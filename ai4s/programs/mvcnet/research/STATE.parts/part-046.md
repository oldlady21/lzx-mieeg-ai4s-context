# State 阅读分段 46

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[22500000, 23000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
193069458,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7252989130434783,
                        "train_loss": 2.910407296747997,
                        "val_acc": 0.7460129310344827,
                        "val_ce_original": 0.7119704568386078,
                        "val_ce_sample_weighted": 0.7220882823755002
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.492753982543945,
                      "learning_rate": 0.001,
                      "train_acc": 0.7214673913043478,
                      "train_loss": 2.92469564183005,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.7018020570278167,
                      "val_ce_sample_weighted": 0.7118841409683228
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed11-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.963790702819825,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5239673913043478,
                        "train_loss": 4.45236120223999,
                        "val_acc": 0.575323275862069,
                        "val_ce_original": 1.070592147509257,
                        "val_ce_sample_weighted": 1.0730556993648925
                      },
                      "11-20": {
                        "gradient_l2": 20.775763702392577,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6309239130434782,
                        "train_loss": 3.6790669486440457,
                        "val_acc": 0.668426724137931,
                        "val_ce_original": 0.8811135369539261,
                        "val_ce_sample_weighted": 0.8841146136152332
                      },
                      "21-30": {
                        "gradient_l2": 20.549248790740968,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6609782608695652,
                        "train_loss": 3.464466494527356,
                        "val_acc": 0.6881465517241379,
                        "val_ce_original": 0.8348665312925974,
                        "val_ce_sample_weighted": 0.8386187701389707
                      },
                      "81-90": {
                        "gradient_l2": 18.19914093017578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7220652173913044,
                        "train_loss": 2.9158939826077432,
                        "val_acc": 0.7408405172413792,
                        "val_ce_original": 0.7377017641067505,
                        "val_ce_sample_weighted": 0.7419924820291585
                      },
                      "91-100": {
                        "gradient_l2": 18.23676643371582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7289945652173914,
                        "train_loss": 2.8562469601631166,
                        "val_acc": 0.7425646551724138,
                        "val_ce_original": 0.7273647771279018,
                        "val_ce_sample_weighted": 0.7315399287075832
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.626386642456055,
                      "learning_rate": 0.001,
                      "train_acc": 0.7241847826086957,
                      "train_loss": 2.9354283439702002,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.7085158745447795,
                      "val_ce_sample_weighted": 0.7136622585099319
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.32502613067627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.526929347826087,
                        "train_loss": 4.421166497263416,
                        "val_acc": 0.5719827586206897,
                        "val_ce_original": 1.0492604740460711,
                        "val_ce_sample_weighted": 1.0601628449456446
                      },
                      "11-20": {
                        "gradient_l2": 19.780093002319337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6315760869565217,
                        "train_loss": 3.678571584306914,
                        "val_acc": 0.6648706896551724,
                        "val_ce_original": 0.8538167856136958,
                        "val_ce_sample_weighted": 0.8662086330611132
                      },
                      "21-30": {
                        "gradient_l2": 19.517949676513673,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6654347826086956,
                        "train_loss": 3.444797034510251,
                        "val_acc": 0.6922413793103448,
                        "val_ce_original": 0.7919593910376231,
                        "val_ce_sample_weighted": 0.8050624343855628
                      },
                      "81-90": {
                        "gradient_l2": 19.347218894958495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7236684782608697,
                        "train_loss": 2.930716844262748,
                        "val_acc": 0.7446120689655172,
                        "val_ce_original": 0.6919188811381658,
                        "val_ce_sample_weighted": 0.7062021368536456
                      },
                      "91-100": {
                        "gradient_l2": 18.817319011688234,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7294293478260869,
                        "train_loss": 2.866194814032522,
                        "val_acc": 0.7507543103448275,
                        "val_ce_original": 0.6780640156070392,
                        "val_ce_sample_weighted": 0.6916589461010079
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.893255233764648,
                      "learning_rate": 0.001,
                      "train_acc": 0.7152173913043478,
                      "train_loss": 2.9331902471081963,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6723979532718658,
                      "val_ce_sample_weighted": 0.6866320854630964
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.20206823348999,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5432608695652175,
                        "train_loss": 4.327740548396932,
                        "val_acc": 0.5851293103448276,
                        "val_ce_original": 1.0254942580064137,
                        "val_ce_sample_weighted": 1.0350605551538794
                      },
                      "11-20": {
                        "gradient_l2": 19.31526699066162,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6566576086956522,
                        "train_loss": 3.5038421721294006,
                        "val_acc": 0.694719827586207,
                        "val_ce_original": 0.8193410476048788,
                        "val_ce_sample_weighted": 0.8318259890737206
                      },
                      "21-30": {
                        "gradient_l2": 19.825516128540038,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6862771739130433,
                        "train_loss": 3.2544923950885902,
                        "val_acc": 0.7214439655172413,
                        "val_ce_original": 0.7576280164718627,
                        "val_ce_sample_weighted": 0.7704972644304406
                      },
                      "81-90": {
                        "gradient_l2": 18.717834091186525,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7515217391304347,
                        "train_loss": 2.6979229084376635,
                        "val_acc": 0.7661637931034482,
                        "val_ce_original": 0.6395031693577766,
                        "val_ce_sample_weighted": 0.653442123480912
                      },
                      "91-100": {
                        "gradient_l2": 19.3101713180542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7576086956521739,
                        "train_loss": 2.635833621847218,
                        "val_acc": 0.7649784482758621,
                        "val_ce_original": 0.633217995762825,
                        "val_ce_sample_weighted": 0.6464336073604123
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.03233528137207,
                      "learning_rate": 0.001,
                      "train_acc": 0.7608695652173914,
                      "train_loss": 2.667189992707351,
                      "val_acc": 0.7747844827586207,
                      "val_ce_original": 0.6311020026604335,
                      "val_ce_sample_weighted": 0.6453498072665314
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.796230888366699,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5047826086956521,
                        "train_loss": 4.52735110809063,
                        "val_acc": 0.5418103448275862,
                        "val_ce_original": 1.0822193280855814,
                        "val_ce_sample_weighted": 1.0927083891013574
                      },
                      "11-20": {
                        "gradient_l2": 20.117698669433594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6169565217391304,
                        "train_loss": 3.80662548747556,
                        "val_acc": 0.6389008620689655,
                        "val_ce_original": 0.898599563439687,
                        "val_ce_sample_weighted": 0.9123640099476125
                      },
                      "21-30": {
                        "gradient_l2": 19.10436944961548,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6440217391304348,
                        "train_loss": 3.576061061332966,
                        "val_acc": 0.6742456896551724,
                        "val_ce_original": 0.8397267778714499,
                        "val_ce_sample_weighted": 0.8541317329324526
                      },
                      "81-90": {
                        "gradient_l2": 20.02399024963379,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7137771739130435,
                        "train_loss": 3.0036677923695794,
                        "val_acc": 0.7301724137931035,
                        "val_ce_original": 0.7238991624116897,
                        "val_ce_sample_weighted": 0.7393722390306408
                      },
                      "91-100": {
                        "gradient_l2": 21.420712089538576,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7168749999999999,
                        "train_loss": 2.951336863123138,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.7162825320164362,
                        "val_ce_sample_weighted": 0.7312529156947958
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.69093132019043,
                      "learning_rate": 0.001,
                      "train_acc": 0.6945652173913044,
                      "train_loss": 3.0862627317165505,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7112301627794901,
                      "val_ce_sample_weighted": 0.7268981717783829
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.584642887115479,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5387228260869565,
                        "train_loss": 4.359344763180305,
                        "val_acc": 0.5840517241379309,
                        "val_ce_original": 1.031212473710378,
                        "val_ce_sample_weighted": 1.0405097340715344
                      },
                      "11-20": {
                        "gradient_l2": 20.51370162963867,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6534782608695652,
                        "train_loss": 3.539789792175951,
                        "val_acc": 0.6919181034482759,
                        "val_ce_original": 0.8193464001019795,
                        "val_ce_sample_weighted": 0.8319216432242558
                      },
                      "21-30": {
                        "gradient_l2": 19.565918731689454,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6805163043478262,
                        "train_loss": 3.313767647743225,
                        "val_acc": 0.7154094827586206,
                        "val_ce_original": 0.763086117307345,
                        "val_ce_sample_weighted": 0.7760795677530355
                      },
                      "81-90": {
                        "gradient_l2": 21.512069129943846,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7371195652173912,
                        "train_loss": 2.797488277945025,
                        "val_acc": 0.7563577586206897,
                        "val_ce_original": 0.6769174101948737,
                        "val_ce_sample_weighted": 0.6914830703673692
                      },
                      "91-100": {
                        "gradient_l2": 20.083223056793212,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7432608695652173,
                        "train_loss": 2.733957095392819,
                        "val_acc": 0.7580818965517242,
                        "val_ce_original": 0.6656324410438538,
                        "val_ce_sample_weighted": 0.6792832119711514
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.406036376953125,
                      "learning_rate": 0.001,
                      "train_acc": 0.7380434782608696,
                      "train_loss": 2.7449845979953635,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.6634987125794093,
                      "val_ce_sample_weighted": 0.6784671529613692
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.004134273529052,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5256521739130434,
                        "train_loss": 4.4105464536568215,
                        "val_acc": 0.5702586206896552,
                        "val_ce_original": 1.0459961819648744,
                        "val_ce_sample_weighted": 1.0562199259626455
                      },
                      "11-20": {
                        "gradient_l2": 19.60196409225464,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6416576086956521,
                        "train_loss": 3.642262762579425,
                        "val_acc": 0.6714439655172413,
                        "val_ce_original": 0.8624532441298168,
                        "val_ce_sample_weighted": 0.8748615460149173
                      },
                      "21-30": {
                        "gradient_l2": 17.750872993469237,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.667961956521739,
                        "train_loss": 3.3929103362149204,
                        "val_acc": 0.702478448275862,
                        "val_ce_original": 0.8008210635185241,
                        "val_ce_sample_weighted": 0.8126841795855555
                      },
                      "81-90": {
                        "gradient_l2": 22.715777778625487,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7401358695652174,
                        "train_loss": 2.7719853738258626,
                        "val_acc": 0.743426724137931,
                        "val_ce_original": 0.6873407417535782,
                        "val_ce_sample_weighted": 0.700451096584057
                      },
                      "91-100": {
                        "gradient_l2": 18.95973434448242,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7489673913043478,
                        "train_loss": 2.704320456447273,
                        "val_acc": 0.7463362068965518,
                        "val_ce_original": 0.6856286418437958,
                        "val_ce_sample_weighted": 0.6980658012217489
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.039036750793457,
                      "learning_rate": 0.001,
                      "train_acc": 0.7434782608695653,
                      "train_loss": 2.7507444825665703,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6862947503725688,
                      "val_ce_sample_weighted": 0.6991826563045896
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.306489562988281,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5328532608695652,
                        "train_loss": 4.361820571587004,
                        "val_acc": 0.5825431034482759,
                        "val_ce_original": 1.0244712205727895,
                        "val_ce_sample_weighted": 1.033476272739213
                      },
                      "11-20": {
                        "gradient_l2": 19.58885908126831,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6497010869565217,
                        "train_loss": 3.542795909273214,
                        "val_acc": 0.6807112068965517,
                        "val_ce_original": 0.8139780074357986,
                        "val_ce_sample_weighted": 0.8256323918186386
                      },
                      "21-30": {
                        "gradient_l2": 18.973268127441408,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.680679347826087,
                        "train_loss": 3.246142420275458,
                        "val_acc": 0.7079741379310345,
                        "val_ce_original": 0.7468140544493992,
                        "val_ce_sample_weighted": 0.759941900804125
                      },
                      "81-90": {
                        "gradient_l2": 21.97525911331177,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7504076086956523,
                        "train_loss": 2.6345218670779262,
                        "val_acc": 0.7512931034482759,
                        "val_ce_original": 0.6367610987027487,
                        "val_ce_sample_weighted": 0.6530712835233788
                      },
                      "91-100": {
                        "gradient_l2": 18.412211990356447,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7549999999999999,
                        "train_loss": 2.5950771185858494,
                        "val_acc": 0.7540948275862069,
                        "val_ce_original": 0.6305090069770813,
                        "val_ce_sample_weighted": 0.646287650383752
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.764989852905273,
                      "learning_rate": 0.001,
                      "train_acc": 0.7451086956521739,
                      "train_loss": 2.721674397073943,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6266215195258459,
                      "val_ce_sample_weighted": 0.6426853419377886
                    },
                    "selected_epoch": 76,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.591120433807372,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5283967391304347,
                        "train_loss": 4.399848847553647,
                        "val_acc": 0.5692887931034483,
                        "val_ce_original": 1.049003508090973,
                        "val_ce_sample_weighted": 1.0589339437155887
                      },
                      "11-20": {
                        "gradient_l2": 20.700030040740966,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6348913043478261,
                        "train_loss": 3.6856509221011193,
                        "val_acc": 0.6543103448275862,
                        "val_ce_original": 0.8733168071508407,
                        "val_ce_sample_weighted": 0.8861637359035427
                      },
                      "21-30": {
                        "gradient_l2": 18.361455726623536,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6587500000000001,
                        "train_loss": 3.4516557438620206,
                        "val_acc": 0.6769396551724138,
                        "val_ce_original": 0.8157765829563142,
                        "val_ce_sample_weighted": 0.8300187806630956
                      },
                      "81-90": {
                        "gradient_l2": 19.49553918838501,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7194565217391304,
                        "train_loss": 2.9350984454154974,
                        "val_acc": 0.7246767241379312,
                        "val_ce_original": 0.7126491237680118,
                        "val_ce_sample_weighted": 0.7298985247468126
                      },
                      "91-100": {
                        "gradient_l2": 18.22337417602539,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7220923913043478,
                        "train_loss": 2.897524905204773,
                        "val_acc": 0.7219827586206897,
                        "val_ce_original": 0.7133458667993546,
                        "val_ce_sample_weighted": 0.7300476945679764
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.731684684753418,
                      "learning_rate": 0.001,
                      "train_acc": 0.7176630434782608,
                      "train_loss": 2.9422950169135786,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.6985454648733139,
                      "val_ce_sample_weighted": 0.7164663369285649
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.696857166290282,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.515570652173913,
                        "train_loss": 4.488433275551632,
                        "val_acc": 0.5598060344827586,
                        "val_ce_original": 1.0683754189809163,
                        "val_ce_sample_weighted": 1.0779241294696416
                      },
                      "11-20": {
                        "gradient_l2": 20.586348819732667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6236413043478262,
                        "train_loss": 3.7818431295197583,
                        "val_acc": 0.6526939655172413,
                        "val_ce_original": 0.8888942384719849,
                        "val_ce_sample_weighted": 0.901837325507197
                      },
                      "21-30": {
                        "gradient_l2": 20.17791690826416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6513858695652174,
                        "train_loss": 3.548965672788949,
                        "val_acc": 0.6808189655172414,
                        "val_ce_original": 0.8287687784433364,
                        "val_ce_sample_weighted": 0.8420091607447328
                      },
                      "81-90": {
                        "gradient_l2": 20.55055332183838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7186413043478261,
                        "train_loss": 2.9608807045837926,
                        "val_acc": 0.7276939655172414,
                        "val_ce_original": 0.7099208195010821,
                        "val_ce_sample_weighted": 0.7267532095313072
                      },
                      "91-100": {
                        "gradient_l2": 17.384429740905762,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.725,
                        "train_loss": 2.915762918570946,
                        "val_acc": 0.7324353448275862,
                        "val_ce_original": 0.711610116759936,
                        "val_ce_sample_weighted": 0.7278457628241901
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.398552894592285,
                      "learning_rate": 0.001,
                      "train_acc": 0.7347826086956522,
                      "train_loss": 2.8900649794216813,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7065524558226267,
                      "val_ce_sample_weighted": 0.7215270831667143
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed10-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.32448558807373,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5241847826086956,
                        "train_loss": 4.4478863231067,
                        "val_acc": 0.560344827586207,
                        "val_ce_original": 1.0692972226937614,
                        "val_ce_sample_weighted": 1.0732732178836033
                      },
                      "11-20": {
                        "gradient_l2": 20.521601486206055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6336684782608696,
                        "train_loss": 3.686251200478652,
                        "val_acc": 0.6546336206896551,
                        "val_ce_original": 0.8943365740776063,
                        "val_ce_sample_weighted": 0.901723778864433
                      },
                      "21-30": {
                        "gradient_l2": 19.687494850158693,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6625543478260869,
                        "train_loss": 3.454655447088439,
                        "val_acc": 0.6755387931034482,
                        "val_ce_original": 0.8497388593355814,
                        "val_ce_sample_weighted": 0.857525669706279
                      },
                      "81-90": {
                        "gradient_l2": 22.452692127227785,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7248097826086957,
                        "train_loss": 2.9078736186027525,
                        "val_acc": 0.721875,
                        "val_ce_original": 0.7580535757541658,
                        "val_ce_sample_weighted": 0.7666281130807153
                      },
                      "91-100": {
                        "gradient_l2": 18.179985141754152,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7279347826086957,
                        "train_loss": 2.8683525258097156,
                        "val_acc": 0.7185344827586206,
                        "val_ce_original": 0.7595323014259339,
                        "val_ce_sample_weighted": 0.7676124932437107
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.738147735595703,
                      "learning_rate": 0.001,
                      "train_acc": 0.721195652173913,
                      "train_loss": 2.946087658405304,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.754799364010493,
                      "val_ce_sample_weighted": 0.7627761199556548
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.239098644256593,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5236413043478262,
                        "train_loss": 4.429881137403949,
                        "val_acc": 0.5717672413793105,
                        "val_ce_original": 1.0547398976484934,
                        "val_ce_sample_weighted": 1.0625595758701192
                      },
                      "11-20": {
                        "gradient_l2": 21.58902530670166,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.634429347826087,
                        "train_loss": 3.6808726261402,
                        "val_acc": 0.6707974137931034,
                        "val_ce_original": 0.8695230627059937,
                        "val_ce_sample_weighted": 0.8804135848735941
                      },
                      "21-30": {
                        "gradient_l2": 19.177479362487794,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6613315217391305,
                        "train_loss": 3.428695594853368,
                        "val_acc": 0.6987068965517242,
                        "val_ce_original": 0.8066086951891581,
                        "val_ce_sample_weighted": 0.8181346244853118
                      },
                      "81-90": {
                        "gradient_l2": 17.9883620262146,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7211413043478261,
                        "train_loss": 2.926144393764693,
                        "val_acc": 0.7501077586206897,
                        "val_ce_original": 0.7064974906047186,
                        "val_ce_sample_weighted": 0.7169792104383994
                      },
                      "91-100": {
                        "gradient_l2": 17.800431537628175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7257608695652176,
                        "train_loss": 2.8782772434168846,
                        "val_acc": 0.7483836206896552,
                        "val_ce_original": 0.705461066365242,
                        "val_ce_sample_weighted": 0.7156695657762988
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.702193260192871,
                      "learning_rate": 0.001,
                      "train_acc": 0.7203804347826087,
                      "train_loss": 2.9100765935305892,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6892914970715841,
                      "val_ce_sample_weighted": 0.700064178170829
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.392655754089354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5390489130434781,
                        "train_loss": 4.32483074623963,
                        "val_acc": 0.5925646551724137,
                        "val_ce_original": 1.0324046154816946,
                        "val_ce_sample_weighted": 1.0391235478993122
                      },
                      "11-20": {
                        "gradient_l2": 20.670127391815186,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6611684782608697,
                        "train_loss": 3.4937469955148366,
                        "val_acc": 0.6891163793103449,
                        "val_ce_original": 0.8216115605831147,
                        "val_ce_sample_weighted": 0.8297260853750952
                      },
                      "21-30": {
                        "gradient_l2": 19.550632286071778,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6933152173913043,
                        "train_loss": 3.230270939448784,
                        "val_acc": 0.7205818965517242,
                        "val_ce_original": 0.7527737802267074,
                        "val_ce_sample_weighted": 0.7614377097836856
                      },
                      "81-90": {
                        "gradient_l2": 17.47115526199341,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7498913043478261,
                        "train_loss": 2.6877569453469636,
                        "val_acc": 0.7689655172413794,
                        "val_ce_original": 0.6508153674999873,
                        "val_ce_sample_weighted": 0.6593093545272433
                      },
                      "91-100": {
                        "gradient_l2": 19.978523635864256,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7568750000000002,
                        "train_loss": 2.6319774919542773,
                        "val_acc": 0.7714439655172414,
                        "val_ce_original": 0.6471646392345429,
                        "val_ce_sample_weighted": 0.6554193189431881
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.451080322265625,
                      "learning_rate": 0.001,
                      "train_acc": 0.7527173913043478,
                      "train_loss": 2.6736728631216904,
                      "val_acc": 0.7931034482758621,
                      "val_ce_original": 0.6292780200640361,
                      "val_ce_sample_weighted": 0.6375869903071173
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.579689407348633,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.507554347826087,
                        "train_loss": 4.521782417544003,
                        "val_acc": 0.5401939655172413,
                        "val_ce_original": 1.09272580464681,
                        "val_ce_sample_weighted": 1.1000202910653476
                      },
                      "11-20": {
                        "gradient_l2": 20.142460536956786,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.620108695652174,
                        "train_loss": 3.7782650039113803,
                        "val_acc": 0.6436422413793104,
                        "val_ce_original": 0.912583327293396,
                        "val_ce_sample_weighted": 0.9234154323051718
                      },
                      "21-30": {
                        "gradient_l2": 17.54401741027832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6491304347826088,
                        "train_loss": 3.5527156266672852,
                        "val_acc": 0.6713362068965516,
                        "val_ce_original": 0.8544488096237183,
                        "val_ce_sample_weighted": 0.8659171624430295
                      },
                      "81-90": {
                        "gradient_l2": 17.21124610900879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7189130434782609,
                        "train_loss": 2.9709388021765086,
                        "val_acc": 0.7280172413793103,
                        "val_ce_original": 0.7424301995833715,
                        "val_ce_sample_weighted": 0.7531236067928117
                      },
                      "91-100": {
                        "gradient_l2": 17.23353452682495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7193478260869565,
                        "train_loss": 2.929603274526267,
                        "val_acc": 0.7353448275862069,
                        "val_ce_original": 0.7349308468898137,
                        "val_ce_sample_weighted": 0.7454683733397517
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.340364456176758,
                      "learning_rate": 0.001,
                      "train_acc": 0.7192934782608695,
                      "train_loss": 2.926088337240548,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7256374816099803,
                      "val_ce_sample_weighted": 0.736280023024
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.897665882110594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5317119565217392,
                        "train_loss": 4.358969403546431,
                        "val_acc": 0.5860991379310344,
                        "val_ce_original": 1.0312427775065105,
                        "val_ce_sample_weighted": 1.0380249783910553
                      },
                      "11-20": {
                        "gradient_l2": 21.171105098724365,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6502173913043479,
                        "train_loss": 3.5597373621217137,
                        "val_acc": 0.6926724137931035,
                        "val_ce_original": 0.830369207461675,
                        "val_ce_sample_weighted": 0.8393501869563398
                      },
                      "21-30": {
                        "gradient_l2": 18.88316535949707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6820652173913043,
                        "train_loss": 3.3046302117150406,
                        "val_acc": 0.7161637931034484,
                        "val_ce_original": 0.771720349987348,
                        "val_ce_sample_weighted": 0.7804975658655167
                      },
                      "81-90": {
                        "gradient_l2": 18.603666591644288,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7370652173913044,
                        "train_loss": 2.794552485079601,
                        "val_acc": 0.7574353448275862,
                        "val_ce_original": 0.6740563893318177,
                        "val_ce_sample_weighted": 0.6813115620407565
                      },
                      "91-100": {
                        "gradient_l2": 19.37280139923096,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7428532608695652,
                        "train_loss": 2.732237150751311,
                        "val_acc": 0.7639008620689655,
                        "val_ce_original": 0.6706815507014593,
                        "val_ce_sample_weighted": 0.6773761613615628
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.34377098083496,
                      "learning_rate": 0.001,
                      "train_acc": 0.725,
                      "train_loss": 2.829150915145874,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6677015086015066,
                      "val_ce_sample_weighted": 0.6750790939248842
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.830054569244385,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5324728260869566,
                        "train_loss": 4.369470237041343,
                        "val_acc": 0.5866379310344827,
                        "val_ce_original": 1.0359035241603851,
                        "val_ce_sample_weighted": 1.0440870058947598
                      },
                      "11-20": {
                        "gradient_l2": 19.737760639190675,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6487228260869565,
                        "train_loss": 3.5780446093657927,
                        "val_acc": 0.684698275862069,
                        "val_ce_original": 0.8380870101849238,
                        "val_ce_sample_weighted": 0.8481448131388631
                      },
                      "21-30": {
                        "gradient_l2": 19.092977428436278,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6827173913043478,
                        "train_loss": 3.314878249990529,
                        "val_acc": 0.7076508620689655,
                        "val_ce_original": 0.7845380260547002,
                        "val_ce_sample_weighted": 0.7945863276720048
                      },
                      "81-90": {
                        "gradient_l2": 16.824726486206053,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7437771739130434,
                        "train_loss": 2.7498521130660487,
                        "val_acc": 0.7560344827586206,
                        "val_ce_original": 0.6715978139638902,
                        "val_ce_sample_weighted": 0.6824018826772427
                      },
                      "91-100": {
                        "gradient_l2": 17.82725887298584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7529347826086956,
                        "train_loss": 2.6785150147717576,
                        "val_acc": 0.7608836206896552,
                        "val_ce_original": 0.6696681549151738,
                        "val_ce_sample_weighted": 0.6798516245751546
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.698932647705078,
                      "learning_rate": 0.001,
                      "train_acc": 0.75625,
                      "train_loss": 2.6623427292396284,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6566851894060771,
                      "val_ce_sample_weighted": 0.6671289452191057
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.952085876464842,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5341304347826087,
                        "train_loss": 4.331625932660596,
                        "val_acc": 0.5927801724137931,
                        "val_ce_original": 1.0183540320396423,
                        "val_ce_sample_weighted": 1.0263905640306143
                      },
                      "11-20": {
                        "gradient_l2": 21.165052223205567,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6527717391304348,
                        "train_loss": 3.5042005810244325,
                        "val_acc": 0.689116379310345,
                        "val_ce_original": 0.814005076289177,
                        "val_ce_sample_weighted": 0.8231822563656446
                      },
                      "21-30": {
                        "gradient_l2": 20.95198736190796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6886684782608695,
                        "train_loss": 3.2190320569893407,
                        "val_acc": 0.7168103448275861,
                        "val_ce_original": 0.7511272352933884,
                        "val_ce_sample_weighted": 0.7593533508736512
                      },
                      "81-90": {
                        "gradient_l2": 19.356161212921144,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7529076086956522,
                        "train_loss": 2.624900114947352,
                        "val_acc": 0.7657327586206897,
                        "val_ce_original": 0.638061503370603,
                        "val_ce_sample_weighted": 0.6449251364017355
                      },
                      "91-100": {
                        "gradient_l2": 19.0417142868042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7601086956521739,
                        "train_loss": 2.5672268725674727,
                        "val_acc": 0.7667025862068966,
                        "val_ce_original": 0.6397124404708545,
                        "val_ce_sample_weighted": 0.6469073747766428
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.90220832824707,
                      "learning_rate": 0.001,
                      "train_acc": 0.7671195652173913,
                      "train_loss": 2.578182002593731,
                      "val_acc": 0.7834051724137931,
                      "val_ce_original": 0.6182823956012726,
                      "val_ce_sample_weighted": 0.6257199408679173
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.321131324768068,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5179891304347826,
                        "train_loss": 4.461679595914381,
                        "val_acc": 0.564655172413793,
                        "val_ce_original": 1.065532126426697,
                        "val_ce_sample_weighted": 1.0749542731663275
                      },
                      "11-20": {
                        "gradient_l2": 19.890697479248047,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6320380434782609,
                        "train_loss": 3.6952892500778725,
                        "val_acc": 0.6643318965517241,
                        "val_ce_original": 0.8716519312063852,
                        "val_ce_sample_weighted": 0.8831357253008875
                      },
                      "21-30": {
                        "gradient_l2": 19.184759521484374,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6662771739130435,
                        "train_loss": 3.4311876399763697,
                        "val_acc": 0.6858836206896551,
                        "val_ce_original": 0.818578220407168,
                        "val_ce_sample_weighted": 0.8297040298067289
                      },
                      "81-90": {
                        "gradient_l2": 17.695925998687745,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7238586956521739,
                        "train_loss": 2.8991132448459496,
                        "val_acc": 0.7359913793103448,
                        "val_ce_original": 0.7167385631799698,
                        "val_ce_sample_weighted": 0.7277140946223818
                      },
                      "91-100": {
                        "gradient_l2": 16.46082181930542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7268478260869565,
                        "train_loss": 2.8517842633970854,
                        "val_acc": 0.7446120689655172,
                        "val_ce_original": 0.7105537855625152,
                        "val_ce_sample_weighted": 0.7210386598932331
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.257572174072266,
                      "learning_rate": 0.001,
                      "train_acc": 0.7214673913043478,
                      "train_loss": 2.8282498121261597,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.7026173988978068,
                      "val_ce_sample_weighted": 0.7132492178472979
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.400841522216798,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5160597826086957,
                        "train_loss": 4.483331365831967,
                        "val_acc": 0.5605603448275863,
                        "val_ce_original": 1.074819944302241,
                        "val_ce_sample_weighted": 1.080944679317803
                      },
                      "11-20": {
                        "gradient_l2": 20.6263147354126,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6251358695652174,
                        "train_loss": 3.739048959468973,
                        "val_acc": 0.663146551724138,
                        "val_ce_original": 0.8865233465035756,
                        "val_ce_sample_weighted": 0.8955873616810504
                      },
                      "21-30": {
                        "gradient_l2": 20.071038055419923,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6591847826086957,
                        "train_loss": 3.5041111193854233,
                        "val_acc": 0.6856681034482759,
                        "val_ce_original": 0.8380800201495487,
                        "val_ce_sample_weighted": 0.8479680819758053
                      },
                      "81-90": {
                        "gradient_l2": 18.22907886505127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7172282608695653,
                        "train_loss": 2.9557606799849148,
                        "val_acc": 0.7417025862068966,
                        "val_ce_original": 0.7243836271762847,
                        "val_ce_sample_weighted": 0.7353871759669534
                      },
                      "91-100": {
                        "gradient_l2": 18.576331615447998,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7253532608695652,
                        "train_loss": 2.915662094642376,
                        "val_acc": 0.7453663793103449,
                        "val_ce_original": 0.7200575516621271,
                        "val_ce_sample_weighted": 0.7308942933534753
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.827842712402344,
                      "learning_rate": 0.001,
                      "train_acc": 0.7298913043478261,
                      "train_loss": 2.9196853637695312,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7008764803409576,
                      "val_ce_sample_weighted": 0.713553693787805
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed11-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.06194496154785,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5246467391304348,
                        "train_loss": 4.443966416243849,
                        "val_acc": 0.5685344827586207,
                        "val_ce_original": 1.0685855158170063,
                        "val_ce_sample_weighted": 1.0710544349818396
                      },
                      "11-20": {
                        "gradient_l2": 21.763119602203368,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6322554347826087,
                        "train_loss": 3.6790096726910817,
                        "val_acc": 0.6758620689655173,
                        "val_ce_original": 0.8746372693777085,
                        "val_ce_sample_weighted": 0.8778189975639871
                      },
                      "21-30": {
                        "gradient_l2": 21.875100898742676,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6648913043478262,
                        "train_loss": 3.448785998903472,
                        "val_acc": 0.691271551724138,
                        "val_ce_original": 0.829573101202647,
                        "val_ce_sample_weighted": 0.8332304481802314
                      },
                      "81-90": {
                        "gradient_l2": 18.374490547180176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7243478260869565,
                        "train_loss": 2.8945702748052007,
                        "val_acc": 0.7359913793103448,
                        "val_ce_original": 0.7332778590917587,
                        "val_ce_sample_weighted": 0.7366437759892694
                      },
                      "91-100": {
                        "gradient_l2": 19.138989448547363,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7348369565217391,
                        "train_loss": 2.829111090405234,
                        "val_acc": 0.7466594827586206,
                        "val_ce_original": 0.7150145083665848,
                        "val_ce_sample_weighted": 0.718068340112423
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.342235565185547,
                      "learning_rate": 0.001,
                      "train_acc": 0.7244565217391304,
                      "train_loss": 2.9320019278033027,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7109403173128764,
                      "val_ce_sample_weighted": 0.714213831671353
                    },
                    "selected_epoch": 77,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.185331583023071,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.479266304347826,
                        "train_loss": 4.795752494499601,
                        "val_acc": 0.5238146551724139,
                        "val_ce_original": 1.1221454052130384,
                        "val_ce_sample_weighted": 1.130915725642237
                      },
                      "11-20": {
                        "gradient_l2": 12.768047428131103,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5928532608695652,
                        "train_loss": 4.148672217336195,
                        "val_acc": 0.6349137931034483,
                        "val_ce_original": 0.9246026657025019,
                        "val_ce_sample_weighted": 0.935421860012515
                      },
                      "21-30": {
                        "gradient_l2": 12.912483596801758,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6224999999999999,
                        "train_loss": 3.915754176008291,
                        "val_acc": 0.6741379310344827,
                        "val_ce_original": 0.8624724000692368,
                        "val_ce_sample_weighted": 0.8740018776778518
                      },
                      "81-90": {
                        "gradient_l2": 13.51458158493042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6878532608695652,
                        "train_loss": 3.4154258723916677,
                        "val_acc": 0.7301724137931034,
                        "val_ce_original": 0.7326337818304698,
                        "val_ce_sample_weighted": 0.7449109415555822
                      },
                      "91-100": {
                        "gradient_l2": 14.113689136505126,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6927717391304349,
                        "train_loss": 3.358475683064296,
                        "val_acc": 0.7273706896551724,
                        "val_ce_original": 0.7302866743008295,
                        "val_ce_sample_weighted": 0.7423554361894212
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.49189281463623,
                      "learning_rate": 0.001,
                      "train_acc": 0.686141304347826,
                      "train_loss": 3.3828791256608635,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7271144886811575,
                      "val_ce_sample_weighted": 0.7400793237932797
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.946766233444214,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5087228260869565,
                        "train_loss": 4.6082244100241825,
                        "val_acc": 0.5723060344827586,
                        "val_ce_original": 1.0675448691844942,
                        "val_ce_sample_weighted": 1.0760398887354752
                      },
                      "11-20": {
                        "gradient_l2": 13.638901615142823,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6173641304347826,
                        "train_loss": 3.9315486566773776,
                        "val_acc": 0.6785560344827586,
                        "val_ce_original": 0.8729090517759323,
                        "val_ce_sample_weighted": 0.8825700669453062
                      },
                      "21-30": {
                        "gradient_l2": 14.423191928863526,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6517934782608695,
                        "train_loss": 3.692767749572623,
                        "val_acc": 0.6992456896551724,
                        "val_ce_original": 0.8154692010084788,
                        "val_ce_sample_weighted": 0.8256679998389606
                      },
                      "81-90": {
                        "gradient_l2": 14.430452156066895,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.713179347826087,
                        "train_loss": 3.189963435715643,
                        "val_acc": 0.7574353448275861,
                        "val_ce_original": 0.6904785029093424,
                        "val_ce_sample_weighted": 0.7012256860733033
                      },
                      "91-100": {
                        "gradient_l2": 14.327764892578125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7195923913043478,
                        "train_loss": 3.1368987811022793,
                        "val_acc": 0.7627155172413793,
                        "val_ce_original": 0.6806788810094198,
                        "val_ce_sample_weighted": 0.6908974951711194
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.28299331665039,
                      "learning_rate": 0.001,
                      "train_acc": 0.7135869565217391,
                      "train_loss": 3.2066906032891107,
                      "val_acc": 0.7737068965517241,
                      "val_ce_original": 0.6815701842308044,
                      "val_ce_sample_weighted": 0.690963888990468
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.975347518920898,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46964673913043475,
                        "train_loss": 4.8139965394447595,
                        "val_acc": 0.5321120689655172,
                        "val_ce_original": 1.1322958377997079,
                        "val_ce_sample_weighted": 1.1419631489391986
                      },
                      "11-20": {
                        "gradient_l2": 12.25419659614563,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5742391304347827,
                        "train_loss": 4.219675696307215,
                        "val_acc": 0.6232758620689656,
                        "val_ce_original": 0.9577627118428549,
                        "val_ce_sample_weighted": 0.9713038436297712
                      },
                      "21-30": {
                        "gradient_l2": 13.237486743927002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6037771739130435,
                        "train_loss": 4.00611216446449,
                        "val_acc": 0.6438577586206897,
                        "val_ce_original": 0.9018762383858363,
                        "val_ce_sample_weighted": 0.9167746324991359
                      },
                      "81-90": {
                        "gradient_l2": 15.323252487182618,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6735597826086958,
                        "train_loss": 3.4763282751214915,
                        "val_acc": 0.7095905172413792,
                        "val_ce_original": 0.7759103824694951,
                        "val_ce_sample_weighted": 0.7903962895787995
                      },
                      "91-100": {
                        "gradient_l2": 15.015459442138672,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6786413043478261,
                        "train_loss": 3.4316824711602307,
                        "val_acc": 0.7141163793103449,
                        "val_ce_original": 0.7738334647814431,
                        "val_ce_sample_weighted": 0.7883972752710868
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.31484317779541,
                      "learning_rate": 0.001,
                      "train_acc": 0.6663043478260869,
                      "train_loss": 3.5007880679492294,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7807246387004853,
                      "val_ce_sample_weighted": 0.7930545519138205
                    },
                    "selected_epoch": 76,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.974554395675659,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49497282608695653,
                        "train_loss": 4.661636732775589,
                        "val_acc": 0.5657327586206897,
                        "val_ce_original": 1.085614854892095,
                        "val_ce_sample_weighted": 1.0953630603592972
                      },
                      "11-20": {
                        "gradient_l2": 12.020158290863037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6124184782608696,
                        "train_loss": 3.960951866363657,
                        "val_acc": 0.6632543103448276,
                        "val_ce_original": 0.8861841901143392,
                        "val_ce_sample_weighted": 0.8974993230967687
                      },
                      "21-30": {
                        "gradient_l2": 14.964555740356445,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6425543478260869,
                        "train_loss": 3.7407363016029884,
                        "val_acc": 0.6808189655172414,
                        "val_ce_original": 0.8368309795856476,
                        "val_ce_sample_weighted": 0.8487515714661829
                      },
                      "81-90": {
                        "gradient_l2": 16.610928058624268,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7052445652173913,
                        "train_loss": 3.2682731505098013,
                        "val_acc": 0.7386853448275862,
                        "val_ce_original": 0.7164406541983286,
                        "val_ce_sample_weighted": 0.7280758820731065
                      },
                      "91-100": {
                        "gradient_l2": 15.421127223968506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7079347826086956,
                        "train_loss": 3.221251034736633,
                        "val_acc": 0.7440732758620691,
                        "val_ce_original": 0.7126325484116872,
                        "val_ce_sample_weighted": 0.7238270056658777
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.692075729370117,
                      "learning_rate": 0.001,
                      "train_acc": 0.7010869565217391,
                      "train_loss": 3.3344595678921403,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.7188240627447764,
                      "val_ce_sample_weighted": 0.7297207682297148
                    },
                    "selected_epoch": 73,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.440489387512207,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4989945652173913,
                        "train_loss": 4.640303345384269,
                        "val_acc": 0.5560344827586208,
                        "val_ce_original": 1.0872224950790406,
                        "val_ce_sample_weighted": 1.0952680534329908
                      },
                      "11-20": {
                        "gradient_l2": 11.394085025787353,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6073641304347825,
                        "train_loss": 3.984102483042355,
                        "val_acc": 0.6600215517241379,
                        "val_ce_original": 0.903902252316475,
                        "val_ce_sample_weighted": 0.9131483376026154
                      },
                      "21-30": {
                        "gradient_l2": 13.804276466369629,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6403532608695652,
                        "train_loss": 3.7356835969563185,
                        "val_acc": 0.6857758620689655,
                        "val_ce_original": 0.8414630820353827,
                        "val_ce_sample_weighted": 0.8520400469673092
                      },
                      "81-90": {
                        "gradient_l2": 16.297612190246582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7091032608695651,
                        "train_loss": 3.208744518510227,
                        "val_acc": 0.7469827586206896,
                        "val_ce_original": 0.6961082756519318,
                        "val_ce_sample_weighted": 0.7081548997040452
                      },
                      "91-100": {
                        "gradient_l2": 14.182146453857422,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7142391304347827,
                        "train_loss": 3.168265815849962,
                        "val_acc": 0.7459051724137931,
                        "val_ce_original": 0.6964607753356298,
                        "val_ce_sample_weighted": 0.7088340484890444
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.547131538391113,
                      "learning_rate": 0.001,
                      "train_acc": 0.7095108695652174,
                      "train_loss": 3.2050432542274736,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6841159760951996,
                      "val_ce_sample_weighted": 0.6961013828885967
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.791797876358032,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49845108695652174,
                        "train_loss": 4.6564119252665295,
                        "val_acc": 0.5677801724137932,
                        "val_ce_original": 1.0729207587242127,
                        "val_ce_sample_weighted": 1.0821735941130537
                      },
                      "11-20": {
                        "gradient_l2": 12.23837594985962,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6152989130434783,
                        "train_loss": 3.9522276989344896,
                        "val_acc": 0.668426724137931,
                        "val_ce_original": 0.8636880195140838,
                        "val_ce_sample_weighted": 0.8736353750886587
                      },
                      "21-30": {
                        "gradient_l2": 15.297561931610108,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6498097826086957,
                        "train_loss": 3.6812812632527843,
                        "val_acc": 0.6965517241379311,
                        "val_ce_original": 0.7942302441596985,
                        "val_ce_sample_weighted": 0.8055092371743301
                      },
                      "81-90": {
                        "gradient_l2": 17.788325595855714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7201630434782608,
                        "train_loss": 3.116566645688024,
                        "val_acc": 0.7546336206896551,
                        "val_ce_original": 0.6613190804918607,
                        "val_ce_sample_weighted": 0.6745656240089186
                      },
                      "91-100": {
                        "gradient_l2": 14.517519474029541,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7208695652173912,
                        "train_loss": 3.085204402331648,
                        "val_acc": 0.7519396551724138,
                        "val_ce_original": 0.6594722278912862,
                        "val_ce_sample_weighted": 0.6726775816802321
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.974678993225098,
                      "learning_rate": 0.001,
                      "train_acc": 0.7206521739130435,
                      "train_loss": 3.0849518611513336,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6452818959951401,
                      "val_ce_sample_weighted": 0.6598835109636702
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.039146041870117,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.489483695652174,
                        "train_loss": 4.679150733043407,
                        "val_acc": 0.5455818965517242,
                        "val_ce_original": 1.104853148460388,
                        "val_ce_sample_weighted": 1.112434576092095
                      },
                      "11-20": {
                        "gradient_l2": 10.97607593536377,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.586875,
                        "train_loss": 4.085604584217071,
                        "val_acc": 0.638469827586207,
                        "val_ce_original": 0.9358495604991912,
                        "val_ce_sample_weighted": 0.9450399920858186
                      },
                      "21-30": {
                        "gradient_l2": 12.580470275878906,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6223369565217391,
                        "train_loss": 3.851701028182589,
                        "val_acc": 0.6579741379310344,
                        "val_ce_original": 0.8809165672461192,
                        "val_ce_sample_weighted": 0.891809058189392
                      },
                      "81-90": {
                        "gradient_l2": 16.108913707733155,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6878804347826086,
                        "train_loss": 3.351616408496068,
                        "val_acc": 0.7233836206896551,
                        "val_ce_original": 0.7461458832025528,
                        "val_ce_sample_weighted": 0.7575987541470035
                      },
                      "91-100": {
                        "gradient_l2": 13.017931842803955,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6906793478260871,
                        "train_loss": 3.308669010113025,
                        "val_acc": 0.7248922413793103,
                        "val_ce_original": 0.7387477606534958,
                        "val_ce_sample_weighted": 0.7499910164495994
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.464763641357422,
                      "learning_rate": 0.001,
                      "train_acc": 0.68125,
                      "train_loss": 3.3205361941765092,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.747341783841451,
                      "val_ce_sample_weighted": 0.7564847633756441
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.703536415100098,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46739130434782605,
                        "train_loss": 4.844916884241433,
                        "val_acc": 0.5293103448275862,
                        "val_ce_original": 1.1380456805229184,
                        "val_ce_sample_weighted": 1.1471457349842993
                      },
                      "11-20": {
                        "gradient_l2": 10.839934158325196,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5720380434782608,
                        "train_loss": 4.283818099827602,
                        "val_acc": 0.6311422413793103,
                        "val_ce_original": 0.9588498059908549,
                        "val_ce_sample_weighted": 0.971145025203968
                      },
                      "21-30": {
                        "gradient_l2": 12.062536144256592,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6114673913043479,
                        "train_loss": 4.012950873786005,
                        "val_acc": 0.6582974137931036,
                        "val_ce_original": 0.8894669993718465,
                        "val_ce_sample_weighted": 0.9037030705090228
                      },
                      "81-90": {
                        "gradient_l2": 16.590195751190187,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6811956521739131,
                        "train_loss": 3.451444837142681,
                        "val_acc": 0.7217672413793104,
                        "val_ce_original": 0.7532444712519647,
                        "val_ce_sample_weighted": 0.7689763059390002
                      },
                      "91-100": {
                        "gradient_l2": 14.014661312103271,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6859239130434782,
                        "train_loss": 3.401232450172819,
                        "val_acc": 0.7191810344827587,
                        "val_ce_original": 0.7507844809691111,
                        "val_ce_sample_weighted": 0.766410184523155
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.4638090133667,
                      "learning_rate": 0.001,
                      "train_acc": 0.6733695652173913,
                      "train_loss": 3.4497743392812796,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7537987927595774,
                      "val_ce_sample_weighted": 0.7690614523558781
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed10-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.54158706665039,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4747826086956522,
                        "train_loss": 4.78025160822375,
                        "val_acc": 0.5295258620689656,
                        "val_ce_original": 1.1344199705123903,
                        "val_ce_sample_weighted": 1.1440428035012606
                      },
                      "11-20": {
                        "gradient_l2": 12.581030654907227,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.584320652173913,
                        "train_loss": 4.140856077753264,
                        "val_acc": 0.628448275862069,
                        "val_ce_original": 0.9571716876824696,
                        "val_ce_sample_weighted": 0.9704638343432854
                      },
                      "21-30": {
                        "gradient_l2": 13.822513866424561,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.615,
                        "train_loss": 3.8973716328883996,
                        "val_acc": 0.6545258620689656,
                        "val_ce_original": 0.9052129062016807,
                        "val_ce_sample_weighted": 0.9180109726971593
                      },
                      "81-90": {
                        "gradient_l2": 15.198319911956787,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6867934782608697,
                        "train_loss": 3.357600592744761,
                        "val_acc": 0.7095905172413792,
                        "val_ce_original": 0.7903785884380341,
                        "val_ce_sample_weighted": 0.8026607672716007
                      },
                      "91-100": {
                        "gradient_l2": 14.565892314910888,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6892663043478261,
                        "train_loss": 3.3223318346615494,
                        "val_acc": 0.710344827586207,
                        "val_ce_original": 0.7837589152654012,
                        "val_ce_sample_weighted": 0.7952482386909682
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.529698371887207,
                      "learning_rate": 0.001,
                      "train_acc": 0.689945652173913,
                      "train_loss": 3.355277620512864,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7778477112452189,
                      "val_ce_sample_weighted": 0.790747863465342
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.231292247772217,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4832065217391305,
                        "train_loss": 4.7794278716218885,
                        "val_acc": 0.5469827586206897,
                        "val_ce_original": 1.1219101989269258,
                        "val_ce_sample_weighted": 1.1302697222808311
                      },
                      "11-20": {
                        "gradient_l2": 13.051350402832032,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5875815217391305,
                        "train_loss": 4.131499846228238,
                        "val_acc": 0.644073275862069,
                        "val_ce_original": 0.931846336523692,
                        "val_ce_sample_weighted": 0.9419224609588754
                      },
                      "21-30": {
                        "gradient_l2": 13.800146579742432,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6266576086956522,
                        "train_loss": 3.8732154114493005,
                        "val_acc": 0.6726293103448275,
                        "val_ce_original": 0.8672881311178207,
                        "val_ce_sample_weighted": 0.8765962929561221
                      },
                      "81-90": {
                        "gradient_l2": 13.89670352935791,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6888858695652175,
                        "train_loss": 3.3722162970181166,
                        "val_acc": 0.7286637931034483,
                        "val_ce_original": 0.7370205712318421,
                        "val_ce_sample_weighted": 0.7444307818494995
                      },
                      "91-100": {
                        "gradient_l2": 13.941748142242432,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6951630434782609,
                        "train_loss": 3.334145341248348,
                        "val_acc": 0.7363146551724138,
                        "val_ce_original": 0.7259258208672206,
                        "val_ce_sample_weighted": 0.7329962117918607
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.9260835647583,
                      "learning_rate": 0.001,
                      "train_acc": 0.6964673913043479,
                      "train_loss": 3.4143564454440414,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7359186132748922,
                      "val_ce_sample_weighted": 0.7439874636715856
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.11905345916748,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.503804347826087,
                        "train_loss": 4.64514536035472,
                        "val_acc": 0.572521551724138,
                        "val_ce_original": 1.0871441066265106,
                        "val_ce_sample_weighted": 1.0932812347494323
                      },
                      "11-20": {
                        "gradient_l2": 13.066089725494384,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.613125,
                        "train_loss": 3.9600348357496586,
                        "val_acc": 0.6709051724137931,
                        "val_ce_original": 0.892268252770106,
                        "val_ce_sample_weighted": 0.899269127023631
                      },
                      "21-30": {
                        "gradient_l2": 14.371239280700683,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6532880434782607,
                        "train_loss": 3.6802010326549928,
                        "val_acc": 0.7091594827586207,
                        "val_ce_original": 0.8160363074143728,
                        "val_ce_sample_weighted": 0.8226623290571673
                      },
                      "81-90": {
                        "gradient_l2": 14.87436408996582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.717445652173913,
                        "train_loss": 3.1330583572387694,
                        "val_acc": 0.7618534482758622,
                        "val_ce_original": 0.682496131658554,
                        "val_ce_sample_weighted": 0.6880334823295987
                      },
                      "91-100": {
                        "gradient_l2": 13.942273998260498,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7286141304347826,
                        "train_loss": 3.074433173804448,
                        "val_acc": 0.7715517241379309,
                        "val_ce_original": 0.6714627158641815,
                        "val_ce_sample_weighted": 0.6764847743100133
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.16254234313965,
                      "learning_rate": 0.001,
                      "train_acc": 0.7277173913043479,
                      "train_loss": 3.085429203921351,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6643914043903351,
                      "val_ce_sample_weighted": 0.6684866342051276
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.296681118011474,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.460625,
                        "train_loss": 4.8461636341851335,
                        "val_acc": 0.5327586206896553,
                        "val_ce_original": 1.1475651633739472,
                        "val_ce_sample_weighted": 1.1554569289602084
                      },
                      "11-20": {
                        "gradient_l2": 12.036026668548583,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.569375,
                        "train_loss": 4.234571703549088,
                        "val_acc": 0.6160560344827586,
                        "val_ce_original": 0.9776280363400778,
                        "val_ce_sample_weighted": 0.9882083788000303
                      },
                      "21-30": {
                        "gradient_l2": 12.571052646636963,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6085054347826087,
                        "train_loss": 3.9722552628352723,
                        "val_acc": 0.6479525862068964,
                        "val_ce_original": 0.9122015750408172,
                        "val_ce_sample_weighted": 0.9219717432712686
                      },
                      "81-90": {
                        "gradient_l2": 13.705449485778809,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6808152173913044,
                        "train_loss": 3.424361588215006,
                        "val_acc": 0.7050646551724138,
                        "val_ce_original": 0.7677744038899739,
                        "val_ce_sample_weighted": 0.7769154136550837
                      },
                      "91-100": {
                        "gradient_l2": 13.096330738067627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6873913043478261,
                        "train_loss": 3.384769878305238,
                        "val_acc": 0.7193965517241379,
                        "val_ce_original": 0.7551865539948146,
                        "val_ce_sample_weighted": 0.7631449421931957
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.559717178344727,
                      "learning_rate": 0.001,
                      "train_acc": 0.6923913043478261,
                      "train_loss": 3.3810144868390313,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7493592262268066,
                      "val_ce_sample_weighted": 0.7574363638614786
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.27200002670288,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4984510869565216,
                        "train_loss": 4.662798686274167,
                        "val_acc": 0.5769396551724137,
                        "val_ce_original": 1.0915831355253856,
                        "val_ce_sample_weighted": 1.097964515357182
                      },
                      "11-20": {
                        "gradient_l2": 13.697540855407714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6077173913043479,
                        "train_loss": 3.9891777498968723,
                        "val_acc": 0.6612068965517242,
                        "val_ce_original": 0.8991562962532044,
                        "val_ce_sample_weighted": 0.9062316793819954
                      },
                      "21-30": {
                        "gradient_l2": 14.088959503173829,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6472282608695653,
                        "train_loss": 3.728056821740907,
                        "val_acc": 0.6993534482758621,
                        "val_ce_original": 0.8270058568318686,
                        "val_ce_sample_weighted": 0.8335191350558709
                      },
                      "81-90": {
                        "gradient_l2": 14.458162784576416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7043478260869566,
                        "train_loss": 3.2300797483016703,
                        "val_acc": 0.7442887931034483,
                        "val_ce_original": 0.7091712454954783,
                        "val_ce_sample_weighted": 0.7141653081466413
                      },
                      "91-100": {
                        "gradient_l2": 13.913859176635743,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7097554347826087,
                        "train_loss": 3.182806197939248,
                        "val_acc": 0.7546336206896552,
                        "val_ce_original": 0.6984771476189295,
                        "val_ce_sample_weighted": 0.7026671946048737
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.460768699645996,
                      "learning_rate": 0.001,
                      "train_acc": 0.7127717391304348,
                      "train_loss": 3.182319456133349,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.6888949553171794,
                      "val_ce_sample_weighted": 0.6923035033817949
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.54374589920044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49519021739130437,
                        "train_loss": 4.639522023858695,
                        "val_acc": 0.5674568965517242,
                        "val_ce_original": 1.0933953436215718,
                        "val_ce_sample_weighted": 1.1007231122460859
                      },
                      "11-20": {
                        "gradient_l2": 12.423470401763916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6014130434782609,
                        "train_loss": 3.9894785572742593,
                        "val_acc": 0.6465517241379309,
                        "val_ce_original": 0.9212352633476255,
                        "val_ce_sample_weighted": 0.9307900973435107
                      },
                      "21-30": {
                        "gradient_l2": 12.554500007629395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.633125,
                        "train_loss": 3.7600351987213925,
                        "val_acc": 0.6732758620689656,
                        "val_ce_original": 0.8627046626806261,
                        "val_ce_sample_weighted": 0.8719707521898993
                      },
                      "81-90": {
                        "gradient_l2": 13.304358386993409,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.708125,
                        "train_loss": 3.212827735111632,
                        "val_acc": 0.734375,
                        "val_ce_original": 0.7121159851551055,
                        "val_ce_sample_weighted": 0.7214555109369343
                      },
                      "91-100": {
                        "gradient_l2": 12.82368278503418,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.714375,
                        "train_loss": 3.158273023161395,
                        "val_acc": 0.7420258620689656,
                        "val_ce_original": 0.6976535006364186,
                        "val_ce_sample_weighted": 0.70651852755711
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.837387084960938,
                      "learning_rate": 0.001,
                      "train_acc": 0.7114130434782608,
                      "train_loss": 3.1611587795717964,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.6987618704636892,
                      "val_ce_sample_weighted": 0.7061808921139816
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.920202445983886,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4951358695652174,
                        "train_loss": 4.635292634881775,
                        "val_acc": 0.5548491379310344,
                        "val_ce_original": 1.0863847140471141,
                        "val_ce_sample_weighted": 1.094639001632559
                      },
                      "11-20": {
                        "gradient_l2": 14.412158584594726,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6146195652173914,
                        "train_loss": 3.926943408620769,
                        "val_acc": 0.6723060344827585,
                        "val_ce_original": 0.8695483694473902,
                        "val_ce_sample_weighted": 0.8790163195338743
                      },
                      "21-30": {
                        "gradient_l2": 15.533971214294434,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6516304347826086,
                        "train_loss": 3.6631702862936875,
                        "val_acc": 0.7030172413793103,
                        "val_ce_original": 0.799201050400734,
                        "val_ce_sample_weighted": 0.8077139990083102
                      },
                      "81-90": {
                        "gradient_l2": 14.438135433197022,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7205978260869565,
                        "train_loss": 3.107328923406272,
                        "val_acc": 0.7494612068965518,
                        "val_ce_original": 0.6746222241719564,
                        "val_ce_sample_weighted": 0.6810895746124201
                      },
                      "91-100": {
                        "gradient_l2": 14.266551876068116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7263858695652173,
                        "train_loss": 3.0676304204710596,
                        "val_acc": 0.7622844827586206,
                        "val_ce_original": 0.6589797302087148,
                        "val_ce_sample_weighted": 0.6637924680422091
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.595595359802246,
                      "learning_rate": 0.001,
                      "train_acc": 0.7290760869565217,
                      "train_loss": 3.0616137447028327,
                      "val_acc": 0.7747844827586207,
                      "val_ce_original": 0.6370899677276611,
                      "val_ce_sample_weighted": 0.6444895431913179
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.4905375957489,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4871195652173913,
                        "train_loss": 4.680206101105131,
                        "val_acc": 0.5542025862068967,
                        "val_ce_original": 1.0996930809815724,
                        "val_ce_sample_weighted": 1.1073518087124001
                      },
                      "11-20": {
                        "gradient_l2": 12.293707180023194,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5873369565217391,
                        "train_loss": 4.0752088941376785,
                        "val_acc": 0.6296336206896551,
                        "val_ce_original": 0.9456490715344747,
                        "val_ce_sample_weighted": 0.9559913450273975
                      },
                      "21-30": {
                        "gradient_l2": 11.981979942321777,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6184239130434782,
                        "train_loss": 3.853894033925287,
                        "val_acc": 0.6560344827586209,
                        "val_ce_original": 0.8911493700742721,
                        "val_ce_sample_weighted": 0.9020562846085121
                      },
                      "81-90": {
                        "gradient_l2": 12.873412322998046,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6895923913043479,
                        "train_loss": 3.353660810815877,
                        "val_acc": 0.7154094827586207,
                        "val_ce_original": 0.7509980992476144,
                        "val_ce_sample_weighted": 0.7637333419816248
                      },
                      "91-100": {
                        "gradient_l2": 12.742264461517333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6905706521739131,
                        "train_loss": 3.317158797691608,
                        "val_acc": 0.7258620689655173,
                        "val_ce_original": 0.7381126443545023,
                        "val_ce_sample_weighted": 0.7501935651590085
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.022550582885742,
                      "learning_rate": 0.001,
                      "train_acc": 0.6858695652173913,
                      "train_loss": 3.324550209374263,
                      "val_acc": 0.7359913793103449,
                      "val_ce_original": 0.7385927756627401,
                      "val_ce_sample_weighted": 0.7487528940726971
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.44812502861023,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4633967391304347,
                        "train_loss": 4.845238608738472,
                        "val_acc": 0.5365301724137931,
                        "val_ce_original": 1.1415996845563252,
                        "val_ce_sample_weighted": 1.1488003895200531
                      },
                      "11-20": {
                        "gradient_l2": 12.825258922576904,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5721195652173912,
                        "train_loss": 4.2483959062346095,
                        "val_acc": 0.6226293103448277,
                        "val_ce_original": 0.971594026486079,
                        "val_ce_sample_weighted": 0.9809259229692919
                      },
                      "21-30": {
                        "gradient_l2": 12.715686225891114,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6095380434782609,
                        "train_loss": 3.990228639799973,
                        "val_acc": 0.664116379310345,
                        "val_ce_original": 0.8979445775349936,
                        "val_ce_sample_weighted": 0.907660160804617
                      },
                      "81-90": {
                        "gradient_l2": 13.287297344207763,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6840217391304348,
                        "train_loss": 3.431402500744524,
                        "val_acc": 0.7223060344827585,
                        "val_ce_original": 0.7471315850814183,
                        "val_ce_sample_weighted": 0.7566978953007995
                      },
                      "91-100": {
                        "gradient_l2": 13.712686252593993,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6857608695652175,
                        "train_loss": 3.401609863495005,
                        "val_acc": 0.7303879310344827,
                        "val_ce_original": 0.7368087063233058,
                        "val_ce_sample_weighted": 0.7460006921455777
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.394729614257812,
                      "learning_rate": 0.001,
                      "train_acc": 0.6790760869565218,
                      "train_loss": 3.4111296020705124,
                      "val_acc": 0.7338362068965517,
                      "val_ce_original": 0.730643089612325,
                      "val_ce_sample_weighted": 0.7384755323673117
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed11-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.271212768554687,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4782336956521739,
                        "train_loss": 4.787156698210486,
                        "val_acc": 0.5488146551724138,
                        "val_ce_original": 1.1196507763862609,
                        "val_ce_sample_weighted": 1.124042030244038
                      },
                      "11-20": {
                        "gradient_l2": 13.057713413238526,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5837228260869565,
                        "train_loss": 4.144176536592944,
                        "val_acc": 0.631896551724138,
                        "val_ce_original": 0.9479585019747416,
                        "val_ce_sample_weighted": 0.95462488573173
                      },
                      "21-30": {
                        "gradient_l2": 15.22413673400879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6162228260869566,
                        "train_loss": 3.8938124960866474,
                        "val_acc": 0.6674568965517242,
                        "val_ce_original": 0.8782751516501108,
                        "val_ce_sample_weighted": 0.8849311304503475
                      },
                      "81-90": {
                        "gradient_l2": 14.8932035446167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688804347826087,
                        "train_loss": 3.33390123104227,
                        "val_acc": 0.7171336206896552,
                        "val_ce_original": 0.7542835698525111,
                        "val_ce_sample_weighted": 0.7584198380338735
                      },
                      "91-100": {
                        "gradient_l2": 13.94244155883789,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6960597826086957,
                        "train_loss": 3.288951557669146,
                        "val_acc": 0.7238146551724138,
                        "val_ce_original": 0.7475738161802291,
                        "val_ce_sample_weighted": 0.7506056173094388
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.14494800567627,
                      "learning_rate": 0.001,
                      "train_acc": 0.6953804347826087,
                      "train_loss": 3.2926203505746248,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7452903389930725,
                      "val_ce_sample_weighted": 0.7480462296255703
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.527517414093017,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5290217391304347,
                        "train_loss": 4.477308732476727,
                        "val_acc": 0.5673491379310345,
                        "val_ce_original": 1.0500953467686969,
                        "val_ce_sample_weighted": 1.0608369888930484
                      },
                      "11-20": {
                        "gradient_l2": 17.653604316711426,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6284782608695653,
                        "train_loss": 3.8281023268041943,
                        "val_acc": 0.6612068965517242,
                        "val_ce_original": 0.863551555077235,
                        "val_ce_sample_weighted": 0.8759822981110934
                      },
                      "21-30": {
                        "gradient_l2": 16.895264530181883,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6555706521739132,
                        "train_loss": 3.625906830409478,
                        "val_acc": 0.6889008620689655,
                        "val_ce_original": 0.8047754025459289,
                        "val_ce_sample_weighted": 0.8180979907512664
                      },
                      "81-90": {
                        "gradient_l2": 15.892774868011475,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7150271739130435,
                        "train_loss": 3.1447012967076793,
                        "val_acc": 0.7372844827586207,
                        "val_ce_original": 0.6983807614445687,
                        "val_ce_sample_weighted": 0.7129114956177515
                      },
                      "91-100": {
                        "gradient_l2": 16.211669921875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7245108695652174,
                        "train_loss": 3.0830292742827843,
                        "val_acc": 0.7389008620689654,
                        "val_ce_original": 0.6904085929195086,
                        "val_ce_sample_weighted": 0.7052366019836789
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.424691200256348,
                      "learning_rate": 0.001,
                      "train_acc": 0.7135869565217391,
                      "train_loss": 3.1164995103046813,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.679379266500473,
                      "val_ce_sample_weighted": 0.6939910136420151
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.045733451843262,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5438586956521739,
                        "train_loss": 4.361021783023045,
                        "val_acc": 0.5927801724137931,
                        "val_ce_original": 1.0176167968908945,
                        "val_ce_sample_weighted": 1.026636966549117
                      },
                      "11-20": {
                        "gradient_l2": 17.92503652572632,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6524184782608696,
                        "train_loss": 3.643872259814164,
                        "val_acc": 0.6989224137931034,
                        "val_ce_original": 0.8260655327637989,
                        "val_ce_sample_weighted": 0.8372296594340225
                      },
                      "21-30": {
                        "gradient_l2": 17.253797912597655,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6793750000000001,
                        "train_loss": 3.42849959792762,
                        "val_acc": 0.7282327586206897,
                        "val_ce_original": 0.7627201412121455,
                        "val_ce_sample_weighted": 0.7747268581184847
                      },
                      "81-90": {
                        "gradient_l2": 16.694279861450195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7377717391304348,
                        "train_loss": 2.9625042491945726,
                        "val_acc": 0.7665948275862069,
                        "val_ce_original": 0.6511639589071274,
                        "val_ce_sample_weighted": 0.6646364046581861
                      },
                      "91-100": {
                        "gradient_l2": 16.1805627822876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7436684782608696,
                        "train_loss": 2.9035256831810394,
                        "val_acc": 0.768426724137931,
                        "val_ce_original": 0.6411934845646222,
                        "val_ce_sample_weighted": 0.6547922052699944
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.529939651489258,
                      "learning_rate": 0.001,
                      "train_acc": 0.7453804347826087,
                      "train_loss": 2.8958384867372184,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.63940988779068,
                      "val_ce_sample_weighted": 0.651793502528092
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.258247089385986,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5147282608695652,
                        "train_loss": 4.550789574919076,
                        "val_acc": 0.5634698275862069,
                        "val_ce_original": 1.06824276248614,
                        "val_ce_sample_weighted": 1.078680347163102
                      },
                      "11-20": {
                        "gradient_l2": 16.295602989196777,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6135597826086958,
                        "train_loss": 3.9302112139504537,
                        "val_acc": 0.6448275862068965,
                        "val_ce_original": 0.8984400753180186,
                        "val_ce_sample_weighted": 0.91170528120008
                      },
                      "21-30": {
                        "gradient_l2": 16.17093095779419,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6363043478260869,
                        "train_loss": 3.733972446671847,
                        "val_acc": 0.678771551724138,
                        "val_ce_original": 0.844312203725179,
                        "val_ce_sample_weighted": 0.8584875214716485
                      },
                      "81-90": {
                        "gradient_l2": 17.593780517578125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7058695652173913,
                        "train_loss": 3.2252016753985964,
                        "val_acc": 0.7254310344827586,
                        "val_ce_original": 0.7178019217650095,
                        "val_ce_sample_weighted": 0.7329657540239137
                      },
                      "91-100": {
                        "gradient_l2": 17.578625869750976,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.715570652173913,
                        "train_loss": 3.176739582933229,
                        "val_acc": 0.7287715517241379,
                        "val_ce_original": 0.7149112212657928,
                        "val_ce_sample_weighted": 0.7297888929473942
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.89773941040039,
                      "learning_rate": 0.001,
                      "train_acc": 0.7146739130434783,
                      "train_loss": 3.2059938496556777,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7097926656405131,
                      "val_ce_sample_weighted": 0.7257677861328783
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.865168476104737,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5441576086956521,
                        "train_loss": 4.374899447786397,
                        "val_acc": 0.5940732758620689,
                        "val_ce_original": 1.019478664000829,
                        "val_ce_sample_weighted": 1.0285122326735794
                      },
                      "11-20": {
                        "gradient_l2": 19.191487789154053,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6481250000000001,
                        "train_loss": 3.668727426282291,
                        "val_acc": 0.6910560344827587,
                        "val_ce_original": 0.8229606900612513,
                        "val_ce_sample_weighted": 0.8342044726527972
                      },
                      "21-30": {
                        "gradient_l2": 17.624599647521972,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6722554347826086,
                        "train_loss": 3.4674817323684692,
                        "val_acc": 0.715301724137931,
                        "val_ce_original": 0.7724583256244658,
                        "val_ce_sample_weighted": 0.7845907493911941
                      },
                      "81-90": {
                        "gradient_l2": 17.630774688720702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7322010869565218,
                        "train_loss": 3.007292759007421,
                        "val_acc": 0.7553879310344829,
                        "val_ce_original": 0.6697043361266455,
                        "val_ce_sample_weighted": 0.6827195659793657
                      },
                      "91-100": {
                        "gradient_l2": 18.178927898406982,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7351630434782609,
                        "train_loss": 2.9589007340628526,
                        "val_acc": 0.7578663793103448,
                        "val_ce_original": 0.6636047877868017,
                        "val_ce_sample_weighted": 0.676111497036342
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.428556442260742,
                      "learning_rate": 0.001,
                      "train_acc": 0.7315217391304348,
                      "train_loss": 2.981370153098271,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.657396533091863,
                      "val_ce_sample_weighted": 0.6705676327491629
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.618526315689087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5266304347826087,
                        "train_loss": 4.464601534399494,
                        "val_acc": 0.5734913793103449,
                        "val_ce_original": 1.046359184185664,
                        "val_ce_sample_weighted": 1.0553571939468385
                      },
                      "11-20": {
                        "gradient_l2": 15.77027177810669,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6376086956521739,
                        "train_loss": 3.743308758735657,
                        "val_acc": 0.6753232758620691,
                        "val_ce_original": 0.8584426281849543,
                        "val_ce_sample_weighted": 0.8694598618252524
                      },
                      "21-30": {
                        "gradient_l2": 15.78213291168213,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6641847826086956,
                        "train_loss": 3.5246095365491406,
                        "val_acc": 0.7088362068965516,
                        "val_ce_original": 0.7970792812108993,
                        "val_ce_sample_weighted": 0.8089182578284166
                      },
                      "81-90": {
                        "gradient_l2": 18.36666603088379,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7324728260869565,
                        "train_loss": 2.9775740689244765,
                        "val_acc": 0.7479525862068965,
                        "val_ce_original": 0.6922548019886017,
                        "val_ce_sample_weighted": 0.7040318323620435
                      },
                      "91-100": {
                        "gradient_l2": 16.734525299072267,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7401358695652174,
                        "train_loss": 2.9222526124839123,
                        "val_acc": 0.7454741379310346,
                        "val_ce_original": 0.69537724395593,
                        "val_ce_sample_weighted": 0.7063437050786512
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.776714324951172,
                      "learning_rate": 0.001,
                      "train_acc": 0.7358695652173913,
                      "train_loss": 2.947233999597615,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6986987312634786,
                      "val_ce_sample_weighted": 0.7082823556045006
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.63870415687561,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5373913043478261,
                        "train_loss": 4.390888219455193,
                        "val_acc": 0.5932112068965517,
                        "val_ce_original": 1.0173602720101675,
                        "val_ce_sample_weighted": 1.0268131097842907
                      },
                      "11-20": {
                        "gradient_l2": 16.557189464569092,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6485869565217391,
                        "train_loss": 3.653961281118722,
                        "val_acc": 0.6848060344827587,
                        "val_ce_original": 0.8168445791800817,
                        "val_ce_sample_weighted": 0.8285888324523795
                      },
                      "21-30": {
                        "gradient_l2": 17.880690574645996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.680054347826087,
                        "train_loss": 3.4030970663859925,
                        "val_acc": 0.7151939655172413,
                        "val_ce_original": 0.7443752783536911,
                        "val_ce_sample_weighted": 0.7573787428181749
                      },
                      "81-90": {
                        "gradient_l2": 20.143581771850585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7414945652173913,
                        "train_loss": 2.893879745129881,
                        "val_acc": 0.7602370689655171,
                        "val_ce_original": 0.6254628752668698,
                        "val_ce_sample_weighted": 0.6406819897992858
                      },
                      "91-100": {
                        "gradient_l2": 16.42954339981079,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7498641304347826,
                        "train_loss": 2.8550522119834505,
                        "val_acc": 0.7634698275862067,
                        "val_ce_original": 0.619823012749354,
                        "val_ce_sample_weighted": 0.6349022495335547
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.810836791992188,
                      "learning_rate": 0.001,
                      "train_acc": 0.7426630434782608,
                      "train_loss": 2.891891199966957,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.6158285558223724,
                      "val_ce_sample_weighted": 0.6314075095900173
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.933209133148193,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5282608695652173,
                        "train_loss": 4.456765039624839,
                        "val_acc": 0.5723060344827587,
                        "val_ce_original": 1.0522430996100107,
                        "val_ce_sample_weighted": 1.0617741784145092
                      },
                      "11-20": {
                        "gradient_l2": 15.666436386108398,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6290217391304347,
                        "train_loss": 3.805399404723069,
                        "val_acc": 0.6544181034482759,
                        "val_ce_original": 0.8818657191594441,
                        "val_ce_sample_weighted": 0.8932610840632998
                      },
                      "21-30": {
                        "gradient_l2": 16.723260593414306,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6546467391304348,
                        "train_loss": 3.59692285718589,
                        "val_acc": 0.6829741379310345,
                        "val_ce_original": 0.8286587504545848,
                        "val_ce_sample_weighted": 0.8413764536380768
                      },
                      "81-90": {
                        "gradient_l2": 16.179933261871337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7161684782608695,
                        "train_loss": 3.1186723704995782,
                        "val_acc": 0.7325431034482758,
                        "val_ce_original": 0.7211789427200953,
                        "val_ce_sample_weighted": 0.7367893635198988
                      },
                      "91-100": {
                        "gradient_l2": 15.48546314239502,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7164673913043479,
                        "train_loss": 3.0930889458491886,
                        "val_acc": 0.7368534482758621,
                        "val_ce_original": 0.7136125755310058,
                        "val_ce_sample_weighted": 0.7289180816247545
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.418631553649902,
                      "learning_rate": 0.001,
                      "train_acc": 0.7195652173913043,
                      "train_loss": 3.092563982667594,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.6999027172724406,
                      "val_ce_sample_weighted": 0.7153796296695183
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.429247665405274,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5195652173913043,
                        "train_loss": 4.523546432626658,
                        "val_acc": 0.5700431034482758,
                        "val_ce_original": 1.0598149116834006,
                        "val_ce_sample_weighted": 1.0689369429802071
                      },
                      "11-20": {
                        "gradient_l2": 17.12917070388794,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.616304347826087,
                        "train_loss": 3.9265210640841515,
                        "val_acc": 0.6519396551724137,
                        "val_ce_original": 0.8950920110940933,
                        "val_ce_sample_weighted": 0.9078024219850015
                      },
                      "21-30": {
                        "gradient_l2": 16.48879337310791,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6425815217391305,
                        "train_loss": 3.7263937645945058,
                        "val_acc": 0.6797413793103447,
                        "val_ce_original": 0.8339486553271611,
                        "val_ce_sample_weighted": 0.8474963088487757
                      },
                      "81-90": {
                        "gradient_l2": 17.6599853515625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7105978260869565,
                        "train_loss": 3.1863225509380473,
                        "val_acc": 0.725646551724138,
                        "val_ce_original": 0.7270599621534347,
                        "val_ce_sample_weighted": 0.7446110040977083
                      },
                      "91-100": {
                        "gradient_l2": 15.54169921875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7180706521739131,
                        "train_loss": 3.1390766008146875,
                        "val_acc": 0.7266163793103447,
                        "val_ce_original": 0.723568143347899,
                        "val_ce_sample_weighted": 0.7407745138838374
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.200094223022461,
                      "learning_rate": 0.001,
                      "train_acc": 0.7160326086956522,
                      "train_loss": 3.19669181314008,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7291695614655812,
                      "val_ce_sample_weighted": 0.7462392305505687
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed10-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.11516876220703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5370380434782609,
                        "train_loss": 4.406516427007215,
                        "val_acc": 0.5846982758620689,
                        "val_ce_original": 1.044135099252065,
                        "val_ce_sample_weighted": 1.0491923578854265
                      },
                      "11-20": {
                        "gradient_l2": 18.7176944732666,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6307065217391304,
                        "train_loss": 3.7420109432319117,
                        "val_acc": 0.6591594827586207,
                        "val_ce_original": 0.8887885085741679,
                        "val_ce_sample_weighted": 0.8961481636968152
                      },
                      "21-30": {
                        "gradient_l2": 16.517487621307374,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6583695652173913,
                        "train_loss": 3.5629877037015456,
                        "val_acc": 0.6775862068965518,
                        "val_ce_original": 0.8483129513263703,
                        "val_ce_sample_weighted": 0.854954694057333
                      },
                      "81-90": {
                        "gradient_l2": 17.63711452484131,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.719429347826087,
                        "train_loss": 3.1029950092578757,
                        "val_acc": 0.7224137931034482,
                        "val_ce_original": 0.7596216148138046,
                        "val_ce_sample_weighted": 0.7677750506277743
                      },
                      "91-100": {
                        "gradient_l2": 17.071184635162354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7229076086956521,
                        "train_loss": 3.061340823255736,
                        "val_acc": 0.7206896551724139,
                        "val_ce_original": 0.7574228882789612,
                        "val_ce_sample_weighted": 0.765043099173184
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.560626029968262,
                      "learning_rate": 0.001,
                      "train_acc": 0.7182065217391305,
                      "train_loss": 3.1131271247206063,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7460109810034434,
                      "val_ce_sample_weighted": 0.7536745831884187
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.231824111938476,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5245652173913044,
                        "train_loss": 4.477832138949427,
                        "val_acc": 0.5725215517241379,
                        "val_ce_original": 1.0569844273726146,
                        "val_ce_sample_weighted": 1.0620958478286349
                      },
                      "11-20": {
                        "gradient_l2": 18.034919929504394,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6305163043478261,
                        "train_loss": 3.803187692576441,
                        "val_acc": 0.6695043103448275,
                        "val_ce_original": 0.8728191383679708,
                        "val_ce_sample_weighted": 0.8801120951257904
                      },
                      "21-30": {
                        "gradient_l2": 17.03844108581543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6588315217391305,
                        "train_loss": 3.584191684887327,
                        "val_acc": 0.6994612068965518,
                        "val_ce_original": 0.8132517186800639,
                        "val_ce_sample_weighted": 0.8202485392833578
                      },
                      "81-90": {
                        "gradient_l2": 15.425960350036622,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7138858695652175,
                        "train_loss": 3.135633938065891,
                        "val_acc": 0.7539870689655173,
                        "val_ce_original": 0.7008789835373561,
                        "val_ce_sample_weighted": 0.707588301650409
                      },
                      "91-100": {
                        "gradient_l2": 15.688106441497803,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7232065217391304,
                        "train_loss": 3.0827810118938315,
                        "val_acc": 0.7495689655172414,
                        "val_ce_original": 0.7035152081648509,
                        "val_ce_sample_weighted": 0.709007746083983
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.166383743286133,
                      "learning_rate": 0.001,
                      "train_acc": 0.7269021739130435,
                      "train_loss": 3.06874209436877,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6857736468315124,
                      "val_ce_sample_weighted": 0.6921821205780424
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.35546655654907,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5471739130434783,
                        "train_loss": 4.329731086204792,
                        "val_acc": 0.609375,
                        "val_ce_original": 1.0113993346691132,
                        "val_ce_sample_weighted": 1.0160519342997978
                      },
                      "11-20": {
                        "gradient_l2": 17.498232269287108,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6572554347826087,
                        "train_loss": 3.6117296962902463,
                        "val_acc": 0.6927801724137931,
                        "val_ce_original": 0.8234293766816458,
                        "val_ce_sample_weighted": 0.8294955964746146
                      },
                      "21-30": {
                        "gradient_l2": 18.271708965301514,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6861684782608696,
                        "train_loss": 3.3970685301155874,
                        "val_acc": 0.7217672413793104,
                        "val_ce_original": 0.7596202252308527,
                        "val_ce_sample_weighted": 0.7659543582077684
                      },
                      "81-90": {
                        "gradient_l2": 15.555418109893798,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7446195652173911,
                        "train_loss": 2.904025517044396,
                        "val_acc": 0.7733836206896552,
                        "val_ce_original": 0.6481235229969025,
                        "val_ce_sample_weighted": 0.6526634898679009
                      },
                      "91-100": {
                        "gradient_l2": 16.912732315063476,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7489130434782608,
                        "train_loss": 2.8568384686420703,
                        "val_acc": 0.7863146551724138,
                        "val_ce_original": 0.6334868282079696,
                        "val_ce_sample_weighted": 0.6381069165879282
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.751211166381836,
                      "learning_rate": 0.001,
                      "train_acc": 0.7451086956521739,
                      "train_loss": 2.850833329661139,
                      "val_acc": 0.7974137931034483,
                      "val_ce_original": 0.6321704268455506,
                      "val_ce_sample_weighted": 0.637154750782868
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.77349920272827,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5119021739130435,
                        "train_loss": 4.545538632212015,
                        "val_acc": 0.553771551724138,
                        "val_ce_original": 1.0825261604785918,
                        "val_ce_sample_weighted": 1.0878650412477295
                      },
                      "11-20": {
                        "gradient_l2": 16.97136583328247,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6155706521739129,
                        "train_loss": 3.894981532672356,
                        "val_acc": 0.6411637931034482,
                        "val_ce_original": 0.9111920245488484,
                        "val_ce_sample_weighted": 0.9191582889392459
                      },
                      "21-30": {
                        "gradient_l2": 17.29863567352295,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6457608695652174,
                        "train_loss": 3.6898888814038244,
                        "val_acc": 0.6772629310344828,
                        "val_ce_original": 0.8467099058628083,
                        "val_ce_sample_weighted": 0.8550370812416077
                      },
                      "81-90": {
                        "gradient_l2": 15.039160919189452,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7082880434782609,
                        "train_loss": 3.217202594362456,
                        "val_acc": 0.7297413793103449,
                        "val_ce_original": 0.7338135993480682,
                        "val_ce_sample_weighted": 0.7415358637941294
                      },
                      "91-100": {
                        "gradient_l2": 16.077506732940673,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7137499999999999,
                        "train_loss": 3.159726588068337,
                        "val_acc": 0.7356681034482759,
                        "val_ce_original": 0.7256245096524557,
                        "val_ce_sample_weighted": 0.7327716663993638
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.007455825805664,
                      "learning_rate": 0.001,
                      "train_acc": 0.7171195652173913,
                      "train_loss": 3.173415948604715,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7253045976161957,
                      "val_ce_sample_weighted": 0.7311771327051623
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.807792377471923,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5360597826086957,
                        "train_loss": 4.402138100821397,
                        "val_acc": 0.5947198275862069,
                        "val_ce_original": 1.0297183756033579,
                        "val_ce_sample_weighted": 1.0340738952159882
                      },
                      "11-20": {
                        "gradient_l2": 18.65293550491333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6483695652173913,
                        "train_loss": 3.666231150051643,
                        "val_acc": 0.6882543103448275,
                        "val_ce_original": 0.8320789440472922,
                        "val_ce_sample_weighted": 0.8376668329896597
                      },
                      "21-30": {
                        "gradient_l2": 16.72976999282837,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6781521739130435,
                        "train_loss": 3.4396834866753943,
                        "val_acc": 0.7227370689655173,
                        "val_ce_original": 0.7662412897745768,
                        "val_ce_sample_weighted": 0.7724896911917062
                      },
                      "81-90": {
                        "gradient_l2": 15.313318920135497,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7314402173913043,
                        "train_loss": 3.0097699625738734,
                        "val_acc": 0.7577586206896552,
                        "val_ce_original": 0.6703831845521927,
                        "val_ce_sample_weighted": 0.6746216085450403
                      },
                      "91-100": {
                        "gradient_l2": 16.747865390777587,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.738179347826087,
                        "train_loss": 2.956869181271257,
                        "val_acc": 0.7630387931034482,
                        "val_ce_original": 0.6643022086222967,
                        "val_ce_sample_weighted": 0.6682554524520348
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.24717140197754,
                      "learning_rate": 0.001,
                      "train_acc": 0.7260869565217392,
                      "train_loss": 3.021969334832553,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.6707291940848032,
                      "val_ce_sample_weighted": 0.6755193821315107
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.978522205352784,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5347826086956521,
                        "train_loss": 4.41301725157376,
                        "val_acc": 0.5927801724137932,
                        "val_ce_original": 1.0382295747598012,
                        "val_ce_sample_weighted": 1.0446077116604509
                      },
                      "11-20": {
                        "gradient_l2": 16.35783166885376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6454076086956521,
                        "train_loss": 3.7116730624231797,
                        "val_acc": 0.6728448275862069,
                        "val_ce_original": 0.8584433086713157,
                        "val_ce_sample_weighted": 0.8654189487983441
                      },
                      "21-30": {
                        "gradient_l2": 15.961820507049561,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6695108695652173,
                        "train_loss": 3.501178307368838,
                        "val_acc": 0.697521551724138,
                        "val_ce_original": 0.8064858887592952,
                        "val_ce_sample_weighted": 0.8133520463417316
                      },
                      "81-90": {
                        "gradient_l2": 15.420161914825439,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7349184782608695,
                        "train_loss": 2.995993799176709,
                        "val_acc": 0.755926724137931,
                        "val_ce_original": 0.6812661447127659,
                        "val_ce_sample_weighted": 0.6881967602104976
                      },
                      "91-100": {
                        "gradient_l2": 15.371539878845216,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7373913043478261,
                        "train_loss": 2.94462229013443,
                        "val_acc": 0.7573275862068966,
                        "val_ce_original": 0.6835072282950083,
                        "val_ce_sample_weighted": 0.6902888855029797
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.830431938171387,
                      "learning_rate": 0.001,
                      "train_acc": 0.7377717391304348,
                      "train_loss": 2.940480269234756,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6623412768046061,
                      "val_ce_sample_weighted": 0.6697040724343267
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.894827842712402,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5442934782608696,
                        "train_loss": 4.333907658067242,
                        "val_acc": 0.6030172413793103,
                        "val_ce_original": 1.0025797613461813,
                        "val_ce_sample_weighted": 1.0086568191133698
                      },
                      "11-20": {
                        "gradient_l2": 17.64789228439331,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6526358695652175,
                        "train_loss": 3.6170824478412498,
                        "val_acc": 0.6894396551724138,
                        "val_ce_original": 0.8161067895094554,
                        "val_ce_sample_weighted": 0.8221767380319793
                      },
                      "21-30": {
                        "gradient_l2": 17.889180755615236,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6804076086956522,
                        "train_loss": 3.376824573401747,
                        "val_acc": 0.7145474137931034,
                        "val_ce_original": 0.7560633997122448,
                        "val_ce_sample_weighted": 0.7613658942025283
                      },
                      "81-90": {
                        "gradient_l2": 15.670254802703857,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.748641304347826,
                        "train_loss": 2.866095233785695,
                        "val_acc": 0.771875,
                        "val_ce_original": 0.6322923109928766,
                        "val_ce_sample_weighted": 0.6357544452979648
                      },
                      "91-100": {
                        "gradient_l2": 16.649705410003662,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7482065217391305,
                        "train_loss": 2.8272476802612174,
                        "val_acc": 0.7735991379310343,
                        "val_ce_original": 0.6283726996183396,
                        "val_ce_sample_weighted": 0.6313705579987887
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.504772186279297,
                      "learning_rate": 0.001,
                      "train_acc": 0.7516304347826087,
                      "train_loss": 2.832549849460865,
                      "val_acc": 0.7963362068965517,
                      "val_ce_original": 0.614062515894572,
                      "val_ce_sample_weighted": 0.6204342985975331
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.214451217651368,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5345108695652174,
                        "train_loss": 4.424654400348664,
                        "val_acc": 0.5908405172413793,
                        "val_ce_original": 1.038633045752843,
                        "val_ce_sample_weighted": 1.0461778548257104
                      },
                      "11-20": {
                        "gradient_l2": 17.40022830963135,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6349728260869566,
                        "train_loss": 3.7708153198505263,
                        "val_acc": 0.6711206896551725,
                        "val_ce_original": 0.8703894734382629,
                        "val_ce_sample_weighted": 0.8786351413562379
                      },
                      "21-30": {
                        "gradient_l2": 15.435534572601318,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6610326086956522,
                        "train_loss": 3.5627532132740676,
                        "val_acc": 0.6949353448275863,
                        "val_ce_original": 0.8197789357105891,
                        "val_ce_sample_weighted": 0.8287744550869384
                      },
                      "81-90": {
                        "gradient_l2": 15.681649684906006,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7167934782608695,
                        "train_loss": 3.100368972482353,
                        "val_acc": 0.7407327586206895,
                        "val_ce_original": 0.7057110170523325,
                        "val_ce_sample_weighted": 0.7150618577825611
                      },
                      "91-100": {
                        "gradient_l2": 15.071621227264405,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7186413043478261,
                        "train_loss": 3.0867157039971187,
                        "val_acc": 0.7451508620689656,
                        "val_ce_original": 0.7074116228024164,
                        "val_ce_sample_weighted": 0.7164038496798483
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.592543601989746,
                      "learning_rate": 0.001,
                      "train_acc": 0.7182065217391305,
                      "train_loss": 3.0699298792871934,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6960365176200867,
                      "val_ce_sample_weighted": 0.7042967831266338
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.29735689163208,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5242391304347824,
                        "train_loss": 4.496981742464262,
                        "val_acc": 0.5739224137931034,
                        "val_ce_original": 1.0600259057680765,
                        "val_ce_sample_weighted": 1.064612174239652
                      },
                      "11-20": {
                        "gradient_l2": 17.20244379043579,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6210326086956522,
                        "train_loss": 3.8519036588997677,
                        "val_acc": 0.659698275862069,
                        "val_ce_original": 0.8917501533031464,
                        "val_ce_sample_weighted": 0.8972235774171764
                      },
                      "21-30": {
                        "gradient_l2": 16.561801624298095,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6532336956521739,
                        "train_loss": 3.6561063371855638,
                        "val_acc": 0.6921336206896551,
                        "val_ce_original": 0.8312321569522222,
                        "val_ce_sample_weighted": 0.8374145885993695
                      },
                      "81-90": {
                        "gradient_l2": 15.56909875869751,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7103804347826087,
                        "train_loss": 3.1844544398373573,
                        "val_acc": 0.7483836206896552,
                        "val_ce_original": 0.7225170209010442,
                        "val_ce_sample_weighted": 0.7290421774675107
                      },
                      "91-100": {
                        "gradient_l2": 15.608784008026124,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7172826086956522,
                        "train_loss": 3.1326152706968373,
                        "val_acc": 0.7502155172413791,
                        "val_ce_original": 0.7122328432401022,
                        "val_ce_sample_weighted": 0.718498832809514
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.124116897583008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7157608695652173,
                      "train_loss": 3.108967526205655,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6977554837862651,
                      "val_ce_sample_weighted": 0.7028084458975956
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R-BNCI2014001-seed11-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.026115036010744,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5280163043478261,
                        "train_loss": 4.437958416445502,
                        "val_acc": 0.5773706896551724,
                        "val_ce_original": 1.0562683828671775,
                        "val_ce_sample_weighted": 1.0595100361725378
                      },
                      "11-20": {
                        "gradient_l2": 18.825862216949464,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6292119565217391,
                        "train_loss": 3.767790160096925,
                        "val_acc": 0.6647629310344827,
                        "val_ce_original": 0.8803014004230499,
                        "val_ce_sample_weighted": 0.8836817562580108
                      },
                      "21-30": {
                        "gradient_l2": 19.713811779022215,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6569565217391304,
                        "train_loss": 3.579080144290266,
                        "val_acc": 0.6907327586206896,
                        "val_ce_original": 0.8304679381847382,
                        "val_ce_sample_weighted": 0.8342078722756485
                      },
                      "81-90": {
                        "gradient_l2": 14.706359386444092,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7165217391304348,
                        "train_loss": 3.106006094505047,
                        "val_acc": 0.7413793103448276,
                        "val_ce_original": 0.7224539285898208,
                        "val_ce_sample_weighted": 0.7255045884642107
                      },
                      "91-100": {
                        "gradient_l2": 14.4810284614563,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7200543478260869,
                        "train_loss": 3.049896661166487,
                        "val_acc": 0.7456896551724137,
                        "val_ce_original": 0.7120124016205469,
                        "val_ce_sample_weighted": 0.7147681667886931
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.671501159667969,
                      "learning_rate": 0.001,
                      "train_acc": 0.7203804347826087,
                      "train_loss": 3.0696780311650245,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.6950860142707824,
                      "val_ce_sample_weighted": 0.6993231465076578
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.662892580032349,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4762771739130434,
                        "train_loss": 4.773454196699734,
                        "val_acc": 0.5262931034482758,
                        "val_ce_original": 1.1194944338003796,
                        "val_ce_sample_weighted": 1.1302967344892436
                      },
                      "11-20": {
                        "gradient_l2": 14.330901527404786,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5951902173913043,
                        "train_loss": 4.064746693084979,
                        "val_acc": 0.6398706896551725,
                        "val_ce_original": 0.9178757989406586,
                        "val_ce_sample_weighted": 0.9313985908853596
                      },
                      "21-30": {
                        "gradient_l2": 16.501936149597167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6336141304347827,
                        "train_loss": 3.800169904067598,
                        "val_acc": 0.6704741379310345,
                        "val_ce_original": 0.8494645953178406,
                        "val_ce_sample_weighted": 0.8639938132516269
                      },
                      "81-90": {
                        "gradient_l2": 16.962992858886718,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6998369565217392,
                        "train_loss": 3.242219180074231,
                        "val_acc": 0.7290948275862068,
                        "val_ce_original": 0.7155991835395497,
                        "val_ce_sample_weighted": 0.7296248806447819
                      },
                      "91-100": {
                        "gradient_l2": 16.744685935974122,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7069565217391305,
                        "train_loss": 3.1827204428870104,
                        "val_acc": 0.7340517241379312,
                        "val_ce_original": 0.70975794672966,
                        "val_ce_sample_weighted": 0.7236502073962112
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.536087036132812,
                      "learning_rate": 0.001,
                      "train_acc": 0.6980978260869565,
                      "train_loss": 3.1833693693424094,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7149673759937286,
                      "val_ce_sample_weighted": 0.7283819307541025
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.30398941040039,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5009510869565218,
                        "train_loss": 4.61163947212285,
                        "val_acc": 0.5641163793103449,
                        "val_ce_original": 1.0763475322723388,
                        "val_ce_sample_weighted": 1.0862570427615066
                      },
                      "11-20": {
                        "gradient_l2": 15.579054927825927,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6243478260869566,
                        "train_loss": 3.855407617832052,
                        "val_acc": 0.674676724137931,
                        "val_ce_original": 0.8690481638908386,
                        "val_ce_sample_weighted": 0.8810964163007409
                      },
                      "21-30": {
                        "gradient_l2": 15.563064098358154,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6569836956521738,
                        "train_loss": 3.584613324855936,
                        "val_acc": 0.7039870689655172,
                        "val_ce_original": 0.7980365478992463,
                        "val_ce_sample_weighted": 0.8104442770111149
                      },
                      "81-90": {
                        "gradient_l2": 16.388755798339844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7308967391304348,
                        "train_loss": 2.982009558019967,
                        "val_acc": 0.7699353448275862,
                        "val_ce_original": 0.6607159654299417,
                        "val_ce_sample_weighted": 0.6726809255008039
                      },
                      "91-100": {
                        "gradient_l2": 16.273750495910644,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7372282608695653,
                        "train_loss": 2.917627656665341,
                        "val_acc": 0.7758620689655172,
                        "val_ce_original": 0.6484234329064686,
                        "val_ce_sample_weighted": 0.660325161958563
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.490891456604004,
                      "learning_rate": 0.001,
                      "train_acc": 0.722554347826087,
                      "train_loss": 2.95744134228805,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6479250490665436,
                      "val_ce_sample_weighted": 0.6607547207125302
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.917328548431396,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4716032608695652,
                        "train_loss": 4.79090617812913,
                        "val_acc": 0.5186422413793104,
                        "val_ce_original": 1.130736776192983,
                        "val_ce_sample_weighted": 1.1410796044201688
                      },
                      "11-20": {
                        "gradient_l2": 15.334558963775635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5797010869565217,
                        "train_loss": 4.174244096772425,
                        "val_acc": 0.6228448275862069,
                        "val_ce_original": 0.9504169529676438,
                        "val_ce_sample_weighted": 0.9649239107452589
                      },
                      "21-30": {
                        "gradient_l2": 13.917742156982422,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6155434782608695,
                        "train_loss": 3.8988421226369923,
                        "val_acc": 0.6553879310344828,
                        "val_ce_original": 0.8778034311532974,
                        "val_ce_sample_weighted": 0.8934070174036354
                      },
                      "81-90": {
                        "gradient_l2": 16.42436637878418,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6870923913043478,
                        "train_loss": 3.3253977611147127,
                        "val_acc": 0.7078663793103448,
                        "val_ce_original": 0.7493954733014107,
                        "val_ce_sample_weighted": 0.7655332686058406
                      },
                      "91-100": {
                        "gradient_l2": 17.535671329498292,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6929076086956522,
                        "train_loss": 3.2787211673013097,
                        "val_acc": 0.7089439655172415,
                        "val_ce_original": 0.745508872270584,
                        "val_ce_sample_weighted": 0.7609847452106148
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.873814582824707,
                      "learning_rate": 0.001,
                      "train_acc": 0.6864130434782608,
                      "train_loss": 3.264527493509753,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7409018139044444,
                      "val_ce_sample_weighted": 0.7566895341051036
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer3": {
                    "by_window": {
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
                    "8": 0.17361111111111
```
