# State 阅读分段 2

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`204edb9cb530ad45281a3572d9dc706e58c6855973df835b416501cdbc63e475`。UTF-8 字节范围：[500000, 1000000) / 2124675。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
[
                          {
                            "accuracy_change": 0.001388888888888884,
                            "ce_improvement": -5.761319777919383e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -8.312154768131436e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001388888888888884,
                            "ce_improvement": 1.4197245024050176e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 2.051448372914218e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.52605458492161e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -2.201595646983177e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001388888888888884,
                            "ce_improvement": -2.2770337777533456e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -3.2877623477406143e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.00032894736842105365,
                        "mean_ce_improvement": 4.5488765698653566e-08,
                        "mean_relative_to_pre_ce": 6.543186330997584e-08,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.424496564623624e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 3.497390592364524e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -6.2777288761806105e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -9.057677046878686e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.0272610345983821e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 2.924467536912821e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0013157894736842146,
                            "ce_improvement": 6.014508179053024e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 8.677218687190855e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.000694444444444442,
                        "mean_ce_improvement": 9.328890510362786e-07,
                        "mean_relative_to_pre_ce": 1.3453575486241574e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.3905603713524357e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -4.891364717284676e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002777777777777768,
                            "ce_improvement": 2.85609919992158e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 4.1195419784952285e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.9544831131888003e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -5.704915866158314e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.609961352677658e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 2.3215162743457005e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  },
                  "retain_CMC_G0_vs_F0": {
                    "mean_accuracy_change": -3.967662515456591e-05,
                    "mean_ce_improvement": 5.750530662762543e-09,
                    "mean_relative_to_pre_ce": 8.707590259524035e-09,
                    "negative_subjects": 5,
                    "per_seed_mean_ce_improvement": {
                      "0": -2.9487926954396837e-08,
                      "4": 4.098898827992192e-08
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": -1.909061395077849e-09,
                      "8": 1.3410122720602935e-08
                    },
                    "positive_subjects": 3,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0003676470588235281,
                        "mean_ce_improvement": -5.407243330868283e-08,
                        "mean_relative_to_pre_ce": -7.81412980458227e-08,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.2963677686883557e-08,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.870198534388364e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -5.358828543133853e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -7.737610582147506e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0014705882352941124,
                            "ce_improvement": 7.895358522524987e-08,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.1390187801688333e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.536032135402877e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 3.6599597335846013e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -3.1105873365966374e-07,
                        "mean_relative_to_pre_ce": -4.465494850924126e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.4612716547901528e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 2.1079328201755994e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.1334180311249895e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -3.07197997954603e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.089016907877664e-08,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 7.339271560351172e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.227910466083948e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.7631859400361191e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.0003378378378378344,
                        "mean_ce_improvement": -1.1943289363047782e-07,
                        "mean_relative_to_pre_ce": -1.7236595068181247e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.715092019746407e-08,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -1.4015318979142208e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.0895550434385513e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -3.0151698231439955e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.0791596616321897e-08,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 1.556720918596436e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.0013513513513513375,
                            "ce_improvement": -1.8241674659691398e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -2.633608398073926e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": true,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -2.919060764772219e-07,
                        "mean_relative_to_pre_ce": -4.2146336749271986e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.6528872492926894e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -2.3843442874397997e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.546016387362855e-07,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.3784895587251807e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.191871519487194e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.3260267832905868e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.0457507948480327e-07,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.5091779004224202e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.000347222222222221,
                        "mean_ce_improvement": 7.063056109701815e-07,
                        "mean_relative_to_pre_ce": 1.0209800873079015e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -7.017564784828068e-08,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.012518652986617e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.1263534293037836e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.627803418347795e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.2827530704306866e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.8506582604560635e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001388888888888884,
                            "ce_improvement": 1.6407693553821545e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 2.372302970136866e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -1.1792912876784634e-07,
                        "mean_relative_to_pre_ce": -1.7050103624205936e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.0575479986462142e-08,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 2.9685311815451424e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -7.040458042117947e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -1.0173196398742832e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 9.66976514416018e-08,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 1.3950295788290083e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.1505615771234545e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 1.6612722520769355e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 8.129681430824043e-08,
                        "mean_relative_to_pre_ce": 1.1730988546044318e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.9298453663173518e-08,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -4.226367556363935e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.720690302579712e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 8.25396672395047e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.1942460154124035e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -1.7227844088923473e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.81587178205956e-08,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -1.4161501410040018e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.5280108586757102e-07,
                        "mean_relative_to_pre_ce": 2.2039188686267462e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.308117544285281e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.8871452802434115e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 3.7520148588043867e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 5.411780765600477e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.1099857144536429e-08,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -1.6013155025182e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.1629096030585373e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.6768809789149156e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  },
                  "retain_CMC_S0_vs_P0": {
                    "mean_accuracy_change": -4.3402777777777624e-05,
                    "mean_ce_improvement": -8.847535933054207e-10,
                    "mean_relative_to_pre_ce": -8.856957364288185e-10,
                    "negative_subjects": 5,
                    "per_seed_mean_ce_improvement": {
                      "0": -3.238136685179693e-08,
                      "4": 3.061185966518609e-08
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": -1.6146674171324538e-08,
                      "8": 1.4377166984713696e-08
                    },
                    "positive_subjects": 3,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -5.6022163408275816e-08,
                        "mean_relative_to_pre_ce": -8.095515306408832e-08,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.7124391904488334e-08,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -2.4704419081993575e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -5.390907871216655e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -7.783929912285377e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 7.912005295374058e-08,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.1414203160649173e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.5300647243930996e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 3.651347664476863e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -3.0584851865023133e-07,
                        "mean_relative_to_pre_ce": -4.3909102501537736e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.4520842983589688e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 2.0946797538559594e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.4003364029745455e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -3.4563246708030334e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.4255174797290806e-08,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 7.824565502528496e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.1828240389366584e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.698445263392087e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -1.245568246877049e-07,
                        "mean_relative_to_pre_ce": -1.7976563954719873e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.265017431037137e-08,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -1.3366026217699962e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.0527479904774992e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -2.9620582692198645e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.136713811966672e-08,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 1.6397445461125184e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.1166946351236504e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -3.05593914550934e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": true,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -3.1464800587244213e-07,
                        "mean_relative_to_pre_ce": -4.5428291520449864e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.4084570731931478e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -2.031745709218422e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.5302858571511e-07,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.3762179963508672e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.597406214201243e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.3845295447363213e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.9550480490071465e-07,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -2.821432529013109e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.000347222222222221,
                        "mean_ce_improvement": 6.82316028149943e-07,
                        "mean_relative_to_pre_ce": 9.862906424203057e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -5.8287162651993185e-08,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -8.409874539726664e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.0879674611219414e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.5723281042968447e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.3011958288622338e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.8772660652033003e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001388888888888884,
                            "ce_improvement": 1.5694642312436002e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 2.269206604261315e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -1.2043382754955978e-07,
                        "mean_relative_to_pre_ce": -1.7412054691761135e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.1510834113946942e-08,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 3.103479571330095e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -7.144937268499518e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -1.032416494130213e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 9.648414966978436e-08,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 1.3919494493493628e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.1476343286798141e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 1.6570456581153038e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 7.33909686079226e-08,
                        "mean_relative_to_pre_ce": 1.0590422327262652e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.0644655257816567e-08,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -4.420560151281536e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.712743305075207e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 8.242500580969803e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.2427541240533913e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -1.7927607891297906e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.2279038841267464e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -1.7715148458067974e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.5872431466390502e-07,
                        "mean_relative_to_pre_ce": 2.2893484816441165e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.3584104963104693e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.959700003982476e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 3.848085190494288e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 5.550349399454432e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.0831310848224973e-08,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -1.5625738014469344e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.250790008233693e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.803601903284251e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  }
                },
                "n_pseudo_subjects": 8,
                "n_seeds": 2,
                "snapshots": [
                  8,
                  32
                ]
              }
            }
          },
          "protocol_routes": {
            "heterogeneous_subjects_route": {
              "datasets": [],
              "interpretation": "May motivate a source-side prospective prediction design; pseudo-target effects cannot gate deployment.",
              "passes_frozen_protocol_rule": false
            },
            "nonexclusive": true,
            "otherwise": "Unresolved; do not turn a modest average into ACM retraining.",
            "retain_cmc_route": {
              "dataset_direction_rules": {
                "001": false,
                "004": false
              },
              "interpretation": "Maintaining current CMC wiring is a design constraint, not proof of general utility.",
              "passes_in_both_datasets": false
            },
            "view_ratio_route": {
              "001_direction_rule": false,
              "001_exceeds_004_raw": true,
              "001_exceeds_004_relative": true,
              "001_mean_exceeds_004_raw_and_relative": true,
              "interpretation": "Only a source-only design-selection clue; not a deployment or paper-claim gate.",
              "passes_frozen_protocol_rule": false
            }
          },
          "source_role": "pseudo_target_source_only"
        }
      },
      "closing_round": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
      "closing_run": {
        "analysis_receipt_sha256": "cc6c149dde4db1efa17ee93dfebd79a9824c12332a31c50b5e03e9352b8f6f68",
        "artifact_manifest_sha256": "393cc06a410044721d3cf1659b00284a0150de6f04d1bc5f290180cec30adc41",
        "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-tx",
        "transfer_bytes": 2763217,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized v4.2 serial selection: first qualifying candidate proceeds to Lab10; three-hour initial preparation/qualification window, then estimate formal campaign from measured cost plus 25 percent, three-lane planning and three-hour closeout."
    },
    {
      "campaign_id": "mvcnet-session-covariance-augmentation-001-20261130",
      "closed_at": "2026-12-01T08:54:18.339316+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
        "run_action": "STOP",
        "session_covariance_analysis": {
          "comparisons": {
            "G0": {
              "mean_nll_change": 0.00030294945350618004,
              "mean_pp": -0.3472222222222222,
              "seed_pp": {
                "0": -0.5594135802469136,
                "4": -0.13503086419753085
              },
              "subject_pp": [
                0.5208333333333334,
                0.1736111111111111,
                1.3020833333333333,
                -2.8645833333333335,
                0.6944444444444444,
                0.1736111111111111,
                -0.78125,
                -0.3472222222222222,
                -1.9965277777777777
              ]
            },
            "M": {
              "mean_nll_change": -0.033642755139315215,
              "mean_pp": 0.6558641975308642,
              "seed_pp": {
                "0": 1.3310185185185186,
                "4": -0.019290123456790122
              },
              "subject_pp": [
                0.6076388888888888,
                -1.8229166666666667,
                -0.1736111111111111,
                0.1736111111111111,
                -0.2604166666666667,
                0.5208333333333334,
                9.20138888888889,
                -1.3888888888888888,
                -0.9548611111111112
              ]
            }
          },
          "coordinates": [
            {
              "accuracy_pp": 70.3125,
              "arm": "G0",
              "correct": 405,
              "nll": 0.845971523124731,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "P",
              "correct": 402,
              "nll": 0.8733296840028034,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "M",
              "correct": 402,
              "nll": 0.8288324766025196,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 43.576388888888886,
              "arm": "G0",
              "correct": 251,
              "nll": 1.2997378239030803,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "P",
              "correct": 253,
              "nll": 1.2861836609612016,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 45.833333333333336,
              "arm": "M",
              "correct": 264,
              "nll": 1.2552694570977583,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 79.6875,
              "arm": "G0",
              "correct": 459,
              "nll": 0.5984053612701533,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 80.72916666666667,
              "arm": "P",
              "correct": 465,
              "nll": 0.6153758334772825,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 80.55555555555556,
              "arm": "M",
              "correct": 464,
              "nll": 0.6017179717413154,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 51.5625,
              "arm": "G0",
              "correct": 297,
              "nll": 1.145160344425209,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.21527777777778,
              "arm": "P",
              "correct": 295,
              "nll": 1.1137785408094267,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.736111111111114,
              "arm": "M",
              "correct": 298,
              "nll": 1.1035413156161193,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "G0",
              "correct": 248,
              "nll": 1.3201625977960907,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "P",
              "correct": 253,
              "nll": 1.271775964085687,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.61805555555556,
              "arm": "M",
              "correct": 257,
              "nll": 1.4015018891723123,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "G0",
              "correct": 254,
              "nll": 2.1831435593654387,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 42.53472222222222,
              "arm": "P",
              "correct": 245,
              "nll": 2.072721690360879,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 44.270833333333336,
              "arm": "M",
              "correct": 255,
              "nll": 2.14679338084474,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 64.23611111111111,
              "arm": "G0",
              "correct": 370,
              "nll": 0.8839626235534982,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 63.71527777777778,
              "arm": "P",
              "correct": 367,
              "nll": 0.9282901505413714,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 44.791666666666664,
              "arm": "M",
              "correct": 258,
              "nll": 1.2624643619852647,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.56944444444444,
              "arm": "G0",
              "correct": 418,
              "nll": 0.6910985662904295,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 71.00694444444444,
              "arm": "P",
              "correct": 409,
              "nll": 0.7224878683139995,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.91666666666667,
              "arm": "M",
              "correct": 420,
              "nll": 0.6869017378572557,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.65972222222223,
              "arm": "G0",
              "correct": 407,
              "nll": 1.0226439817973874,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "P",
              "correct": 391,
              "nll": 1.1306113820788284,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 68.22916666666667,
              "arm": "M",
              "correct": 393,
              "nll": 1.0395079764509711,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.31944444444444,
              "arm": "G0",
              "correct": 382,
              "nll": 0.8718809985007352,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "P",
              "correct": 391,
              "nll": 0.8526542185962337,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "M",
              "correct": 384,
              "nll": 0.8912300318845089,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "G0",
              "correct": 253,
              "nll": 1.2726363921137431,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "P",
              "correct": 253,
              "nll": 1.282179964225293,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 45.65972222222222,
              "arm": "M",
              "correct": 263,
              "nll": 1.2377960785071744,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 78.99305555555556,
              "arm": "G0",
              "correct": 455,
              "nll": 0.6241922538350759,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 80.55555555555556,
              "arm": "P",
              "correct": 464,
              "nll": 0.6169438274979354,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 81.07638888888889,
              "arm": "M",
              "correct": 467,
              "nll": 0.6276922878345835,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 54.861111111111114,
              "arm": "G0",
              "correct": 316,
              "nll": 1.110459546698016,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.479166666666664,
              "arm": "P",
              "correct": 285,
              "nll": 1.1691172458351617,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 48.611111111111114,
              "arm": "M",
              "correct": 280,
              "nll": 1.1523947992681691,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 45.138888888888886,
              "arm": "G0",
              "correct": 260,
              "nll": 1.3617970035484561,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 45.65972222222222,
              "arm": "P",
              "correct": 263,
              "nll": 1.29101136693281,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 45.486111111111114,
              "arm": "M",
              "correct": 262,
              "nll": 1.3585340299055026,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "G0",
              "correct": 243,
              "nll": 2.1488934428889244,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "P",
              "correct": 254,
              "nll": 2.1915310299232917,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "M",
              "correct": 238,
              "nll": 2.400550808856068,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 63.71527777777778,
              "arm": "G0",
              "correct": 367,
              "nll": 0.9367822875711551,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 62.673611111111114,
              "arm": "P",
              "correct": 361,
              "nll": 0.9189445439566859,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 63.19444444444444,
              "arm": "M",
              "correct": 364,
              "nll": 0.9584498034617199,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 71.52777777777777,
              "arm": "G0",
              "correct": 412,
              "nll": 0.7360284463524374,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "P",
              "correct": 417,
              "nll": 0.706166495714853,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 73.26388888888889,
              "arm": "M",
              "correct": 422,
              "nll": 0.6766356051879233,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 68.22916666666667,
              "arm": "G0",
              "correct": 393,
              "nll": 1.0430435232158657,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "P",
              "correct": 386,
              "nll": 1.0583498990997942,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 68.57638888888889,
              "arm": "M",
              "correct": 395,
              "nll": 1.077208946647306,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "G0_accuracy": false,
            "G0_individual_risk": true,
            "G0_nll": false,
            "G0_seed_direction": false,
            "M_accuracy": true,
            "M_seed_direction": false
          },
          "passed": false
        }
      },
      "closing_round": "mvcnet-session-covariance-augmentation-001-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "511c4f58bd0090179dc5241428eebe509187d9ac8be87702af044dff6fc6e0b9",
        "artifact_manifest_sha256": "678532a47e305a51f851d1223839060b828d1302b3ca9be1ea380b4cbb9a40f1",
        "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-tx",
        "transfer_bytes": 1937650,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "011 web review source-only opposite-hand auditor, 8 held-source IFNet fits, no candidate or target training"
    },
    {
      "campaign_id": "mvcnet-csp-hand-exchange-011-source-judge-20261201",
      "closed_at": "2026-12-01T12:59:44.299851+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
        "run_action": "STOP",
        "session_covariance_analysis": {
          "comparisons": {
            "G0": {
              "mean_nll_change": 0.00030294945350618004,
              "mean_pp": -0.3472222222222222,
              "seed_pp": {
                "0": -0.5594135802469136,
                "4": -0.13503086419753085
              },
              "subject_pp": [
                0.5208333333333334,
                0.1736111111111111,
                1.3020833333333333,
                -2.8645833333333335,
                0.6944444444444444,
                0.1736111111111111,
                -0.78125,
                -0.3472222222222222,
                -1.9965277777777777
              ]
            },
            "M": {
              "mean_nll_change": -0.033642755139315215,
              "mean_pp": 0.6558641975308642,
              "seed_pp": {
                "0": 1.3310185185185186,
                "4": -0.019290123456790122
              },
              "subject_pp": [
                0.6076388888888888,
                -1.8229166666666667,
                -0.1736111111111111,
                0.1736111111111111,
                -0.2604166666666667,
                0.5208333333333334,
                9.20138888888889,
                -1.3888888888888888,
                -0.9548611111111112
              ]
            }
          },
          "coordinates": [
            {
              "accuracy_pp": 70.3125,
              "arm": "G0",
              "correct": 405,
              "nll": 0.845971523124731,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "P",
              "correct": 402,
              "nll": 0.8733296840028034,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "M",
              "correct": 402,
              "nll": 0.8288324766025196,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 43.576388888888886,
              "arm": "G0",
              "correct": 251,
              "nll": 1.2997378239030803,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "P",
              "correct": 253,
              "nll": 1.2861836609612016,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 45.833333333333336,
              "arm": "M",
              "correct": 264,
              "nll": 1.2552694570977583,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 79.6875,
              "arm": "G0",
              "correct": 459,
              "nll": 0.5984053612701533,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 80.72916666666667,
              "arm": "P",
              "correct": 465,
              "nll": 0.6153758334772825,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 80.55555555555556,
              "arm": "M",
              "correct": 464,
              "nll": 0.6017179717413154,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 51.5625,
              "arm": "G0",
              "correct": 297,
              "nll": 1.145160344425209,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.21527777777778,
              "arm": "P",
              "correct": 295,
              "nll": 1.1137785408094267,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.736111111111114,
              "arm": "M",
              "correct": 298,
              "nll": 1.1035413156161193,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "G0",
              "correct": 248,
              "nll": 1.3201625977960907,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "P",
              "correct": 253,
              "nll": 1.271775964085687,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.61805555555556,
              "arm": "M",
              "correct": 257,
              "nll": 1.4015018891723123,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "G0",
              "correct": 254,
              "nll": 2.1831435593654387,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 42.53472222222222,
              "arm": "P",
              "correct": 245,
              "nll": 2.072721690360879,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 44.270833333333336,
              "arm": "M",
              "correct": 255,
              "nll": 2.14679338084474,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 64.23611111111111,
              "arm": "G0",
              "correct": 370,
              "nll": 0.8839626235534982,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 63.71527777777778,
              "arm": "P",
              "correct": 367,
              "nll": 0.9282901505413714,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 44.791666666666664,
              "arm": "M",
              "correct": 258,
              "nll": 1.2624643619852647,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.56944444444444,
              "arm": "G0",
              "correct": 418,
              "nll": 0.6910985662904295,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 71.00694444444444,
              "arm": "P",
              "correct": 409,
              "nll": 0.7224878683139995,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.91666666666667,
              "arm": "M",
              "correct": 420,
              "nll": 0.6869017378572557,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.65972222222223,
              "arm": "G0",
              "correct": 407,
              "nll": 1.0226439817973874,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "P",
              "correct": 391,
              "nll": 1.1306113820788284,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 68.22916666666667,
              "arm": "M",
              "correct": 393,
              "nll": 1.0395079764509711,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.31944444444444,
              "arm": "G0",
              "correct": 382,
              "nll": 0.8718809985007352,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "P",
              "correct": 391,
              "nll": 0.8526542185962337,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "M",
              "correct": 384,
              "nll": 0.8912300318845089,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "G0",
              "correct": 253,
              "nll": 1.2726363921137431,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "P",
              "correct": 253,
              "nll": 1.282179964225293,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 45.65972222222222,
              "arm": "M",
              "correct": 263,
              "nll": 1.2377960785071744,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 78.99305555555556,
              "arm": "G0",
              "correct": 455,
              "nll": 0.6241922538350759,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 80.55555555555556,
              "arm": "P",
              "correct": 464,
              "nll": 0.6169438274979354,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 81.07638888888889,
              "arm": "M",
              "correct": 467,
              "nll": 0.6276922878345835,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 54.861111111111114,
              "arm": "G0",
              "correct": 316,
              "nll": 1.110459546698016,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.479166666666664,
              "arm": "P",
              "correct": 285,
              "nll": 1.1691172458351617,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 48.611111111111114,
              "arm": "M",
              "correct": 280,
              "nll": 1.1523947992681691,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 45.138888888888886,
              "arm": "G0",
              "correct": 260,
              "nll": 1.3617970035484561,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 45.65972222222222,
              "arm": "P",
              "correct": 263,
              "nll": 1.29101136693281,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 45.486111111111114,
              "arm": "M",
              "correct": 262,
              "nll": 1.3585340299055026,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "G0",
              "correct": 243,
              "nll": 2.1488934428889244,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "P",
              "correct": 254,
              "nll": 2.1915310299232917,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "M",
              "correct": 238,
              "nll": 2.400550808856068,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 63.71527777777778,
              "arm": "G0",
              "correct": 367,
              "nll": 0.9367822875711551,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 62.673611111111114,
              "arm": "P",
              "correct": 361,
              "nll": 0.9189445439566859,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 63.19444444444444,
              "arm": "M",
              "correct": 364,
              "nll": 0.9584498034617199,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 71.52777777777777,
              "arm": "G0",
              "correct": 412,
              "nll": 0.7360284463524374,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "P",
              "correct": 417,
              "nll": 0.706166495714853,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 73.26388888888889,
              "arm": "M",
              "correct": 422,
              "nll": 0.6766356051879233,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 68.22916666666667,
              "arm": "G0",
              "correct": 393,
              "nll": 1.0430435232158657,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "P",
              "correct": 386,
              "nll": 1.0583498990997942,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 68.57638888888889,
              "arm": "M",
              "correct": 395,
              "nll": 1.077208946647306,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "G0_accuracy": false,
            "G0_individual_risk": true,
            "G0_nll": false,
            "G0_seed_direction": false,
            "M_accuracy": true,
            "M_seed_direction": false
          },
          "passed": false
        }
      },
      "closing_round": "mvcnet-session-covariance-augmentation-001-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "511c4f58bd0090179dc5241428eebe509187d9ac8be87702af044dff6fc6e0b9",
        "artifact_manifest_sha256": "678532a47e305a51f851d1223839060b828d1302b3ca9be1ea380b4cbb9a40f1",
        "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-tx",
        "transfer_bytes": 1937650,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User resumed G0 serial screening; candidate 017 design passed independent web review; one authorized Lab10 development round; scope and budget in runtime17/AUTHORITY.md"
    },
    {
      "campaign_id": "mvcnet-paired-temporal-binding-001-20261201",
      "closed_at": "2026-12-03T13:36:24.537389+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "disposition": "At least one host-utility gate and one binding-specificity gate failed. Report C-G0, both seed directions, subject risks, NLL, and branch telemetry.",
        "interpretation": {
          "C_vs_G0_is_descriptive_and_not_a_primary_gate": true,
          "C_vs_G0_reference_gates_passed_descriptively": false,
          "P_vs_C_passed": false,
          "P_vs_G0_passed": false,
          "branch_activity_has_no_extra_numeric_promotion_threshold": true
        },
        "next_training_authorized": false,
        "paired_temporal_binding_analysis": {
          "accuracy_unit": "percentage_points",
          "aggregation": "equal_weight_subject_means across two paired seeds",
          "branch_telemetry": {
            "C": {
              "active_coordinates": 18,
              "epoch_records": 1800,
              "final_geometry_records": 18,
              "fit_coordinates": 18
            },
            "G0": {
              "active_coordinates": 0,
              "epoch_records": 0,
              "final_geometry_records": 0,
              "fit_coordinates": 18
            },
            "P": {
              "active_coordinates": 18,
              "epoch_records": 1800,
              "final_geometry_records": 18,
              "fit_coordinates": 18
            }
          },
          "check_count": 54,
          "comparisons": {
            "C_vs_G0": {
              "mean_nll_change": 0.017128199815066684,
              "mean_pp": -0.30864197530864196,
              "seed_pp": {
                "0": -0.6365740740740741,
                "4": 0.019290123456790122
              },
              "subject_pp": [
                0.6944444444444444,
                0.78125,
                1.8229166666666667,
                -0.5208333333333334,
                0.5208333333333334,
                -1.6493055555555556,
                -2.2569444444444446,
                0.6944444444444444,
                -2.8645833333333335
              ],
              "subjects_harmed_at_least_10pp": 0,
              "subjects_harmed_at_least_5pp": 0,
              "worst_subject_pp": -2.8645833333333335
            },
            "P_vs_C": {
              "mean_nll_change": 0.00953311426222802,
              "mean_pp": -0.4050925925925926,
              "seed_pp": {
                "0": -0.13503086419753085,
                "4": -0.6751543209876543
              },
              "subject_pp": [
                -1.3888888888888888,
                0.2604166666666667,
                -0.6076388888888888,
                -0.9548611111111112,
                -2.34375,
                1.8229166666666667,
                -0.08680555555555555,
                -1.2152777777777777,
                0.8680555555555556
              ],
              "subjects_harmed_at_least_10pp": 0,
              "subjects_harmed_at_least_5pp": 0,
              "worst_subject_pp": -2.34375
            },
            "P_vs_G0": {
              "mean_nll_change": 0.026661314077294704,
              "mean_pp": -0.7137345679012346,
              "seed_pp": {
                "0": -0.7716049382716049,
                "4": -0.6558641975308642
              },
              "subject_pp": [
                -0.6944444444444444,
                1.0416666666666667,
                1.2152777777777777,
                -1.4756944444444444,
                -1.8229166666666667,
                0.1736111111111111,
                -2.34375,
                -0.5208333333333334,
                -1.9965277777777777
              ],
              "subjects_harmed_at_least_10pp": 0,
              "subjects_harmed_at_least_5pp": 0,
              "worst_subject_pp": -2.34375
            }
          },
          "fit_count": 54,
          "fit_seal_sha256": "0075ce9bbcaa08a614ee0b639910f3f472e609119d99123763732bbd90fbdd3e",
          "gate_thresholds": {
            "P_vs_C_mean_accuracy_pp_min": 0.5,
            "P_vs_C_seed_means_strictly_positive": true,
            "P_vs_G0_mean_accuracy_pp_min": 1.0,
            "P_vs_G0_mean_nll_change_max": 0.0,
            "P_vs_G0_seed_means_strictly_positive": true,
            "P_vs_G0_subjects_harmed_at_least_10pp_max": 0,
            "P_vs_G0_subjects_harmed_at_least_5pp_max": 1
          },
          "gates": {
            "P_C_accuracy": false,
            "P_C_seed_direction": false,
            "P_G0_accuracy": false,
            "P_G0_individual_risk": true,
            "P_G0_nll": false,
            "P_G0_seed_direction": false
          },
          "intake_verification": "verified_compact_intake_recomputed",
          "passed": false,
          "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
          "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1"
        },
        "reason": "HOST_UTILITY_AND_BINDING_GATES_NOT_PASSED",
        "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-paired-temporal-binding-001-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "73e0188dd7b5dce0bc5f4c332f479e9b1f85bb43b2c59059e3063948e69a2fd5",
        "artifact_manifest_sha256": "081c9240bd12fa1512f5751bc5d82068f8c428921962800d12e546c8dd8f283d",
        "contract_sha256": "8111c55ef169ba86c41f291e45a24eb120112c2c3353abd8ff4b9d0809b2d28b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-tx",
        "transfer_bytes": 3361567,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized first locally accepted G0 candidate 029 on Lab10; one 001 G0/P/R development screen per 29_LOCAL_DECISION.md."
    },
    {
      "campaign_id": "mvcnet-paired-trial-difference-001-20261203",
      "closed_at": "2026-12-05T04:54:13.565681+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "paired_trial_difference_analysis": {
          "arm_means": {
            "G0": {
              "accuracy_pct": 59.70293209876544,
              "nll": 1.1164444597916905
            },
            "P": {
              "accuracy_pct": 53.90625000000001,
              "nll": 1.2727161079947058
            },
            "R": {
              "accuracy_pct": 58.23688271604937,
              "nll": 1.15439920874672
            }
          },
          "check_count": 54,
          "comparisons": {
            "P_vs_G0": {
              "mean_nll_change": 0.1562716482030154,
              "mean_pp": -5.796682098765432,
              "seed_pp": {
                "0": -5.5169753086419755,
                "4": -6.076388888888888
              },
              "subject_two_seed_mean": {
                "0": {
                  "accuracy_pp": -2.34375,
                  "nll_change": -0.015278652843028984
                },
                "1": {
                  "accuracy_pp": -5.642361111111111,
                  "nll_change": 0.08182288780761371
                },
                "2": {
                  "accuracy_pp": -6.336805555555564,
                  "nll_change": 0.16056539258383412
                },
                "3": {
                  "accuracy_pp": -4.947916666666664,
                  "nll_change": 0.07147018541221217
                },
                "4": {
                  "accuracy_pp": -10.763888888888893,
                  "nll_change": 0.22649639643254393
                },
                "5": {
                  "accuracy_pp": -8.59375,
                  "nll_change": 0.5142063531179355
                },
                "6": {
                  "accuracy_pp": -11.631944444444446,
                  "nll_change": 0.2718886692019366
                },
                "7": {
                  "accuracy_pp": 1.3020833333333357,
                  "nll_change": -0.030540270992813534
                },
                "8": {
                  "accuracy_pp": -3.211805555555543,
                  "nll_change": 0.12581387310690484
                }
              },
              "subjects_harmed_at_least_10pp": 2,
              "subjects_harmed_at_least_5pp": 5
            },
            "P_vs_R": {
              "mean_nll_change": 0.11831689924798555,
              "mean_pp": -4.330632716049381,
              "seed_pp": {
                "0": -4.205246913580247,
                "4": -4.4560185185185155
              },
              "subject_two_seed_mean": {
                "0": {
                  "accuracy_pp": -1.8229166666666643,
                  "nll_change": -0.016269526022162695
                },
                "1": {
                  "accuracy_pp": -4.079861111111111,
                  "nll_change": 0.04575087973993697
                },
                "2": {
                  "accuracy_pp": -1.2152777777777857,
                  "nll_change": 0.083575806092063
                },
                "3": {
                  "accuracy_pp": -2.8645833333333286,
                  "nll_change": 0.04350479020950615
                },
                "4": {
                  "accuracy_pp": -9.809027777777779,
                  "nll_change": 0.21953373236487028
                },
                "5": {
                  "accuracy_pp": -8.59375,
                  "nll_change": 0.4961808542866535
                },
                "6": {
                  "accuracy_pp": -9.54861111111111,
                  "nll_change": 0.193416253554888
                },
                "7": {
                  "accuracy_pp": -1.3020833333333286,
                  "nll_change": 0.0017234750006762667
                },
                "8": {
                  "accuracy_pp": 0.2604166666666785,
                  "nll_change": -0.0025641719945616037
                }
              },
              "subjects_harmed_at_least_10pp": 0,
              "subjects_harmed_at_least_5pp": 3
            },
            "R_vs_G0": {
              "mean_nll_change": 0.037954748955029836,
              "mean_pp": -1.4660493827160508,
              "seed_pp": {
                "0": -1.3117283950617287,
                "4": -1.620370370370373
              },
              "subject_two_seed_mean": {
                "0": {
                  "accuracy_pp": -0.5208333333333357,
                  "nll_change": 0.000990873179133711
                },
                "1": {
                  "accuracy_pp": -1.5625,
                  "nll_change": 0.03607200806767674
                },
                "2": {
                  "accuracy_pp": -5.121527777777779,
                  "nll_change": 0.07698958649177112
                },
                "3": {
                  "accuracy_pp": -2.0833333333333357,
                  "nll_change": 0.027965395202706023
                },
                "4": {
                  "accuracy_pp": -0.9548611111111143,
                  "nll_change": 0.006962664067673652
                },
                "5": {
                  "accuracy_pp": 0.0,
                  "nll_change": 0.018025498831282016
                },
                "6": {
                  "accuracy_pp": -2.0833333333333357,
                  "nll_change": 0.0784724156470486
                },
                "7": {
                  "accuracy_pp": 2.6041666666666643,
                  "nll_change": -0.0322637459934898
                },
                "8": {
                  "accuracy_pp": -3.4722222222222214,
                  "nll_change": 0.12837804510146644
                }
              },
              "subjects_harmed_at_least_10pp": 0,
              "subjects_harmed_at_least_5pp": 1
            }
          },
          "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
          "fit_count": 54,
          "fit_seal_sha256": "42fe7d5c09c1f3e3a7a75a4ac7e8c1b3f60479a7ab0c804cffb743e8a91a2d5e",
          "fresh_check_count": 1,
          "fresh_fit_count": 1,
          "gates": {
            "P_G0_accuracy": false,
            "P_G0_individual_risk": false,
            "P_G0_nll": false,
            "P_G0_seed_direction": false,
            "P_R_accuracy": false,
            "P_R_seed_direction": false
          },
          "intake_proof": {
            "analysis_receipt_sha256": "5833d58261940b439539a219bd2efccbc597e7a2bab9e5af1d9514ff4d3f9997",
            "artifact_manifest_sha256": "a9da168f6c0a8c988f258d148f507485491165fb46c19d060f61f3d7fd5fc644",
            "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
            "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-tx",
            "transfer_bytes": 1471743,
            "verified": true
          },
          "parent_reuse_sha256": "acda2a1bdd8aa72a64bcc18eb2d18729c66818d1d145d81e92d8718b66c19d2b",
          "reused_pairs": 53,
          "round_id": "mvcnet-paired-trial-difference-001-development-v1",
          "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
          "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-tx"
        },
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-paired-trial-difference-001-development-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-paired-trial-difference-001-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "5833d58261940b439539a219bd2efccbc597e7a2bab9e5af1d9514ff4d3f9997",
        "artifact_manifest_sha256": "a9da168f6c0a8c988f258d148f507485491165fb46c19d060f61f3d7fd5fc644",
        "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-tx",
        "transfer_bytes": 1471743,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "2026-12-05 user explicitly authorized one BNCI2014002 S0/P/C Lab10 screen, 14 LOSO folds, seeds 0/4, 24 hours excluding pure resource wait."
    },
    {
      "campaign_id": "mvcnet-cross-person-neighbor-mix-002-20261205",
      "closed_at": "2026-12-06T04:14:51.955086+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "cross_person_neighbor_mix_analysis": {
          "P_C_historical_E_rank_gain_pp": {
            "all": {
              "by_seed": {
                "0": 1.7029560106323962,
                "4": 2.805043224860787
              },
              "mean": 2.2539996177465915
            },
            "raw_gap_far": {
              "by_seed": {
                "0": -0.7786460485485973,
                "4": 0.7058702791461412
              },
              "mean": -0.03638788470122803
            },
            "raw_gap_near": {
              "by_seed": {
                "0": 3.997251731952306,
                "4": 4.115504599987359
              },
              "mean": 4.056378165969832
            },
            "residual_distance_far": {
              "by_seed": {
                "0": 1.9338863216299498,
                "4": 6.308290527897585
              },
              "mean": 4.121088424763768
            },
            "residual_distance_near": {
              "by_seed": {
                "0": 1.565678342309838,
                "4": -0.29994370597818876
              },
              "mean": 0.6328673181658245
            }
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.3125,
            "1": -0.3125,
            "10": 0.3125,
            "11": -2.5,
            "12": -0.3125,
            "13": 0.9375,
            "2": 0.9375,
            "3": -1.875,
            "4": 0.3125,
            "5": -1.875,
            "6": 0.3125,
            "7": -2.5,
            "8": 8.125,
            "9": -0.3125
          },
          "P_S0_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": -5.0,
                "4": -0.9523809523809523
              },
              "mean": -2.9761904761904763
            },
            "E_hand": {
              "by_seed": {
                "0": 0.9523809523809523,
                "4": 5.238095238095238
              },
              "mean": 3.0952380952380953
            },
            "T_foot": {
              "by_seed": {
                "0": -2.0,
                "4": 0.5714285714285714
              },
              "mean": -0.7142857142857143
            },
            "T_hand": {
              "by_seed": {
                "0": 1.0,
                "4": 1.0
              },
              "mean": 1.0
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": 0.17857142857142858,
                "4": -0.26785714285714285
              },
              "mean": -0.044642857142857144
            },
            "S0": {
              "by_seed": {
                "0": -1.0714285714285714,
                "4": 1.2946428571428572
              },
              "mean": 0.11160714285714286
            }
          },
          "arm_accuracy_pct": {
            "C": 69.64285714285714,
            "P": 69.59821428571429,
            "S0": 69.48660714285714
          },
          "both_seed_rank_positive_people": [
            4,
            9,
            10
          ],
          "check_count": 84,
          "contract_sha256": "2151463d6f5b5aad330f73eeb02702c813880815bd7e35935b5dc1ff55fdc690",
          "fit_count": 84,
          "fit_seal_sha256": "58955d2c4d66e7312894354e6a02e20be1df4a631c9643ba6f16e8f23434852b",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "accuracy_pct": 48.75,
                  "historical_E_rank_pct": {
                    "all": 51.37931034482759,
                    "raw_gap_far": 60.0,
                    "raw_gap_near": 42.758620689655174,
                    "residual_distance_far": 46.89655172413793,
                    "residual_distance_near": 55.86206896551724
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 0.0,
                    "T_hand": 98.0
                  }
                },
                "P": {
                  "accuracy_pct": 49.375,
                  "historical_E_rank_pct": {
                    "all": 52.06896551724138,
                    "raw_gap_far": 61.37931034482759,
                    "raw_gap_near": 42.758620689655174,
                    "residual_distance_far": 46.89655172413793,
                    "residual_distance_near": 57.241379310344826
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 0.0,
                    "T_hand": 100.0
                  }
                },
                "S0": {
                  "accuracy_pct": 48.75,
                  "historical_E_rank_pct": {
                    "all": 55.86206896551724,
                    "raw_gap_far": 60.0,
                    "raw_gap_near": 51.724137931034484,
                    "residual_distance_far": 49.6551724137931,
                    "residual_distance_near": 62.06896551724138
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 0.0,
                    "T_hand": 98.0
                  }
                }
              },
              "pair_counts": {
                "all": 290,
                "raw_gap_far": 145,
                "raw_gap_near": 145,
                "residual_distance_far": 145,
                "residual_distance_near": 145
              }
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "accuracy_pct": 81.25,
                  "historical_E_rank_pct": {
                    "all": 80.0,
                    "raw_gap_far": 98.18181818181819,
                    "raw_gap_near": 61.81818181818182,
                    "residual_distance_far": 76.36363636363636,
                    "residual_distance_near": 83.63636363636364
                  },
                  "recall_pct": {
                    "E_foot": 70.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 70.0,
                    "T_hand": 90.0
                  }
                },
                "P": {
                  "accuracy_pct": 80.625,
                  "historical_E_rank_pct": {
                    "all": 80.0,
                    "raw_gap_far": 98.18181818181819,
                    "raw_gap_near": 61.81818181818182,
                    "residual_distance_far": 70.9090909090909,
                    "residual_distance_near": 89.0909090909091
                  },
                  "recall_pct": {
                    "E_foot": 63.333333333333336,
                    "E_hand": 100.0,
                    "T_foot": 68.0,
                    "T_hand": 92.0
                  }
                },
                "S0": {
                  "accuracy_pct": 81.875,
                  "historical_E_rank_pct": {
                    "all": 80.9090909090909,
                    "raw_gap_far": 98.18181818181819,
                    "raw_gap_near": 63.63636363636363,
                    "residual_distance_far": 76.36363636363636,
                    "residual_distance_near": 85.45454545454545
                  },
                  "recall_pct": {
                    "E_foot": 63.333333333333336,
                    "E_hand": 100.0,
                    "T_foot": 68.0,
                    "T_hand": 96.0
                  }
                }
              },
              "pair_counts": {
                "all": 110,
                "raw_gap_far": 55,
                "raw_gap_near": 55,
                "residual_distance_far": 55,
                "residual_distance_near": 55
              }
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "accuracy_pct": 73.125,
                  "historical_E_rank_pct": {
                    "all": 71.73913043478261,
                    "raw_gap_far": 84.34782608695652,
                    "raw_gap_near": 59.130434782608695,
                    "residual_distance_far": 66.08695652173913,
                    "residual_distance_near": 77.3913043478261
                  },
                  "recall_pct": {
                    "E_foot": 23.333333333333332,
                    "E_hand": 100.0,
                    "T_foot": 74.0,
                    "T_hand": 86.0
                  }
                },
                "P": {
                  "accuracy_pct": 68.75,
                  "historical_E_rank_pct": {
                    "all": 73.47826086956522,
                    "raw_gap_far": 86.08695652173913,
                    "raw_gap_near": 60.869565217391305,
                    "residual_distance_far": 70.43478260869566,
                    "residual_distance_near": 76.52173913043478
                  },
                  "recall_pct": {
                    "E_foot": 10.0,
                    "E_hand": 100.0,
                    "T_foot": 62.0,
                    "T_hand": 92.0
                  }
                },
                "S0": {
                  "accuracy_pct": 74.375,
                  "historical_E_rank_pct": {
                    "all": 74.34782608695652,
                    "raw_gap_far": 86.08695652173913,
                    "raw_gap_near": 62.608695652173914,
                    "residual_distance_far": 77.3913043478261,
                    "residual_distance_near": 71.30434782608695
                  },
                  "recall_pct": {
                    "E_foot": 23.333333333333332,
                    "E_hand": 100.0,
                    "T_foot": 72.0,
                    "T_hand": 92.0
                  }
                }
              },
              "pair_counts": {
                "all": 230,
                "raw_gap_far": 115,
                "raw_gap_near": 115,
                "residual_distance_far": 115,
                "residual_distance_near": 115
              }
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "accuracy_pct": 63.125,
                  "historical_E_rank_pct": {
                    "all": 50.76923076923077,
                    "raw_gap_far": 43.75,
                    "raw_gap_near": 57.57575757575758,
                    "residual_distance_far": 62.5,
                    "residual_distance_near": 39.39393939393939
                  },
                  "recall_pct": {
                    "E_foot": 63.333333333333336,
                    "E_hand": 66.66666666666667,
                    "T_foot": 54.0,
                    "T_hand": 70.0
                  }
                },
                "P": {
                  "accuracy_pct": 59.375,
                  "historical_E_rank_pct": {
                    "all": 43.07692307692308,
                    "raw_gap_far": 31.25,
                    "raw_gap_near": 54.54545454545455,
                    "residual_distance_far": 50.0,
                    "residual_distance_near": 36.36363636363637
                  },
                  "recall_pct": {
                    "E_foot": 53.333333333333336,
                    "E_hand": 56.666666666666664,
                    "T_foot": 72.0,
                    "T_hand": 52.0
                  }
                },
                "S0": {
                  "accuracy_pct": 65.0,
                  "historical_E_rank_pct": {
                    "all": 55.38461538461539,
                    "raw_gap_far": 53.125,
                    "raw_gap_near": 57.57575757575758,
                    "residual_distance_far": 59.375,
                    "residual_distance_near": 51.515151515151516
                  },
                  "recall_pct": {
                    "E_foot": 66.66666666666667,
                    "E_hand": 66.66666666666667,
                    "T_foot": 82.0,
                    "T_hand": 46.0
                  }
                }
              },
              "pair_counts": {
                "all": 65,
                "raw_gap_far": 32,
                "raw_gap_near": 33,
                "residual_distance_far": 32,
                "residual_distance_near": 33
              }
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "accuracy_pct": 56.875,
                  "historical_E_rank_pct": {
                    "all": 50.0,
                    "raw_gap_far": 50.0,
                    "raw_gap_near": 50.0,
                    "residual_distance_far": 60.0,
                    "residual_distance_near": 40.0
                  },
                  "recall_pct": {
                    "E_foot": 76.66666666666667,
                    "E_hand": 36.666666666666664,
                    "T_foot": 64.0,
                    "T_hand": 50.0
                  }
                },
                "P": {
                  "accuracy_pct": 57.5,
                  "historical_E_rank_pct": {
                    "all": 50.0,
                    "raw_gap_far": 50.0,
                    "raw_gap_near": 50.0,
                    "residual_distance_far": 60.0,
                    "residual_distance_near": 40.0
                  },
                  "recall_pct": {
                    "E_foot": 66.66666666666667,
                    "E_hand": 40.0,
                    "T_foot": 58.0,
                    "T_hand": 62.0
                  }
                },
                "S0": {
                  "accuracy_pct": 56.875,
                  "historical_E_rank_pct": {
                    "all": 45.0,
                    "raw_gap_far": 50.0,
                    "raw_gap_near": 40.0,
                    "residual_distance_far": 60.0,
                    "residual_distance_near": 30.0
                  },
                  "recall_pct": {
                    "E_foot": 83.33333333333333,
                    "E_hand": 33.333333333333336,
                    "T_foot": 62.0,
                    "T_hand": 50.0
                  }
                }
              },
              "pair_counts": {
                "all": 20,
                "raw_gap_far": 10,
                "raw_gap_near": 10,
                "residual_distance_far": 10,
                "residual_distance_near": 10
              }
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "accuracy_pct": 45.0,
                  "historical_E_rank_pct": {
                    "all": 56.4,
                    "raw_gap_far": 59.2,
                    "raw_gap_near": 53.6,
                    "residual_distance_far": 60.0,
                    "residual_distance_near": 52.8
                  },
                  "recall_pct": {
                    "E_foot": 6.666666666666667,
                    "E_hand": 93.33333333333333,
                    "T_foot": 10.0,
                    "T_hand": 74.0
                  }
                },
                "P": {
                  "accuracy_pct": 45.625,
                  "historical_E_rank_pct": {
                    "all": 59.2,
                    "raw_gap_far": 57.6,
                    "raw_gap_near": 60.8,
                    "residual_distance_far": 64.0,
                    "residual_distance_near": 54.4
                  },
                  "recall_pct": {
                    "E_foot": 3.3333333333333335,
                    "E_hand": 93.33333333333333,
                    "T_foot": 14.0,
                    "T_hand": 74.0
                  }
                },
                "S0": {
                  "accuracy_pct": 45.0,
                  "historical_E_rank_pct": {
                    "all": 58.8,
                    "raw_gap_far": 57.6,
                    "raw_gap_near": 60.0,
                    "residual_distance_far": 63.2,
                    "residual_distance_near": 54.4
                  },
                  "recall_pct": {
                    "E_foot": 6.666666666666667,
                    "E_hand": 90.0,
                    "T_foot": 16.0,
                    "T_hand": 70.0
                  }
                }
              },
              "pair_counts": {
                "all": 250,
                "raw_gap_far": 125,
                "raw_gap_near": 125,
                "residual_distance_far": 125,
                "residual_distance_near": 125
              }
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "accuracy_pct": 81.25,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 53.333333333333336,
                    "T_foot": 94.0,
                    "T_hand": 74.0
                  }
                },
                "P": {
                  "accuracy_pct": 87.5,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 73.33333333333333,
                    "T_foot": 90.0,
                    "T_hand": 88.0
                  }
                },
                "S0": {
                  "accuracy_pct": 88.75,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 83.33333333333333,
                    "T_foot": 86.0,
                    "T_hand": 88.0
                  }
                }
              },
              "pair_counts": {
                "all": 0,
                "raw_gap_far": 0,
                "raw_gap_near": 0,
                "residual_distance_far": 0,
                "residual_distance_near": 0
              }
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "accuracy_pct": 85.625,
                  "historical_E_rank_pct": {
                    "all": 93.22033898305085,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 86.66666666666667,
                    "residual_distance_far": 86.20689655172414,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 90.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 76.0,
                    "T_hand": 86.0
                  }
                },
                "P": {
                  "accuracy_pct": 85.625,
                  "historical_E_rank_pct": {
                    "all": 91.52542372881356,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 83.33333333333333,
                    "residual_distance_far": 89.65517241379311,
                    "residual_distance_near": 93.33333333333333
                  },
                  "recall_pct": {
                    "E_foot": 83.33333333333333,
                    "E_hand": 96.66666666666667,
                    "T_foot": 80.0,
                    "T_hand": 86.0
                  }
                },
                "S0": {
                  "accuracy_pct": 86.25,
                  "historical_E_rank_pct": {
                    "all": 89.83050847457628,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 80.0,
                    "residual_distance_far": 79.3103448275862,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 80.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 82.0,
                    "T_hand": 88.0
                  }
                }
              },
              "pair_counts": {
                "all": 59,
                "raw_gap_far": 29,
                "raw_gap_near": 30,
                "residual_distance_far": 29,
                "residual_distance_near": 30
              }
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "accuracy_pct": 58.125,
                  "historical_E_rank_pct": {
                    "all": 63.1578947368421,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 30.0,
                    "residual_distance_far": 55.55555555555556,
                    "residual_distance_near": 70.0
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 30.0,
                    "T_foot": 98.0,
                    "T_hand": 12.0
                  }
                },
                "P": {
                  "accuracy_pct": 61.875,
                  "historical_E_rank_pct": {
                    "all": 84.21052631578948,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 70.0,
                    "residual_distance_far": 88.88888888888889,
                    "residual_distance_near": 80.0
                  },
                  "recall_pct": {
                    "E_foot": 90.0,
                    "E_hand": 53.333333333333336,
                    "T_foot": 98.0,
                    "T_hand": 14.0
                  }
                },
                "S0": {
                  "accuracy_pct": 63.75,
                  "historical_E_rank_pct": {
                    "all": 63.1578947368421,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 30.0,
                    "residual_distance_far": 66.66666666666667,
                    "residual_distance_near": 60.0
                  },
                  "recall_pct": {
                    "E_foot": 90.0,
                    "E_hand": 53.333333333333336,
                    "T_foot": 96.0,
                    "T_hand": 22.0
                  }
                }
              },
              "pair_counts": {
                "all": 19,
                "raw_gap_far": 9,
                "raw_gap_near": 10,
                "residual_distance_far": 9,
                "residual_distance_near": 10
              }
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "accuracy_pct": 78.125,
                  "historical_E_rank_pct": {
                    "all": 75.28089887640449,
                    "raw_gap_far": 88.63636363636364,
                    "raw_gap_near": 62.22222222222222,
                    "residual_distance_far": 86.36363636363636,
                    "residual_distance_near": 64.44444444444444
                  },
                  "recall_pct": {
                    "E_foot": 73.33333333333333,
                    "E_hand": 96.66666666666667,
                    "T_foot": 70.0,
                    "T_hand": 78.0
                  }
                },
                "P": {
                  "accuracy_pct": 77.5,
                  "historical_E_rank_pct": {
                    "all": 79.7752808988764,
                    "raw_gap_far": 90.9090909090909,
                    "raw_gap_near": 68.88888888888889,
                    "residual_distance_far": 86.36363636363636,
                    "residual_distance_near": 73.33333333333333
                  },
                  "recall_pct": {
                    "E_foot": 70.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 76.0,
                    "T_hand": 72.0
                  }
                },
                "S0": {
                  "accuracy_pct": 77.5,
                  "historical_E_rank_pct": {
                    "all": 75.28089887640449,
                    "raw_gap_far": 88.63636363636364,
                    "raw_gap_near": 62.22222222222222,
                    "residual_distance_far": 86.36363636363636,
                    "residual_distance_near": 64.44444444444444
                  },
                  "recall_pct": {
                    "E_foot": 70.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 72.0,
                    "T_hand": 76.0
                  }
                }
              },
              "pair_counts": {
                "all": 89,
                "raw_gap_far": 44,
                "raw_gap_near": 45,
                "residual_distance_far": 44,
                "residual_distance_near": 45
              }
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "accuracy_pct": 85.0,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 86.66666666666667,
                    "T_foot": 98.0,
                    "T_hand": 62.0
                  }
                },
                "P": {
                  "accuracy_pct": 93.125,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 100.0,
                    "T_foot": 100.0,
                    "T_hand": 78.0
                  }
                },
                "S0": {
                  "accuracy_pct": 91.875,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 96.66666666666667,
                    "T_foot": 100.0,
                    "T_hand": 78.0
                  }
                }
              },
              "pair_counts": {
                "all": 10,
                "raw_gap_far": 5,
                "raw_gap_near": 5,
                "residual_distance_far": 5,
                "residual_distance_near": 5
              }
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "accuracy_pct": 59.375,
                  "historical_E_rank_pct": {
                    "all": 79.14691943127963,
                    "raw_gap_far": 82.85714285714286,
                    "raw_gap_near": 75.47169811320755,
                    "residual_distance_far": 78.0952380952381,
                    "residual_distance_near": 80.18867924528301
                  },
                  "recall_pct": {
                    "E_foot": 56.666666666666664,
                    "E_hand": 93.33333333333333,
                    "T_foot": 100.0,
                    "T_hand": 0.0
                  }
                },
                "P": {
                  "accuracy_pct": 54.375,
                  "historical_E_rank_pct": {
                    "all": 71.56398104265404,
                    "raw_gap_far": 80.0,
                    "raw_gap_near": 63.20754716981132,
                    "residual_distance_far": 68.57142857142857,
                    "residual_distance_near": 74.52830188679245
                  },
                  "recall_pct": {
                    "E_foot": 23.333333333333332,
                    "E_hand": 96.66666666666667,
                    "T_foot": 100.0,
                    "T_hand": 2.0
                  }
                },
                "S0": {
                  "accuracy_pct": 54.375,
                  "historical_E_rank_pct": {
                    "all": 70.61611374407583,
                    "raw_gap_far": 79.04761904761905,
                    "raw_gap_near": 62.264150943396224,
                    "residual_distance_far": 67.61904761904762,
                    "residual_distance_near": 73.58490566037736
                  },
                  "recall_pct": {
                    "E_foot": 26.666666666666668,
                    "E_hand": 96.66666666666667,
                    "T_foot": 100.0,
                    "T_hand": 0.0
                  }
                }
              },
              "pair_counts": {
                "all": 211,
                "raw_gap_far": 105,
                "raw_gap_near": 106,
                "residual_distance_far": 105,
                "residual_distance_near": 106
              }
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "accuracy_pct": 89.375,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 70.0,
                    "T_foot": 92.0,
                    "T_hand": 92.0
                  }
                },
                "P": {
                  "accuracy_pct": 85.0,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 53.333333333333336,
                    "T_foot": 92.0,
                    "T_hand": 88.0
                  }
                },
                "S0": {
                  "accuracy_pct": 86.875,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 53.333333333333336,
                    "T_foot": 94.0,
                    "T_hand": 92.0
                  }
                }
              },
              "pair_counts": {
                "all": 0,
                "raw_gap_far": 0,
                "raw_gap_near": 0,
                "residual_distance_far": 0,
                "residual_distance_near": 0
              }
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "accuracy_pct": 60.0,
                  "historical_E_rank_pct": {
                    "all": 53.03867403314917,
                    "raw_gap_far": 53.333333333333336,
                    "raw_gap_near": 52.747252747252745,
                    "residual_distance_far": 54.44444444444444,
                    "residual_distance_near": 51.64835164835165
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 90.0,
                    "T_foot": 42.0,
                    "T_hand": 96.0
                  }
                },
                "P": {
                  "accuracy_pct": 61.25,
                  "historical_E_rank_pct": {
                    "all": 59.668508287292816,
                    "raw_gap_far": 55.55555555555556,
                    "raw_gap_near": 63.73626373626374,
                    "residual_distance_far": 60.0,
                    "residual_distance_near": 59.34065934065934
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 40.0,
                    "T_hand": 98.0
                  }
                },
                "S0": {
                  "accuracy_pct": 61.25,
                  "historical_E_rank_pct": {
                    "all": 59.11602209944751,
                    "raw_gap_far": 54.44444444444444,
                    "raw_gap_near": 63.73626373626374,
                    "residual_distance_far": 60.0,
                    "residual_distance_near": 58.24175824175824
                  },
                  "recall_pct": {
                    "E_foot": 23.333333333333332,
                    "E_hand": 76.66666666666667,
                    "T_foot": 48.0,
                    "T_hand": 88.0
                  }
                }
              },
              "pair_counts": {
                "all": 181,
                "raw_gap_far": 90,
                "raw_gap_near": 91,
                "residual_distance_far": 90,
                "residual_distance_near": 91
              }
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "accuracy_pct": 48.75,
                  "historical_E_rank_pct": {
                    "all": 53.793103448275865,
                    "raw_gap_far": 49.6551724137931,
                    "raw_gap_near": 57.93103448275862,
                    "residual_distance_far": 48.96551724137931,
                    "residual_distance_near": 58.62068965517241
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 0.0,
                    "T_hand": 98.0
                  }
                },
                "P": {
                  "accuracy_pct": 49.375,
                  "historical_E_rank_pct": {
                    "all": 51.724137931034484,
                    "raw_gap_far": 49.6551724137931,
                    "raw_gap_near": 53.793103448275865,
                    "residual_distance_far": 49.6551724137931,
                    "residual_distance_near": 53.793103448275865
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 2.0,
                    "T_hand": 98.0
                  }
                },
                "S0": {
                  "accuracy_pct": 49.375,
                  "historical_E_rank_pct": {
                    "all": 49.6551724137931,
                    "raw_gap_far": 48.96551724137931,
                    "raw_gap_near": 50.3448275862069,
                    "residual_distance_far": 43.44827586206897,
                    "residual_distance_near": 55.86206896551724
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 0.0,
                    "T_hand": 100.0
                  }
                }
              },
              "pair_counts": {
                "all": 290,
                "raw_gap_far": 145,
                "raw_gap_near": 145,
                "residual_distance_far": 145,
                "residual_distance_near": 145
              }
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "accuracy_pct": 83.125,
                  "historical_E_rank_pct": {
                    "all": 82.75862068965517,
                    "raw_gap_far": 90.69767441860465,
                    "raw_gap_near": 75.0,
                    "residual_distance_far": 86.04651162790698,
                    "residual_distance_near": 79.54545454545455
                  },
                  "recall_pct": {
                    "E_foot": 86.66666666666667,
                    "E_hand": 96.66666666666667,
                    "T_foot": 76.0,
                    "T_hand": 80.0
                  }
                },
                "P": {
                  "accuracy_pct": 83.125,
                  "historical_E_rank_pct": {
                    "all": 87.35632183908046,
                    "raw_gap_far": 90.69767441860465,
                    "raw_gap_near": 84.0909090909091,
                    "residual_distance_far": 88.37209302325581,
                    "residual_distance_near": 86.36363636363636
                  },
                  "recall_pct": {
                    "E_foot": 80.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 74.0,
                    "T_hand": 86.0
                  }
                },
                "S0": {
                  "accuracy_pct": 82.5,
                  "historical_E_rank_pct": {
                    "all": 72.41379310344827,
                    "raw_gap_far": 86.04651162790698,
                    "raw_gap_near": 59.09090909090909,
                    "residual_distance_far": 74.4186046511628,
                    "residual_distance_near": 70.45454545454545
                  },
                  "recall_pct": {
                    "E_foot": 70.0,
                    "E_hand": 96.66666666666667,
                    "T_foot": 68.0,
                    "T_hand": 96.0
                  }
                }
              },
              "pair_counts": {
                "all": 87,
                "raw_gap_far": 43,
                "raw_gap_near": 44,
                "residual_distance_far": 43,
                "residual_distance_near": 44
              }
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "accuracy_pct": 75.625,
                  "historical_E_rank_pct": {
                    "all": 84.0,
                    "raw_gap_far": 92.0,
                    "raw_gap_near": 76.0,
                    "residual_distance_far": 84.0,
                    "residual_distance_near": 84.0
                  },
                  "recall_pct": {
                    "E_foot": 30.0,
                    "E_hand": 100.0,
                    "T_foot": 74.0,
                    "T_hand": 90.0
                  }
                },
                "P": {
                  "accuracy_pct": 75.625,
                  "historical_E_rank_pct": {
                    "all": 84.8,
                    "raw_gap_far": 92.0,
                    "raw_gap_near": 77.6,
                    "residual_distance_far": 82.4,
                    "residual_distance_near": 87.2
                  },
                  "recall_pct": {
                    "E_foot": 30.0,
                    "E_hand": 100.0,
                    "T_foot": 76.0,
                    "T_hand": 88.0
                  }
                },
                "S0": {
                  "accuracy_pct": 69.375,
                  "historical_E_rank_pct": {
                    "all": 78.4,
                    "raw_gap_far": 92.0,
                    "raw_gap_near": 64.8,
                    "residual_distance_far": 78.4,
                    "residual_distance_near": 78.4
                  },
                  "recall_pct": {
                    "E_foot": 16.666666666666668,
                    "E_hand": 100.0,
                    "T_foot": 60.0,
                    "T_hand": 92.0
                  }
                }
              },
              "pair_counts": {
                "all": 250,
                "raw_gap_far": 125,
                "raw_gap_near": 125,
                "residual_distance_far": 125,
                "residual_distance_near": 125
              }
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "accuracy_pct": 61.25,
                  "historical_E_rank_pct": {
                    "all": 78.57142857142857,
                    "raw_gap_far": 85.71428571428571,
                    "raw_gap_near": 71.42857142857143,
                    "residual_distance_far": 85.71428571428571,
                    "residual_distance_near": 71.42857142857143
                  },
                  "recall_pct": {
                    "E_foot": 70.0,
                    "E_hand": 50.0,
                    "T_foot": 82.0,
                    "T_hand": 42.0
                  }
                },
                "P": {
                  "accuracy_pct": 59.375,
                  "historical_E_rank_pct": {
                    "all": 71.42857142857143,
                    "raw_gap_far": 85.71428571428571,
                    "raw_gap_near": 57.142857142857146,
                    "residual_distance_far": 71.42857142857143,
                    "residual_distance_near": 71.42857142857143
                  },
                  "recall_pct": {
                    "E_foot": 76.66666666666667,
                    "E_hand": 36.666666666666664,
                    "T_foot": 78.0,
                    "T_hand": 44.0
                  }
                },
                "S0": {
                  "accuracy_pct": 58.75,
                  "historical_E_rank_pct": {
                    "all": 78.57142857142857,
                    "raw_gap_far": 85.71428571428571,
                    "raw_gap_near": 71.42857142857143,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 57.142857142857146
                  },
                  "recall_pct": {
                    "E_foot": 86.66666666666667,
                    "E_hand": 26.666666666666668,
                    "T_foot": 92.0,
                    "T_hand": 28.0
                  }
                }
              },
              "pair_counts": {
                "all": 14,
                "raw_gap_far": 7,
                "raw_gap_near": 7,
                "residual_distance_far": 7,
                "residual_distance_near": 7
              }
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "accuracy_pct": 57.5,
                  "historical_E_rank_pct": {
                    "all": 56.0,
                    "raw_gap_far": 50.0,
                    "raw_gap_near": 61.53846153846154,
                    "residual_distance_far": 58.333333333333336,
                    "residual_distance_near": 53.84615384615385
                  },
                  "recall_pct": {
                    "E_foot": 83.33333333333333,
                    "E_hand": 33.333333333333336,
                    "T_foot": 64.0,
                    "T_hand": 50.0
                  }
                },
                "P": {
                  "accuracy_pct": 57.5,
                  "historical_E_rank_pct": {
                    "all": 56.0,
                    "raw_gap_far": 50.0,
                    "raw_gap_near": 61.53846153846154,
                    "residual_distance_far": 66.66666666666667,
                    "residual_distance_near": 46.15384615384615
                  },
                  "recall_pct": {
                    "E_foot": 76.66666666666667,
                    "E_hand": 40.0,
                    "T_foot": 58.0,
                    "T_hand": 56.0
                  }
                },
                "S0": {
                  "accuracy_pct": 58.75,
                  "historical_E_rank_pct": {
                    "all": 52.0,
                    "raw_gap_far": 50.0,
                    "raw_gap_near": 53.84615384615385,
                    "residual_distance_far": 58.333333333333336,
                    "residual_distance_near": 46.15384615384615
                  },
                  "recall_pct": {
                    "E_foot": 76.66666666666667,
                    "E_hand": 33.333333333333336,
                    "T_foot": 66.0,
                    "T_hand": 56.0
                  }
                }
              },
              "pair_counts": {
                "all": 25,
                "raw_gap_far": 12,
                "raw_gap_near": 13,
                "residual_distance_far": 12,
                "residual_distance_near": 13
              }
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "accuracy_pct": 46.25,
                  "historical_E_rank_pct": {
                    "all": 46.206896551724135,
                    "raw_gap_far": 46.206896551724135,
                    "raw_gap_near": 46.206896551724135,
                    "residual_distance_far": 48.275862068965516,
                    "residual_distance_near": 44.13793103448276
                  },
                  "recall_pct": {
                    "E_foot": 6.666666666666667,
                    "E_hand": 90.0,
                    "T_foot": 8.0,
                    "T_hand": 82.0
                  }
                },
                "P": {
                  "accuracy_pct": 47.5,
                  "historical_E_rank_pct": {
                    "all": 42.41379310344828,
                    "raw_gap_far": 51.03448275862069,
                    "raw_gap_near": 33.793103448275865,
                    "residual_distance_far": 48.96551724137931,
                    "residual_distance_near": 35.86206896551724
                  },
                  "recall_pct": {
                    "E_foot": 6.666666666666667,
                    "E_hand": 96.66666666666667,
                    "T_foot": 6.0,
                    "T_hand": 84.0
                  }
                },
                "S0": {
                  "accuracy_pct": 46.25,
                  "historical_E_rank_pct": {
                    "all": 52.06896551724138,
                    "raw_gap_far": 53.10344827586207,
                    "raw_gap_near": 51.03448275862069,
                    "residual_distance_far": 55.172413793103445,
                    "residual_distance_near": 48.96551724137931
                  },
                  "recall_pct": {
                    "E_foot": 3.3333333333333335,
                    "E_hand": 100.0,
                    "T_foot": 6.0,
                    "T_hand": 80.0
                  }
                }
              },
              "pair_counts": {
                "all": 290,
                "raw_gap_far": 145,
                "raw_gap_near": 145,
                "residual_distance_far": 145,
                "residual_distance_near": 145
              }
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "accuracy_pct": 81.875,
                  "historical_E_rank_pct": {
                    "all": 71.42857142857143,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 50.0,
                    "residual_distance_far": 66.66666666666667,
                    "residual_distance_near": 75.0
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 63.333333333333336,
                    "T_foot": 94.0,
                    "T_hand": 72.0
                  }
                },
                "P": {
                  "accuracy_pct": 86.25,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 73.33333333333333,
                    "T_foot": 94.0,
                    "T_hand": 78.0
                  }
                },
                "S0": {
                  "accuracy_pct": 83.125,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 73.33333333333333,
                    "T_foot": 94.0,
                    "T_hand": 70.0
                  }
                }
              },
              "pair_counts": {
                "all": 7,
                "raw_gap_far": 3,
                "raw_gap_near": 4,
                "residual_distance_far": 3,
                "residual_distance_near": 4
              }
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "accuracy_pct": 81.25,
                  "historical_E_rank_pct": {
                    "all": 88.88888888888889,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 80.0,
                    "residual_distance_far": 75.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 63.333333333333336,
                    "T_foot": 100.0,
                    "T_hand": 62.0
                  }
                },
                "P": {
                  "accuracy_pct": 87.5,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 86.66666666666667,
                    "T_foot": 92.0,
                    "T_hand": 78.0
                  }
                },
                "S0": {
                  "accuracy_pct": 90.625,
                  "historical_E_rank_pct": {
                    "all": 100.0,
                    "raw_gap_far": 100.0,
                    "raw_gap_near": 100.0,
                    "residual_distance_far": 100.0,
                    "residual_distance_near": 100.0
                  },
                  "recall_pct": {
                    "E_foot": 96.66666666666667,
                    "E_hand": 96.66666666666667,
                    "T_foot": 88.0,
                    "T_hand": 86.0
                  }
                }
              },
              "pair_counts": {
                "all": 9,
                "raw_gap_far": 4,
                "raw_gap_near": 5,
                "residual_distance_far": 4,
                "residual_distance_near": 5
              }
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "accuracy_pct": 68.75,
                  "historical_E_rank_pct": {
                    "all": 62.7906976744186,
                    "raw_gap_far": 71.42857142857143,
                    "raw_gap_near": 54.54545454545455,
                    "residual_distance_far": 61.904761904761905,
                    "residual_distance_near": 63.63636363636363
                  },
                  "recall_pct": {
                    "E_foot": 76.66666666666667,
                    "E_hand": 73.33333333333333,
                    "T_foot": 96.0,
                    "T_hand": 34.0
                  }
                },
                "P": {
                  "accuracy_pct": 67.5,
                  "historical_E_rank_pct": {
                    "all": 67.44186046511628,
                    "raw_gap_far": 76.19047619047619,
                    "raw_gap_near": 59.09090909090909,
                    "residual_distance_far": 71.42857142857143,
                    "residual_distance_near": 63.63636363636363
                  },
                  "recall_pct": {
                    "E_foot": 86.66666666666667,
                    "E_hand": 63.333333333333336,
                    "T_foot": 94.0,
                    "T_hand": 32.0
                  }
                },
                "S0": {
                  "accuracy_pct": 65.0,
                  "historical_E_rank_pct": {
                    "all": 65.11627906976744,
                    "raw_gap_far": 76.19047619047619,
                    "raw_gap_near": 54.54545454545455,
                    "residual_distance_far": 66.66666666666667,
                    "residual_distance_near": 63.63636363636363
                  },
                  "recall_pct": {
                    "E_foot": 80.0,
                    "E_hand": 63.333333333333336,
                    "T_foot": 96.0,
                    "T_hand": 26.0
                  }
                }
              },
              "pair_counts": {
                "all": 43,
                "raw_gap_far": 21,
                "raw_gap_near": 22,
                "residual_distance_far": 21,
                "residual_distance_near": 22
              }
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "accuracy_pct": 75.625,
                  "historical_E_rank_pct": {
                    "all": 68.91891891891892,
                    "raw_gap_far": 89.1891891891892,
                    "raw_gap_near": 48.648648648648646,
                    "residual_distance_far": 72.97297297297297,
                    "residual_distance_near": 64.86486486486487
                  },
                  "recall_pct": {
                    "E_foot": 73.33333333333333,
                    "E_hand": 93.33333333333333,
                    "T_foot": 80.0,
                    "T_hand": 62.0
                  }
                },
                "P": {
                  "accuracy_pct": 73.125,
                  "historical_E_rank_pct": {
                    "all": 64.86486486486487,
                    "raw_gap_far": 89.1891891891892,
                    "raw_gap_near": 40.54054054054054,
                    "residual_distance_far": 67.56756756756756,
                    "residual_distance_near": 62.16216216216216
                  },
                  "recall_pct": {
                    "E_foot": 70.0,
                    "E_hand": 93.33333333333333,
                    "T_foot": 76.0,
                    "T_hand": 60.0
                  }
                },
                "S0": {
                  "accuracy_pct": 76.875,
                  "historical_E_rank_pct": {
                    "all": 78.37837837837837,
                    "raw_gap_far": 91.89189189189189,
                    "raw_gap_near": 64.86486486486487,
                    "residual_distance_far": 78.37837837837837,
                    "residual_distance_near": 78.37837837837837
                  },
                  "recall_pct": {
                    "E_foot": 73.33333333333333,
                    "E_hand": 93.33333333333333,
                    "T_foot": 76.0,
                    "T_hand": 70.0
                  }
                }
              },
              "pair_counts": {
                "all": 74,
                "raw_gap_far": 37,
                "raw_gap_near": 37,
                "residual_distance_far": 37,
                "residual_distance_near": 37
              }
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "accuracy_pct": 91.25,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 100.0,
                    "T_foot": 94.0,
                    "T_hand": 78.0
                  }
                },
                "P": {
                  "accuracy_pct": 88.75,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 83.33333333333333,
                    "T_foot": 100.0,
                    "T_hand": 74.0
                  }
                },
                "S0": {
                  "accuracy_pct": 89.375,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 90.0,
                    "T_foot": 94.0,
                    "T_hand": 78.0
                  }
                }
              },
              "pair_counts": {
                "all": 0,
                "raw_gap_far": 0,
                "raw_gap_near": 0,
                "residual_distance_far": 0,
                "residual_distance_near": 0
              }
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "accuracy_pct": 58.75,
                  "historical_E_rank_pct": {
                    "all": 61.607142857142854,
                    "raw_gap_far": 78.57142857142857,
                    "raw_gap_near": 44.642857142857146,
                    "residual_distance_far": 64.28571428571429,
                    "residual_distance_near": 58.92857142857143
                  },
                  "recall_pct": {
                    "E_foot": 43.333333333333336,
                    "E_hand": 96.66666666666667,
                    "T_foot": 100.0,
                    "T_hand": 4.0
                  }
                },
                "P": {
                  "accuracy_pct": 52.5,
                  "historical_E_rank_pct": {
                    "all": 58.92857142857143,
                    "raw_gap_far": 76.78571428571429,
                    "raw_gap_near": 41.07142857142857,
                    "residual_distance_far": 60.714285714285715,
                    "residual_distance_near": 57.142857142857146
                  },
                  "recall_pct": {
                    "E_foot": 16.666666666666668,
                    "E_hand": 96.66666666666667,
                    "T_foot": 100.0,
                    "T_hand": 0.0
                  }
                },
                "S0": {
                  "accuracy_pct": 57.5,
                  "historical_E_rank_pct": {
                    "all": 60.714285714285715,
                    "raw_gap_far": 73.21428571428571,
                    "raw_gap_near": 48.214285714285715,
                    "residual_distance_far": 58.92857142857143,
                    "residual_distance_near": 62.5
                  },
                  "recall_pct": {
                    "E_foot": 53.333333333333336,
                    "E_hand": 83.33333333333333,
                    "T_foot": 100.0,
                    "T_hand": 2.0
                  }
                }
              },
              "pair_counts": {
                "all": 112,
                "raw_gap_far": 56,
                "raw_gap_near": 56,
                "residual_distance_far": 56,
                "residual_distance_near": 56
              }
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "accuracy_pct": 90.625,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 76.66666666666667,
                    "T_foot": 90.0,
                    "T_hand": 94.0
                  }
                },
                "P": {
                  "accuracy_pct": 92.5,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 83.33333333333333,
                    "T_foot": 90.0,
                    "T_hand": 96.0
                  }
                },
                "S0": {
                  "accuracy_pct": 74.375,
                  "historical_E_rank_pct": {
                    "all": null,
                    "raw_gap_far": null,
                    "raw_gap_near": null,
                    "residual_distance_far": null,
                    "residual_distance_near": null
                  },
                  "recall_pct": {
                    "E_foot": 100.0,
                    "E_hand": 20.0,
                    "T_foot": 94.0,
                    "T_hand": 72.0
                  }
                }
              },
              "pair_counts": {
                "all": 0,
                "raw_gap_far": 0,
                "raw_gap_near": 0,
                "residual_distance_far": 0,
                "residual_distance_near": 0
              }
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "accuracy_pct": 64.375,
                  "historical_E_rank_pct": {
                    "all": 51.0,
                    "raw_gap_far": 51.333333333333336,
                    "raw_gap_near": 50.666666666666664,
                    "residual_distance_far": 42.0,
                    "residual_distance_near": 60.0
                  },
                  "recall_pct": {
                    "E_foot": 60.0,
                    "E_hand": 43.333333333333336,
                    "T_foot": 52.0,
                    "T_hand": 92.0
                  }
                },
                "P": {
                  "accuracy_pct": 60.625,
                  "historical_E_rank_pct": {
                    "all": 54.666666666666664,
                    "raw_gap_far": 52.0,
                    "raw_gap_near": 57.333333333333336,
                    "residual_distance_far": 62.666666666666664,
                    "residual_distance_near": 46.666666666666664
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 100.0,
                    "T_foot": 40.0,
                    "T_hand": 94.0
                  }
                },
                "S0": {
                  "accuracy_pct": 61.25,
                  "historical_E_rank_pct": {
                    "all": 48.666666666666664,
                    "raw_gap_far": 51.333333333333336,
                    "raw_gap_near": 46.0,
                    "residual_distance_far": 59.333333333333336,
                    "residual_distance_near": 38.0
                  },
                  "recall_pct": {
                    "E_foot": 0.0,
                    "E_hand": 100.0,
                    "T_foot": 38.0,
                    "T_hand": 98.0
                  }
                }
              },
              "pair_counts": {
                "all": 300,
                "raw_gap_far": 150,
                "raw_gap_near": 150,
                "residual_distance_far": 150,
                "residual_distance_near": 150
              }
            }
          },
          "gates": {
            "P_C_E_rank_both_seed_people": false,
            "P_C_E_rank_each_seed": false,
            "P_C_accuracy": false,
            "P_C_each_seed_positive": false,
            "P_S0_E_foot_recall": false,
            "P_S0_E_hand_recall_protection": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": true
          },
          "historical_pair_people_by_seed": {
            "0": [
              0,
              1,
              3,
              4,
              5,
              6,
              7,
              9,
              10,
              11,
              12,
              13
            ],
            "4": [
              0,
              1,
              2,
              3,
              4,
              5,
              7,
              9,
              10,
              11,
              12,
              13
            ]
          },
          "historical_roster_sha256": "b065e08558abbd6e77e8a9b0add0929339469f92028091f5ce5d557bf78ec7f6",
          "intake_proof": {
            "analysis_receipt_sha256": "c7370cec031a5c326cd1c050ba5a0cba228e8f0819493cf91a5aba3278dd4918",
            "artifact_manifest_sha256": "293439433cdcfd087272c1955b17de9ee9a39d9bc794d77be69b014b52dd3419",
            "contract_sha256": "2151463d6f5b5aad330f73eeb02702c813880815bd7e35935b5dc1ff55fdc690",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
            "transaction_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-tx",
            "transfer_bytes": 2556904,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [],
          "people_harmed_at_least_5pp": [],
          "round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
          "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
          "transaction_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-tx"
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
      "closing_run": {
        "analysis_receipt_sha256": "c7370cec031a5c326cd1c050ba5a0cba228e8f0819493cf91a5aba3278dd4918",
        "artifact_manifest_sha256": "293439433cdcfd087272c1955b17de9ee9a39d9bc794d77be69b014b52dd3419",
        "contract_sha256": "2151463d6f5b5aad330f73eeb02702c813880815bd7e35935b5dc1ff55fdc690",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-tx",
        "transfer_bytes": 2556904,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized temporal slot risk on 002 S0/P/C Lab10, 14 LOSO folds, seeds 0/4, 24h excluding pure resource wait; future qualified upload and launch authorized"
    },
    {
      "campaign_id": "mvcnet-temporal-slot-risk-002-20261206",
      "closed_at": "2026-12-06T09:18:51.985456+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-temporal-slot-risk-002-development-v1",
        "run_action": "STOP",
        "temporal_slot_risk_analysis": {
          "P_C_historical_subgroup_gain_pp": {
            "rest": {
              "by_seed": {
                "0": -0.07942930635435382,
                "4": 0.6840433420364763
              },
              "mean": 0.30230701784106123
            },
            "vulnerable": {
              "by_seed": {
                "0": -2.0196260710349363,
                "4": -1.9323691670758973
              },
              "mean": -1.9759976190554167
            }
          },
          "P_C_vulnerable_minus_rest_gain_pp": {
            "by_seed": {
              "0": -1.9401967646805824,
              "4": -2.6164125091123736
            },
            "mean": -2.278304636896478
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.0,
            "1": 0.0,
            "10": -1.5625,
            "11": 0.9375,
            "12": -0.3125,
            "13": 1.25,
            "2": -10.3125,
            "3": -0.3125,
            "4": 0.3125,
            "5": 0.0,
            "6": -0.9375,
            "7": 0.625,
            "8": 7.8125,
            "9": 1.5625
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": -0.23809523809523808,
                "4": -1.1904761904761905
              },
              "mean": -0.7142857142857143
            },
            "E_hand": {
              "by_seed": {
                "0": -0.9523809523809523,
                "4": 2.142857142857143
              },
              "mean": 0.5952380952380952
            },
            "T_foot": {
              "by_seed": {
                "0": -1.0,
                "4": 0.5714285714285714
              },
              "mean": -0.21428571428571427
            },
            "T_hand": {
              "by_seed": {
                "0": -1.4285714285714286,
                "4": 1.5714285714285714
              },
              "mean": 0.07142857142857142
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": -0.44642857142857145,
                "4": -0.17857142857142858
              },
              "mean": -0.3125
            },
            "S0": {
              "by_seed": {
                "0": -0.9821428571428571,
                "4": 0.8482142857142857
              },
              "mean": -0.06696428571428571
            }
          },
          "arm_accuracy_pct": {
            "C": 69.73214285714286,
            "P": 69.41964285714286,
            "S0": 69.48660714285714
          },
          "check_count": 84,
          "contract_sha256": "28371f3a424ba38e29bb5927c88aaa2ba2007d354442be0ac63ad8e3a1bb352f",
          "fit_count": 84,
          "fit_seal_sha256": "b9cafdfe9e7f5a99831bcddf2e869d5fbbcdd1e732d08c31b004ce1586f79a9c",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "rest": 49.681528662420384,
                  "vulnerable": 33.333333333333336
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "rest": 49.681528662420384,
                  "vulnerable": 33.333333333333336
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75,
                  "rest": 49.681528662420384,
                  "vulnerable": 0.0
                }
              },
              "n_vulnerable": 3
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "E_foot": 80.0,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 85.0,
                  "rest": 86.25954198473282,
                  "vulnerable": 79.3103448275862
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 100.0,
                  "T_foot": 66.0,
                  "T_hand": 92.0,
                  "clean": 81.25,
                  "rest": 85.49618320610686,
                  "vulnerable": 62.06896551724138
                },
                "S0": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875,
                  "rest": 85.49618320610686,
                  "vulnerable": 65.51724137931035
                }
              },
              "n_vulnerable": 29
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 90.0,
                  "clean": 73.125,
                  "rest": 74.80916030534351,
                  "vulnerable": 65.51724137931035
                },
                "P": {
                  "E_foot": 10.0,
                  "E_hand": 100.0,
                  "T_foot": 56.0,
                  "T_hand": 94.0,
                  "clean": 67.5,
                  "rest": 74.80916030534351,
                  "vulnerable": 34.48275862068966
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375,
                  "rest": 74.80916030534351,
                  "vulnerable": 72.41379310344827
                }
              },
              "n_vulnerable": 29
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 70.0,
                  "T_foot": 66.0,
                  "T_hand": 60.0,
                  "clean": 64.375,
                  "rest": 72.72727272727273,
                  "vulnerable": 54.166666666666664
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 60.0,
                  "T_foot": 78.0,
                  "T_hand": 46.0,
                  "clean": 63.125,
                  "rest": 75.0,
                  "vulnerable": 48.611111111111114
                },
                "S0": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 46.0,
                  "clean": 65.0,
                  "rest": 76.13636363636364,
                  "vulnerable": 51.388888888888886
                }
              },
              "n_vulnerable": 72
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 43.333333333333336,
                  "T_foot": 56.0,
                  "T_hand": 50.0,
                  "clean": 55.625,
                  "rest": 62.92134831460674,
                  "vulnerable": 46.478873239436616
                },
                "P": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 68.0,
                  "T_hand": 46.0,
                  "clean": 56.875,
                  "rest": 61.79775280898876,
                  "vulnerable": 50.70422535211268
                },
                "S0": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875,
                  "rest": 61.79775280898876,
                  "vulnerable": 50.70422535211268
                }
              },
              "n_vulnerable": 71
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 93.33333333333333,
                  "T_foot": 14.0,
                  "T_hand": 76.0,
                  "clean": 46.875,
                  "rest": 48.214285714285715,
                  "vulnerable": 43.75
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 93.33333333333333,
                  "T_foot": 8.0,
                  "T_hand": 86.0,
                  "clean": 47.5,
                  "rest": 48.214285714285715,
                  "vulnerable": 45.833333333333336
                },
                "S0": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 90.0,
                  "T_foot": 16.0,
                  "T_hand": 70.0,
                  "clean": 45.0,
                  "rest": 47.32142857142857,
                  "vulnerable": 39.583333333333336
                }
              },
              "n_vulnerable": 48
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 56.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 81.25,
                  "rest": 89.83050847457628,
                  "vulnerable": 57.142857142857146
                },
                "P": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 68.0,
                  "clean": 78.75,
                  "rest": 88.98305084745763,
                  "vulnerable": 50.0
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 86.0,
                  "T_hand": 88.0,
                  "clean": 88.75,
                  "rest": 95.76271186440678,
                  "vulnerable": 69.04761904761905
                }
              },
              "n_vulnerable": 42
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 90.0,
                  "clean": 83.125,
                  "rest": 94.78260869565217,
                  "vulnerable": 53.333333333333336
                },
                "P": {
                  "E_foot": 93.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 88.0,
                  "T_hand": 84.0,
                  "clean": 88.75,
                  "rest": 94.78260869565217,
                  "vulnerable": 73.33333333333333
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 88.0,
                  "clean": 86.25,
                  "rest": 93.91304347826087,
                  "vulnerable": 66.66666666666667
                }
              },
              "n_vulnerable": 45
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 50.0,
                  "T_foot": 96.0,
                  "T_hand": 24.0,
                  "clean": 63.75,
                  "rest": 72.72727272727273,
                  "vulnerable": 49.18032786885246
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 24.0,
                  "clean": 63.125,
                  "rest": 72.72727272727273,
                  "vulnerable": 47.540983606557376
                },
                "S0": {
                  "E_foot": 90.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.75,
                  "rest": 72.72727272727273,
                  "vulnerable": 49.18032786885246
                }
              },
              "n_vulnerable": 61
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 84.0,
                  "T_hand": 62.0,
                  "clean": 76.25,
                  "rest": 80.95238095238095,
                  "vulnerable": 58.8235294117647
                },
                "P": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 90.0,
                  "T_foot": 78.0,
                  "T_hand": 64.0,
                  "clean": 75.625,
                  "rest": 80.15873015873017,
                  "vulnerable": 58.8235294117647
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 76.0,
                  "clean": 77.5,
                  "rest": 83.33333333333333,
                  "vulnerable": 55.88235294117647
                }
              },
              "n_vulnerable": 34
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 100.0,
                  "T_foot": 92.0,
                  "T_hand": 78.0,
                  "clean": 90.0,
                  "rest": 95.1219512195122,
                  "vulnerable": 72.97297297297297
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 72.0,
                  "clean": 90.0,
                  "rest": 95.1219512195122,
                  "vulnerable": 72.97297297297297
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 91.875,
                  "rest": 95.1219512195122,
                  "vulnerable": 81.08108108108108
                }
              },
              "n_vulnerable": 37
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "E_foot": 13.333333333333334,
                  "E_hand": 100.0,
                  "T_foot": 100.0,
                  "T_hand": 4.0,
                  "clean": 53.75,
                  "rest": 57.57575757575758,
                  "vulnerable": 35.714285714285715
                },
                "P": {
                  "E_foot": 33.333333333333336,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 55.625,
                  "rest": 56.81818181818182,
                  "vulnerable": 50.0
                },
                "S0": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375,
                  "rest": 56.81818181818182,
                  "vulnerable": 42.857142857142854
                }
              },
              "n_vulnerable": 28
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 76.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 92.0,
                  "clean": 90.625,
                  "rest": 92.98245614035088,
                  "vulnerable": 84.78260869565217
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 76.66666666666667,
                  "T_foot": 90.0,
                  "T_hand": 92.0,
                  "clean": 90.0,
                  "rest": 92.98245614035088,
                  "vulnerable": 82.6086956521739
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875,
                  "rest": 92.10526315789474,
                  "vulnerable": 73.91304347826087
                }
              },
              "n_vulnerable": 46
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 44.0,
                  "T_hand": 94.0,
                  "clean": 61.875,
                  "rest": 68.46846846846847,
                  "vulnerable": 46.93877551020408
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 42.0,
                  "T_hand": 94.0,
                  "clean": 61.25,
                  "rest": 69.36936936936937,
                  "vulnerable": 42.857142857142854
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 48.0,
                  "T_hand": 88.0,
                  "clean": 61.25,
                  "rest": 68.46846846846847,
                  "vulnerable": 44.89795918367347
                }
              },
              "n_vulnerable": 49
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 96.0,
                  "clean": 48.75,
                  "rest": 49.35897435897436,
                  "vulnerable": 25.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 96.0,
                  "clean": 48.75,
                  "rest": 49.35897435897436,
                  "vulnerable": 25.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "rest": 49.35897435897436,
                  "vulnerable": 50.0
                }
              },
              "n_vulnerable": 4
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 90.0,
                  "T_foot": 72.0,
                  "T_hand": 88.0,
                  "clean": 81.25,
                  "rest": 83.33333333333333,
                  "vulnerable": 73.52941176470588
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 72.0,
                  "T_hand": 94.0,
                  "clean": 83.125,
                  "rest": 84.12698412698413,
                  "vulnerable": 79.41176470588235
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 82.5,
                  "rest": 84.92063492063492,
                  "vulnerable": 73.52941176470588
                }
              },
              "n_vulnerable": 34
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_foot": 36.666666666666664,
                  "E_hand": 100.0,
                  "T_foot": 80.0,
                  "T_hand": 90.0,
                  "clean": 78.75,
                  "rest": 77.09923664122137,
                  "vulnerable": 86.20689655172414
                },
                "P": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 66.0,
                  "T_hand": 94.0,
                  "clean": 73.125,
                  "rest": 74.04580152671755,
                  "vulnerable": 68.96551724137932
                },
                "S0": {
                  "E_foot": 16.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 92.0,
                  "clean": 69.375,
                  "rest": 73.2824427480916,
                  "vulnerable": 51.724137931034484
                }
              },
              "n_vulnerable": 29
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "E_foot": 70.0,
                  "E_hand": 46.666666666666664,
                  "T_foot": 80.0,
                  "T_hand": 48.0,
                  "clean": 61.875,
                  "rest": 59.61538461538461,
                  "vulnerable": 66.07142857142857
                },
                "P": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 63.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 60.0,
                  "clean": 62.5,
                  "rest": 61.53846153846154,
                  "vulnerable": 64.28571428571429
                },
                "S0": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 92.0,
                  "T_hand": 28.0,
                  "clean": 58.75,
                  "rest": 63.46153846153846,
                  "vulnerable": 50.0
                }
              },
              "n_vulnerable": 56
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 23.333333333333332,
                  "T_foot": 80.0,
                  "T_hand": 36.0,
                  "clean": 57.5,
                  "rest": 62.244897959183675,
                  "vulnerable": 50.0
                },
                "P": {
                  "E_foot": 90.0,
                  "E_hand": 23.333333333333332,
                  "T_foot": 76.0,
                  "T_hand": 42.0,
                  "clean": 58.125,
                  "rest": 62.244897959183675,
                  "vulnerable": 51.61290322580645
                },
                "S0": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 66.0,
                  "T_hand": 56.0,
                  "clean": 58.75,
                  "rest": 58.16326530612245,
                  "vulnerable": 59.67741935483871
                }
              },
              "n_vulnerable": 62
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "E_foot": 10.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 8.0,
                  "T_hand": 78.0,
                  "clean": 46.25,
                  "rest": 46.96969696969697,
                  "vulnerable": 42.857142857142854
                },
                "P": {
                  "E_foot": 10.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 10.0,
                  "T_hand": 74.0,
                  "clean": 46.25,
                  "rest": 46.96969696969697,
                  "vulnerable": 42.857142857142854
                },
                "S0": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 80.0,
                  "clean": 46.25,
                  "rest": 47.72727272727273,
                  "vulnerable": 39.285714285714285
                }
              },
              "n_vulnerable": 28
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 66.66666666666667,
                  "T_foot": 96.0,
                  "T_hand": 76.0,
                  "clean": 85.0,
                  "rest": 94.31818181818181,
                  "vulnerable": 73.61111111111111
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 36.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 56.0,
                  "clean": 72.5,
                  "rest": 92.04545454545455,
                  "vulnerable": 48.611111111111114
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 94.0,
                  "T_hand": 70.0,
                  "clean": 83.125,
                  "rest": 93.18181818181819,
                  "vulnerable": 70.83333333333333
                }
              },
              "n_vulnerable": 72
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 73.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 76.0,
                  "clean": 87.5,
                  "rest": 94.0677966101695,
                  "vulnerable": 69.04761904761905
                },
                "P": {
                  "E_foot": 80.0,
                  "E_hand": 100.0,
                  "T_foot": 86.0,
                  "T_hand": 86.0,
                  "clean": 87.5,
                  "rest": 96.61016949152543,
                  "vulnerable": 61.904761904761905
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 86.0,
                  "clean": 90.625,
                  "rest": 96.61016949152543,
                  "vulnerable": 73.80952380952381
                }
              },
              "n_vulnerable": 42
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 94.0,
                  "T_hand": 38.0,
                  "clean": 68.125,
                  "rest": 74.07407407407408,
                  "vulnerable": 55.76923076923077
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 34.0,
                  "clean": 66.25,
                  "rest": 72.22222222222223,
                  "vulnerable": 53.84615384615385
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.0,
                  "rest": 72.22222222222223,
                  "vulnerable": 50.0
                }
              },
              "n_vulnerable": 52
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 84.0,
                  "T_hand": 54.0,
                  "clean": 73.75,
                  "rest": 80.99173553719008,
                  "vulnerable": 51.282051282051285
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 80.0,
                  "clean": 78.75,
                  "rest": 85.12396694214875,
                  "vulnerable": 58.97435897435897
                },
                "S0": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 76.875,
                  "rest": 84.29752066115702,
                  "vulnerable": 53.84615384615385
                }
              },
              "n_vulnerable": 39
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 70.0,
                  "clean": 87.5,
                  "rest": 90.8256880733945,
                  "vulnerable": 80.3921568627451
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 96.0,
                  "T_hand": 74.0,
                  "clean": 89.375,
                  "rest": 94.4954128440367,
                  "vulnerable": 78.43137254901961
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 94.0,
                  "T_hand": 78.0,
                  "clean": 89.375,
                  "rest": 93.57798165137615,
                  "vulnerable": 80.3921568627451
                }
              },
              "n_vulnerable": 51
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "E_foot": 13.333333333333334,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 4.0,
                  "clean": 52.5,
                  "rest": 56.75675675675676,
                  "vulnerable": 42.857142857142854
                },
                "P": {
                  "E_foot": 50.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5,
                  "rest": 58.55855855855856,
                  "vulnerable": 55.10204081632653
                },
                "S0": {
                  "E_foot": 53.333333333333336,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5,
                  "rest": 58.55855855855856,
                  "vulnerable": 55.10204081632653
                }
              },
              "n_vulnerable": 49
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 43.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 86.0,
                  "clean": 83.125,
                  "rest": 84.48275862068965,
                  "vulnerable": 79.54545454545455
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875,
                  "rest": 87.06896551724138,
                  "vulnerable": 86.36363636363636
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 20.0,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 74.375,
                  "rest": 80.17241379310344,
                  "vulnerable": 59.09090909090909
                }
              },
              "n_vulnerable": 44
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 58.0,
                  "T_hand": 92.0,
                  "clean": 65.625,
                  "rest": 65.27777777777777,
                  "vulnerable": 68.75
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 54.0,
                  "T_hand": 92.0,
                  "clean": 64.375,
                  "rest": 64.58333333333333,
                  "vulnerable": 62.5
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25,
                  "rest": 61.111111111111114,
                  "vulnerable": 62.5
                }
              },
              "n_vulnerable": 16
            }
          },
          "gates": {
            "P_C_accuracy": false,
            "P_C_each_seed_positive": false,
            "P_C_historical_vulnerable_each_seed": false,
            "P_C_vulnerable_exceeds_rest_each_seed": false,
            "P_S0_E_foot_recall": false,
            "P_S0_E_hand_recall_protection": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": false
          },
          "historical_roster_sha256": "a47208259d93280be5adce1836bcc560df847d3c11e32c97693efac0d8695689",
          "intake_proof": {
            "analysis_receipt_sha256": "c42985575d6724a6673ee9696324380cd05366f3cfa3ab0d4ffdd15f8564091a",
            "artifact_manifest_sha256": "2b52f48ca2198e76c239567f99bbe8e4d418900cbc3325d2af86757d543058cb",
            "contract_sha256": "28371f3a424ba38e29bb5927c88aaa2ba2007d354442be0ac63ad8e3a1bb352f",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
            "transaction_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-tx",
            "transfer_bytes": 2508791,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [
            2
          ],
          "people_harmed_at_least_5pp": [
            2
          ],
          "round_id": "mvcnet-temporal-slot-risk-002-development-v1",
          "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
          "transaction_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-tx"
        }
      },
      "closing_round": "mvcnet-temporal-slot-risk-002-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "c42985575d6724a6673ee9696324380cd05366f3cfa3ab0d4ffdd15f8564091a",
        "artifact_manifest_sha256": "2b52f48ca2198e76c239567f99bbe8e4d418900cbc3325d2af86757d543058cb",
        "contract_sha256": "28371f3a424ba38e29bb5927c88aaa2ba2007d354442be0ac63ad8e3a1bb352f",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-tx",
        "transfer_bytes": 2508791,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "2026-12-06 user instructs automatic dispatch at the first qualified BNCI2014002 S0 P C screen; use previous 24h bounded matrix and exclude resource wait."
    },
    {
      "campaign_id": "mvcnet-cross-trial-group-difficulty-002-20261206",
      "closed_at": "2026-12-06T15:39:37.918537+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "cross_trial_group_difficulty_analysis": {
          "P_C_harder_minus_rest_E_foot_recall_gain_pp": {
            "by_seed": {
              "0": -6.190476190476191,
              "4": -6.190476190476191
            },
            "mean": -6.190476190476191
          },
          "P_C_historical_subgroup_E_foot_recall_gain_pp": {
            "harder": {
              "by_seed": {
                "0": -2.380952380952381,
                "4": -4.285714285714286
              },
              "mean": -3.3333333333333335
            },
            "rest": {
              "by_seed": {
                "0": 3.8095238095238093,
                "4": 1.9047619047619047
              },
              "mean": 2.857142857142857
            }
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.625,
            "1": 1.25,
            "10": 0.3125,
            "11": -2.5,
            "12": 1.5625,
            "13": 3.4375,
            "2": -8.125,
            "3": -5.3125,
            "4": -1.5625,
            "5": -0.3125,
            "6": -2.5,
            "7": 3.125,
            "8": 3.75,
            "9": -0.9375
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": 1.1904761904761905,
                "4": 1.4285714285714286
              },
              "mean": 1.3095238095238095
            },
            "E_hand": {
              "by_seed": {
                "0": -1.6666666666666667,
                "4": 0.7142857142857143
              },
              "mean": -0.47619047619047616
            },
            "T_foot": {
              "by_seed": {
                "0": -1.2857142857142858,
                "4": 1.2857142857142858
              },
              "mean": 0.0
            },
            "T_hand": {
              "by_seed": {
                "0": -1.8571428571428572,
                "4": -2.4285714285714284
              },
              "mean": -2.142857142857143
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": -1.4732142857142858,
                "4": -0.44642857142857145
              },
              "mean": -0.9598214285714286
            },
            "S0": {
              "by_seed": {
                "0": -1.0714285714285714,
                "4": 0.044642857142857144
              },
              "mean": -0.5133928571428571
            }
          },
          "arm_accuracy_pct": {
            "C": 69.93303571428571,
            "P": 68.97321428571429,
            "S0": 69.48660714285714
          },
          "check_count": 84,
          "contract_sha256": "75873a0d588578665f8ca450c7f60501289402c71b4777e1996299051c69904a",
          "fit_count": 84,
          "fit_seal_sha256": "d0914522b7b3c05123c110d5df2ec6301e1551a6532a36b42db2f9eded3489da",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 98.0,
                  "clean": 49.375
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75
                }
              },
              "historical_harder": true
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 90.0,
                  "T_foot": 72.0,
                  "T_hand": 86.0,
                  "clean": 81.875
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 92.0,
                  "clean": 83.125
                },
                "S0": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875
                }
              },
              "historical_harder": true
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_foot": 30.0,
                  "E_hand": 100.0,
                  "T_foot": 82.0,
                  "T_hand": 86.0,
                  "clean": 76.875
                },
                "P": {
                  "E_foot": 20.0,
                  "E_hand": 100.0,
                  "T_foot": 74.0,
                  "T_hand": 92.0,
                  "clean": 74.375
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375
                }
              },
              "historical_harder": true
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 42.0,
                  "clean": 65.0
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 56.666666666666664,
                  "T_foot": 88.0,
                  "T_hand": 30.0,
                  "clean": 63.125
                },
                "S0": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 46.0,
                  "clean": 65.0
                }
              },
              "historical_harder": false
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 43.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 53.333333333333336,
                  "T_foot": 60.0,
                  "T_hand": 60.0,
                  "clean": 61.25
                },
                "S0": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875
                }
              },
              "historical_harder": true
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 10.0,
                  "T_hand": 82.0,
                  "clean": 47.5
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 8.0,
                  "T_hand": 90.0,
                  "clean": 50.0
                },
                "S0": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 90.0,
                  "T_foot": 16.0,
                  "T_hand": 70.0,
                  "clean": 45.0
                }
              },
              "historical_harder": true
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 73.33333333333333,
                  "T_foot": 90.0,
                  "T_hand": 82.0,
                  "clean": 86.25
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 30.0,
                  "T_foot": 98.0,
                  "T_hand": 54.0,
                  "clean": 71.875
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 86.0,
                  "T_hand": 88.0,
                  "clean": 88.75
                }
              },
              "historical_harder": false
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "E_foot": 93.33333333333333,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 74.0,
                  "clean": 88.125
                },
                "P": {
                  "E_foot": 60.0,
                  "E_hand": 100.0,
                  "T_foot": 62.0,
                  "T_hand": 90.0,
                  "clean": 77.5
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 88.0,
                  "clean": 86.25
                }
              },
              "historical_harder": false
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 50.0,
                  "T_foot": 96.0,
                  "T_hand": 16.0,
                  "clean": 61.25
                },
                "P": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 50.0,
                  "T_foot": 98.0,
                  "T_hand": 12.0,
                  "clean": 60.0
                },
                "S0": {
                  "E_foot": 90.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.75
                }
              },
              "historical_harder": false
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 74.0,
                  "T_hand": 80.0,
                  "clean": 79.375
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 74.0,
                  "T_hand": 74.0,
                  "clean": 78.125
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 76.0,
                  "clean": 77.5
                }
              },
              "historical_harder": true
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 100.0,
                  "T_foot": 90.0,
                  "T_hand": 82.0,
                  "clean": 90.625
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 100.0,
                  "T_foot": 92.0,
                  "T_hand": 78.0,
                  "clean": 90.625
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 91.875
                }
              },
              "historical_harder": false
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "E_foot": 20.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 52.5
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 60.625
                },
                "S0": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375
                }
              },
              "historical_harder": false
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 80.0,
                  "T_foot": 92.0,
                  "T_hand": 96.0,
                  "clean": 92.5
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 56.666666666666664,
                  "T_foot": 92.0,
                  "T_hand": 94.0,
                  "clean": 87.5
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875
                }
              },
              "historical_harder": false
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 36.0,
                  "T_hand": 100.0,
                  "clean": 60.0
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 90.0,
                  "T_foot": 44.0,
                  "T_hand": 92.0,
                  "clean": 60.0
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 48.0,
                  "T_hand": 88.0,
                  "clean": 61.25
                }
              },
              "historical_harder": true
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 96.0,
                  "clean": 48.75
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 4.0,
                  "T_hand": 98.0,
                  "clean": 50.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                }
              },
              "historical_harder": true
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 94.0,
                  "clean": 81.25
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 88.0,
                  "clean": 83.75
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 82.5
                }
              },
              "historical_harder": true
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 96.0,
                  "clean": 71.875
                },
                "P": {
                  "E_foot": 13.333333333333334,
                  "E_hand": 100.0,
                  "T_foot": 64.0,
                  "T_hand": 92.0,
                  "clean": 70.0
                },
                "S0": {
                  "E_foot": 16.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 92.0,
                  "clean": 69.375
                }
              },
              "historical_harder": true
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 40.0,
                  "T_foot": 86.0,
                  "T_hand": 24.0,
                  "clean": 58.75
                },
                "P": {
                  "E_foot": 90.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 88.0,
                  "T_hand": 16.0,
                  "clean": 55.625
                },
                "S0": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 92.0,
                  "T_hand": 28.0,
                  "clean": 58.75
                }
              },
              "historical_harder": false
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 68.0,
                  "T_hand": 46.0,
                  "clean": 58.125
                },
                "P": {
                  "E_foot": 90.0,
                  "E_hand": 26.666666666666668,
                  "T_foot": 70.0,
                  "T_hand": 44.0,
                  "clean": 57.5
                },
                "S0": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 66.0,
                  "T_hand": 56.0,
                  "clean": 58.75
                }
              },
              "historical_harder": true
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "E_foot": 10.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 8.0,
                  "T_hand": 78.0,
                  "clean": 46.25
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 8.0,
                  "T_hand": 86.0,
                  "clean": 48.125
                },
                "S0": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 80.0,
                  "clean": 46.25
                }
              },
              "historical_harder": true
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 98.0,
                  "T_hand": 64.0,
                  "clean": 79.375
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 73.33333333333333,
                  "T_foot": 92.0,
                  "T_hand": 72.0,
                  "clean": 83.75
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 94.0,
                  "T_hand": 70.0,
                  "clean": 83.125
                }
              },
              "historical_harder": false
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 98.0,
                  "T_hand": 80.0,
                  "clean": 91.25
                },
                "P": {
                  "E_foot": 93.33333333333333,
                  "E_hand": 90.0,
                  "T_foot": 92.0,
                  "T_hand": 82.0,
                  "clean": 88.75
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 86.0,
                  "clean": 90.625
                }
              },
              "historical_harder": false
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 20.0,
                  "clean": 62.5
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.625
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.0
                }
              },
              "historical_harder": false
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 78.0,
                  "T_hand": 62.0,
                  "clean": 75.0
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 78.0,
                  "T_hand": 64.0,
                  "clean": 75.625
                },
                "S0": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 76.875
                }
              },
              "historical_harder": true
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 76.0,
                  "clean": 91.875
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 64.0,
                  "clean": 85.625
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 94.0,
                  "T_hand": 78.0,
                  "clean": 89.375
                }
              },
              "historical_harder": false
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 54.375
                },
                "P": {
                  "E_foot": 43.333333333333336,
                  "E_hand": 93.33333333333333,
                  "T_foot": 98.0,
                  "T_hand": 4.0,
                  "clean": 57.5
                },
                "S0": {
                  "E_foot": 53.333333333333336,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5
                }
              },
              "historical_harder": false
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 92.0,
                  "T_hand": 94.0,
                  "clean": 86.875
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 36.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 84.0,
                  "clean": 81.25
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 20.0,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 74.375
                }
              },
              "historical_harder": false
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "E_foot": 33.333333333333336,
                  "E_hand": 76.66666666666667,
                  "T_foot": 44.0,
                  "T_hand": 94.0,
                  "clean": 63.75
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 34.0,
                  "T_hand": 100.0,
                  "clean": 60.625
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25
                }
              },
              "historical_harder": true
            }
          },
          "gates": {
            "P_C_accuracy": false,
            "P_C_each_seed_positive": false,
            "P_C_harder_E_foot_exceeds_rest_each_seed": false,
            "P_C_historical_harder_E_foot_each_seed": false,
            "P_S0_E_foot_recall": false,
            "P_S0_E_hand_recall_protection": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": true
          },
          "historical_harder_subjects_by_seed_zero_based": {
            "0": [
              0,
              1,
              5,
              9,
              10,
              12,
              13
            ],
            "4": [
              0,
              1,
              5,
              9,
              10,
              12,
              13
            ]
          },
          "historical_roster_sha256": "ff6855edda0c96b315d0438df152f52b130e9f92fddd3fa73842c77232338636",
          "intake_proof": {
            "analysis_receipt_sha256": "4b4be09e9a328d8cb4aa8774c1a8b8ed4067cd7ce3816b2943beb4a0f56fdeb9",
            "artifact_manifest_sha256": "328bf363209179e2c9b6d04d5e41e30346e61dd60e5b9df094035d61767ccf54",
            "contract_sha256": "75873a0d588578665f8ca450c7f60501289402c71b4777e1996299051c69904a",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
            "transaction_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-tx",
            "transfer_bytes": 2554362,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [],
          "people_harmed_at_least_5pp": [
            2,
            3
          ],
          "round_id": "mvcnet-cross-trial-group-difficulty-002-development-v1",
          "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
          "transaction_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-tx"
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-cross-trial-group-difficulty-002-development-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-cross-trial-group-difficulty-002-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "4b4be09e9a328d8cb4aa8774c1a8b8ed4067cd7ce3816b2943beb4a0f56fdeb9",
        "artifact_manifest_sha256": "328bf363209179e2c9b6d04d5e41e30346e61dd60e5b9df094035d61767ccf54",
        "contract_sha256": "75873a0d588578665f8ca450c7f60501289402c71b4777e1996299051c69904a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-tx",
        "transfer_bytes": 2554362,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First locally supported candidate under user-authorized serial MVCNet screening on BNCI2014002 and S0"
    },
    {
      "campaign_id": "mvcnet-paired-frequency-jitter-002-20261206",
      "closed_at": "2026-12-07T09:09:40.282938+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "paired_frequency_jitter_analysis": {
          "P_C_E_foot_repair_gain_pp": {
            "other": {
              "by_seed": {
                "0": -8.333333333333334,
                "4": 4.385964912280702
              },
              "mean": -1.9736842105263157
            },
            "sensitive": {
              "by_seed": {
                "0": 1.9741532976827094,
                "4": -8.711600342616386
              },
              "mean": -3.368723522466838
            }
          },
          "P_C_sensitive_minus_other_E_foot_repair_gain_pp": {
            "by_seed": {
              "0": 10.307486631016042,
              "4": -13.097565254897088
            },
            "mean": -1.3950393119405222
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.3125,
            "1": -4.0625,
            "10": 4.6875,
            "11": -1.5625,
            "12": 0.625,
            "13": 1.5625,
            "2": -5.0,
            "3": -9.6875,
            "4": -0.9375,
            "5": -3.125,
            "6": -4.0625,
            "7": 0.9375,
            "8": 7.8125,
            "9": 1.25
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": -0.47619047619047616,
                "4": -0.47619047619047616
              },
              "mean": -0.47619047619047616
            },
            "E_hand": {
              "by_seed": {
                "0": 2.619047619047619,
                "4": -0.47619047619047616
              },
              "mean": 1.0714285714285714
            },
            "T_foot": {
              "by_seed": {
                "0": -1.1428571428571428,
                "4": 1.1428571428571428
              },
              "mean": 0.0
            },
            "T_hand": {
              "by_seed": {
                "0": -2.0,
                "4": -3.857142857142857
              },
              "mean": -2.9285714285714284
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": 0.0,
                "4": -0.13392857142857142
              },
              "mean": -0.06696428571428571
            },
            "S0": {
              "by_seed": {
                "0": -0.5803571428571429,
                "4": -1.0267857142857142
              },
              "mean": -0.8035714285714286
            }
          },
          "arm_accuracy_pct": {
            "C": 68.75,
            "P": 68.68303571428571,
            "S0": 69.48660714285714
          },
          "check_count": 84,
          "contract_sha256": "c4ea62bf4b7e9ad2adcd8f53829d32717d11df6b4d3fa65b665ad2c4b90ec43e",
          "fit_count": 84,
          "fit_seal_sha256": "01caaad28704ef91dd3c8fcc9704d34caa8048d9f64fe3e4ea53c154fe1ee8f9",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 98.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 23,
                "sensitive": 7
              }
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 94.0,
                  "clean": 83.75,
                  "repair_other": 20.0,
                  "repair_sensitive": 33.333333333333336
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 88.0,
                  "clean": 80.625,
                  "repair_other": 20.0,
                  "repair_sensitive": 16.666666666666668
                },
                "S0": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 5,
                "sensitive": 6
              }
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_foot": 13.333333333333334,
                  "E_hand": 100.0,
                  "T_foot": 66.0,
                  "T_hand": 90.0,
                  "clean": 70.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 30.0,
                  "E_hand": 100.0,
                  "T_foot": 74.0,
                  "T_hand": 90.0,
                  "clean": 75.625,
                  "repair_other": 16.666666666666668,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 12,
                "sensitive": 11
              }
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "E_foot": 80.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 20.0,
                  "clean": 61.25,
                  "repair_other": 100.0,
                  "repair_sensitive": 37.5
                },
                "P": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 50.0,
                  "T_foot": 82.0,
                  "T_hand": 40.0,
                  "clean": 61.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 50.0
                },
                "S0": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 46.0,
                  "clean": 65.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 8
              }
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 44.0,
                  "clean": 53.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 80.0,
                  "E_hand": 43.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 58.125,
                  "repair_other": 33.333333333333336,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 3,
                "sensitive": 2
              }
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 10.0,
                  "T_hand": 80.0,
                  "clean": 46.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 10.0,
                  "T_hand": 78.0,
                  "clean": 46.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 90.0,
                  "T_foot": 16.0,
                  "T_hand": 70.0,
                  "clean": 45.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 17,
                "sensitive": 11
              }
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 46.666666666666664,
                  "T_foot": 96.0,
                  "T_hand": 70.0,
                  "clean": 79.375
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 82.5
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 86.0,
                  "T_hand": 88.0,
                  "clean": 88.75
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 93.33333333333333,
                  "T_foot": 88.0,
                  "T_hand": 88.0,
                  "clean": 88.75,
                  "repair_other": 50.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 60.0,
                  "E_hand": 100.0,
                  "T_foot": 58.0,
                  "T_hand": 92.0,
                  "clean": 76.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 88.0,
                  "clean": 86.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 4,
                "sensitive": 2
              }
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 60.0,
                  "T_foot": 96.0,
                  "T_hand": 28.0,
                  "clean": 65.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 60.0,
                  "T_foot": 96.0,
                  "T_hand": 28.0,
                  "clean": 63.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 90.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 2
              }
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 70.0,
                  "T_hand": 78.0,
                  "clean": 77.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 16.666666666666668
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 86.66666666666667,
                  "T_foot": 80.0,
                  "T_hand": 66.0,
                  "clean": 75.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 16.666666666666668
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 76.0,
                  "clean": 77.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 3,
                "sensitive": 6
              }
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 64.0,
                  "clean": 86.25,
                  "repair_other": 100.0
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 62.0,
                  "clean": 87.5,
                  "repair_other": 100.0
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 91.875,
                  "repair_other": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 0
              }
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "E_foot": 40.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 56.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 20.0
                },
                "P": {
                  "E_foot": 53.333333333333336,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 58.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 40.0
                },
                "S0": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 20
              }
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 90.0,
                  "T_hand": 100.0,
                  "clean": 95.0
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 90.0,
                  "T_hand": 98.0,
                  "clean": 94.375
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 38.0,
                  "T_hand": 96.0,
                  "clean": 60.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 46.0,
                  "T_hand": 94.0,
                  "clean": 62.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 5.882352941176471
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 48.0,
                  "T_hand": 88.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 6,
                "sensitive": 17
              }
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 96.0,
                  "clean": 48.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 17,
                "sensitive": 13
              }
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 73.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 64.0,
                  "clean": 74.375,
                  "repair_other": 100.0,
                  "repair_sensitive": 57.142857142857146
                },
                "P": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 80.0,
                  "T_foot": 74.0,
                  "T_hand": 68.0,
                  "clean": 75.625,
                  "repair_other": 100.0,
                  "repair_sensitive": 42.857142857142854
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 82.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 7
              }
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_foot": 20.0,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 90.0,
                  "clean": 71.875,
                  "repair_other": 5.2631578947368425,
                  "repair_sensitive": 16.666666666666668
                },
                "P": {
                  "E_foot": 36.666666666666664,
                  "E_hand": 100.0,
                  "T_foot": 74.0,
                  "T_hand": 92.0,
                  "clean": 77.5,
                  "repair_other": 15.789473684210526,
                  "repair_sensitive": 50.0
                },
                "S0": {
                  "E_foot": 16.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 92.0,
                  "clean": 69.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 19,
                "sensitive": 6
              }
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 20.0,
                  "T_foot": 96.0,
                  "T_hand": 8.0,
                  "clean": 54.375,
                  "repair_sensitive": 75.0
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 36.666666666666664,
                  "T_foot": 88.0,
                  "T_hand": 28.0,
                  "clean": 58.75,
                  "repair_sensitive": 50.0
                },
                "S0": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 92.0,
                  "T_hand": 28.0,
                  "clean": 58.75,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 4
              }
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 16.666666666666668,
                  "T_foot": 70.0,
                  "T_hand": 46.0,
                  "clean": 56.25,
                  "repair_other": 50.0,
                  "repair_sensitive": 60.0
                },
                "P": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 36.666666666666664,
                  "T_foot": 62.0,
                  "T_hand": 52.0,
                  "clean": 58.75,
                  "repair_other": 50.0,
                  "repair_sensitive": 40.0
                },
                "S0": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 66.0,
                  "T_hand": 56.0,
                  "clean": 58.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 5
              }
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 8.0,
                  "T_hand": 86.0,
                  "clean": 48.75,
                  "repair_other": 8.333333333333334,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 10.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 8.0,
                  "T_hand": 80.0,
                  "clean": 47.5,
                  "repair_other": 8.333333333333334,
                  "repair_sensitive": 5.882352941176471
                },
                "S0": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 80.0,
                  "clean": 46.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 12,
                "sensitive": 17
              }
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 98.0,
                  "T_hand": 58.0,
                  "clean": 73.75,
                  "repair_other": 100.0
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 66.0,
                  "clean": 79.375,
                  "repair_other": 100.0
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 94.0,
                  "T_hand": 70.0,
                  "clean": 83.125,
                  "repair_other": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 0
              }
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 90.625,
                  "repair_sensitive": 100.0
                },
                "P": {
                  "E_foot": 56.666666666666664,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 80.625,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 86.0,
                  "clean": 90.625,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 1
              }
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "E_foot": 80.0,
                  "E_hand": 70.0,
                  "T_foot": 94.0,
                  "T_hand": 34.0,
                  "clean": 68.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 56.666666666666664,
                  "T_foot": 96.0,
                  "T_hand": 20.0,
                  "clean": 63.125,
                  "repair_other": 33.333333333333336,
                  "repair_sensitive": 33.333333333333336
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 3,
                "sensitive": 3
              }
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 74.0,
                  "T_hand": 54.0,
                  "clean": 71.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 90.0,
                  "T_foot": 78.0,
                  "T_hand": 56.0,
                  "clean": 72.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 76.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 6
              }
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 96.0,
                  "T_hand": 78.0,
                  "clean": 88.75
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 62.0,
                  "clean": 85.625
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 94.0,
                  "T_hand": 78.0,
                  "clean": 89.375
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 8.0,
                  "clean": 55.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 9.090909090909092
                },
                "P": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 55.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 53.333333333333336,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 3,
                "sensitive": 11
              }
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 90.0,
                  "clean": 86.25
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 36.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 88.0,
                  "clean": 82.5
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 20.0,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 74.375
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 42.0,
                  "T_hand": 96.0,
                  "clean": 61.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 46.0,
                  "T_hand": 94.0,
                  "clean": 62.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 6,
                "sensitive": 24
              }
            }
          },
          "gates": {
            "P_C_accuracy": false,
            "P_C_each_seed_positive": false,
            "P_C_sensitive_E_foot_repair_each_seed": false,
            "P_C_sensitive_E_foot_repair_exceeds_other_each_seed": false,
            "P_S0_E_foot_recall": false,
            "P_S0_E_hand_recall_protection": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": true
          },
          "historical_roster_sha256": "3d8cc7bf30a77835748ea0c0ab43750e3f040feaebc6078ac2513bb493b72a04",
          "intake_proof": {
            "analysis_receipt_sha256": "51eecadf08d8cdda75d0641fbbccb35f7dbdc8de528ff0e5d38dfab3ef29e77e",
            "artifact_manifest_sha256": "082ac752d70b60dbd3f09865e5ce3b770109bac07861dc0d9704dbaa7245c5cc",
            "contract_sha256": "c4ea62bf4b7e9ad2adcd8f53829d32717d11df6b4d3fa65b665ad2c4b90ec43e",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
            "transaction_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-tx",
            "transfer_bytes": 2539280,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [],
          "people_harmed_at_least_5pp": [
            2,
            3
          ],
          "repair_support": {
            "0": {
              "other": {
                "people": 12,
                "trials": 79
              },
              "sensitive": {
                "people": 11,
                "trials": 92
              }
            },
            "4": {
              "other": {
                "people": 10,
                "trials": 67
              },
              "sensitive": {
                "people": 11,
                "trials": 97
              }
            }
          },
          "round_id": "mvcnet-paired-frequency-jitter-002-development-v1",
          "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
          "transaction_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-tx"
        },
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-paired-frequency-jitter-002-development-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-paired-frequency-jitter-002-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "51eecadf08d8cdda75d0641fbbccb35f7dbdc8de528ff0e5d38dfab3ef29e77e",
        "artifact_manifest_sha256": "082ac752d70b60dbd3f09865e5ce3b770109bac07861dc0d9704dbaa7245c5cc",
        "contract_sha256": "c4ea62bf4b7e9ad2adcd8f53829d32717d11df6b4d3fa65b665ad2c4b90ec43e",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-tx",
        "transfer_bytes": 2539280,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First source-qualified relative-channel gain candidate under user-authorized serial MVCNet screening on BNCI2014002 and S0"
    },
    {
      "campaign_id": "mvcnet-relative-gain-pattern-002-20261207",
      "closed_at": "2026-12-07T15:34:20.746890+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "FROZEN_GATES_NOT_PASSED",
        "relative_gain_pattern_analysis": {
          "P_C_E_foot_repair_gain_pp": {
            "other": {
              "by_seed": {
                "0": -6.0606060606060606,
                "4": 0.0
              },
              "mean": -3.0303030303030303
            },
            "sensitive": {
              "by_seed": {
                "0": 5.4337231968810915,
                "4": -4.567210567210568
              },
              "mean": 0.4332563148352622
            }
          },
          "P_C_sensitive_minus_other_E_foot_repair_gain_pp": {
            "by_seed": {
              "0": 11.494329257487152,
              "4": -4.567210567210568
            },
            "mean": 3.4635593451382927
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.0,
            "1": 0.9375,
            "10": 3.125,
            "11": -2.8125,
            "12": -0.9375,
            "13": 2.8125,
            "2": -6.875,
            "3": -7.5,
            "4": 5.9375,
            "5": -2.1875,
            "6": 0.625,
            "7": 1.25,
            "8": 7.8125,
            "9": -0.3125
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": -2.619047619047619,
                "4": -2.857142857142857
              },
              "mean": -2.738095238095238
            },
            "E_hand": {
              "by_seed": {
                "0": 1.6666666666666667,
                "4": 3.8095238095238093
              },
              "mean": 2.738095238095238
            },
            "T_foot": {
              "by_seed": {
                "0": -1.8571428571428572,
                "4": -0.7142857142857143
              },
              "mean": -1.2857142857142858
            },
            "T_hand": {
              "by_seed": {
                "0": 2.4285714285714284,
                "4": 1.0
              },
              "mean": 1.7142857142857142
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": 0.9375,
                "4": 1.4732142857142858
              },
              "mean": 1.2053571428571428
            },
            "S0": {
              "by_seed": {
                "0": 0.0,
                "4": 0.26785714285714285
              },
              "mean": 0.13392857142857142
            }
          },
          "arm_accuracy_pct": {
            "C": 68.41517857142857,
            "P": 69.62053571428571,
            "S0": 69.48660714285714
          },
          "check_count": 84,
          "contract_sha256": "dcfcbe69bd79638fad8c75787ff4cbed7095a4a620fee311a1dbd1e959d4cea0",
          "fit_count": 84,
          "fit_seal_sha256": "07df6f15a2d3fcb3a9338c06d249cd049469cf1eb9c1fdb941cec67c1b09f555",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 6,
                "sensitive": 24
              }
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 86.0,
                  "clean": 81.25,
                  "repair_other": 50.0,
                  "repair_sensitive": 22.22222222222222
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 70.0,
                  "T_hand": 96.0,
                  "clean": 83.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 22.22222222222222
                },
                "S0": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 9
              }
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_foot": 13.333333333333334,
                  "E_hand": 100.0,
                  "T_foot": 64.0,
                  "T_hand": 92.0,
                  "clean": 70.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 78.0,
                  "T_hand": 90.0,
                  "clean": 75.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 6,
                "sensitive": 17
              }
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 60.0,
                  "T_foot": 72.0,
                  "T_hand": 48.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 22.22222222222222
                },
                "P": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 50.0,
                  "T_foot": 86.0,
                  "T_hand": 46.0,
                  "clean": 63.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 11.11111111111111
                },
                "S0": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 46.0,
                  "clean": 65.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 9
              }
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "E_foot": 70.0,
                  "E_hand": 40.0,
                  "T_foot": 56.0,
                  "T_hand": 56.0,
                  "clean": 55.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 66.66666666666667,
                  "E_hand": 40.0,
                  "T_foot": 58.0,
                  "T_hand": 58.0,
                  "clean": 56.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 3
              }
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 12.0,
                  "T_hand": 80.0,
                  "clean": 48.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 10.0,
                  "T_hand": 88.0,
                  "clean": 48.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 90.0,
                  "T_foot": 16.0,
                  "T_hand": 70.0,
                  "clean": 45.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 6,
                "sensitive": 22
              }
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 98.0,
                  "T_hand": 76.0,
                  "clean": 83.125
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 88.0,
                  "T_hand": 82.0,
                  "clean": 83.75
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 86.0,
                  "T_hand": 88.0,
                  "clean": 88.75
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 96.0,
                  "T_hand": 84.0,
                  "clean": 89.375,
                  "repair_other": 50.0,
                  "repair_sensitive": 50.0
                },
                "P": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 64.0,
                  "T_hand": 90.0,
                  "clean": 78.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 88.0,
                  "clean": 86.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 4
              }
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "E_foot": 80.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 61.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 66.66666666666667,
                  "T_foot": 96.0,
                  "T_hand": 32.0,
                  "clean": 68.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 90.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 1
              }
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 77.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 12.5
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 70.0,
                  "T_hand": 74.0,
                  "clean": 76.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 12.5
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 76.0,
                  "clean": 77.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 8
              }
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 78.0,
                  "clean": 89.375,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 98.0,
                  "T_hand": 80.0,
                  "clean": 91.875,
                  "repair_sensitive": 100.0
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 91.875,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 1
              }
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 54.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 46.666666666666664,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 58.125,
                  "repair_other": 33.333333333333336,
                  "repair_sensitive": 26.31578947368421
                },
                "S0": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 3,
                "sensitive": 19
              }
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 66.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 88.0,
                  "clean": 87.5
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 66.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 90.0,
                  "clean": 88.125
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 36.0,
                  "T_hand": 100.0,
                  "clean": 60.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 42.0,
                  "T_hand": 92.0,
                  "clean": 60.625,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 48.0,
                  "T_hand": 88.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 2,
                "sensitive": 21
              }
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 9,
                "sensitive": 21
              }
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "E_foot": 70.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 68.0,
                  "T_hand": 90.0,
                  "clean": 80.0,
                  "repair_sensitive": 22.22222222222222
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 83.125,
                  "repair_sensitive": 11.11111111111111
                },
                "S0": {
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 82.5,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 9
              }
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 76.0,
                  "T_hand": 88.0,
                  "clean": 75.0,
                  "repair_other": 25.0,
                  "repair_sensitive": 9.523809523809524
                },
                "P": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 92.0,
                  "clean": 74.375,
                  "repair_other": 25.0,
                  "repair_sensitive": 9.523809523809524
                },
                "S0": {
                  "E_foot": 16.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 92.0,
                  "clean": 69.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 4,
                "sensitive": 21
              }
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "E_foot": 80.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 90.0,
                  "T_hand": 4.0,
                  "clean": 50.625,
                  "repair_sensitive": 25.0
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 10.0,
                  "clean": 55.0,
                  "repair_sensitive": 75.0
                },
                "S0": {
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 92.0,
                  "T_hand": 28.0,
                  "clean": 58.75,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 4
              }
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "E_foot": 90.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 52.0,
                  "clean": 58.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 66.66666666666667
                },
                "P": {
                  "E_foot": 83.33333333333333,
                  "E_hand": 36.666666666666664,
                  "T_foot": 58.0,
                  "T_hand": 54.0,
                  "clean": 57.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 50.0
                },
                "S0": {
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 66.0,
                  "T_hand": 56.0,
                  "clean": 58.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 6
              }
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "E_foot": 10.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 8.0,
                  "T_hand": 86.0,
                  "clean": 49.375,
                  "repair_other": 0.0,
                  "repair_sensitive": 8.0
                },
                "P": {
                  "E_foot": 6.666666666666667,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 84.0,
                  "clean": 48.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 4.0
                },
                "S0": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 80.0,
                  "clean": 46.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 4,
                "sensitive": 25
              }
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 92.0,
                  "T_hand": 68.0,
                  "clean": 80.625,
                  "repair_sensitive": 100.0
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 98.0,
                  "T_hand": 60.0,
                  "clean": 74.375,
                  "repair_sensitive": 100.0
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 94.0,
                  "T_hand": 70.0,
                  "clean": 83.125,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 1
              }
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "E_foot": 70.0,
                  "E_hand": 100.0,
                  "T_foot": 82.0,
                  "T_hand": 92.0,
                  "clean": 86.25,
                  "repair_other": 0.0
                },
                "P": {
                  "E_foot": 70.0,
                  "E_hand": 100.0,
                  "T_foot": 76.0,
                  "T_hand": 88.0,
                  "clean": 83.125,
                  "repair_other": 0.0
                },
                "S0": {
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 86.0,
                  "clean": 90.625,
                  "repair_other": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 0
              }
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "E_foot": 93.33333333333333,
                  "E_hand": 50.0,
                  "T_foot": 96.0,
                  "T_hand": 20.0,
                  "clean": 63.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 80.0
                },
                "P": {
                  "E_foot": 63.333333333333336,
                  "E_hand": 86.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 54.0,
                  "clean": 72.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.0,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 5
              }
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 74.0,
                  "T_hand": 62.0,
                  "clean": 73.75,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 72.0,
                  "T_hand": 62.0,
                  "clean": 73.125,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 76.875,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 7
              }
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 100.0,
                  "T_hand": 76.0,
                  "clean": 90.625
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 90.625
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 94.0,
                  "T_hand": 78.0,
                  "clean": 89.375
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 6.0,
                  "clean": 56.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "P": {
                  "E_foot": 33.333333333333336,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 56.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 15.384615384615385
                },
                "S0": {
                  "E_foot": 53.333333333333336,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 1,
                "sensitive": 13
              }
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "E_foot": 100.0,
                  "E_hand": 13.333333333333334,
                  "T_foot": 96.0,
                  "T_hand": 64.0,
                  "clean": 71.25
                },
                "P": {
                  "E_foot": 100.0,
                  "E_hand": 66.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 92.0,
                  "clean": 88.75
                },
                "S0": {
                  "E_foot": 100.0,
                  "E_hand": 20.0,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 74.375
                }
              },
              "repair_trial_counts": {
                "other": 0,
                "sensitive": 0
              }
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 36.0,
                  "T_hand": 100.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 3.8461538461538463
                },
                "P": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                },
                "S0": {
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25,
                  "repair_other": 0.0,
                  "repair_sensitive": 0.0
                }
              },
              "repair_trial_counts": {
                "other": 4,
                "sensitive": 26
              }
            }
          },
          "gates": {
            "P_C_accuracy": true,
            "P_C_each_seed_positive": true,
            "P_C_sensitive_E_foot_repair_each_seed": false,
            "P_C_sensitive_E_foot_repair_exceeds_other_each_seed": false,
            "P_S0_E_foot_recall": false,
            "P_S0_E_hand_recall_protection": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": true
          },
          "historical_roster_sha256": "081338fde68a7290e4bdf99ebdbc68b785a64149a3bee3beec189bf8cf7d8e41",
          "intake_proof": {
            "analysis_receipt_sha256": "2c7d777aa430bc04334e1ce0f7801cdc67c763a7dcd220795eb00a2768a7bd5a",
            "artifact_manifest_sha256": "99a580987b6506be328ac5eb5ac4eeacba888b03b39f7ef6b860b8fc996d27c6",
            "contract_sha256": "dcfcbe69bd79638fad8c75787ff4cbed7095a4a620fee311a1dbd1e959d4cea0",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
            "transaction_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-tx",
            "transfer_bytes": 2525185,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [],
          "people_harmed_at_least_5pp": [
            2,
            3
          ],
          "repair_support": {
            "0": {
              "other": {
                "people": 11,
                "trials": 33
              },
              "sensitive": {
                "people": 12,
                "trials": 138
              }
            },
            "4": {
              "other": {
                "people": 9,
                "trials": 26
              },
              "sensitive": {
                "people": 11,
                "trials": 138
              }
            }
          },
          "round_id": "mvcnet-relative-gain-pattern-002-development-v1",
          "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
          "transaction_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-tx"
        },
        "round_id": "mvcnet-relative-gain-pattern-002-development-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-relative-gain-pattern-002-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "2c7d777aa430bc04334e1ce0f7801cdc67c763a7dcd220795eb00a2768a7bd5a",
        "artifact_manifest_sha256": "99a580987b6506be328ac5eb5ac4eeacba888b03b39f7ef6b860b8fc996d27c6",
        "contract_sha256": "dcfcbe69bd79638fad8c75787ff4cbed7095a4a620fee311a1dbd1e959d4cea0",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-tx",
        "transfer_bytes": 2525185,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "同人跨阶段类别方向已过事前源门，按用户明确授权准备一轮 Lab10 002 三臂开发筛查，执行联调和冻结后再派发。"
    },
    {
      "campaign_id": "mvcnet-within-person-stage-class-direction-002-20261207",
      "closed_at": "2026-12-08T10:50:39.332862+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-within-person-stage-class-direction-002-development-v1",
        "run_action": "STOP",
        "stage_direction_analysis": {
          "P_C_E_auc_gain_pp": {
            "by_seed": {
              "0": -0.8968253968253969,
              "4": 0.9920634920634921
            },
            "mean": 0.047619047619047616
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.3125,
            "1": 0.625,
            "10": 4.375,
            "11": 2.1875,
            "12": -1.25,
            "13": 0.9375,
            "2": -9.375,
            "3": -0.9375,
            "4": 0.9375,
            "5": -0.9375,
            "6": -2.1875,
            "7": -0.625,
            "8": 6.5625,
            "9": 0.0
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": 0.7142857142857143,
                "4": 2.380952380952381
              },
              "mean": 1.5476190476190477
            },
            "E_hand": {
              "by_seed": {
                "0": -2.857142857142857,
                "4": 1.1904761904761905
              },
              "mean": -0.8333333333333334
            },
            "T_foot": {
              "by_seed": {
                "0": 0.42857142857142855,
                "4": 2.7142857142857144
              },
              "mean": 1.5714285714285714
            },
            "T_hand": {
              "by_seed": {
                "0": -2.4285714285714284,
                "4": -1.2857142857142858
              },
              "mean": -1.8571428571428572
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": -0.22321428571428573,
                "4": 1.5178571428571428
              },
              "mean": 0.6473214285714286
            },
            "S0": {
              "by_seed": {
                "0": -1.0267857142857142,
                "4": 1.1160714285714286
              },
              "mean": 0.044642857142857144
            }
          },
          "arm_accuracy_pct": {
            "C": 68.88392857142857,
            "P": 69.53125,
            "S0": 69.48660714285714
          },
          "check_count": 84,
          "contract_sha256": "1bcb2f3c4a6467c0486c9a3be64ada2a1e73cbbfccd450400c3067bacd73f76d",
          "fit_count": 84,
          "fit_seal_sha256": "ccee25070566ca5c3041c91301651f10cd81a1940f098216e9096d19080ada1f",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_auc": 50.44444444444444,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                },
                "P": {
                  "E_auc": 50.55555555555556,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                },
                "S0": {
                  "E_auc": 54.44444444444444,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75
                }
              }
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "E_auc": 94.66666666666667,
                  "E_foot": 76.66666666666667,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 92.0,
                  "clean": 83.75
                },
                "P": {
                  "E_auc": 95.11111111111111,
                  "E_foot": 76.66666666666667,
                  "E_hand": 100.0,
                  "T_foot": 74.0,
                  "T_hand": 90.0,
                  "clean": 84.375
                },
                "S0": {
                  "E_auc": 94.22222222222223,
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875
                }
              }
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_auc": 83.77777777777777,
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 74.0,
                  "T_hand": 92.0,
                  "clean": 75.0
                },
                "P": {
                  "E_auc": 83.22222222222223,
                  "E_foot": 20.0,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 73.75
                },
                "S0": {
                  "E_auc": 79.22222222222223,
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375
                }
              }
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "E_auc": 80.66666666666667,
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 84.0,
                  "T_hand": 40.0,
                  "clean": 65.625
                },
                "P": {
                  "E_auc": 74.66666666666667,
                  "E_foot": 66.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 70.0,
                  "T_hand": 46.0,
                  "clean": 62.5
                },
                "S0": {
                  "E_auc": 72.33333333333333,
                  "E_foot": 66.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 46.0,
                  "clean": 65.0
                }
              }
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "E_auc": 60.77777777777778,
                  "E_foot": 86.66666666666667,
                  "E_hand": 30.0,
                  "T_foot": 70.0,
                  "T_hand": 42.0,
                  "clean": 56.875
                },
                "P": {
                  "E_auc": 60.77777777777778,
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 72.0,
                  "T_hand": 40.0,
                  "clean": 56.25
                },
                "S0": {
                  "E_auc": 61.0,
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875
                }
              }
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "E_auc": 49.888888888888886,
                  "E_foot": 13.333333333333334,
                  "E_hand": 83.33333333333333,
                  "T_foot": 22.0,
                  "T_hand": 68.0,
                  "clean": 46.25
                },
                "P": {
                  "E_auc": 47.333333333333336,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 93.33333333333333,
                  "T_foot": 4.0,
                  "T_hand": 92.0,
                  "clean": 48.125
                },
                "S0": {
                  "E_auc": 50.111111111111114,
                  "E_foot": 6.666666666666667,
                  "E_hand": 90.0,
                  "T_foot": 16.0,
                  "T_hand": 70.0,
                  "clean": 45.0
                }
              }
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "E_auc": 98.33333333333333,
                  "E_foot": 100.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 88.0,
                  "T_hand": 84.0,
                  "clean": 84.375
                },
                "P": {
                  "E_auc": 97.33333333333333,
                  "E_foot": 100.0,
                  "E_hand": 36.666666666666664,
                  "T_foot": 92.0,
                  "T_hand": 62.0,
                  "clean": 73.75
                },
                "S0": {
                  "E_auc": 99.11111111111111,
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 86.0,
                  "T_hand": 88.0,
                  "clean": 88.75
                }
              }
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "E_auc": 97.44444444444444,
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 64.0,
                  "T_hand": 90.0,
                  "clean": 78.75
                },
                "P": {
                  "E_auc": 97.88888888888889,
                  "E_foot": 93.33333333333333,
                  "E_hand": 90.0,
                  "T_foot": 96.0,
                  "T_hand": 78.0,
                  "clean": 88.75
                },
                "S0": {
                  "E_auc": 97.11111111111111,
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 88.0,
                  "clean": 86.25
                }
              }
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "E_auc": 82.55555555555556,
                  "E_foot": 80.0,
                  "E_hand": 56.666666666666664,
                  "T_foot": 98.0,
                  "T_hand": 20.0,
                  "clean": 62.5
                },
                "P": {
                  "E_auc": 82.11111111111111,
                  "E_foot": 93.33333333333333,
                  "E_hand": 40.0,
                  "T_foot": 98.0,
                  "T_hand": 16.0,
                  "clean": 60.625
                },
                "S0": {
                  "E_auc": 84.22222222222223,
                  "E_foot": 90.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.75
                }
              }
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "E_auc": 92.55555555555556,
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 74.0,
                  "T_hand": 76.0,
                  "clean": 78.75
                },
                "P": {
                  "E_auc": 93.88888888888889,
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 70.0,
                  "T_hand": 80.0,
                  "clean": 78.75
                },
                "S0": {
                  "E_auc": 92.77777777777777,
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 76.0,
                  "clean": 77.5
                }
              }
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 74.0,
                  "clean": 89.375
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 100.0,
                  "T_hand": 70.0,
                  "clean": 88.75
                },
                "S0": {
                  "E_auc": 99.66666666666667,
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 91.875
                }
              }
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "E_auc": 83.88888888888889,
                  "E_foot": 50.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 58.125
                },
                "P": {
                  "E_auc": 81.77777777777777,
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375
                },
                "S0": {
                  "E_auc": 77.55555555555556,
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375
                }
              }
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 36.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 84.0,
                  "clean": 81.25
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 92.0,
                  "T_hand": 90.0,
                  "clean": 87.5
                },
                "S0": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875
                }
              }
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "E_auc": 54.666666666666664,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 93.33333333333333,
                  "T_foot": 44.0,
                  "T_hand": 94.0,
                  "clean": 61.25
                },
                "P": {
                  "E_auc": 52.44444444444444,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 44.0,
                  "T_hand": 94.0,
                  "clean": 61.25
                },
                "S0": {
                  "E_auc": 54.0,
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 48.0,
                  "T_hand": 88.0,
                  "clean": 61.25
                }
              }
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "E_auc": 52.111111111111114,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 98.0,
                  "clean": 50.0
                },
                "P": {
                  "E_auc": 55.111111111111114,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 2.0,
                  "T_hand": 98.0,
                  "clean": 49.375
                },
                "S0": {
                  "E_auc": 47.77777777777778,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                }
              }
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "E_auc": 94.77777777777777,
                  "E_foot": 76.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 90.0,
                  "clean": 81.875
                },
                "P": {
                  "E_auc": 93.33333333333333,
                  "E_foot": 73.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 90.0,
                  "clean": 81.25
                },
                "S0": {
                  "E_auc": 90.33333333333333,
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 82.5
                }
              }
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_auc": 84.44444444444444,
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375
                },
                "P": {
                  "E_auc": 82.0,
                  "E_foot": 33.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 82.0,
                  "T_hand": 90.0,
                  "clean": 78.75
                },
                "S0": {
                  "E_auc": 81.44444444444444,
                  "E_foot": 16.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 92.0,
                  "clean": 69.375
                }
              }
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "E_auc": 74.88888888888889,
                  "E_foot": 73.33333333333333,
                  "E_hand": 60.0,
                  "T_foot": 76.0,
                  "T_hand": 46.0,
                  "clean": 63.125
                },
                "P": {
                  "E_auc": 75.22222222222223,
                  "E_foot": 86.66666666666667,
                  "E_hand": 56.666666666666664,
                  "T_foot": 86.0,
                  "T_hand": 38.0,
                  "clean": 65.625
                },
                "S0": {
                  "E_auc": 63.22222222222222,
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 92.0,
                  "T_hand": 28.0,
                  "clean": 58.75
                }
              }
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "E_auc": 63.666666666666664,
                  "E_foot": 83.33333333333333,
                  "E_hand": 23.333333333333332,
                  "T_foot": 64.0,
                  "T_hand": 44.0,
                  "clean": 53.75
                },
                "P": {
                  "E_auc": 59.666666666666664,
                  "E_foot": 90.0,
                  "E_hand": 23.333333333333332,
                  "T_foot": 72.0,
                  "T_hand": 42.0,
                  "clean": 56.875
                },
                "S0": {
                  "E_auc": 63.77777777777778,
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 66.0,
                  "T_hand": 56.0,
                  "clean": 58.75
                }
              }
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "E_auc": 54.44444444444444,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 93.33333333333333,
                  "T_foot": 12.0,
                  "T_hand": 76.0,
                  "clean": 45.625
                },
                "P": {
                  "E_auc": 51.333333333333336,
                  "E_foot": 10.0,
                  "E_hand": 90.0,
                  "T_foot": 12.0,
                  "T_hand": 72.0,
                  "clean": 45.0
                },
                "S0": {
                  "E_auc": 51.55555555555556,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 80.0,
                  "clean": 46.25
                }
              }
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "E_auc": 99.22222222222223,
                  "E_foot": 96.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 86.0,
                  "T_hand": 78.0,
                  "clean": 85.625
                },
                "P": {
                  "E_auc": 99.88888888888889,
                  "E_foot": 100.0,
                  "E_hand": 50.0,
                  "T_foot": 92.0,
                  "T_hand": 72.0,
                  "clean": 79.375
                },
                "S0": {
                  "E_auc": 98.77777777777777,
                  "E_foot": 96.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 94.0,
                  "T_hand": 70.0,
                  "clean": 83.125
                }
              }
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "E_auc": 95.66666666666667,
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 84.0,
                  "T_hand": 86.0,
                  "clean": 84.375
                },
                "P": {
                  "E_auc": 97.0,
                  "E_foot": 90.0,
                  "E_hand": 90.0,
                  "T_foot": 88.0,
                  "T_hand": 80.0,
                  "clean": 86.25
                },
                "S0": {
                  "E_auc": 99.88888888888889,
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 86.0,
                  "clean": 90.625
                }
              }
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "E_auc": 72.0,
                  "E_foot": 90.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 98.0,
                  "T_hand": 4.0,
                  "clean": 55.0
                },
                "P": {
                  "E_auc": 85.77777777777777,
                  "E_foot": 83.33333333333333,
                  "E_hand": 70.0,
                  "T_foot": 96.0,
                  "T_hand": 36.0,
                  "clean": 70.0
                },
                "S0": {
                  "E_auc": 83.33333333333333,
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.0
                }
              }
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "E_auc": 92.55555555555556,
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 62.0,
                  "clean": 74.375
                },
                "P": {
                  "E_auc": 93.44444444444444,
                  "E_foot": 73.33333333333333,
                  "E_hand": 90.0,
                  "T_foot": 78.0,
                  "T_hand": 60.0,
                  "clean": 73.75
                },
                "S0": {
                  "E_auc": 93.66666666666667,
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 76.875
                }
              }
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "E_auc": 99.77777777777777,
                  "E_foot": 90.0,
                  "E_hand": 100.0,
                  "T_foot": 90.0,
                  "T_hand": 86.0,
                  "clean": 90.625
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 70.0,
                  "clean": 88.125
                },
                "S0": {
                  "E_auc": 99.77777777777777,
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 94.0,
                  "T_hand": 78.0,
                  "clean": 89.375
                }
              }
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "E_auc": 73.33333333333333,
                  "E_foot": 40.0,
                  "E_hand": 80.0,
                  "T_foot": 100.0,
                  "T_hand": 6.0,
                  "clean": 55.625
                },
                "P": {
                  "E_auc": 78.33333333333333,
                  "E_foot": 36.666666666666664,
                  "E_hand": 93.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 56.25
                },
                "S0": {
                  "E_auc": 76.0,
                  "E_foot": 53.333333333333336,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5
                }
              }
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 46.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 84.0,
                  "clean": 83.125
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 56.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 90.0,
                  "clean": 86.875
                },
                "S0": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 20.0,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 74.375
                }
              }
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "E_auc": 53.666666666666664,
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 94.0,
                  "clean": 60.0
                },
                "P": {
                  "E_auc": 53.333333333333336,
                  "E_foot": 10.0,
                  "E_hand": 90.0,
                  "T_foot": 40.0,
                  "T_hand": 96.0,
                  "clean": 61.25
                },
                "S0": {
                  "E_auc": 50.333333333333336,
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25
                }
              }
            }
          },
          "gates": {
            "P_C_E_auc_each_seed": false,
            "P_C_accuracy": true,
            "P_C_each_seed_positive": false,
            "P_S0_E_foot_recall": false,
            "P_S0_E_hand_recall_protection": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": true
          },
          "intake_proof": {
            "analysis_receipt_sha256": "c6328f48cfcde9be8219b438acc1d6621881e8d140e1d8518bbc9cccea252d7b",
            "artifact_manifest_sha256": "8abee274003153e77df95d3b2719199af3f0dc76b0ae9d3bc34abd7eaa628c7e",
            "contract_sha256": "1bcb2f3c4a6467c0486c9a3be64ada2a1e73cbbfccd450400c3067bacd73f76d",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
            "transaction_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-tx",
            "transfer_bytes": 2634232,
            "verified": true
          },
          "metadata_sha256": "85931e8cc69f2d4864372fd051c89e552dfbfe755cda69b3c7386a467b8b9d1d",
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [],
          "people_harmed_at_least_5pp": [
            2
          ],
          "round_id": "mvcnet-within-person-stage-class-direction-002-development-v1",
          "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
          "split_indices_sha256": "f3048ebf5ab55093802acb2e007d53c13cdacfc55e1c21468460597c010a2353",
          "transaction_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-tx"
        }
      },
      "closing_round": "mvcnet-within-person-stage-class-direction-002-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "c6328f48cfcde9be8219b438acc1d6621881e8d140e1d8518bbc9cccea252d7b",
        "artifact_manifest_sha256": "8abee274003153e77df95d3b2719199af3f0dc76b0ae9d3bc34abd7eaa628c7e",
        "contract_sha256": "1bcb2f3c4a6467c0486c9a3be64ada2a1e73cbbfccd450400c3067bacd73f76d",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-tx",
        "transfer_bytes": 2634232,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User commissioned one next qualified MVCNet development candidate under active v4.4 and Lab10 dispatch"
    },
    {
      "campaign_id": "mvcnet-cross-band-conditional-readout-002-20261208",
      "closed_at": "2026-12-08T17:06:36.688909+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "cross_band_readout_analysis": {
          "P_C_E_auc_gain_pp_descriptive": {
            "by_seed": {
              "0": 1.4285714285714286,
              "4": 0.21428571428571427
            },
            "mean": 0.8214285714285714
          },
          "P_S0_individual_accuracy_pp": {
            "0": 0.0,
            "1": -0.9375,
            "10": -2.5,
            "11": 1.25,
            "12": -2.5,
            "13": 1.5625,
            "2": -2.5,
            "3": -10.0,
            "4": -0.3125,
            "5": -2.8125,
            "6": 0.625,
            "7": 0.625,
            "8": 0.3125,
            "9": 3.125
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": -3.3333333333333335,
                "4": 1.1904761904761905
              },
              "mean": -1.0714285714285714
            },
            "E_hand": {
              "by_seed": {
                "0": 1.4285714285714286,
                "4": -2.142857142857143
              },
              "mean": -0.35714285714285715
            },
            "T_foot": {
              "by_seed": {
                "0": -3.4285714285714284,
                "4": 2.0
              },
              "mean": -0.7142857142857143
            },
            "T_hand": {
              "by_seed": {
                "0": -0.14285714285714285,
                "4": -3.142857142857143
              },
              "mean": -1.6428571428571428
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": -0.5357142857142857,
                "4": -1.2053571428571428
              },
              "mean": -0.8705357142857143
            },
            "S0": {
              "by_seed": {
                "0": -1.4732142857142858,
                "4": -0.5357142857142857
              },
              "mean": -1.0044642857142858
            }
          },
          "arm_accuracy_pct": {
            "C": 69.35267857142857,
            "P": 68.48214285714286,
            "S0": 69.48660714285714
          },
          "check_count": 84,
          "contract_sha256": "93b94c0a3eb0fa57164e3706c9e0a1ba889e7b901169b8806304cd327eed2597",
          "fit_count": 84,
          "fit_seal_sha256": "c5adc834b8d90190bc30ffb2f479989d72531e723f791c79997b718d51a93a6a",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_auc": 50.888888888888886,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                },
                "P": {
                  "E_auc": 50.0,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                },
                "S0": {
                  "E_auc": 54.44444444444444,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75
                }
              }
            },
            "seed0-outer1": {
              "arms": {
                "C": {
                  "E_auc": 96.0,
                  "E_foot": 83.33333333333333,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 86.0,
                  "clean": 83.125
                },
                "P": {
                  "E_auc": 93.66666666666667,
                  "E_foot": 76.66666666666667,
                  "E_hand": 93.33333333333333,
                  "T_foot": 72.0,
                  "T_hand": 90.0,
                  "clean": 82.5
                },
                "S0": {
                  "E_auc": 94.22222222222223,
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875
                }
              }
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_auc": 68.11111111111111,
                  "E_foot": 10.0,
                  "E_hand": 100.0,
                  "T_foot": 62.0,
                  "T_hand": 92.0,
                  "clean": 68.75
                },
                "P": {
                  "E_auc": 79.22222222222223,
                  "E_foot": 13.333333333333334,
                  "E_hand": 100.0,
                  "T_foot": 62.0,
                  "T_hand": 92.0,
                  "clean": 69.375
                },
                "S0": {
                  "E_auc": 79.22222222222223,
                  "E_foot": 23.333333333333332,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 92.0,
                  "clean": 74.375
                }
              }
            },
            "seed0-outer11": {
              "arms": {
                "C": {
                  "E_auc": 73.33333333333333,
                  "E_foot": 66.66666666666667,
                  "E_hand": 53.333333333333336,
                  "T_foot": 80.0,
                  "T_hand": 52.0,
                  "clean": 63.75
                },
                "P": {
                  "E_auc": 75.11111111111111,
                  "E_foot": 73.33333333333333,
                  "E_hand": 73.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 48.0,
                  "clean": 66.25
                },
                "S0": {
                  "E_auc": 72.33333333333333,
                  "E_foot": 66.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 46.0,
                  "clean": 65.0
                }
              }
            },
            "seed0-outer12": {
              "arms": {
                "C": {
                  "E_auc": 62.111111111111114,
                  "E_foot": 86.66666666666667,
                  "E_hand": 30.0,
                  "T_foot": 68.0,
                  "T_hand": 42.0,
                  "clean": 56.25
                },
                "P": {
                  "E_auc": 63.111111111111114,
                  "E_foot": 76.66666666666667,
                  "E_hand": 36.666666666666664,
                  "T_foot": 56.0,
                  "T_hand": 52.0,
                  "clean": 55.0
                },
                "S0": {
                  "E_auc": 61.0,
                  "E_foot": 83.33333333333333,
                  "E_hand": 33.333333333333336,
                  "T_foot": 62.0,
                  "T_hand": 50.0,
                  "clean": 56.875
                }
              }
            },
            "seed0-outer13": {
              "arms": {
                "C": {
                  "E_auc": 52.77777777777778,
                  "E_foot": 20.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 28.0,
                  "T_hand": 64.0,
                  "clean": 48.125
                },
                "P": {
                  "E_auc": 54.333333333333336,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 10.0,
                  "T_hand": 76.0,
                  "clean": 45.625
                },
                "S0": {
                  "E_auc": 50.111111111111114,
                  "E_foot": 6.666666666666667,
                  "E_hand": 90.0,
                  "T_foot": 16.0,
                  "T_hand": 70.0,
                  "clean": 45.0
                }
              }
            },
            "seed0-outer2": {
              "arms": {
                "C": {
                  "E_auc": 99.66666666666667,
                  "E_foot": 100.0,
                  "E_hand": 43.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 68.0,
                  "clean": 78.125
                },
                "P": {
                  "E_auc": 98.66666666666667,
                  "E_foot": 100.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 82.0,
                  "clean": 86.25
                },
                "S0": {
                  "E_auc": 99.11111111111111,
                  "E_foot": 100.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 86.0,
                  "T_hand": 88.0,
                  "clean": 88.75
                }
              }
            },
            "seed0-outer3": {
              "arms": {
                "C": {
                  "E_auc": 91.11111111111111,
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 80.0,
                  "clean": 80.0
                },
                "P": {
                  "E_auc": 97.11111111111111,
                  "E_foot": 60.0,
                  "E_hand": 100.0,
                  "T_foot": 48.0,
                  "T_hand": 90.0,
                  "clean": 73.125
                },
                "S0": {
                  "E_auc": 97.11111111111111,
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 88.0,
                  "clean": 86.25
                }
              }
            },
            "seed0-outer4": {
              "arms": {
                "C": {
                  "E_auc": 82.88888888888889,
                  "E_foot": 76.66666666666667,
                  "E_hand": 60.0,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 63.75
                },
                "P": {
                  "E_auc": 83.11111111111111,
                  "E_foot": 76.66666666666667,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.125
                },
                "S0": {
                  "E_auc": 84.22222222222223,
                  "E_foot": 90.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 22.0,
                  "clean": 63.75
                }
              }
            },
            "seed0-outer5": {
              "arms": {
                "C": {
                  "E_auc": 92.33333333333333,
                  "E_foot": 80.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 82.0,
                  "T_hand": 68.0,
                  "clean": 78.125
                },
                "P": {
                  "E_auc": 90.66666666666667,
                  "E_foot": 66.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 70.0,
                  "T_hand": 78.0,
                  "clean": 76.875
                },
                "S0": {
                  "E_auc": 92.77777777777777,
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 76.0,
                  "clean": 77.5
                }
              }
            },
            "seed0-outer6": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 96.66666666666667,
                  "E_hand": 100.0,
                  "T_foot": 98.0,
                  "T_hand": 76.0,
                  "clean": 91.25
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 100.0,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 93.125
                },
                "S0": {
                  "E_auc": 99.66666666666667,
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 78.0,
                  "clean": 91.875
                }
              }
            },
            "seed0-outer7": {
              "arms": {
                "C": {
                  "E_auc": 82.77777777777777,
                  "E_foot": 66.66666666666667,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 59.375
                },
                "P": {
                  "E_auc": 83.77777777777777,
                  "E_foot": 33.333333333333336,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 56.25
                },
                "S0": {
                  "E_auc": 77.55555555555556,
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 54.375
                }
              }
            },
            "seed0-outer8": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 92.0,
                  "T_hand": 86.0,
                  "clean": 84.375
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 46.666666666666664,
                  "T_foot": 94.0,
                  "T_hand": 82.0,
                  "clean": 82.5
                },
                "S0": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 53.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 92.0,
                  "clean": 86.875
                }
              }
            },
            "seed0-outer9": {
              "arms": {
                "C": {
                  "E_auc": 53.111111111111114,
                  "E_foot": 20.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 52.0,
                  "T_hand": 88.0,
                  "clean": 65.0
                },
                "P": {
                  "E_auc": 56.333333333333336,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 96.66666666666667,
                  "T_foot": 50.0,
                  "T_hand": 90.0,
                  "clean": 62.5
                },
                "S0": {
                  "E_auc": 54.0,
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 48.0,
                  "T_hand": 88.0,
                  "clean": 61.25
                }
              }
            },
            "seed4-outer0": {
              "arms": {
                "C": {
                  "E_auc": 51.888888888888886,
                  "E_foot": 10.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 4.0,
                  "T_hand": 96.0,
                  "clean": 51.25
                },
                "P": {
                  "E_auc": 48.77777777777778,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 98.0,
                  "clean": 48.75
                },
                "S0": {
                  "E_auc": 47.77777777777778,
                  "E_foot": 0.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 0.0,
                  "T_hand": 100.0,
                  "clean": 49.375
                }
              }
            },
            "seed4-outer1": {
              "arms": {
                "C": {
                  "E_auc": 96.33333333333333,
                  "E_foot": 90.0,
                  "E_hand": 83.33333333333333,
                  "T_foot": 74.0,
                  "T_hand": 80.0,
                  "clean": 80.625
                },
                "P": {
                  "E_auc": 93.77777777777777,
                  "E_foot": 86.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 72.0,
                  "T_hand": 80.0,
                  "clean": 80.0
                },
                "S0": {
                  "E_auc": 90.33333333333333,
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 82.5
                }
              }
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_auc": 71.66666666666667,
                  "E_foot": 20.0,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 92.0,
                  "clean": 73.125
                },
                "P": {
                  "E_auc": 69.88888888888889,
                  "E_foot": 13.333333333333334,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 94.0,
                  "clean": 69.375
                },
                "S0": {
                  "E_auc": 81.44444444444444,
                  "E_foot": 16.666666666666668,
                  "E_hand": 100.0,
                  "T_foot": 60.0,
                  "T_hand": 92.0,
                  "clean": 69.375
                }
              }
            },
            "seed4-outer11": {
              "arms": {
                "C": {
                  "E_auc": 76.66666666666667,
                  "E_foot": 83.33333333333333,
                  "E_hand": 50.0,
                  "T_foot": 90.0,
                  "T_hand": 36.0,
                  "clean": 64.375
                },
                "P": {
                  "E_auc": 74.88888888888889,
                  "E_foot": 90.0,
                  "E_hand": 46.666666666666664,
                  "T_foot": 88.0,
                  "T_hand": 22.0,
                  "clean": 60.0
                },
                "S0": {
                  "E_auc": 63.22222222222222,
                  "E_foot": 86.66666666666667,
                  "E_hand": 26.666666666666668,
                  "T_foot": 92.0,
                  "T_hand": 28.0,
                  "clean": 58.75
                }
              }
            },
            "seed4-outer12": {
              "arms": {
                "C": {
                  "E_auc": 63.888888888888886,
                  "E_foot": 86.66666666666667,
                  "E_hand": 23.333333333333332,
                  "T_foot": 66.0,
                  "T_hand": 48.0,
                  "clean": 56.25
                },
                "P": {
                  "E_auc": 65.77777777777777,
                  "E_foot": 90.0,
                  "E_hand": 16.666666666666668,
                  "T_foot": 68.0,
                  "T_hand": 46.0,
                  "clean": 55.625
                },
                "S0": {
                  "E_auc": 63.77777777777778,
                  "E_foot": 76.66666666666667,
                  "E_hand": 33.333333333333336,
                  "T_foot": 66.0,
                  "T_hand": 56.0,
                  "clean": 58.75
                }
              }
            },
            "seed4-outer13": {
              "arms": {
                "C": {
                  "E_auc": 47.333333333333336,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 93.33333333333333,
                  "T_foot": 6.0,
                  "T_hand": 82.0,
                  "clean": 45.625
                },
                "P": {
                  "E_auc": 54.111111111111114,
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 2.0,
                  "T_hand": 94.0,
                  "clean": 48.75
                },
                "S0": {
                  "E_auc": 51.55555555555556,
                  "E_foot": 3.3333333333333335,
                  "E_hand": 100.0,
                  "T_foot": 6.0,
                  "T_hand": 80.0,
                  "clean": 46.25
                }
              }
            },
            "seed4-outer2": {
              "arms": {
                "C": {
                  "E_auc": 99.55555555555556,
                  "E_foot": 100.0,
                  "E_hand": 50.0,
                  "T_foot": 96.0,
                  "T_hand": 66.0,
                  "clean": 78.75
                },
                "P": {
                  "E_auc": 97.11111111111111,
                  "E_foot": 96.66666666666667,
                  "E_hand": 63.333333333333336,
                  "T_foot": 92.0,
                  "T_hand": 70.0,
                  "clean": 80.625
                },
                "S0": {
                  "E_auc": 98.77777777777777,
                  "E_foot": 96.66666666666667,
                  "E_hand": 73.33333333333333,
                  "T_foot": 94.0,
                  "T_hand": 70.0,
                  "clean": 83.125
                }
              }
            },
            "seed4-outer3": {
              "arms": {
                "C": {
                  "E_auc": 96.66666666666667,
                  "E_foot": 83.33333333333333,
                  "E_hand": 100.0,
                  "T_foot": 84.0,
                  "T_hand": 84.0,
                  "clean": 86.875
                },
                "P": {
                  "E_auc": 96.22222222222223,
                  "E_foot": 80.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 80.0,
                  "T_hand": 82.0,
                  "clean": 83.75
                },
                "S0": {
                  "E_auc": 99.88888888888889,
                  "E_foot": 96.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 88.0,
                  "T_hand": 86.0,
                  "clean": 90.625
                }
              }
            },
            "seed4-outer4": {
              "arms": {
                "C": {
                  "E_auc": 83.88888888888889,
                  "E_foot": 86.66666666666667,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 64.375
                },
                "P": {
                  "E_auc": 82.0,
                  "E_foot": 86.66666666666667,
                  "E_hand": 50.0,
                  "T_foot": 98.0,
                  "T_hand": 28.0,
                  "clean": 65.0
                },
                "S0": {
                  "E_auc": 83.33333333333333,
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 26.0,
                  "clean": 65.0
                }
              }
            },
            "seed4-outer5": {
              "arms": {
                "C": {
                  "E_auc": 93.22222222222223,
                  "E_foot": 73.33333333333333,
                  "E_hand": 90.0,
                  "T_foot": 80.0,
                  "T_hand": 64.0,
                  "clean": 75.625
                },
                "P": {
                  "E_auc": 92.66666666666667,
                  "E_foot": 93.33333333333333,
                  "E_hand": 73.33333333333333,
                  "T_foot": 90.0,
                  "T_hand": 40.0,
                  "clean": 71.875
                },
                "S0": {
                  "E_auc": 93.66666666666667,
                  "E_foot": 73.33333333333333,
                  "E_hand": 93.33333333333333,
                  "T_foot": 76.0,
                  "T_hand": 70.0,
                  "clean": 76.875
                }
              }
            },
            "seed4-outer6": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 98.0,
                  "T_hand": 70.0,
                  "clean": 88.75
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 74.0,
                  "clean": 89.375
                },
                "S0": {
                  "E_auc": 99.77777777777777,
                  "E_foot": 100.0,
                  "E_hand": 90.0,
                  "T_foot": 94.0,
                  "T_hand": 78.0,
                  "clean": 89.375
                }
              }
            },
            "seed4-outer7": {
              "arms": {
                "C": {
                  "E_auc": 81.55555555555556,
                  "E_foot": 20.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 98.0,
                  "T_hand": 8.0,
                  "clean": 55.0
                },
                "P": {
                  "E_auc": 89.11111111111111,
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 8.0,
                  "clean": 56.875
                },
                "S0": {
                  "E_auc": 76.0,
                  "E_foot": 53.333333333333336,
                  "E_hand": 83.33333333333333,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 57.5
                }
              }
            },
            "seed4-outer8": {
              "arms": {
                "C": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 70.0,
                  "T_foot": 92.0,
                  "T_hand": 92.0,
                  "clean": 89.375
                },
                "P": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 33.333333333333336,
                  "T_foot": 94.0,
                  "T_hand": 80.0,
                  "clean": 79.375
                },
                "S0": {
                  "E_auc": 100.0,
                  "E_foot": 100.0,
                  "E_hand": 20.0,
                  "T_foot": 94.0,
                  "T_hand": 72.0,
                  "clean": 74.375
                }
              }
            },
            "seed4-outer9": {
              "arms": {
                "C": {
                  "E_auc": 48.44444444444444,
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 44.0,
                  "T_hand": 96.0,
                  "clean": 62.5
                },
                "P": {
                  "E_auc": 49.77777777777778,
                  "E_foot": 6.666666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 56.0,
                  "T_hand": 94.0,
                  "clean": 66.25
                },
                "S0": {
                  "E_auc": 50.333333333333336,
                  "E_foot": 0.0,
                  "E_hand": 100.0,
                  "T_foot": 38.0,
                  "T_hand": 98.0,
                  "clean": 61.25
                }
              }
            }
          },
          "gates": {
            "P_C_accuracy": false,
            "P_C_each_seed_positive": false,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": false
          },
          "intake_proof": {
            "analysis_receipt_sha256": "103969e9afb289c5657b0e9877a378173ff42cb563b522e055be3a74fa54cdb2",
            "artifact_manifest_sha256": "ebc5e2e2a2d1658ca4a1a0074c7779c382f4a239ee467d1cb05cc7e3d3d6c8f3",
            "contract_sha256": "93b94c0a3eb0fa57164e3706c9e0a1ba889e7b901169b8806304cd327eed2597",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1",
            "transaction_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-tx",
            "transfer_bytes": 2617557,
            "verified": true
          },
          "metadata_sha256": "85931e8cc69f2d4864372fd051c89e552dfbfe755cda69b3c7386a467b8b9d1d",
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [
            3
          ],
          "people_harmed_at_least_5pp": [
            3
          ],
          "round_id": "mvcnet-cross-band-conditional-readout-002-development-v1",
          "run_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1",
          "split_indices_sha256": "f3048ebf5ab55093802acb2e007d53c13cdacfc55e1c21468460597c010a2353",
          "transaction_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-tx"
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-cross-band-conditional-readout-002-development-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-cross-band-conditional-readout-002-development-v1",
      "closing_run": {
        "analysis_receipt_sha256": "103969e9afb289c5657b0e9877a378173ff42cb563b522e055be3a74fa54cdb2",
        "artifact_manifest_sha256": "ebc5e2e2a2d1658ca4a1a0074c7779c382f4a239ee467d1cb05cc7e3d3d6c8f3",
        "contract_sha256": "93b94c0a3eb0fa57164e3706c9e0a1ba889e7b901169b8806304cd327eed2597",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-tx",
        "transfer_bytes": 2617557,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User commissioned first eligible new MVCNet v4.4 development screen and Lab10 dispatch"
    }
  ],
  "campaign": {
    "allowed_transitions": [
      "SCREEN_NEW"
    ],
    "authorization_reason": "User commissioned first eligible new MVCNet v4.4 development screen and Lab10 dispatch",
    "budget_policy": {
      "exclude_verified_stopped_seconds": true
    },
    "campaign_id": "mvcnet-raw-ce-radius-002-20261209",
    "continuation_policy_version": "evidence_to_design_v1",
    "decision_policy": "stop_at_positive",
    "execution_authorization": {
      "allowed_operations": [
        "upload",
        "launch",
        "probe",
        "fetch",
        "intake"
      ],
      "allowed_transitions": [
        "SCREEN_NEW"
      ],
      "authorization_ref": "ai4s/programs/mvcnet/research/raw_ce_radius_002_20261209/AUTHORITY.md",
      "campaign_id": "mvcnet-raw-ce-radius-002-20261209",
      "executor_id": "lab10",
      "recorded_at": "2026-12-08T17:06:42.663095+00:00",
      "research_scope": {
        "allow_new_module": true,
        "allowed_module_ids": [
          "src.models.ai4s.mvcnet.raw_ce_radius"
        ],
        "allowed_stages": [
          "full"
        ],
        "data_scope_id": "bnci2014002_loso_clean_raw_development",
        "question_id": "mvcnet-raw-ce-radius-002"
      },
      "source_sha256": "1bc96a54c5c699ea17de4a83c13f90bf3ae9444d7a8e3661c3a0eb162c02aaad"
    },
    "extensions": [
      {
        "additional_hours": 4.0,
        "authorized_at": "2026-12-09T09:23:24.586933+00:00",
        "budget_argument_semantics": "night_budget_hours is the new cumulative campaign total, not an increment",
        "new_max_rounds": 1,
        "new_night_budget_hours": 14.0,
        "previous_max_rounds": 1,
        "previous_night_budget_hours": 10.0,
        "reason": "2026-12-09 user authorization: cumulative 14h excluding pure queue for original raw CE radius Run only; keep all qualification attempts and original outcome; science unchanged."
      }
    ],
    "governance_chain_id": "mvcnet-transaction-v4.4",
    "invalid_behavior": "fail_closed_without_advancing",
    "positive_signal_behavior": "pause_for_human_review",
    "purpose": "user-authorized bounded AI4S campaign",
    "queue_accounting": {
      "2026-12-09_mvcnet_raw_ce_radius_002_lab10-full-w1": {
        "contract_sha256": "09c02d4991d641632bae036359d68687cb2e89faf8d3f402aa66e6b199a35e26",
        "queue_seconds": 7415.4690454006195,
        "run_id": "2026-12-09_mvcnet_raw_ce_radius_002_lab10-full-w1",
        "transaction_id": "2026-12-09_mvcnet_raw_ce_radius_002_lab10-tx"
      }
    },
    "round_decisions": [],
    "started_at": "2026-12-08T17:06:36.688909+00:00",
    "stopped_accounting": [
      {
        "authorization_ref": "ai4s/programs/mvcnet/research/raw_ce_radius_002_20261209/BUDGET14_RECOVERY.md",
        "end": 1796808092.9684176,
        "evidence_ref": "ai4s/programs/mvcnet/research/raw_ce_radius_002_20261209/BUDGET14_RECOVERY.md",
        "source_run_id": "2026-12-09_mvcnet_raw_ce_radius_002_lab10-full-w1",
        "start": 1796750027.5344243
      },
      {
        "authorization_ref": "ai4s/programs/mvcnet/research/raw_ce_radius_002_20261209/BUDGET14_RECOVERY.md",
        "end": 1796808185.2798064,
        "evidence_ref": "ai4s/programs/mvcnet/research/raw_ce_radius_002_20261209/BUDGET14_RECOVERY.md",
        "source_run_id": "2026-12-09_mvcnet_raw_ce_radius_002_lab10-full-w1",
        "start": 1796808103.5427163
      }
    ]
  },
  "capacity_rollover_history": [
    {
      "budget_settlement_sha256": "37e031bed599a289971c210a481e1df6cbe70fdcf31d4df91619b3f61c218a73",
      "check_dispatch_count": 270,
      "kind": "verified_gpu10_operational_rollover",
      "parent_proof_path": "_work\\s8_loso_extension_20261118\\gpu10\\parent_drain.json",
      "parent_proof_sha256": "d17ed03163af590acfba53d81042b8078ec6c291ac9ed86ce754ea4875e4475a",
      "parent_round_id": "mvcnet-acm-s8-loso-extension",
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-bundle",
        "dispatch_status": "PENDING_UPLOAD",
        "estimated_training_hours": 38.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T01:40:06.100887+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T01:40:22.754995+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T01:40:25.399837+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1"
            }
          }
        ]
      },
      "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
      "recorded_at": "2026-11-18T02:34:31.123085+00:00",
      "reused_fit_count": 22,
      "terminal_ledger_sha256": "a6eec4b365437c7364e1382d67c551379c722368b40e2a8e757eddc91a83e1ec",
      "unstarted_fit_count": 248
    },
    {
      "budget_settlement_sha256": "04cfa06dc08ee24d32507e85f6f2999a4be38a6932d1199c44f548d82bd1ba80",
      "check_dispatch_count": 270,
      "kind": "verified_gpu10_operational_rollover",
      "parent_proof_path": "_work\\s8_loso_extension_20261118\\gpu10\\parent_drain.json",
      "parent_proof_sha256": "d17ed03163af590acfba53d81042b8078ec6c291ac9ed86ce754ea4875e4475a",
      "parent_round_id": "mvcnet-acm-s8-loso-extension-gpu10",
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
        "dispatch_status": "PENDING_UPLOAD",
        "dispatch_units": 518,
        "estimated_training_hours": 37.582,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T02:34:31.123085+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T02:34:41.114743+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T02:34:44.473669+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-full-w1"
            }
          }
        ]
      },
      "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
      "recorded_at": "2026-11-18T02:40:48.348463+00:00",
      "reused_fit_count": 22,
      "terminal_ledger_sha256": "a6eec4b365437c7364e1382d67c551379c722368b40e2a8e757eddc91a83e1ec",
      "unstarted_fit_count": 248
    },
    {
      "check_dispatch_count": 270,
      "kind": "verified_s8_gpu10_pack_rollover",
      "max_active_tasks": 10,
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-full-w1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 518,
        "estimated_training_hours": 37.582,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T02:40:48.348463+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10-importfix1",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T02:40:53.174657+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T02:40:55.871849+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-18T02:42:03.293670+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95c0195f1c6acf7ff000e9ca5384ea610b9ad5931a6e5da3a7733655b935f424",
                "execution_seconds": 64.52348971366882,
                "queue_seconds": 1.4207758903503418,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1",
                "transaction_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 65.94426560401917
              }
            }
          }
        ]
      },
      "parent_run_ids": [
        "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-full-w1",
        "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1"
      ],
      "recorded_at": "2026-11-18T05:08:39.702448+00:00",
      "reused_fit_count": 89,
      "settlement_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/budget_settlement.json",
      "settlement_sha256": "d82bcd707f2e8d0d2f7dfc337114338f63402b881f6eb32ddd922eff15cda84b",
      "sources": [
        {
          "contract_path": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension.yaml",
          "ledger_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/transaction_status.json",
          "ledger_sha256": "a6eec4b365437c7364e1382d67c551379c722368b40e2a8e757eddc91a83e1ec",
          "proof_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/parent_drain.json",
          "proof_sha256": "d17ed03163af590acfba53d81042b8078ec6c291ac9ed86ce754ea4875e4475a",
          "queue_clock_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/science.queue_clock.json",
          "queue_clock_sha256": "963ab9bfd7bb776ea1d7d5106490691f94afec1ea651d50f78c5e3a938039358",
          "scheduler_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/parent_drain_scheduler.json",
          "scheduler_sha256": "50e6fec754d46cb1ccb37281cd91dfa98ca1e220609278849ed9096d24f02611"
        },
        {
          "contract_path": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension-gpu10-importfix1.yaml",
          "ledger_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/transaction_status.json",
          "ledger_sha256": "21a778e1a7a56cf7e9befd830b53775ab6361f5dc08c381f25b25cdc95af8349",
          "proof_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/parent_drain.json",
          "proof_sha256": "1bd5df1edce2e446492493d1405b555a092c86ad453d2c7c159fda50da4b10cb",
          "queue_clock_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/science.queue_clock.json",
          "queue_clock_sha256": "7d1dc01817313b23e75774e4bccea87c1234099247a2efea1f5dc28d3a23bb1b",
          "scheduler_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/parent_drain_scheduler.json",
          "scheduler_sha256": "e931d842f8124561559606a73096f5607ee1bb54990905151bd1d84dc663a852"
        }
      ],
      "unstarted_fit_count": 181
    },
    {
      "check_dispatch_count": 270,
      "checkfinish": {
        "check_dispatch_count": 270,
        "fit_dispatch_count": 0,
        "fit_scheduler_metrics_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/scheduler_metrics.json",
        "fit_scheduler_metrics_sha256": "c817c4c36ae83019bf0579f31ed2b55963673a3ead89b28bea7db4d2c458eb22",
        "fit_seal_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/fit_seal.json",
        "fit_seal_sha256": "0ef765a2fa3c9ee523c8dfcfe8085338f2d7a32138736152877188cee5f2b77e",
        "parent_bundle_root": "[REDACTED_MACHINE]",
        "parent_check_dispatch_count": 0,
        "parent_contract_path": "ai4s/programs/mvcnet/research/mvcnet-acm-s8-loso-extension-gpu10-pack1.yaml",
        "parent_contract_sha256": "a42a2d04baa175076ff3a36209d198136c7e1076a7b7ee0469ffb461dc249cbe",
        "parent_failure_log_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/science.log",
        "parent_failure_log_sha256": "75135e2ddb36643dc4e18580c5a0169c3677b290976fe49694af94a7543d606e",
        "parent_ledger_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/transaction_status.json",
        "parent_ledger_sha256": "340a6a176336e375c379ec78cfe726410acbd626c18c4b5617577f417424bd77",
        "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
        "settlement_path": "ai4s/_work/s8_loso_extension_20261118/gpu10/pack1/checkfix1/budget_settlement.json",
        "settlement_sha256": "32d19127d61c8529c2938b3bcea876d0383091808caaa8f38edb93ccc33be392"
      },
      "fit_dispatch_count": 0,
      "kind": "verified_s8_checks_only_repair",
      "parent_run": {
        "bundle_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-bundle",
        "capacity_rollover_of": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-importfix1-full-w1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 451,
        "estimated_training_hours": 35.178,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 540,
        "recorded_at": "2026-11-18T05:08:39.702448+00:00",
        "round_id": "mvcnet-acm-s8-loso-extension-gpu10-pack1",
        "run_prefix": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-18T05:08:54.246392+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-18T05:09:36.276303+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-18T05:11:56.146394+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a42a2d04baa175076ff3a36209d198136c7e1076a7b7ee0469ffb461dc249cbe",
                "execution_seconds": 138.22561049461365,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
                "transaction_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 138.22561049461365
              }
            }
          }
        ]
      },
      "parent_run_id": "2026-11-18_mvcnet_acm_s8_loso_extension_lab10-gpu10-pack1-full-w1",
      "recorded_at": "2026-11-18T08:39:07.605625+00:00",
      "reused_fit_count": 270
    }
  ],
  "completed_rounds": [
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-r01-vcn-p1-new-seed-stability-v0.1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-r01-vcn-p1-new-seed-stability-v0.1",
      "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1",
      "run": {
        "bundle_id": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1_bundle_r1b",
        "estimated_training_hours": 7.407,
        "planned_units": 36,
        "recorded_at": "2026-08-30T05:40:20.694905+00:00",
        "retry_of": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1-check",
        "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1",
        "run_prefix": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1b"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l1-seed78-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_bundle_fixed1024_r1b",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-08-31T17:18:35.803010+00:00",
        "retry_of": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024-full-w1",
        "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0",
        "run_prefix": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024_r1b"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l2-seed910-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-01T04:25:58.876917+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_reconciled_at": "2026-09-01T04:17:58.835128+00:00",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T03:28:33.011537+00:00",
        "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l3-seed1112-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-01T12:14:35.300277+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T12:13:26.525251+00:00",
        "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l4-seed1314-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-01T16:10:06.848920+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T16:09:04.732950+00:00",
        "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l5-seed1516-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T00:14:07.139536+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-01T22:11:00.611170+00:00",
        "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
        "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l6-seed1718-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T04:17:09.881936+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-02T04:16:01.581269+00:00",
        "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
        "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l7-seed1920-fixed1024-v1.0_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
      "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
      "run": {
        "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_bundle_fixed1024_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T08:16:55.428470+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_fixed1024_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-02T08:15:38.984875+00:00",
        "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
        "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_fixed1024_r1"
      }
    },
    {
      "decision": {
        "decision": "INVALID",
        "reason": "matrix is incomplete",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
      "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
      "run": {
        "bundle_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_bundle_lab10_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-02T20:16:38.898524+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r1-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-02T20:10:46.694057+00:00",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
        "run_prefix": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r1"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2"
      },
      "decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "run": {
        "bundle_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_bundle_lab10_r2",
        "dispatch_receipt": {
          "observed_at": "2026-09-03T01:13:15.239712+00:00",
          "path": "ai4s/archive/programs/mvcnet/research/dispatch_receipts/2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1/run_status.json",
          "remote_status": "running"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.407,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 36,
        "recorded_at": "2026-09-03T01:08:21.537253+00:00",
        "round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
        "run_prefix": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2"
      }
    },
    {
      "decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-tapr-v0.1-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-tapr-v0.1-screen-lab10-r1",
      "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-07_mvcnet_tapr_lab10_bundle_r5",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T03:04:07.182786+00:00",
          "path": "ai4s\\_work\\tapr_20260906\\remote_r5_launch\\transaction_status.json",
          "sha256": "77fe797e8493d9d1940b2899860e1b7fb2138e082993b4b573b692171f61444e",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_COMPLETE_FETCHED_VERIFIED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 9,
        "queue_time_policy": "exclude_resource_wait",
        "recorded_at": "2026-09-06T10:27:20.342317+00:00",
        "recovery_analysis": {
          "analysis_sha256": "ffd39280c1487f61cfa33a77bf352045039abc7dc9e2a33817ede1885a6c11ee",
          "device_association_review": "UNRESOLVED",
          "formal_decision_registered": false,
          "frozen_rule_result": "NO_SIGNAL",
          "independent_review": "BACKEND_UNAVAILABLE",
          "path": "ai4s/programs/mvcnet/research/tapr_r4_r5_analysis/REPORT.md",
          "r5_manifest_verified": true,
          "retained_r4_task_hashes_verified": true,
          "task_count": 45
        },
        "repair_record": "ai4s/programs/mvcnet/research/TAPR_COMPAT_REPAIR_20260906.md",
        "retained_task_units": 37,
        "retry_of": "2026-09-07_mvcnet_tapr_lab10_r4-full-w1",
        "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1",
        "run_prefix": "2026-09-07_mvcnet_tapr_lab10_r5",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_timeout_seconds": 14400,
        "transport_authorization": "用户：直接从本机通过新增的ssh [REDACTED_MACHINE]-via-ccmu链路推送实验"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-tcrd-v0.1-screen-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-tcrd-v0.1-screen-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-tcrd-v0.1-screen-lab10-r1",
      "round_id": "mvcnet-tcrd-v0.1-screen-lab10-r1",
      "run": {
        "bundle_id": "2026-09-07_mvcnet_tcrd_lab10_bundle_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T06:12:49.975982+00:00",
          "path": "ai4s/_work/tcrd_20260907/remote_launch/transaction_status.json",
          "sha256": "f5c9b4d9ad3f275cfef5cd975cf89fc6b4a0d415744db05b8c2a4ad75a120ec2",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.877,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 48,
        "recorded_at": "2026-09-07T06:10:55.172653+00:00",
        "round_id": "mvcnet-tcrd-v0.1-screen-lab10-r1",
        "run_prefix": "2026-09-07_mvcnet_tcrd_lab10_r1",
        "ssh_alias": "[REDACTED_MACHINE]"
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "source-only diagnostic observation; no performance screen or paper claim",
        "round_id": "mvcnet-vogr-d0-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-vogr-d0-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-vogr-d0-diagnostic-lab10-r1",
      "round_id": "mvcnet-vogr-d0-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-07_mvcnet_vogr_lab10_bundle_r3",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T14:00:29.987326+00:00",
          "path": "ai4s\\_work\\vogr_20260907\\remote_r3_launch\\transaction_status.json",
          "sha256": "e86120d72e756178a16cb94ac92515895d12a405d6329ab42cae14db49d422c4",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 8,
        "recorded_at": "2026-09-07T11:13:47.375902+00:00",
        "retained_task_units": 11,
        "retry_of": "2026-09-07_mvcnet_vogr_lab10_r2-full-w1",
        "round_id": "mvcnet-vogr-d0-diagnostic-lab10-r1",
        "run_prefix": "2026-09-07_mvcnet_vogr_lab10_r3",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_timeout_seconds": 14400,
        "transport_authorization": "VOGR_AUTHORIZATION.md: user confirmed one-stage 10h GPU0-9 execution"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-ocst-v0.1-screen-lab10-r1-repair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-ocst-v0.1-screen-lab10-r1-repair2",
      "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair2",
      "run": {
        "bundle_id": "2026-09-08_mvcnet_ocst_lab10_bundle_r3",
        "dispatch_receipt": {
          "observed_at": "2026-09-08T04:50:22.231840+00:00",
          "path": "ai4s/_work/ocst_20260908/r3_launch/transaction_status.json",
          "sha256": "2f137b78b8310f2e45fd3b3807170f468dc4cf959eeb9321b8e2ac18b6168872"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "new_fit_units": 61,
        "planned_units": 95,
        "recorded_at": "2026-09-08T04:46:53.855070+00:00",
        "retry_of": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
        "reused_scientific_units": 34,
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair2",
        "run_prefix": "2026-09-08_mvcnet_ocst_lab10_r3",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T04:50:22.231840+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "receipt": "ai4s/programs/mvcnet/research/OCST_R3_UPLOAD_RECEIPT_20260908.json"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T04:50:22.231840+00:00",
            "result": {
              "action": "REMOTE_ACCEPTED",
              "pid": "[REDACTED_MACHINE]"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T04:51:20.344270+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 105.12116718292236,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 105.12116718292236
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T13:37:16.569957+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 21410.546359539032,
                "queue_seconds": 10248.405418634415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 31658.951778173447
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T14:19:59.685481+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 23974.25834965706,
                "queue_seconds": 10248.405418634415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 34222.66376829147
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T16:02:43.425536+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 30138.163298606873,
                "queue_seconds": 10248.405418634415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 40386.56871724129
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T16:45:24.809343+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.01293683052,
                "queue_seconds": 10361.357925653458,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 42947.37086248398
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T17:00:00.891825+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.013247966766,
                "queue_seconds": 11238.1125934124,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 43824.125841379166
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T17:10:21.413919+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.01286959648,
                "queue_seconds": 11858.016333341599,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 44444.02920293808
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T17:19:34.123862+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32586.0128633976,
                "queue_seconds": 12410.658194303513,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 44996.67105770111
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T18:40:23.153590+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32595.588133573532,
                "queue_seconds": 17250.404087543488,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 49845.99222111702
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T19:31:12.068529+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32597.57228255272,
                "queue_seconds": 20297.505122184753,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 52895.07740473747
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T20:27:45.907260+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 32795.941015958786,
                "queue_seconds": 23493.72462296486,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": true,
                "wall_seconds": 56289.665638923645
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T02:21:44.363570+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bee4cac0704cd8c4ea7bd1873f482b70b8ce32db3fa94d7750853dadb84ee342",
                "execution_seconds": 34795.36248779297,
                "queue_seconds": 40996.55089712143,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r3-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r3",
                "waiting_for_resources": false,
                "wall_seconds": 75791.9133849144
              }
            },
            "transport_host": "[REDACTED_MACHINE]"
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "source-only readout diagnosis; no performance screen or paper claim",
        "round_id": "mvcnet-wcr-d0-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-wcr-d0-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-wcr-d0-diagnostic-lab10-r1",
      "round_id": "mvcnet-wcr-d0-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-09_mvcnet_wcr_d0_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T06:46:02.361025+00:00",
        "round_id": "mvcnet-wcr-d0-diagnostic-lab10-r1",
        "run_prefix": "2026-09-09_mvcnet_wcr_d0_lab10_r1",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T06:58:14.138556+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ca069ca67ab77643722a7b2af2d9bb8305b56cd48fb285a7b6afe093d8d20ca6",
                "execution_seconds": 153.77106404304504,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-wcr-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 153.77106404304504
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T09:33:06.035236+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ca069ca67ab77643722a7b2af2d9bb8305b56cd48fb285a7b6afe093d8d20ca6",
                "execution_seconds": 8467.830948114395,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-wcr-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 8467.830948114395
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T09:35:13.485775+00:00",
            "result": {
              "artifact_manifest_sha256": "0250b3d6566a2c42b85447a6ac7e2aca76fa0737aa48ad18a46aed9ba922ea9a",
              "contract_sha256": "ca069ca67ab77643722a7b2af2d9bb8305b56cd48fb285a7b6afe093d8d20ca6",
              "run_id": "2026-09-09_mvcnet_wcr_d0_lab10_r1-full-w1",
              "transaction_id": "mvcnet-wcr-d0-tx-20260909-r1",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "DIAGNOSTIC_SUPPORT",
        "reason": "source-only readout transfer diagnosis; no outer-target evaluation or paper claim",
        "round_id": "mvcnet-srtd-d0-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-d0-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-srtd-d0-diagnostic-lab10-r1",
      "round_id": "mvcnet-srtd-d0-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-09_mvcnet_srtd_d0_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T10:24:06.754991+00:00",
        "round_id": "mvcnet-srtd-d0-diagnostic-lab10-r1",
        "run_prefix": "2026-09-09_mvcnet_srtd_d0_lab10_r1",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T10:29:09.739314+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
                "execution_seconds": 42.35027050971985,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 42.35027050971985
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T12:56:55.507240+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
                "execution_seconds": 8907.362440347672,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 8907.362440347672
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T15:19:52.958539+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
                "execution_seconds": 14847.843437671661,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
                "waiting_for_resources": false,
                "wall_seconds": 14847.843437671661
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T15:20:03.969838+00:00",
            "result": {
              "artifact_manifest_sha256": "dd60d9ebd8ec772ce292f914e051cb5105424470dd05cc7e8fe6185e10daec97",
              "contract_sha256": "fda94a78401b1bfb2b9c2c0738569ce51d2762ddd987728d1cf2589482c63014",
              "run_id": "2026-09-09_mvcnet_srtd_d0_lab10_r1-full-w1",
              "transaction_id": "mvcnet-srtd-d0-tx-20260909-r1",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "frozen calibration transfer diagnosis; target evaluation only, no backbone training or paper claim",
        "round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-t1-diagnostic-lab10-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-srtd-t1-diagnostic-lab10-r2",
      "round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2",
      "run": {
        "bundle_id": "2026-09-10_mvcnet_srtd_t1_lab10_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T16:31:15.320402+00:00",
        "round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2",
        "run_prefix": "2026-09-10_mvcnet_srtd_t1_lab10_r2",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T16:32:47.080602+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
                "execution_seconds": 44.15142750740051,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
                "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 44.15142750740051
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T16:33:33.244523+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
                "execution_seconds": 90.32332062721252,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
                "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 90.32332062721252
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T17:10:28.891610+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
                "execution_seconds": 1377.7600412368774,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
                "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 1377.7600412368774
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T17:10:57.138986+00:00",
            "result": {
              "artifact_manifest_sha256": "965850cd247cd4fcbc773e23c1e7c8af2b93fd4eb82ea7c21b7bac48939be516",
              "contract_sha256": "83df4a6ee95a9e2089e93a22b4e80f9e1d24fa88db5823d2dd7dfc20e3594915",
              "run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r2-full-w1",
              "transaction_id": "mvcnet-srtd-t1-tx-20260910-r2",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "source-only conditional readout diagnosis; no backbone training or paper claim",
        "round_id": "mvcnet-srtd-c1-diagnostic-lab10-r1"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-c1-diagnostic-lab10-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-srtd-c1-diagnostic-lab10-r1",
      "round_id": "mvcnet-srtd-c1-diagnostic-lab10-r1",
      "run": {
        "bundle_id": "2026-09-10_mvcnet_srtd_c1_lab10_bundle_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.583,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-09T18:46:30.767717+00:00",
        "round_id": "mvcnet-srtd-c1-diagnostic-lab10-r1",
        "run_prefix": "2026-09-10_mvcnet_srtd_c1_lab10_r1",
        "transaction_operations": [
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T18:47:24.960853+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
                "execution_seconds": 9.782309532165527,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
                "waiting_for_resources": false,
                "wall_seconds": 9.782309532165527
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T18:48:32.775335+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
                "execution_seconds": 77.58704662322998,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
                "waiting_for_resources": false,
                "wall_seconds": 77.58704662322998
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T04:12:32.849376+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
                "execution_seconds": 376.78810119628906,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
                "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
                "waiting_for_resources": false,
                "wall_seconds": 376.78810119628906
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-10T04:12:51.193665+00:00",
            "result": {
              "artifact_manifest_sha256": "ca8c4d1f6b9fc62d0a19d15673d9e69b8806fd256427389d76f7d9034abfae4b",
              "contract_sha256": "ae511d3a9a1a64a73aa5f26ae758bc45821dc292b42621e692cf1cfb9d0cf865",
              "run_id": "2026-09-10_mvcnet_srtd_c1_lab10_r1-full-w1",
              "transaction_id": "mvcnet-srtd-c1-tx-20260910-r1",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "frozen S0/P0/N0 screen did not pass all paired gates; no_paper_claim",
        "round_id": "mvcnet-source-factorized-head-screen-lab10-r2"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-factorized-head-screen-lab10-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-factorized-head-screen-lab10-r2",
      "round_id": "mvcnet-source-factorized-head-screen-lab10-r2",
      "run": {
        "bundle_id": "2026-09-10_mvcnet_sfh_lab10_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.75,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-10T07:34:27.292111+00:00",
        "recovery_of": "2026-09-10_mvcnet_sfh_lab10_r1-full-w1",
        "round_id": "mvcnet-source-factorized-head-screen-lab10-r2",
        "run_prefix": "2026-09-10_mvcnet_sfh_lab10_r2",
        "transaction_operations": [
          {
            "operation": "launch",
            "recorded_at": "2026-09-10T07:45:41.281413+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T07:46:33.115174+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "706d2021dd66ebb9477b144b39aa09ccddf4788f878bf6921110da72428ee556",
                "execution_seconds": 11.236568212509155,
                "queue_seconds": 38.85790419578552,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
                "transaction_id": "mvcnet-sfh-tx-20260910-r2",
                "waiting_for_resources": true,
                "wall_seconds": 50.09447240829468
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T13:06:50.148921+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "706d2021dd66ebb9477b144b39aa09ccddf4788f878bf6921110da72428ee556",
                "execution_seconds": 8992.07553267479,
                "queue_seconds": 75.22376537322998,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
                "transaction_id": "mvcnet-sfh-tx-20260910-r2",
                "waiting_for_resources": false,
                "wall_seconds": 9067.29929804802
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-10T13:07:42.194223+00:00",
            "result": {
              "artifact_manifest_sha256": "70c09f03f9ac9fce4900727b176e5dbe61016fbed2900d7107ba7bb64e507973",
              "contract_sha256": "706d2021dd66ebb9477b144b39aa09ccddf4788f878bf6921110da72428ee556",
              "run_id": "2026-09-10_mvcnet_sfh_lab10_r2-full-w1",
              "transaction_id": "mvcnet-sfh-tx-20260910-r2",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "frozen S0/C0/P0 screen did not pass all main gates; C0-S0 cannot promote; no_paper_claim",
        "round_id": "mvcnet-energy-complementarity-screen-lab10-r3"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-energy-complementarity-screen-lab10-r3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-energy-complementarity-screen-lab10-r3",
      "round_id": "mvcnet-energy-complementarity-screen-lab10-r3",
      "run": {
        "bundle_id": "2026-09-11_mvcnet_energy_lab10_bundle_r3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 10,
        "estimated_training_hours": 0.833,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-11T09:10:36.901187+00:00",
        "recovery_of": "2026-09-11_mvcnet_energy_lab10_r2-full-w1",
        "round_id": "mvcnet-energy-complementarity-screen-lab10-r3",
        "run_prefix": "2026-09-11_mvcnet_energy_lab10_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-11T09:12:23.211665+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-11T09:13:35.753891+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T09:14:01.471254+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
                "execution_seconds": 22.393019914627075,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
                "transaction_id": "mvcnet-energy-tx-20260911-r3",
                "waiting_for_resources": false,
                "wall_seconds": 22.393019914627075
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T09:15:25.222193+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
                "execution_seconds": 106.14168882369995,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
                "transaction_id": "mvcnet-energy-tx-20260911-r3",
                "waiting_for_resources": false,
                "wall_seconds": 106.14168882369995
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T11:11:04.583373+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
                "execution_seconds": 3284.867282152176,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
                "transaction_id": "mvcnet-energy-tx-20260911-r3",
                "waiting_for_resources": false,
                "wall_seconds": 3284.867282152176
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-11T11:11:54.846236+00:00",
            "result": {
              "artifact_manifest_sha256": "0e012778c1cf7b518239b69820aab3020a928f039835ed37232852713c1a2547",
              "contract_sha256": "8e682f3e2cb6e6beea2a4436cb3e04fe425ce05984c8cc28908d09334f2b7d57",
              "run_id": "2026-09-11_mvcnet_energy_lab10_r3-full-w1",
              "transaction_id": "mvcnet-energy-tx-20260911-r3",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "endpoint": {
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -2.8564453125,
              -2.63671875,
              -2.8483072916666665,
              -2.5553385416666665,
              -2.6204427083333335,
              -2.7506510416666665,
              -1.7496744791666667,
              -2.8483072916666665,
              -2.5065104166666665
            ],
            "minimum_direction_seed_gain_pp": -14.84375,
            "overall_accuracy_gain_pp": -2.5969328703703702,
            "overall_ce_gain": 0.031767697118924555,
            "per_subject_seed": [
              {
                "accuracy_gain_pp": -2.4739583333333335,
                "ce_gain": -0.0566773529876311,
                "seed": 35,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 1.4322916666666667,
                "ce_gain": -0.051770274722436005,
                "seed": 36,
                "subject": 0
              },
              {
                "accuracy_gain_pp": -1.8229166666666667,
                "ce_gain": -0.01549290209133436,
                "seed": 35,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -2.734375,
                "ce_gain": -0.018711175718011175,
                "seed": 36,
                "subject": 1
              },
              {
                "accuracy_gain_pp": 2.0833333333333335,
                "ce_gain": 0.0062713582933244805,
                "seed": 35,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -3.2552083333333335,
                "ce_gain": -0.04760968196452925,
                "seed": 36,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -2.34375,
                "ce_gain": -0.061895373116734875,
                "seed": 35,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -3.515625,
                "ce_gain": -0.08657977209028889,
                "seed": 36,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -1.5625,
                "ce_gain": 0.08233542751600209,
                "seed": 35,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -3.255208333333333,
                "ce_gain": 0.15575661280014652,
                "seed": 36,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -0.26041666666666663,
                "ce_gain": 0.19841027621884,
                "seed": 35,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -2.4739583333333335,
                "ce_gain": 0.6814662109295778,
                "seed": 36,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -8.59375,
                "ce_gain": -0.11005384412237029,
                "seed": 35,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -10.15625,
                "ce_gain": -0.1287578805091555,
                "seed": 36,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -1.5625,
                "ce_gain": -0.047869942814525335,
                "seed": 35,
                "subject": 7
              },
              {
                "accuracy_gain_pp": 0.390625,
                "ce_gain": -0.0008152742957301395,
                "seed": 36,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -5.989583333333334,
                "ce_gain": 0.06703536613211669,
                "seed": 35,
                "subject": 8
              },
              {
                "accuracy_gain_pp": -0.6510416666666666,
                "ce_gain": 0.006776770683381339,
                "seed": 36,
                "subject": 8
              }
            ],
            "seed_accuracy_gains_pp": [
              -2.5028935185185186,
              -2.6909722222222223
            ],
            "subject_accuracy_gains_pp": [
              -0.5208333333333334,
              -2.2786458333333335,
              -0.5859375,
              -2.9296875,
              -2.4088541666666665,
              -1.3671875,
              -9.375,
              -0.5859375,
              -3.3203125000000004
            ]
          },
          "independent_subjects": 9,
          "main": {
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -2.490234375,
              -2.5390625,
              -2.44140625,
              -2.1321614583333335,
              -2.0589192708333335,
              -2.2542317708333335,
              -1.2858072916666665,
              -2.5309244791666665,
              -2.189127604166667
            ],
            "minimum_direction_seed_gain_pp": -15.364583333333334,
            "overall_accuracy_gain_pp": -2.2135416666666665,
            "overall_ce_gain": 0.027291237006719364,
            "per_subject_seed": [
              {
                "accuracy_gain_pp": -0.3906249999999998,
                "ce_gain": -0.05784724225998211,
                "seed": 35,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 0.390625,
                "ce_gain": -0.0744819784500308,
                "seed": 36,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 2.213541666666667,
                "ce_gain": 0.02560500809365429,
                "seed": 35,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -1.4322916666666665,
                "ce_gain": -0.008694865536459817,
                "seed": 36,
                "subject": 1
              },
              {
                "accuracy_gain_pp": 4.036458333333334,
                "ce_gain": 0.03445243622826405,
                "seed": 35,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -4.817708333333333,
                "ce_gain": -0.058271770671954604,
                "seed": 36,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -2.213541666666667,
                "ce_gain": -0.06575526526334619,
                "seed": 35,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -3.515625,
                "ce_gain": -0.07629402657446471,
                "seed": 36,
                "subject": 3
              },
              {
                "accuracy_gain_pp": -4.947916666666667,
                "ce_gain": 0.020132503937581925,
                "seed": 35,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -1.953125,
                "ce_gain": 0.0822841426944112,
                "seed": 36,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -2.2135416666666665,
                "ce_gain": 0.20098646829851807,
                "seed": 35,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -1.5625,
                "ce_gain": 0.6605150736566773,
                "seed": 36,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -8.854166666666668,
                "ce_gain": -0.11617185294917892,
                "seed": 35,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -10.416666666666668,
                "ce_gain": -0.13661241910160143,
                "seed": 36,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -0.5208333333333333,
                "ce_gain": -0.03819831634220677,
                "seed": 35,
                "subject": 7
              },
              {
                "accuracy_gain_pp": 1.171875,
                "ce_gain": 0.0033758646611127263,
                "seed": 36,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -4.817708333333333,
                "ce_gain": 0.09116168057992502,
                "seed": 35,
                "subject": 8
              },
              {
                "accuracy_gain_pp": 0.0,
                "ce_gain": 0.005056825120029362,
                "seed": 36,
                "subject": 8
              }
            ],
            "seed_accuracy_gains_pp": [
              -1.9675925925925926,
              -2.459490740740741
            ],
            "subject_accuracy_gains_pp": [
              1.1102230246251565e-16,
              0.3906250000000002,
              -0.39062499999999956,
              -2.8645833333333335,
              -3.4505208333333335,
              -1.8880208333333333,
              -9.635416666666668,
              0.32552083333333337,
              -2.4088541666666665
            ]
          },
          "seen_vs_last100": {
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -0.36621093749999994,
              -0.09765625000000001,
              -0.40690104166666663,
              -0.4231770833333333,
              -0.5615234375,
              -0.4964192708333333,
              -0.4638671875,
              -0.31738281249999994,
              -0.31738281249999994
            ],
            "minimum_direction_seed_gain_pp": -5.46875,
            "overall_accuracy_gain_pp": -0.38339120370370366,
            "overall_ce_gain": 0.004476460112205193,
            "per_subject_seed": [
              {
                "accuracy_gain_pp": -2.0833333333333335,
                "ce_gain": 0.0011698892723510101,
                "seed": 35,
                "subject": 0
              },
              {
                "accuracy_gain_pp": 1.0416666666666667,
                "ce_gain": 0.02271170372759479,
                "seed": 36,
                "subject": 0
              },
              {
                "accuracy_gain_pp": -4.036458333333333,
                "ce_gain": -0.04109791018498865,
                "seed": 35,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -1.3020833333333333,
                "ce_gain": -0.010016310181551358,
                "seed": 36,
                "subject": 1
              },
              {
                "accuracy_gain_pp": -1.953125,
                "ce_gain": -0.02818107793493957,
                "seed": 35,
                "subject": 2
              },
              {
                "accuracy_gain_pp": 1.5625,
                "ce_gain": 0.010662088707425355,
                "seed": 36,
                "subject": 2
              },
              {
                "accuracy_gain_pp": -0.13020833333333334,
                "ce_gain": 0.00385989214661131,
                "seed": 35,
                "subject": 3
              },
              {
                "accuracy_gain_pp": 0.0,
                "ce_gain": -0.010285745515824174,
                "seed": 36,
                "subject": 3
              },
              {
                "accuracy_gain_pp": 3.385416666666667,
                "ce_gain": 0.062202923578420166,
                "seed": 35,
                "subject": 4
              },
              {
                "accuracy_gain_pp": -1.3020833333333335,
                "ce_gain": 0.07347247010573532,
                "seed": 36,
                "subject": 4
              },
              {
                "accuracy_gain_pp": 1.953125,
                "ce_gain": -0.0025761920796780746,
                "seed": 35,
                "subject": 5
              },
              {
                "accuracy_gain_pp": -0.9114583333333334,
                "ce_gain": 0.020951137272900544,
                "seed": 36,
                "subject": 5
              },
              {
                "accuracy_gain_pp": 0.26041666666666674,
                "ce_gain": 0.00611800882680863,
                "seed": 35,
                "subject": 6
              },
              {
                "accuracy_gain_pp": 0.26041666666666663,
                "ce_gain": 0.007854538592445948,
                "seed": 36,
                "subject": 6
              },
              {
                "accuracy_gain_pp": -1.0416666666666667,
                "ce_gain": -0.009671626472318562,
                "seed": 35,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -0.78125,
                "ce_gain": -0.004191138956842866,
                "seed": 36,
                "subject": 7
              },
              {
                "accuracy_gain_pp": -1.171875,
                "ce_gain": -0.024126314447808328,
                "seed": 35,
                "subject": 8
              },
              {
                "accuracy_gain_pp": -0.6510416666666667,
                "ce_gain": 0.0017199455633519767,
                "seed": 36,
                "subject": 8
              }
            ],
            "seed_accuracy_gains_pp": [
              -0.5353009259259259,
              -0.2314814814814815
            ],
            "subject_accuracy_gains_pp": [
              -0.5208333333333334,
              -2.669270833333333,
              -0.1953125,
              -0.06510416666666667,
              1.0416666666666667,
              0.5208333333333333,
              0.2604166666666667,
              -0.9114583333333334,
              -0.9114583333333334
            ]
          }
        },
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "reason": "complete frozen six-source selection-transfer diagnostic did not pass the fixed main gate",
        "round_id": "mvcnet-source-selection-transfer-d0-lab10-r8"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-selection-transfer-d0-lab10-r8_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-selection-transfer-d0-lab10-r8",
      "round_id": "mvcnet-source-selection-transfer-d0-lab10-r8",
      "run": {
        "bundle_id": "2026-09-14_mvcnet_sstd0_lab10_bundle_r8",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 18,
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-14T15:28:04.530324+00:00",
        "retry_of": "2026-09-14_mvcnet_sstd0_lab10_r7-full-w1",
        "round_id": "mvcnet-source-selection-transfer-d0-lab10-r8",
        "run_prefix": "2026-09-14_mvcnet_sstd0_lab10_r8",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-14T15:28:30.523978+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "archive_sha256": "9d56849d0509e2cb10090f3f18a6b858c5cab6b9f6f65034085a475bf8fffdd2",
              "files": 111,
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-14T15:28:42.695209+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T15:28:58.664248+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ed8a7c71def64770486b2027a1af12d08b74f1c9fe3cf48d4d5911f16fdff21e",
                "execution_seconds": 12.328562498092651,
                "queue_seconds": 1.2366766929626465,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
                "transaction_id": "mvcnet-sstd0-tx-20260914-r8",
                "waiting_for_resources": true,
                "wall_seconds": 13.565239191055298
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T15:39:14.040736+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ed8a7c71def64770486b2027a1af12d08b74f1c9fe3cf48d4d5911f16fdff21e",
                "execution_seconds": 211.79992842674255,
                "queue_seconds": 62.43610668182373,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
                "transaction_id": "mvcnet-sstd0-tx-20260914-r8",
                "waiting_for_resources": false,
                "wall_seconds": 274.2360351085663
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-14T15:41:12.974670+00:00",
            "result": {
              "artifact_manifest_sha256": "80e5ed7587fd7bca995fe3d3153af73ca56bcc47debe85d712abb5383a18cee9",
              "contract_sha256": "ed8a7c71def64770486b2027a1af12d08b74f1c9fe3cf48d4d5911f16fdff21e",
              "run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
              "transaction_id": "mvcnet-sstd0-tx-20260914-r8",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "N0-S0": {
            "gates_passed": false,
            "loo_gains_pp": [
              0.6944444444444444,
              0.7269965277777778,
              0.4014756944444444,
              0.5967881944444444,
              0.3255208333333333,
              0.7052951388888888,
              0.6510416666666666,
              0.11935763888888891,
              1.1610243055555556
            ],
            "mean_accuracy_gain_pp": 0.5979938271604939,
            "mean_ce_gain": 0.03157671338227008,
            "minimum_pair_gain_pp": -8.159722222222221,
            "seed_gains_pp": [
              0.0,
              1.1959876543209877
            ],
            "subject_gains_pp": [
              -0.17361111111111116,
              -0.4340277777777779,
              2.170138888888889,
              0.607638888888889,
              2.7777777777777777,
              -0.2604166666666665,
              0.17361111111111094,
              4.427083333333333,
              -3.9062499999999996
            ]
          },
          "P0-N0": {
            "gates_passed": false,
            "loo_gains_pp": [
              -1.07421875,
              -1.0416666666666665,
              -0.9982638888888888,
              -0.9982638888888888,
              -0.9006076388888888,
              -1.1935763888888888,
              -1.1610243055555556,
              -0.6293402777777777,
              -1.3780381944444444
            ],
            "mean_accuracy_gain_pp": -1.0416666666666667,
            "mean_ce_gain": -0.0011569742718150046,
            "minimum_pair_gain_pp": -5.381944444444445,
            "seed_gains_pp": [
              -0.7523148148148149,
              -1.3310185185185186
            ],
            "subject_gains_pp": [
              -0.7812499999999999,
              -1.0416666666666667,
              -1.3888888888888888,
              -1.3888888888888888,
              -2.170138888888889,
              0.17361111111111105,
              -0.08680555555555558,
              -4.340277777777778,
              1.6493055555555558
            ]
          },
          "P0-S0": {
            "gates_passed": false,
            "loo_gains_pp": [
              -0.3797743055555556,
              -0.31467013888888895,
              -0.5967881944444444,
              -0.4014756944444445,
              -0.5750868055555556,
              -0.48828125000000006,
              -0.509982638888889,
              -0.509982638888889,
              -0.2170138888888889
            ],
            "mean_accuracy_gain_pp": -0.44367283950617287,
            "mean_ce_gain": 0.030419739110455077,
            "minimum_pair_gain_pp": -5.902777777777778,
            "seed_gains_pp": [
              -0.7523148148148149,
              -0.13503086419753085
            ],
            "subject_gains_pp": [
              -0.9548611111111112,
              -1.4756944444444444,
              0.78125,
              -0.7812500000000001,
              0.6076388888888888,
              -0.08680555555555547,
              0.08680555555555558,
              0.08680555555555558,
              -2.2569444444444446
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "round_id": "mvcnet-shared-subnetwork-screen-lab10-r3"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-shared-subnetwork-screen-lab10-r3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-shared-subnetwork-screen-lab10-r3",
      "round_id": "mvcnet-shared-subnetwork-screen-lab10-r3",
      "run": {
        "bundle_id": "2026-09-15_mvcnet_ssn_lab10_bundle_r3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 97,
        "estimated_training_hours": 8.083,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-15T07:06:13.012664+00:00",
        "recovery_of": "2026-09-15_mvcnet_ssn_lab10_r2-full-w1",
        "round_id": "mvcnet-shared-subnetwork-screen-lab10-r3",
        "run_prefix": "2026-09-15_mvcnet_ssn_lab10_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-15T07:06:31.311452+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-15T07:07:33.669773+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-15T07:07:46.953169+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4a390b9306d39bf8aa5021cfa4e0f812ec866a2f05bb3e96f96f13d19d79d303",
                "execution_seconds": 10.972963809967041,
                "queue_seconds": 0.8107006549835205,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
                "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 11.783664464950562
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-15T11:27:14.476911+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4a390b9306d39bf8aa5021cfa4e0f812ec866a2f05bb3e96f96f13d19d79d303",
                "execution_seconds": 7079.972918987274,
                "queue_seconds": 1.6073341369628906,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
                "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 7081.580253124237
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-15T11:28:10.801255+00:00",
            "result": {
              "artifact_manifest_sha256": "58c08e4b6ec5f40ee3f4aff8dd1745467282bb675ea62b730a123892c51cd8d2",
              "contract_sha256": "4a390b9306d39bf8aa5021cfa4e0f812ec866a2f05bb3e96f96f13d19d79d303",
              "run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
              "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r3",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "D01-D00": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.7426697530864198,
              0.7040895061728395
            ],
            "bootstrap_ce_gain_ci": [
              -0.017615773511917152,
              0.094077370563808
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": true,
            "ci_level": 95.0,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.02170138888888886,
              -0.17361111111111113,
              0.0759548611111111,
              -3.469446951953614e-17,
              -0.17361111111111113,
              -0.3363715277777778,
              -0.09765625000000003,
              0.043402777777777755,
              0.11935763888888887
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": -0.05787037037037039,
            "mean_ce_gain": 0.026108075162186925,
            "minimum_pair_gain_pp": -1.7361111111111112,
            "seed_accuracy_gains_pp": [
              -0.5594135802469136,
              0.4436728395061728
            ],
            "subject_accuracy_gains_pp": [
              -0.6944444444444444,
              0.8680555555555555,
              -1.1284722222222223,
              -0.5208333333333333,
              0.8680555555555555,
              2.170138888888889,
              0.2604166666666667,
              -0.8680555555555556,
              -1.4756944444444444
            ]
          },
          "D10-D00": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.935570987654321,
              0.6462191358024693
            ],
            "bootstrap_ce_gain_ci": [
              -0.03842189869068714,
              0.015229840241639519
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": false,
            "ci_level": 95.0,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -0.2061631944444444,
              -0.16276041666666663,
              -0.21701388888888884,
              -0.5642361111111112,
              -0.3255208333333333,
              -0.21701388888888884,
              5.204170427930421e-17,
              -0.07595486111111108,
              -0.14105902777777773
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": -0.21219135802469133,
            "mean_ce_gain": -0.010222560427125334,
            "minimum_pair_gain_pp": -3.8194444444444446,
            "seed_accuracy_gains_pp": [
              -0.1350308641975308,
              -0.28935185185185186
            ],
            "subject_accuracy_gains_pp": [
              -0.2604166666666667,
              -0.6076388888888888,
              -0.17361111111111116,
              2.604166666666667,
              0.6944444444444445,
              -0.17361111111111113,
              -1.9097222222222223,
              -1.3020833333333333,
              -0.78125
            ]
          },
          "D11-D00": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.1091820987654322,
              1.4371141975308641
            ],
            "bootstrap_ce_gain_ci": [
              -0.07475953884083085,
              0.0677195831730413
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": false,
            "ci_level": 98.33333333333333,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.10850694444444448,
              0.0759548611111111,
              0.6076388888888888,
              0.1736111111111111,
              0.24956597222222224,
              0.09765625,
              0.4014756944444444,
              0.1736111111111111,
              0.6293402777777778
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.2797067901234568,
            "mean_ce_gain": 0.00027058503454198873,
            "minimum_pair_gain_pp": -6.25,
            "seed_accuracy_gains_pp": [
              0.38580246913580246,
              0.17361111111111116
            ],
            "subject_accuracy_gains_pp": [
              1.6493055555555554,
              1.9097222222222223,
              -2.34375,
              1.1284722222222223,
              0.5208333333333333,
              1.7361111111111112,
              -0.6944444444444444,
              1.1284722222222223,
              -2.517361111111111
            ]
          },
          "D11-D01": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.6688046553497943,
              1.4018293467078236
            ],
            "bootstrap_ce_gain_ci": [
              -0.08021215276526114,
              0.017450475300456826
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": true,
            "ci_level": 98.33333333333333,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.08680555555555551,
              0.2495659722222222,
              0.5316840277777777,
              0.1736111111111111,
              0.42317708333333326,
              0.43402777777777773,
              0.4991319444444444,
              0.13020833333333331,
              0.5099826388888888
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.33757716049382713,
            "mean_ce_gain": -0.025837490127644937,
            "minimum_pair_gain_pp": -4.861111111111111,
            "seed_accuracy_gains_pp": [
              0.945216049382716,
              -0.2700617283950617
            ],
            "subject_accuracy_gains_pp": [
              2.34375,
              1.0416666666666665,
              -1.2152777777777777,
              1.6493055555555554,
              -0.3472222222222221,
              -0.4340277777777778,
              -0.9548611111111112,
              1.9965277777777777,
              -1.0416666666666667
            ]
          },
          "D11-D10": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.954861111111111,
              1.7939814814814816
            ],
            "bootstrap_ce_gain_ci": [
              -0.035860211079001586,
              0.05702133568372893
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": false,
            "ci_level": 98.33333333333333,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.31467013888888895,
              0.23871527777777785,
              0.8246527777777779,
              0.7378472222222223,
              0.5750868055555556,
              0.31467013888888895,
              0.40147569444444453,
              0.24956597222222232,
              0.7703993055555556
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.4918981481481482,
            "mean_ce_gain": 0.010493145461667321,
            "minimum_pair_gain_pp": -5.208333333333333,
            "seed_accuracy_gains_pp": [
              0.5208333333333334,
              0.462962962962963
            ],
            "subject_accuracy_gains_pp": [
              1.9097222222222223,
              2.517361111111111,
              -2.170138888888889,
              -1.4756944444444442,
              -0.17361111111111094,
              1.9097222222222223,
              1.215277777777778,
              2.4305555555555554,
              -1.7361111111111112
            ]
          },
          "interaction": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.42438271604938266,
              1.6010802469135803
            ],
            "bootstrap_ce_gain_ci": [
              -0.05828274247145702,
              0.0210623603943979
            ],
            "bootstrap_replicates": 20000,
            "ce_tradeoff": true,
            "ci_level": 95.0,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              0.29296875,
              0.4123263888888889,
              0.7486979166666666,
              0.7378472222222222,
              0.7486979166666666,
              0.6510416666666666,
              0.4991319444444444,
              0.20616319444444442,
              0.6510416666666666
            ],
            "material_stable": false,
            "mean_accuracy_gain_pp": 0.5497685185185185,
            "mean_ce_gain": -0.01561492970051961,
            "minimum_pair_gain_pp": -5.034722222222222,
            "seed_accuracy_gains_pp": [
              1.0802469135802468,
              0.01929012345679014
            ],
            "subject_accuracy_gains_pp": [
              2.6041666666666665,
              1.6493055555555554,
              -1.0416666666666665,
              -0.9548611111111109,
              -1.0416666666666667,
              -0.2604166666666667,
              0.9548611111111112,
              3.298611111111111,
              -0.2604166666666667
            ]
          }
        },
        "contribution_map": {
          "D01-D00": "none",
          "D10-D00": "none",
          "D11-D00": "none",
          "D11-D01": "none",
          "D11-D10": "none",
          "interaction": "none"
        },
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r3"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-contrastive-factorial-diagnostic-lab10-r3_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-contrastive-factorial-diagnostic-lab10-r3",
      "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r3",
      "run": {
        "bundle_id": "2026-09-15_mvcnet_ccf_lab10_bundle_r3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 136,
        "estimated_training_hours": 8.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 149,
        "recorded_at": "2026-09-16T04:01:08.957913+00:00",
        "recovery_of": "2026-09-15_mvcnet_ccf_lab10_r2a-full-w1",
        "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r3",
        "run_prefix": "2026-09-15_mvcnet_ccf_lab10_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-16T04:01:19.061054+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-16T04:07:17.173026+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T04:07:25.059214+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 4.572739362716675,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 4.572739362716675
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T06:04:06.645753+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 4720.632656574249,
                "queue_seconds": 2285.6753590106964,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 7006.308015584946
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T10:45:53.471731+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.470905303955,
                "queue_seconds": 5608.437703132629,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 23910.908608436584
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T10:48:34.144352+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.47124838829,
                "queue_seconds": 5769.123576402664,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 24071.594824790955
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T11:56:54.000394+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.47284221649,
                "queue_seconds": 9869.011158943176,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 28171.484001159668
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T15:00:08.517358+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.472361326218,
                "queue_seconds": 20863.918405056,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 39166.39076638222
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T16:36:56.898000+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.471775770187,
                "queue_seconds": 26669.953315734863,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 44972.42509150505
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T18:02:35.136098+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 18302.4728243351,
                "queue_seconds": 31808.312581539154,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": true,
                "wall_seconds": 50110.78540587425
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-17T03:37:59.160938+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
                "execution_seconds": 22236.9811770916,
                "queue_seconds": 32686.180792331696,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
                "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
                "waiting_for_resources": false,
                "wall_seconds": 54923.161969423294
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-17T03:45:15.995606+00:00",
            "result": {
              "artifact_manifest_sha256": "eca0c136bdea92106a1ec58189c561fb429e1da27e85a79dad32588d34cf4126",
              "contract_sha256": "632ffeef9f8853ebfe35542cc645f6e990262d8cb9e2aef4a80fbd5157582483",
              "run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
              "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r3",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "N0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -3.423996913580247,
              0.14467592592592593
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260917,
            "ce_gain_nonnegative": false,
            "ci_level": 95.0,
            "direction": "descriptive",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              -1.26953125,
              -1.3780381944444444,
              -1.5082465277777777,
              -1.3020833333333333,
              -1.3237847222222223,
              -1.2261284722222223,
              -1.4865451388888888,
              -1.3888888888888888,
              -0.22786458333333331
            ],
            "mean_accuracy_gain_pp": -1.2345679012345678,
            "mean_ce_gain": -0.021747564294052793,
            "seed_accuracy_gains_pp": [
              -1.7939814814814816,
              -0.6751543209876544
            ],
            "subject_accuracy_gains_pp": [
              -0.954861111111111,
              -0.08680555555555558,
              0.954861111111111,
              -0.6944444444444444,
              -0.5208333333333333,
              -1.3020833333333333,
              0.78125,
              0.0,
              -9.288194444444445
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.6847993827160493,
              3.607253086419753
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260917,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "loo_accuracy_gains_pp": [
              1.0308159722222223,
              1.4539930555555556,
              1.0633680555555556,
              1.0308159722222223,
              0.9765625,
              1.2369791666666667,
              1.1827256944444444,
              1.2478298611111112,
              0.06510416666666671
            ],
            "mean_accuracy_gain_pp": 1.0320216049382716,
            "mean_ce_gain": -0.030486518824137967,
            "seed_accuracy_gains_pp": [
              1.6396604938271604,
              0.42438271604938277
            ],
            "subject_accuracy_gains_pp": [
              1.0416666666666667,
              -2.34375,
              0.78125,
              1.0416666666666667,
              1.4756944444444444,
              -0.6076388888888888,
              -0.17361111111111094,
              -0.6944444444444444,
              8.76736111111111
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.1670524691358024,
              0.6944444444444445
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260917,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.23871527777777773,
              0.07595486111111113,
              -0.4448784722222222,
              -0.27126736111111105,
              -0.3472222222222222,
              0.010850694444444503,
              -0.3038194444444444,
              -0.14105902777777773,
              -0.16276041666666663
            ],
            "mean_accuracy_gain_pp": -0.20254629629629625,
            "mean_ce_gain": -0.052234083118190756,
            "seed_accuracy_gains_pp": [
              -0.15432098765432098,
              -0.2507716049382716
            ],
            "subject_accuracy_gains_pp": [
              0.08680555555555558,
              -2.4305555555555554,
              1.7361111111111112,
              0.3472222222222223,
              0.9548611111111112,
              -1.9097222222222223,
              0.6076388888888888,
              -0.6944444444444444,
              -0.5208333333333333
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "interpretation_boundary": "selection-used discovery only; no default protocol or paper claim",
        "round_id": "mvcnet-cross-objective-collision-screen-lab10-r8"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-objective-collision-screen-lab10-r8_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cross-objective-collision-screen-lab10-r8",
      "round_id": "mvcnet-cross-objective-collision-screen-lab10-r8",
      "run": {
        "bundle_id": "2026-09-17_mvcnet_coc_lab10_bundle_r8",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 56,
        "estimated_training_hours": 3.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 112,
        "recorded_at": "2026-09-19T07:43:26.307662+00:00",
        "recovery_of": "2026-09-17_mvcnet_coc_lab10_r7-full-w1",
        "round_id": "mvcnet-cross-objective-collision-screen-lab10-r8",
        "run_prefix": "2026-09-17_mvcnet_coc_lab10_r8",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-19T07:44:32.295734+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-19T07:44:34.672438+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T07:45:01.856963+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 24.91859006881714,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 24.91859006881714
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T08:15:02.197883+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 1336.66539645195,
                "queue_seconds": 488.6252529621124,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 1825.2906494140625
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T10:49:07.612905+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 2896.700206756592,
                "queue_seconds": 8172.53889298439,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": true,
                "wall_seconds": 11069.239099740982
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T14:14:43.618841+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 3067.3624591827393,
                "queue_seconds": 20338.647734880447,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": true,
                "wall_seconds": 23406.010194063187
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T15:44:52.499988+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "diagnostic",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 3604.545350790024,
                "queue_seconds": 25210.469210863113,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": true,
                "wall_seconds": 28815.014561653137
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T16:51:23.053758+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 4864.8332986831665,
                "queue_seconds": 25542.590287685394,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 30407.42358636856
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T17:45:54.269884+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
                "execution_seconds": 4864.8332986831665,
                "queue_seconds": 25542.590287685394,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
                "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
                "waiting_for_resources": false,
                "wall_seconds": 30407.42358636856
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-19T17:58:16.976417+00:00",
            "result": {
              "artifact_manifest_sha256": "09361ad755c752f77b130b07c0f9fb8c9cc495eed88b62939b44dabd9116e995",
              "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
              "verified": true
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-19T17:59:21.790968+00:00",
            "result": {
              "artifact_manifest_sha256": "09361ad755c752f77b130b07c0f9fb8c9cc495eed88b62939b44dabd9116e995",
              "contract_sha256": "5814414916aed7d1066bcd30affb974494de5a78af788da0f70e08dafb564b2a",
              "run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
              "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r8",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "C0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.8584104938271605,
              1.707175925925926
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.4231770833333333,
              0.5750868055555556,
              0.7703993055555556,
              0.4123263888888889,
              0.3146701388888889,
              0.5099826388888888,
              0.14105902777777773,
              0.8138020833333334,
              0.20616319444444442
            ],
            "mean_accuracy_gain_pp": 0.46296296296296297,
            "mean_ce_gain": 0.011149484206088764,
            "seed_accuracy_gains_pp": [
              0.9645061728395061,
              -0.03858024691358023
            ],
            "subject_accuracy_gains_pp": [
              0.78125,
              -0.43402777777777773,
              -1.996527777777778,
              0.8680555555555556,
              1.6493055555555554,
              0.08680555555555547,
              3.0381944444444446,
              -2.34375,
              2.517361111111111
            ]
          },
          "N0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.4564043209876543,
              0.5883487654320987
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.4448784722222222,
              -0.6510416666666666,
              -0.4774305555555555,
              -0.4774305555555555,
              -0.010850694444444461,
              -0.3797743055555555,
              -0.2712673611111111,
              -0.43402777777777773,
              -0.23871527777777773
            ],
            "mean_accuracy_gain_pp": -0.3761574074074074,
            "mean_ce_gain": -0.015178489716008757,
            "seed_accuracy_gains_pp": [
              -1.2924382716049383,
              0.5401234567901234
            ],
            "subject_accuracy_gains_pp": [
              0.1736111111111111,
              1.8229166666666665,
              0.4340277777777778,
              0.4340277777777777,
              -3.2986111111111107,
              -0.3472222222222222,
              -1.2152777777777777,
              0.08680555555555552,
              -1.4756944444444444
            ]
          },
          "N0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.0321421682098766,
              1.089891975308642
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.021701388888888964,
              -0.07595486111111117,
              0.29296874999999994,
              -0.06510416666666673,
              0.3038194444444444,
              0.13020833333333326,
              -0.13020833333333343,
              0.3797743055555555,
              -0.032552083333333384
            ],
            "mean_accuracy_gain_pp": 0.0868055555555555,
            "mean_ce_gain": -0.004029005509919994,
            "seed_accuracy_gains_pp": [
              -0.32793209876543217,
              0.5015432098765432
            ],
            "subject_accuracy_gains_pp": [
              0.9548611111111112,
              1.3888888888888888,
              -1.5625,
              1.3020833333333333,
              -1.6493055555555558,
              -0.26041666666666663,
              1.8229166666666667,
              -2.2569444444444446,
              1.0416666666666665
            ]
          },
          "P0-C0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.9483024691358024,
              1.7169415509259331
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              -0.05425347222222221,
              -0.04340277777777776,
              -0.7161458333333334,
              -0.35807291666666663,
              0.22786458333333337,
              -0.4991319444444444,
              0.18446180555555558,
              -0.4448784722222222,
              0.054253472222222265
            ],
            "mean_accuracy_gain_pp": -0.18325617283950615,
            "mean_ce_gain": -0.04262437858586407,
            "seed_accuracy_gains_pp": [
              0.17361111111111108,
              -0.5401234567901234
            ],
            "subject_accuracy_gains_pp": [
              -1.2152777777777777,
              -1.3020833333333333,
              4.079861111111112,
              1.2152777777777777,
              -3.4722222222222223,
              2.34375,
              -3.125,
              1.909722222222222,
              -2.0833333333333335
            ]
          },
          "P0-N0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -1.3213734567901234,
              1.7746913580246912
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.390625,
              0.6076388888888888,
              -0.23871527777777776,
              0.11935763888888887,
              0.23871527777777776,
              -0.11935763888888892,
              0.45572916666666663,
              -0.010850694444444475,
              0.29296875
            ],
            "mean_accuracy_gain_pp": 0.1929012345679012,
            "mean_ce_gain": -0.027445888869855314,
            "seed_accuracy_gains_pp": [
              1.4660493827160495,
              -1.0802469135802468
            ],
            "subject_accuracy_gains_pp": [
              -1.3888888888888888,
              -3.125,
              3.645833333333333,
              0.78125,
              -0.17361111111111116,
              2.6909722222222223,
              -1.9097222222222223,
              1.8229166666666667,
              -0.6076388888888888
            ]
          },
          "P0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.8294753086419753,
              1.417824074074074
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260920,
            "ce_gain_nonnegative": false,
            "ci_level": 97.5,
            "direction": "none",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.368923611111111,
              0.5316840277777777,
              0.05425347222222214,
              0.05425347222222214,
              0.5425347222222221,
              0.01085069444444435,
              0.3255208333333332,
              0.368923611111111,
              0.2604166666666666
            ],
            "mean_accuracy_gain_pp": 0.2797067901234567,
            "mean_ce_gain": -0.03147489437977531,
            "seed_accuracy_gains_pp": [
              1.1381172839506173,
              -0.5787037037037037
            ],
            "subject_accuracy_gains_pp": [
              -0.4340277777777778,
              -1.7361111111111112,
              2.083333333333333,
              2.083333333333333,
              -1.8229166666666667,
              2.4305555555555554,
              -0.08680555555555558,
              -0.4340277777777777,
              0.4340277777777777
            ]
          }
        },
        "decision": "NO_SIGNAL",
        "descriptive_contrasts": [
          "N0-S0",
          "C0-S0",
          "N0-C0"
        ],
        "primary_contrasts": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "round_id": "mvcnet-dual-atom-screen-lab10-r4"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-dual-atom-screen-lab10-r4_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-dual-atom-screen-lab10-r4",
      "round_id": "mvcnet-dual-atom-screen-lab10-r4",
      "run": {
        "bundle_id": "2026-09-24_mvcnet_mv03_lab10_bundle_r4",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 1,
        "estimated_training_hours": 0.062,
        "execution_mode": "agent_managed",
        "executor_id": "lab10",
        "planned_units": 149,
        "recorded_at": "2026-09-24T01:40:59.804767+00:00",
        "retry_of": "2026-09-23_mvcnet_mv03_lab10_r3-full-w1",
        "round_id": "mvcnet-dual-atom-screen-lab10-r4",
        "run_prefix": "2026-09-24_mvcnet_mv03_lab10_r4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T01:41:19.642897+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T01:41:20.743055+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T01:41:33.191371+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "00283c8161394537060b277a1abdc92d37884528fd80ec4bcb3d3617b3debe81",
                "execution_seconds": 8.894522905349731,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
                "transaction_id": "mvcnet-dual-atom-tx-20260924-r4",
                "waiting_for_resources": false,
                "wall_seconds": 8.894522905349731
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T01:43:07.296272+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "00283c8161394537060b277a1abdc92d37884528fd80ec4bcb3d3617b3debe81",
                "execution_seconds": 45.561349868774414,
                "queue_seconds": 9.631254196166992,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
                "transaction_id": "mvcnet-dual-atom-tx-20260924-r4",
                "waiting_for_resources": false,
                "wall_seconds": 55.192604064941406
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-24T01:44:07.662370+00:00",
            "result": {
              "artifact_manifest_sha256": "417737db7572bb6279f224ef1cfe9aa442342c587b4c62536392d1034930fe8f",
              "contract_sha256": "00283c8161394537060b277a1abdc92d37884528fd80ec4bcb3d3617b3debe81",
              "run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
              "transaction_id": "mvcnet-dual-atom-tx-20260924-r4",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "aggregate": {
          "N0-S0": {
            "bootstrap_accuracy_gain_pp_ci": [
              -0.81030574845679,
              0.5304783950617284
            ],
            "bootstrap_replicates": 20000,
            "bootstrap_seed": 20260924,
            "ce_gain_nonnegative": true,
            "ci_level": 97.5,
            "direction": "descriptive",
            "gates_passed": false,
            "harm_below_minus5pp_subjects": 0,
            "loo_accuracy_gains_pp": [
              0.0217013888888889,
              -0.10850694444444445,
              -0.23871527777777776,
              -0.13020833333333331,
              -0.10850694444444445,
              -0.16276041666666666,
              -0.1736111111111111,
              -0.2495659722222222,
              -0.4123263888888889
            ],
   
```
