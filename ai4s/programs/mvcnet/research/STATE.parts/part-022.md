# State 阅读分段 22

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`183c062a8c9c5a6b4a6bc7554c4adc8e66066216f7a682d968aceb93a354d70a`。UTF-8 字节范围：[10500000, 11000000) / 32496320。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
6,
                    "T_L": 0.8166666666666667,
                    "T_R": 0.9491525423728814,
                    "U-C": 0.0,
                    "U-D2": -3.361344537815126,
                    "U-H": -5.042016806722689,
                    "U-M4": 0.0,
                    "U-P": -2.5210084033613445,
                    "U-R": 2.5210084033613445,
                    "U-T": -7.563025210084033,
                    "U_ACC": 80.67226890756302,
                    "U_AUC": 0.8415254237288136,
                    "U_F1": 0.8053481260223313,
                    "U_Kappa": 0.612926035921369,
                    "U_L": 0.8833333333333333,
                    "U_R": 0.7288135593220338,
                    "augmentation": 3.7815126050420167,
                    "bn": -1.2605042016806722,
                    "mirror_x_temporal": -2.5210084033613445
                  }
                },
                {
                  "costs": {
                    "C": [
                      31.966,
                      189,
                      false,
                      2
                    ],
                    "D2": [
                      52.856,
                      1573,
                      false,
                      3
                    ],
                    "H": [
                      56.37,
                      1573,
                      false,
                      8
                    ],
                    "R": [
                      35.007,
                      183,
                      false,
                      9
                    ],
                    "T": [
                      60.51,
                      1573,
                      false,
                      4
                    ],
                    "U": [
                      36.121,
                      315,
                      false,
                      8
                    ]
                  },
                  "outer": 1,
                  "pairs": {
                    "C vs M4 A": {
                      "fixed": 0,
                      "left": 35,
                      "lost": 0,
                      "n": 50,
                      "right": 35
                    },
                    "C vs M4 B": {
                      "fixed": 0,
                      "left": 37,
                      "lost": 0,
                      "n": 50,
                      "right": 37
                    },
                    "C vs M4 all": {
                      "fixed": 0,
                      "left": 72,
                      "lost": 0,
                      "n": 100,
                      "right": 72
                    },
                    "C vs U A": {
                      "fixed": 0,
                      "left": 35,
                      "lost": 0,
                      "n": 50,
                      "right": 35
                    },
                    "C vs U B": {
                      "fixed": 1,
                      "left": 37,
                      "lost": 0,
                      "n": 50,
                      "right": 36
                    },
                    "C vs U all": {
                      "fixed": 1,
                      "left": 72,
                      "lost": 0,
                      "n": 100,
                      "right": 71
                    },
                    "D2 vs C A": {
                      "fixed": 11,
                      "left": 42,
                      "lost": 4,
                      "n": 50,
                      "right": 35
                    },
                    "D2 vs C B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "D2 vs C all": {
                      "fixed": 17,
                      "left": 82,
                      "lost": 7,
                      "n": 100,
                      "right": 72
                    },
                    "D2 vs H A": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "D2 vs H B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "D2 vs H all": {
                      "fixed": 1,
                      "left": 82,
                      "lost": 2,
                      "n": 100,
                      "right": 83
                    },
                    "D2 vs M4 A": {
                      "fixed": 11,
                      "left": 42,
                      "lost": 4,
                      "n": 50,
                      "right": 35
                    },
                    "D2 vs M4 B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "D2 vs M4 all": {
                      "fixed": 17,
                      "left": 82,
                      "lost": 7,
                      "n": 100,
                      "right": 72
                    },
                    "D2 vs U A": {
                      "fixed": 11,
                      "left": 42,
                      "lost": 4,
                      "n": 50,
                      "right": 35
                    },
                    "D2 vs U B": {
                      "fixed": 7,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 36
                    },
                    "D2 vs U all": {
                      "fixed": 18,
                      "left": 82,
                      "lost": 7,
                      "n": 100,
                      "right": 71
                    },
                    "H vs C A": {
                      "fixed": 10,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 35
                    },
                    "H vs C B": {
                      "fixed": 6,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "H vs C all": {
                      "fixed": 16,
                      "left": 83,
                      "lost": 5,
                      "n": 100,
                      "right": 72
                    },
                    "H vs M4 A": {
                      "fixed": 10,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 35
                    },
                    "H vs M4 B": {
                      "fixed": 6,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "H vs M4 all": {
                      "fixed": 16,
                      "left": 83,
                      "lost": 5,
                      "n": 100,
                      "right": 72
                    },
                    "H vs U A": {
                      "fixed": 10,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 35
                    },
                    "H vs U B": {
                      "fixed": 7,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "H vs U all": {
                      "fixed": 17,
                      "left": 83,
                      "lost": 5,
                      "n": 100,
                      "right": 71
                    },
                    "P vs C A": {
                      "fixed": 10,
                      "left": 41,
                      "lost": 4,
                      "n": 50,
                      "right": 35
                    },
                    "P vs C B": {
                      "fixed": 7,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 37
                    },
                    "P vs C all": {
                      "fixed": 17,
                      "left": 81,
                      "lost": 8,
                      "n": 100,
                      "right": 72
                    },
                    "P vs D2 A": {
                      "fixed": 1,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "P vs D2 B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "P vs D2 all": {
                      "fixed": 3,
                      "left": 81,
                      "lost": 4,
                      "n": 100,
                      "right": 82
                    },
                    "P vs H A": {
                      "fixed": 0,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "P vs H B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "P vs H all": {
                      "fixed": 1,
                      "left": 81,
                      "lost": 3,
                      "n": 100,
                      "right": 83
                    },
                    "P vs M4 A": {
                      "fixed": 10,
                      "left": 41,
                      "lost": 4,
                      "n": 50,
                      "right": 35
                    },
                    "P vs M4 B": {
                      "fixed": 7,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 37
                    },
                    "P vs M4 all": {
                      "fixed": 17,
                      "left": 81,
                      "lost": 8,
                      "n": 100,
                      "right": 72
                    },
                    "P vs R A": {
                      "fixed": 6,
                      "left": 41,
                      "lost": 5,
                      "n": 50,
                      "right": 40
                    },
                    "P vs R B": {
                      "fixed": 3,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 40
                    },
                    "P vs R all": {
                      "fixed": 9,
                      "left": 81,
                      "lost": 8,
                      "n": 100,
                      "right": 80
                    },
                    "P vs T A": {
                      "fixed": 0,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 44
                    },
                    "P vs T B": {
                      "fixed": 4,
                      "left": 40,
                      "lost": 5,
                      "n": 50,
                      "right": 41
                    },
                    "P vs T all": {
                      "fixed": 4,
                      "left": 81,
                      "lost": 8,
                      "n": 100,
                      "right": 85
                    },
                    "P vs U A": {
                      "fixed": 10,
                      "left": 41,
                      "lost": 4,
                      "n": 50,
                      "right": 35
                    },
                    "P vs U B": {
                      "fixed": 8,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 36
                    },
                    "P vs U all": {
                      "fixed": 18,
                      "left": 81,
                      "lost": 8,
                      "n": 100,
                      "right": 71
                    },
                    "R vs C A": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 35
                    },
                    "R vs C B": {
                      "fixed": 4,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "R vs C all": {
                      "fixed": 9,
                      "left": 80,
                      "lost": 1,
                      "n": 100,
                      "right": 72
                    },
                    "R vs D2 A": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 7,
                      "n": 50,
                      "right": 42
                    },
                    "R vs D2 B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "R vs D2 all": {
                      "fixed": 7,
                      "left": 80,
                      "lost": 9,
                      "n": 100,
                      "right": 82
                    },
                    "R vs H A": {
                      "fixed": 4,
                      "left": 40,
                      "lost": 6,
                      "n": 50,
                      "right": 42
                    },
                    "R vs H B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "R vs H all": {
                      "fixed": 5,
                      "left": 80,
                      "lost": 8,
                      "n": 100,
                      "right": 83
                    },
                    "R vs M4 A": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 35
                    },
                    "R vs M4 B": {
                      "fixed": 4,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "R vs M4 all": {
                      "fixed": 9,
                      "left": 80,
                      "lost": 1,
                      "n": 100,
                      "right": 72
                    },
                    "R vs U A": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 35
                    },
                    "R vs U B": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 36
                    },
                    "R vs U all": {
                      "fixed": 10,
                      "left": 80,
                      "lost": 1,
                      "n": 100,
                      "right": 71
                    },
                    "T vs C A": {
                      "fixed": 11,
                      "left": 44,
                      "lost": 2,
                      "n": 50,
                      "right": 35
                    },
                    "T vs C B": {
                      "fixed": 7,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "T vs C all": {
                      "fixed": 18,
                      "left": 85,
                      "lost": 5,
                      "n": 100,
                      "right": 72
                    },
                    "T vs D2 A": {
                      "fixed": 3,
                      "left": 44,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "T vs D2 B": {
                      "fixed": 4,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 40
                    },
                    "T vs D2 all": {
                      "fixed": 7,
                      "left": 85,
                      "lost": 4,
                      "n": 100,
                      "right": 82
                    },
                    "T vs H A": {
                      "fixed": 2,
                      "left": 44,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "T vs H B": {
                      "fixed": 3,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 41
                    },
                    "T vs H all": {
                      "fixed": 5,
                      "left": 85,
                      "lost": 3,
                      "n": 100,
                      "right": 83
                    },
                    "T vs M4 A": {
                      "fixed": 11,
                      "left": 44,
                      "lost": 2,
                      "n": 50,
                      "right": 35
                    },
                    "T vs M4 B": {
                      "fixed": 7,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "T vs M4 all": {
                      "fixed": 18,
                      "left": 85,
                      "lost": 5,
                      "n": 100,
                      "right": 72
                    },
                    "T vs R A": {
                      "fixed": 7,
                      "left": 44,
                      "lost": 3,
                      "n": 50,
                      "right": 40
                    },
                    "T vs R B": {
                      "fixed": 3,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "T vs R all": {
                      "fixed": 10,
                      "left": 85,
                      "lost": 5,
                      "n": 100,
                      "right": 80
                    },
                    "T vs U A": {
                      "fixed": 11,
                      "left": 44,
                      "lost": 2,
                      "n": 50,
                      "right": 35
                    },
                    "T vs U B": {
                      "fixed": 7,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "T vs U all": {
                      "fixed": 18,
                      "left": 85,
                      "lost": 4,
                      "n": 100,
                      "right": 71
                    },
                    "U vs M4 A": {
                      "fixed": 0,
                      "left": 35,
                      "lost": 0,
                      "n": 50,
                      "right": 35
                    },
                    "U vs M4 B": {
                      "fixed": 0,
                      "left": 36,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "U vs M4 all": {
                      "fixed": 0,
                      "left": 71,
                      "lost": 1,
                      "n": 100,
                      "right": 72
                    }
                  },
                  "seed": 4,
                  "stats": {
                    "C": {
                      "ACC": 72.0,
                      "AUC": 0.8252,
                      "F1": 0.7083333333333334,
                      "Kappa": 0.43999999999999995,
                      "L": 0.52,
                      "R": 0.92
                    },
                    "D2": {
                      "ACC": 82.0,
                      "AUC": 0.8884,
                      "F1": 0.8193496587715776,
                      "Kappa": 0.6399999999999999,
                      "L": 0.76,
                      "R": 0.88
                    },
                    "H": {
                      "ACC": 83.0,
                      "AUC": 0.8964,
                      "F1": 0.8286117552172598,
                      "Kappa": 0.6599999999999999,
                      "L": 0.74,
                      "R": 0.92
                    },
                    "M4": {
                      "ACC": 72.0,
                      "AUC": 0.8188,
                      "F1": 0.7083333333333334,
                      "Kappa": 0.43999999999999995,
                      "L": 0.52,
                      "R": 0.92
                    },
                    "P": {
                      "ACC": 81.0,
                      "AUC": 0.8868,
                      "F1": 0.8095238095238095,
                      "Kappa": 0.6200000000000001,
                      "L": 0.76,
                      "R": 0.86
                    },
                    "R": {
                      "ACC": 80.0,
                      "AUC": 0.8812,
                      "F1": 0.797979797979798,
                      "Kappa": 0.6000000000000001,
                      "L": 0.7,
                      "R": 0.9
                    },
                    "T": {
                      "ACC": 85.0,
                      "AUC": 0.9292,
                      "F1": 0.8487750781328763,
                      "Kappa": 0.7,
                      "L": 0.76,
                      "R": 0.94
                    },
                    "U": {
                      "ACC": 71.0,
                      "AUC": 0.8152,
                      "F1": 0.69662098545873,
                      "Kappa": 0.41999999999999993,
                      "L": 0.5,
                      "R": 0.92
                    }
                  },
                  "values": {
                    "C-D2": -10.0,
                    "C-H": -11.0,
                    "C-M4": 0.0,
                    "C-P": -9.0,
                    "C-R": -8.0,
                    "C-T": -13.0,
                    "C-U": 1.0,
                    "C_ACC": 72.0,
                    "C_AUC": 0.8252,
                    "C_F1": 0.7083333333333334,
                    "C_Kappa": 0.43999999999999995,
                    "C_L": 0.52,
                    "C_R": 0.92,
                    "D2-C": 10.0,
                    "D2-H": -1.0,
                    "D2-M4": 10.0,
                    "D2-P": 1.0,
                    "D2-R": 2.0,
                    "D2-T": -3.0,
                    "D2-U": 11.0,
                    "D2_ACC": 82.0,
                    "D2_AUC": 0.8884,
                    "D2_F1": 0.8193496587715776,
                    "D2_Kappa": 0.6399999999999999,
                    "D2_L": 0.76,
                    "D2_R": 0.88,
                    "H-C": 11.0,
                    "H-D2": 1.0,
                    "H-M4": 11.0,
                    "H-P": 2.0,
                    "H-R": 3.0,
                    "H-T": -2.0,
                    "H-U": 12.0,
                    "H_ACC": 83.0,
                    "H_AUC": 0.8964,
                    "H_F1": 0.8286117552172598,
                    "H_Kappa": 0.6599999999999999,
                    "H_L": 0.74,
                    "H_R": 0.92,
                    "I": -3.0,
                    "M4-C": 0.0,
                    "M4-D2": -10.0,
                    "M4-H": -11.0,
                    "M4-P": -9.0,
                    "M4-R": -8.0,
                    "M4-T": -13.0,
                    "M4-U": 1.0,
                    "M4_ACC": 72.0,
                    "M4_AUC": 0.8188,
                    "M4_F1": 0.7083333333333334,
                    "M4_Kappa": 0.43999999999999995,
                    "M4_L": 0.52,
                    "M4_R": 0.92,
                    "P-C": 9.0,
                    "P-D2": -1.0,
                    "P-H": -2.0,
                    "P-M4": 9.0,
                    "P-R": 1.0,
                    "P-T": -4.0,
                    "P-U": 10.0,
                    "P_ACC": 81.0,
                    "P_AUC": 0.8868,
                    "P_F1": 0.8095238095238095,
                    "P_Kappa": 0.6200000000000001,
                    "P_L": 0.76,
                    "P_R": 0.86,
                    "R-C": 8.0,
                    "R-D2": -2.0,
                    "R-H": -3.0,
                    "R-M4": 8.0,
                    "R-P": -1.0,
                    "R-T": -5.0,
                    "R-U": 9.0,
                    "R_ACC": 80.0,
                    "R_AUC": 0.8812,
                    "R_F1": 0.797979797979798,
                    "R_Kappa": 0.6000000000000001,
                    "R_L": 0.7,
                    "R_R": 0.9,
                    "T-C": 13.0,
                    "T-D2": 3.0,
                    "T-H": 2.0,
                    "T-M4": 13.0,
                    "T-P": 4.0,
                    "T-R": 5.0,
                    "T-U": 14.0,
                    "T_ACC": 85.0,
                    "T_AUC": 0.9292,
                    "T_F1": 0.8487750781328763,
                    "T_Kappa": 0.7,
                    "T_L": 0.76,
                    "T_R": 0.94,
                    "U-C": -1.0,
                    "U-D2": -11.0,
                    "U-H": -12.0,
                    "U-M4": -1.0,
                    "U-P": -10.0,
                    "U-R": -9.0,
                    "U-T": -14.0,
                    "U_ACC": 71.0,
                    "U_AUC": 0.8152,
                    "U_F1": 0.69662098545873,
                    "U_Kappa": 0.41999999999999993,
                    "U_L": 0.5,
                    "U_R": 0.92,
                    "augmentation": 10.5,
                    "bn": -0.5,
                    "mirror_x_temporal": -12.0
                  }
                },
                {
                  "costs": {
                    "C": [
                      50.02,
                      1573,
                      false,
                      7
                    ],
                    "D2": [
                      48.293,
                      1573,
                      false,
                      5
                    ],
                    "H": [
                      48.496,
                      1573,
                      false,
                      2
                    ],
                    "R": [
                      36.204,
                      989,
                      false,
                      6
                    ],
                    "T": [
                      47.155,
                      1573,
                      false,
                      8
                    ],
                    "U": [
                      53.814,
                      1573,
                      false,
                      3
                    ]
                  },
                  "outer": 2,
                  "pairs": {
                    "C vs M4 A": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "C vs M4 B": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 0,
                      "n": 50,
                      "right": 44
                    },
                    "C vs M4 all": {
                      "fixed": 4,
                      "left": 93,
                      "lost": 1,
                      "n": 100,
                      "right": 90
                    },
                    "C vs U A": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "C vs U B": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 0,
                      "n": 50,
                      "right": 44
                    },
                    "C vs U all": {
                      "fixed": 4,
                      "left": 93,
                      "lost": 1,
                      "n": 100,
                      "right": 90
                    },
                    "D2 vs C A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 47
                    },
                    "D2 vs C B": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 6,
                      "n": 50,
                      "right": 46
                    },
                    "D2 vs C all": {
                      "fixed": 6,
                      "left": 93,
                      "lost": 6,
                      "n": 100,
                      "right": 93
                    },
                    "D2 vs H A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 50
                    },
                    "D2 vs H B": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "D2 vs H all": {
                      "fixed": 3,
                      "left": 93,
                      "lost": 0,
                      "n": 100,
                      "right": 90
                    },
                    "D2 vs M4 A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "D2 vs M4 B": {
                      "fixed": 5,
                      "left": 43,
                      "lost": 6,
                      "n": 50,
                      "right": 44
                    },
                    "D2 vs M4 all": {
                      "fixed": 9,
                      "left": 93,
                      "lost": 6,
                      "n": 100,
                      "right": 90
                    },
                    "D2 vs U A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "D2 vs U B": {
                      "fixed": 5,
                      "left": 43,
                      "lost": 6,
                      "n": 50,
                      "right": 44
                    },
                    "D2 vs U all": {
                      "fixed": 9,
                      "left": 93,
                      "lost": 6,
                      "n": 100,
                      "right": 90
                    },
                    "H vs C A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 47
                    },
                    "H vs C B": {
                      "fixed": 3,
                      "left": 40,
                      "lost": 9,
                      "n": 50,
                      "right": 46
                    },
                    "H vs C all": {
                      "fixed": 6,
                      "left": 90,
                      "lost": 9,
                      "n": 100,
                      "right": 93
                    },
                    "H vs M4 A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "H vs M4 B": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 9,
                      "n": 50,
                      "right": 44
                    },
                    "H vs M4 all": {
                      "fixed": 9,
                      "left": 90,
                      "lost": 9,
                      "n": 100,
                      "right": 90
                    },
                    "H vs U A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "H vs U B": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 9,
                      "n": 50,
                      "right": 44
                    },
                    "H vs U all": {
                      "fixed": 9,
                      "left": 90,
                      "lost": 9,
                      "n": 100,
                      "right": 90
                    },
                    "P vs C A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 47
                    },
                    "P vs C B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 7,
                      "n": 50,
                      "right": 46
                    },
                    "P vs C all": {
                      "fixed": 6,
                      "left": 92,
                      "lost": 7,
                      "n": 100,
                      "right": 93
                    },
                    "P vs D2 A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 50
                    },
                    "P vs D2 B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "P vs D2 all": {
                      "fixed": 0,
                      "left": 92,
                      "lost": 1,
                      "n": 100,
                      "right": 93
                    },
                    "P vs H A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 50
                    },
                    "P vs H B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "P vs H all": {
                      "fixed": 2,
                      "left": 92,
                      "lost": 0,
                      "n": 100,
                      "right": 90
                    },
                    "P vs M4 A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "P vs M4 B": {
                      "fixed": 5,
                      "left": 42,
                      "lost": 7,
                      "n": 50,
                      "right": 44
                    },
                    "P vs M4 all": {
                      "fixed": 9,
                      "left": 92,
                      "lost": 7,
                      "n": 100,
                      "right": 90
                    },
                    "P vs R A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 50
                    },
                    "P vs R B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "P vs R all": {
                      "fixed": 2,
                      "left": 92,
                      "lost": 2,
                      "n": 100,
                      "right": 92
                    },
                    "P vs T A": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "P vs T B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 4,
                      "n": 50,
                      "right": 45
                    },
                    "P vs T all": {
                      "fixed": 3,
                      "left": 92,
                      "lost": 4,
                      "n": 100,
                      "right": 93
                    },
                    "P vs U A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "P vs U B": {
                      "fixed": 5,
                      "left": 42,
                      "lost": 7,
                      "n": 50,
                      "right": 44
                    },
                    "P vs U all": {
                      "fixed": 9,
                      "left": 92,
                      "lost": 7,
                      "n": 100,
                      "right": 90
                    },
                    "R vs C A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 47
                    },
                    "R vs C B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 6,
                      "n": 50,
                      "right": 46
                    },
                    "R vs C all": {
                      "fixed": 5,
                      "left": 92,
                      "lost": 6,
                      "n": 100,
                      "right": 93
                    },
                    "R vs D2 A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 50
                    },
                    "R vs D2 B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 43
                    },
                    "R vs D2 all": {
                      "fixed": 1,
                      "left": 92,
                      "lost": 2,
                      "n": 100,
                      "right": 93
                    },
                    "R vs H A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 50
                    },
                    "R vs H B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "R vs H all": {
                      "fixed": 4,
                      "left": 92,
                      "lost": 2,
                      "n": 100,
                      "right": 90
                    },
                    "R vs M4 A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "R vs M4 B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 6,
                      "n": 50,
                      "right": 44
                    },
                    "R vs M4 all": {
                      "fixed": 8,
                      "left": 92,
                      "lost": 6,
                      "n": 100,
                      "right": 90
                    },
                    "R vs U A": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "R vs U B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 6,
                      "n": 50,
                      "right": 44
                    },
                    "R vs U all": {
                      "fixed": 8,
                      "left": 92,
                      "lost": 6,
                      "n": 100,
                      "right": 90
                    },
                    "T vs C A": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 47
                    },
                    "T vs C B": {
                      "fixed": 2,
                      "left": 45,
                      "lost": 3,
                      "n": 50,
                      "right": 46
                    },
                    "T vs C all": {
                      "fixed": 4,
                      "left": 93,
                      "lost": 4,
                      "n": 100,
                      "right": 93
                    },
                    "T vs D2 A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 2,
                      "n": 50,
                      "right": 50
                    },
                    "T vs D2 B": {
                      "fixed": 3,
                      "left": 45,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "T vs D2 all": {
                      "fixed": 3,
                      "left": 93,
                      "lost": 3,
                      "n": 100,
                      "right": 93
                    },
                    "T vs H A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 2,
                      "n": 50,
                      "right": 50
                    },
                    "T vs H B": {
                      "fixed": 6,
                      "left": 45,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "T vs H all": {
                      "fixed": 6,
                      "left": 93,
                      "lost": 3,
                      "n": 100,
                      "right": 90
                    },
                    "T vs M4 A": {
                      "fixed": 3,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "T vs M4 B": {
                      "fixed": 4,
                      "left": 45,
                      "lost": 3,
                      "n": 50,
                      "right": 44
                    },
                    "T vs M4 all": {
                      "fixed": 7,
                      "left": 93,
                      "lost": 4,
                      "n": 100,
                      "right": 90
                    },
                    "T vs R A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 2,
                      "n": 50,
                      "right": 50
                    },
                    "T vs R B": {
                      "fixed": 3,
                      "left": 45,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "T vs R all": {
                      "fixed": 3,
                      "left": 93,
                      "lost": 2,
                      "n": 100,
                      "right": 92
                    },
                    "T vs U A": {
                      "fixed": 3,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "T vs U B": {
                      "fixed": 4,
                      "left": 45,
                      "lost": 3,
                      "n": 50,
                      "right": 44
                    },
                    "T vs U all": {
                      "fixed": 7,
                      "left": 93,
                      "lost": 4,
                      "n": 100,
                      "right": 90
                    },
                    "U vs M4 A": {
                      "fixed": 0,
                      "left": 46,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "U vs M4 B": {
                      "fixed": 0,
                      "left": 44,
                      "lost": 0,
                      "n": 50,
                      "right": 44
                    },
                    "U vs M4 all": {
                      "fixed": 0,
                      "left": 90,
                      "lost": 0,
                      "n": 100,
                      "right": 90
                    }
                  },
                  "seed": 4,
                  "stats": {
                    "C": {
                      "ACC": 93.0,
                      "AUC": 0.976,
                      "F1": 0.9299369432489241,
                      "Kappa": 0.8600000000000001,
                      "L": 0.96,
                      "R": 0.9
                    },
                    "D2": {
                      "ACC": 93.0,
                      "AUC": 0.9824,
                      "F1": 0.9296553110240177,
                      "Kappa": 0.8600000000000001,
                      "L": 0.86,
                      "R": 1.0
                    },
                    "H": {
                      "ACC": 90.0,
                      "AUC": 0.9844,
                      "F1": 0.898989898989899,
                      "Kappa": 0.8,
                      "L": 0.8,
                      "R": 1.0
                    },
                    "M4": {
                      "ACC": 90.0,
                      "AUC": 0.9736,
                      "F1": 0.8993558776167472,
                      "Kappa": 0.8,
                      "L": 0.98,
                      "R": 0.82
                    },
                    "P": {
                      "ACC": 92.0,
                      "AUC": 0.9856,
                      "F1": 0.9194847020933977,
                      "Kappa": 0.8400000000000001,
                      "L": 0.84,
                      "R": 1.0
                    },
                    "R": {
                      "ACC": 92.0,
                      "AUC": 0.9812,
                      "F1": 0.9197109594540345,
                      "Kappa": 0.8400000000000001,
                      "L": 0.86,
                      "R": 0.98
                    },
                    "T": {
                      "ACC": 93.0,
                      "AUC": 0.9856,
                      "F1": 0.9299929992999301,
                      "Kappa": 0.8600000000000001,
                      "L": 0.92,
                      "R": 0.94
                    },
                    "U": {
                      "ACC": 90.0,
                      "AUC": 0.9792,
                      "F1": 0.8993558776167472,
                      "Kappa": 0.8,
                      "L": 0.98,
                      "R": 0.82
                    }
                  },
                  "values": {
                    "C-D2": 0.0,
                    "C-H": 3.0,
                    "C-M4": 3.0,
                    "C-P": 1.0,
                    "C-R": 1.0,
                    "C-T": 0.0,
                    "C-U": 3.0,
                    "C_ACC": 93.0,
                    "C_AUC": 0.976,
                    "C_F1": 0.9299369432489241,
                    "C_Kappa": 0.8600000000000001,
                    "C_L": 0.96,
                    "C_R": 0.9,
                    "D2-C": 0.0,
                    "D2-H": 3.0,
                    "D2-M4": 3.0,
                    "D2-P": 1.0,
                    "D2-R": 1.0,
                    "D2-T": 0.0,
                    "D2-U": 3.0,
                    "D2_ACC": 93.0,
                    "D2_AUC": 0.9824,
                    "D2_F1": 0.9296553110240177,
                    "D2_Kappa": 0.8600000000000001,
                    "D2_L": 0.86,
                    "D2_R": 1.0,
                    "H-C": -3.0,
                    "H-D2": -3.0,
                    "H-M4": 0.0,
                    "H-P": -2.0,
                    "H-R": -2.0,
                    "H-T": -3.0,
                    "H-U": 0.0,
                    "H_ACC": 90.0,
                    "H_AUC": 0.9844,
                    "H_F1": 0.898989898989899,
                    "H_Kappa": 0.8,
                    "H_L": 0.8,
                    "H_R": 1.0,
                    "I": -1.0,
                    "M4-C": -3.0,
                    "M4-D2": -3.0,
                    "M4-H": 0.0,
                    "M4-P": -2.0,
                    "M4-R": -2.0,
                    "M4-T": -3.0,
                    "M4-U": 0.0,
                    "M4_ACC": 90.0,
                    "M4_AUC": 0.9736,
                    "M4_F1": 0.8993558776167472,
                    "M4_Kappa": 0.8,
                    "M4_L": 0.98,
                    "M4_R": 0.82,
                    "P-C": -1.0,
                    "P-D2": -1.0,
                    "P-H": 2.0,
                    "P-M4": 2.0,
                    "P-R": 0.0,
                    "P-T": -1.0,
                    "P-U": 2.0,
                    "P_ACC": 92.0,
                    "P_AUC": 0.9856,
                    "P_F1": 0.9194847020933977,
                    "P_Kappa": 0.8400000000000001,
                    "P_L": 0.84,
                    "P_R": 1.0,
                    "R-C": -1.0,
                    "R-D2": -1.0,
                    "R-H": 2.0,
                    "R-M4": 2.0,
                    "R-P": 0.0,
                    "R-T": -1.0,
                    "R-U": 2.0,
                    "R_ACC": 92.0,
                    "R_AUC": 0.9812,
                    "R_F1": 0.9197109594540345,
                    "R_Kappa": 0.8400000000000001,
                    "R_L": 0.86,
                    "R_R": 0.98,
                    "T-C": 0.0,
                    "T-D2": 0.0,
                    "T-H": 3.0,
                    "T-M4": 3.0,
                    "T-P": 1.0,
                    "T-R": 1.0,
                    "T-U": 3.0,
                    "T_ACC": 93.0,
                    "T_AUC": 0.9856,
                    "T_F1": 0.9299929992999301,
                    "T_Kappa": 0.8600000000000001,
                    "T_L": 0.92,
                    "T_R": 0.94,
                    "U-C": -3.0,
                    "U-D2": -3.0,
                    "U-H": 0.0,
                    "U-M4": 0.0,
                    "U-P": -2.0,
                    "U-R": -2.0,
                    "U-T": -3.0,
                    "U_ACC": 90.0,
                    "U_AUC": 0.9792,
                    "U_F1": 0.8993558776167472,
                    "U_Kappa": 0.8,
                    "U_L": 0.98,
                    "U_R": 0.82,
                    "augmentation": -0.5,
                    "bn": 2.5,
                    "mirror_x_temporal": 0.0
                  }
                },
                {
                  "costs": {
                    "C": [
                      31.34,
                      1573,
                      false,
                      9
                    ],
                    "D2": [
                      49.128,
                      1573,
                      false,
                      5
                    ],
                    "H": [
                      49.408,
                      1573,
                      false,
                      8
                    ],
                    "R": [
                      34.077,
                      1573,
                      false,
                      3
                    ],
                    "T": [
                      44.831,
                      1573,
                      false,
                      7
                    ],
                    "U": [
                      32.904,
                      1449,
                      false,
                      1
                    ]
                  },
                  "outer": 3,
                  "pairs": {
                    "C vs M4 A": {
                      "fixed": 0,
                      "left": 23,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "C vs M4 B": {
                      "fixed": 0,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 43
                    },
                    "C vs M4 all": {
                      "fixed": 0,
                      "left": 66,
                      "lost": 0,
                      "n": 90,
                      "right": 66
                    },
                    "C vs U A": {
                      "fixed": 0,
                      "left": 23,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "C vs U B": {
                      "fixed": 0,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 43
                    },
                    "C vs U all": {
                      "fixed": 0,
                      "left": 66,
                      "lost": 0,
                      "n": 90,
                      "right": 66
                    },
                    "D2 vs C A": {
                      "fixed": 10,
                      "left": 32,
                      "lost": 1,
                      "n": 40,
                      "right": 23
                    },
                    "D2 vs C B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "D2 vs C all": {
                      "fixed": 17,
                      "left": 78,
                      "lost": 5,
                      "n": 90,
                      "right": 66
                    },
                    "D2 vs H A": {
                      "fixed": 0,
                      "left": 32,
                      "lost": 2,
                      "n": 40,
                      "right": 34
                    },
                    "D2 vs H B": {
                      "fixed": 0,
                      "left": 46,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "D2 vs H all": {
                      "fixed": 0,
                      "left": 78,
                      "lost": 2,
                      "n": 90,
                      "right": 80
                    },
                    "D2 vs M4 A": {
                      "fixed": 10,
                      "left": 32,
                      "lost": 1,
                      "n": 40,
                      "right": 23
                    },
                    "D2 vs M4 B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "D2 vs M4 all": {
                      "fixed": 17,
                      "left": 78,
                      "lost": 5,
                      "n": 90,
                      "right": 66
                    },
                    "D2 vs U A": {
                      "fixed": 10,
                      "left": 32,
                      "lost": 1,
                      "n": 40,
                      "right": 23
                    },
                    "D2 vs U B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "D2 vs U all": {
                      "fixed": 17,
                      "left": 78,
                      "lost": 5,
                      "n": 90,
                      "right": 66
                    },
                    "H vs C A": {
                      "fixed": 11,
                      "left": 34,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "H vs C B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "H vs C all": {
                      "fixed": 18,
                      "left": 80,
                      "lost": 4,
                      "n": 90,
                      "right": 66
                    },
                    "H vs M4 A": {
                      "fixed": 11,
                      "left": 34,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "H vs M4 B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "H vs M4 all": {
                      "fixed": 18,
                      "left": 80,
                      "lost": 4,
                      "n": 90,
                      "right": 66
                    },
                    "H vs U A": {
                      "fixed": 11,
                      "left": 34,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "H vs U B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "H vs U all": {
                      "fixed": 18,
                      "left": 80,
                      "lost": 4,
                      "n": 90,
                      "right": 66
                    },
                    "P vs C A": {
                      "fixed": 10,
                      "left": 33,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "P vs C B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "P vs C all": {
                      "fixed": 17,
                      "left": 79,
                      "lost": 4,
                      "n": 90,
                      "right": 66
                    },
                    "P vs D2 A": {
                      "fixed": 1,
                      "left": 33,
                      "lost": 0,
                      "n": 40,
                      "right": 32
                    },
                    "P vs D2 B": {
                      "fixed": 1,
                      "left": 46,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "P vs D2 all": {
                      "fixed": 2,
                      "left": 79,
                      "lost": 1,
                      "n": 90,
                      "right": 78
                    },
                    "P vs H A": {
                      "fixed": 0,
                      "left": 33,
                      "lost": 1,
                      "n": 40,
                      "right": 34
                    },
                    "P vs H B": {
                      "fixed": 1,
                      "left": 46,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "P vs H all": {
                      "fixed": 1,
                      "left": 79,
                      "lost": 2,
                      "n": 90,
                      "right": 80
                    },
                    "P vs M4 A": {
                      "fixed": 10,
                      "left": 33,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "P vs M4 B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "P vs M4 all": {
                      "fixed": 17,
                      "left": 79,
                      "lost": 4,
                      "n": 90,
                      "right": 66
                    },
                    "P vs R A": {
                      "fixed": 7,
                      "left": 33,
                      "lost": 0,
                      "n": 40,
                      "right": 26
                    },
                    "P vs R B": {
                      "fixed": 6,
                      "left": 46,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "P vs R all": {
                      "fixed": 13,
                      "left": 79,
                      "lost": 2,
                      "n": 90,
                      "right": 68
                    },
                    "P vs T A": {
                      "fixed": 6,
                      "left": 33,
                      "lost": 0,
                      "n": 40,
                      "right": 27
                    },
                    "P vs T B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 46
                    },
                    "P vs T all": {
                      "fixed": 10,
                      "left": 79,
                      "lost": 4,
                      "n": 90,
                      "right": 73
                    },
                    "P vs U A": {
                      "fixed": 10,
                      "left": 33,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "P vs U B": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "P vs U all": {
                      "fixed": 17,
                      "left": 79,
                      "lost": 4,
                      "n": 90,
                      "right": 66
                    },
                    "R vs C A": {
                      "fixed": 5,
                      "left": 26,
                      "lost": 2,
                      "n": 40,
                      "right": 23
                    },
                    "R vs C B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 43
                    },
                    "R vs C all": {
                      "fixed": 9,
                      "left": 68,
                      "lost": 7,
                      "n": 90,
                      "right": 66
                    },
                    "R vs D2 A": {
                      "fixed": 1,
                      "left": 26,
                      "lost": 7,
                      "n": 40,
                      "right": 32
                    },
                    "R vs D2 B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 6,
                      "n": 50,
                      "right": 46
                    },
                    "R vs D2 all": {
                      "fixed": 3,
                      "left": 68,
                      "lost": 13,
                      "n": 90,
                      "right": 78
                    },
                    "R vs H A": {
                      "fixed": 0,
                      "left": 26,
                      "lost": 8,
                      "n": 40,
                      "right": 34
                    },
                    "R vs H B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 6,
                      "n": 50,
                      "right": 46
                    },
                    "R vs H all": {
                      "fixed": 2,
                      "left": 68,
                      "lost": 14,
                      "n": 90,
                      "right": 80
                    },
                    "R vs M4 A": {
                      "fixed": 5,
                      "left": 26,
                      "lost": 2,
                      "n": 40,
                      "right": 23
                    },
                    "R vs M4 B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 43
                    },
                    "R vs M4 all": {
                      "fixed": 9,
                      "left": 68,
                      "lost": 7,
                      "n": 90,
                      "right": 66
                    },
                    "R vs U A": {
                      "fixed": 5,
                      "left": 26,
                      "lost": 2,
                      "n": 40,
                      "right": 23
                    },
                    "R vs U B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 43
                    },
                    "R vs U all": {
                      "fixed": 9,
                      "left": 68,
                      "lost": 7,
                      "n": 90,
                      "right": 66
                    },
                    "T vs C A": {
                      "fixed": 6,
                      "left": 27,
                      "lost": 2,
                      "n": 40,
                      "right": 23
                    },
                    "T vs C B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "T vs C all": {
                      "fixed": 10,
                      "left": 73,
                      "lost": 3,
                      "n": 90,
                      "right": 66
                    },
                    "T vs D2 A": {
                      "fixed": 1,
                      "left": 27,
                      "lost": 6,
                      "n": 40,
                      "right": 32
                    },
                    "T vs D2 B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 46
                    },
                    "T vs D2 all": {
                      "fixed": 5,
                      "left": 73,
                      "lost": 10,
                      "n": 90,
                      "right": 78
                    },
                    "T vs H A": {
                      "fixed": 0,
                      "left": 27,
                      "lost": 7,
                      "n": 40,
                      "right": 34
                    },
                    "T vs H B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 46
                    },
                    "T vs H all": {
                      "fixed": 4,
                      "left": 73,
                      "lost": 11,
                      "n": 90,
                      "right": 80
                    },
                    "T vs M4 A": {
                      "fixed": 6,
                      "left": 27,
                      "lost": 2,
                      "n": 40,
                      "right": 23
                    },
                    "T vs M4 B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "T vs M4 all": {
                      "fixed": 10,
                      "left": 73,
                      "lost": 3,
                      "n": 90,
                      "right": 66
                    },
                    "T vs R A": {
                      "fixed": 5,
                      "left": 27,
                      "lost": 4,
                      "n": 40,
                      "right": 26
                    },
                    "T vs R B": {
                      "fixed": 6,
                      "left": 46,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "T vs R all": {
                      "fixed": 11,
                      "left": 73,
                      "lost": 6,
                      "n": 90,
                      "right": 68
                    },
                    "T vs U A": {
                      "fixed": 6,
                      "left": 27,
                      "lost": 2,
                      "n": 40,
                      "right": 23
                    },
                    "T vs U B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "T vs U all": {
                      "fixed": 10,
                      "left": 73,
                      "lost": 3,
                      "n": 90,
                      "right": 66
                    },
                    "U vs M4 A": {
                      "fixed": 0,
                      "left": 23,
                      "lost": 0,
                      "n": 40,
                      "right": 23
                    },
                    "U vs M4 B": {
                      "fixed": 0,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 43
                    },
                    "U vs M4 all": {
                      "fixed": 0,
                      "left": 66,
                      "lost": 0,
                      "n": 90,
                      "right": 66
                    }
                  },
                  "seed": 4,
                  "stats": {
                    "C": {
                      "ACC": 73.33333333333333,
                      "AUC": 0.8167901234567901,
                      "F1": 0.73,
                      "Kappa": 0.46666666666666656,
                      "L": 0.8444444444444444,
                      "R": 0.6222222222222222
                    },
                    "D2": {
                      "ACC": 86.66666666666667,
                      "AUC": 0.9387654320987654,
                      "F1": 0.8666666666666667,
                      "Kappa": 0.7333333333333334,
                      "L": 0.8666666666666667,
                      "R": 0.8666666666666667
                    },
                    "H": {
                      "ACC": 88.88888888888889,
                      "AUC": 0.9446913580246914,
                      "F1": 0.8888339920948616,
                      "Kappa": 0.7777777777777777,
                      "L": 0.8666666666666667,
                      "R": 0.9111111111111111
                    },
                    "M4": {
                      "ACC": 73.33333333333333,
                      "AUC": 0.8158024691358025,
                      "F1": 0.73,
                      "Kappa": 0.46666666666666656,
                      "L": 0.8444444444444444,
                      "R": 0.6222222222222222
                    },
                    "P": {
                      "ACC": 87.77777777777777,
                      "AUC": 0.9239506172839507,
                      "F1": 0.8777626867514507,
                      "Kappa": 0.7555555555555555,
                      "L": 0.8888888888888888,
                      "R": 0.8666666666666667
                    },
                    "R": {
                      "ACC": 75.55555555555556,
                      "AUC": 0.8222222222222222,
                      "F1": 0.7536087605774017,
                      "Kappa": 0.5111111111111111,
                      "L": 0.8444444444444444,
                      "R": 0.6666666666666666
                    },
                    "T": {
                      "ACC": 81.11111111111111,
                      "AUC": 0.8967901234567901,
                      "F1": 0.8110877886158785,
                      "Kappa": 0.6222222222222222,
                      "L": 0.8,
                      "R": 0.8222222222222222
                    },
                    "U": {
                      "ACC": 73.33333333333333,
                      "AUC": 0.8158024691358025,
                      "F1": 0.73,
                      "Kappa": 0.46666666666666656,
                      "L": 0.8444444444444444,
                      "R": 0.6222222222222222
                    }
                  },
                  "values": {
                    "C-D2": -13.333333333333334,
                    "C-H": -15.555555555555555,
                    "C-M4": 0.0,
                    "C-P": -14.444444444444445,
                    "C-R": -2.2222222222222223,
                    "C-T": -7.777777777777778,
                    "C-U": 0.0,
                    "C_ACC": 73.33333333333333,
                    "C_AUC": 0.8167901234567901,
                    "C_F1": 0.73,
                    "C_Kappa": 0.46666666666666656,
                    "C_L": 0.8444444444444444,
                    "C_R": 0.6222222222222222,
                    "D2-C": 13.333333333333334,
                    "D2-H": -2.2222222222222223,
                    "D2-M4": 13.333333333333334,
                    "D2-P": -1.1111111111111112,
                    "D2-R": 11.11111111111111,
                    "D2-T": 5.555555555555555,
                    "D2-U": 13.333333333333334,
                    "D2_ACC": 86.66666666666667,
                    "D2_AUC": 0.9387654320987654,
                    "D2_F1": 0.8666666666666667,
                    "D2_Kappa": 0.7333333333333334,
                    "D2_L": 0.8666666666666667,
                    "D2_R": 0.8666666666666667,
                    "H-C": 15.555555555555555,
                    "H-D2": 2.2222222222222223,
                    "H-M4": 15.555555555555555,
                    "H-P": 1.1111111111111112,
                    "H-R": 13.333333333333334,
                    "H-T": 7.777777777777778,
                    "H-U": 15.555555555555555,
                    "H_ACC": 88.88888888888889,
                    "H_AUC": 0.9446913580246914,
                    "H_F1": 0.8888339920948616,
                    "H_Kappa": 0.7777777777777777,
                    "H_L": 0.8666666666666667,
                    "H_R": 0.9111111111111111,
                    "I": -1.1111111111111112,
                    "M4-C": 0.0,
                    "M4-D2": -13.333333333333334,
                    "M4-H": -15.555555555555555,
                    "M4-P": -14.444444444444445,
                    "M4-R": -2.2222222222222223,
                    "M4-T": -7.777777777777778,
                    "M4-U": 0.0,
                    "M4_ACC": 73.33333333333333,
                    "M4_AUC": 0.8158024691358025,
                    "M4_F1": 0.73,
                    "M4_Kappa": 0.46666666666666656,
                    "M4_L": 0.8444444444444444,
                    "M4_R": 0.6222222222222222,
                    "P-C": 14.444444444444445,
                    "P-D2": 1.1111111111111112,
                    "P-H": -1.1111111111111112,
                    "P-M4": 14.444444444444445,
                    "P-R": 12.222222222222221,
                    "P-T": 6.666666666666667,
                    "P-U": 14.444444444444445,
                    "P_ACC": 87.77777777777777,
                    "P_AUC": 0.9239506172839507,
                    "P_F1": 0.8777626867514507,
                    "P_Kappa": 0.7555555555555555,
                    "P_L": 0.8888888888888888,
                    "P_R": 0.8666666666666667,
                    "R-C": 2.2222222222222223,
                    "R-D2": -11.11111111111111,
                    "R-H": -13.333333333333334,
                    "R-M4": 2.2222222222222223,
                    "R-P": -12.222222222222221,
                    "R-T": -5.555555555555555,
                    "R-U": 2.2222222222222223,
                    "R_ACC": 75.55555555555556,
                    "R_AUC": 0.8222222222222222,
                    "R_F1": 0.7536087605774017,
                    "R_Kappa": 0.5111111111111111,
                    "R_L": 0.8444444444444444,
                    "R_R": 0.6666666666666666,
                    "T-C": 7.777777777777778,
                    "T-D2": -5.555555555555555,
                    "T-H": -7.777777777777778,
                    "T-M4": 7.777777777777778,
                    "T-P": -6.666666666666667,
                    "T-R": 5.555555555555555,
                    "T-U": 7.777777777777778,
                    "T_ACC": 81.11111111111111,
                    "T_AUC": 0.8967901234567901,
                    "T_F1": 0.8110877886158785,
                    "T_Kappa": 0.6222222222222222,
                    "T_L": 0.8,
                    "T_R": 0.8222222222222222,
                    "U-C": 0.0,
                    "U-D2": -13.333333333333334,
                    "U-H": -15.555555555555555,
                    "U-M4": 0.0,
                    "U-P": -14.444444444444445,
                    "U-R": -2.2222222222222223,
                    "U-T": -7.777777777777778,
                    "U_ACC": 73.33333333333333,
                    "U_AUC": 0.8158024691358025,
                    "U_F1": 0.73,
                    "U_Kappa": 0.46666666666666656,
                    "U_L": 0.8444444444444444,
                    "U_R": 0.6222222222222222,
                    "augmentation": 15.0,
                    "bn": -0.5555555555555556,
                    "mirror_x_temporal": 4.444444444444445
                  }
                }
              ],
              "contrasts": {
                "C-D2": {
                  "mean": -6.457749766573296,
                  "min_loo": -8.610333022097729,
                  "people": [
                    -6.38655462184874,
                    -11.0,
                    0.0,
                    -8.444444444444445
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -5.310924369747899,
                    -8.0765639589169,
                    -4.9792250233426705,
                    -7.248366013071895,
                    -6.673669467787115
                  ],
                  "worst": -11.0
                },
                "C-H": {
                  "mean": -5.958450046685341,
                  "min_loo": -8.211266728913788,
                  "people": [
                    -6.722689075630252,
                    -8.8,
                    0.8,
                    -9.11111111111111
                  ],
                  "positive_people": 1,
                  "positive_seeds": 0,
                  "seeds": [
                    -6.857843137254902,
                    -5.536647992530345,
                    -3.8333333333333335,
                    -6.415032679738562,
                    -7.1493930905695615
                  ],
                  "worst": -9.11111111111111
                },
                "C-M4": {
                  "mean": 0.45485527544351073,
                  "min_loo": 0.08795518207282914,
                  "people": [
                    -0.33613445378151263,
                    -0.4,
                    1.0,
                    1.5555555555555556
                  ],
                  "positive_people": 2,
                  "positive_seeds": 3,
                  "seeds": [
                    1.4288048552754435,
                    -0.18930905695611577,
                    0.46008403361344535,
                    -0.1753034547152194,
                    0.75
                  ],
                  "worst": -0.4
                },
                "C-P": {
                  "mean": -6.246638655462185,
                  "min_loo": -8.195518207282912,
                  "people": [
                    -6.38655462184874,
                    -10.2,
                    -0.4,
                    -8.0
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -7.580065359477124,
                    -4.795284780578898,
                    -5.9792250233426705,
                    -6.637254901960785,
                    -6.241363211951447
                  ],
                  "worst": -10.2
                },
                "C-R": {
                  "mean": -1.2642390289449112,
                  "min_loo": -2.0560224089635852,
                  "people": [
                    -0.16806722689075632,
                    -7.0,
                    1.0,
                    1.1111111111111112
                  ],
                  "positive_people": 2,
                  "positive_seeds": 1,
                  "seeds": [
                    1.4565826330532212,
                    -2.3004201680672267,
                    -1.9444444444444444,
                    -1.857609710550887,
                    -1.6753034547152195
                  ],
                  "worst": -7.0
                },
                "C-T": {
                  "mean": -7.000840336134454,
                  "min_loo": -9.201120448179271,
                  "people": [
                    -8.403361344537815,
                    -11.2,
                    -0.4,
                    -8.0
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -4.446311858076564,
                    -7.453314659197012,
                    -7.375116713352008,
                    -8.644257703081232,
                    -7.0852007469654525
                  ],
                  "worst": -11.2
                },
                "C-U": {
                  "mean": 0.515639589169001,
                  "min_loo": 0.4074074074074074,
                  "people": [
                    0.8403361344537815,
                    0.2,
                    0.8,
                    0.2222222222222222
                  ],
                  "positive_people": 4,
                  "positive_seeds": 3,
                  "seeds": [
                    1.2621381886087768,
                    1.2135854341736694,
                    -0.28991596638655465,
                    -0.607609710550887,
                    1.0
                  ],
                  "worst": 0.2
                },
                "C_ACC": {
                  "mean": 79.18781512605042,
                  "min_loo": 75.51708683473389,
                  "people": [
                    78.15126050420169,
                    72.4,
                    90.2,
                    76.0
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    80.39542483660131,
                    78.54645191409897,
                    78.99439775910363,
                    78.25140056022408,
                    79.75140056022408
                  ],
                  "worst": 72.4
                },
                "C_AUC": {
                  "mean": 0.8490199832600963,
                  "min_loo": 0.8098399776801283,
                  "people": [
                    0.8322033898305085,
                    0.78744,
                    0.96656,
                    0.8098765432098766
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8529386691776523,
                    0.8445983260096255,
                    0.8509177024482109,
                    0.8314838459928855,
                    0.8651613726721071
                  ],
                  "worst": 0.78744
                },
                "C_F1": {
                  "mean": 0.7889988793176603,
                  "min_loo": 0.751501014465798,
                  "people": [
                    0.7785480114997563,
                    0.7177393497329055,
                    0.9014924738732475,
                    0.7582156821647321
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8026638379711668,
                    0.7814761031144801,
                    0.7881885177111376,
                    0.7790408465220591,
                    0.7936250912694581
                  ],
                  "worst": 0.7177393497329055
                },
                "C_Kappa": {
                  "mean": 0.5835742154713739,
                  "min_loo": 0.5100989539618319,
                  "people": [
                    0.5622968618854957,
                    0.44800000000000006,
                    0.804,
                    0.5199999999999999
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.6076670755102682,
                    0.5705579166076404,
                    0.5797676610584853,
                    0.5649255384325369,
                    0.5949528857479387
                  ],
                  "worst": 0.44800000000000006
                },
                "C_L": {
                  "mean": 0.7759999999999999,
                  "min_loo": 0.7435555555555555,
                  "people": [
                    0.8733333333333333,
                    0.592,
                    0.852,
                    0.7866666666666666
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7947222222222222,
                    0.805,
                    0.7355555555555555,
                    0.7511111111111111,
                    0.7936111111111112
                  ],
                  "worst": 0.592
                },
                "C_R": {
                  "mean": 0.8073672316384181,
                  "min_loo": 0.7591563088512241,
                  "people": [
                    0.6881355932203389,
                    0.8560000000000001,
                    0.952,
                    0.7333333333333333
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.812683615819209,
                    0.7651789077212806,
                    0.8440772128060264,
                    0.813662900188324,
                    0.8012335216572505
                  ],
                  "worst": 0.6881355932203389
                },
                "D2-C": {
                  "mean": 6.457749766573296,
                  "min_loo": 4.943666355431061,
                  "people": [
                    6.38655462184874,
                    11.0,
                    0.0,
                    8.444444444444445
                  ],
                  "positive_people": 3,
                  "positive_seeds": 5,
                  "seeds": [
                    5.310924369747899,
                    8.0765639589169,
                    4.9792250233426705,
                    7.248366013071895,
                    6.673669467787115
                  ],
                  "worst": 0.0
                },
                "D2-H": {
                  "mean": 0.4992997198879552,
                  "min_loo": -0.06760037348272642,
                  "people": [
                    -0.33613445378151263,
                    2.2,
                    0.8,
                    -0.6666666666666666
                  ],
                  "positive_people": 2,
                  "positive_seeds": 3,
                  "seeds": [
                    -1.5469187675070029,
                    2.5399159663865545,
                    1.145891690009337,
                    0.8333333333333334,
                    -0.4757236227824463
                  ],
                  "worst": -0.6666666666666666
                },
                "D2-M4": {
                  "mean": 6.912605042016807,
                  "min_loo": 5.6834733893557425,
                  "people": [
                    6.050420168067227,
                    10.6,
                    1.0,
                    10.0
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    6.739729225023343,
                    7.887254901960785,
                    5.439309056956116,
                    7.073062558356676,
                    7.423669467787115
                  ],
                  "worst": 1.0
                },
                "D2-P": {
                  "mean": 0.2111111111111111,
                  "min_loo": 0.014814814814814815,
                  "people": [
                    0.0,
                    0.8,
                    -0.4,
                    0.4444444444444444
                  ],
                  "positive_people": 2,
                  "positive_seeds": 3,
                  "seeds": [
                    -2.269140989729225,
                    3.2812791783380018,
                    -1.0,
                    0.6111111111111112,
                    0.4323062558356676
                  ],
                  "worst": -0.4
                },
                "D2-R": {
                  "mean": 5.193510737628385,
                  "min_loo": 3.7394957983193278,
                  "people": [
                    6.218487394957983,
                    4.0,
                    1.0,
                    9.555555555555555
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    6.76750700280112,
                    5.776143790849673,
                    3.034780578898226,
                    5.390756302521009,
                    4.998366013071895
                  ],
                  "worst": 1.0
                },
                "D2-T": {
                  "mean": -0.5430905695611578,
                  "min_loo": -0.8722689075630252,
                  "people": [
                    -2.0168067226890756,
                    -0.2,
                    -0.4,
                    0.4444444444444444
                  ],
                  "positive_people": 1,
                  "positive_seeds": 2,
                  "seeds": [
                    0.8646125116713352,
                    0.623249299719888,
                    -2.395891690009337,
                    -1.395891690009337,
                    -0.411531279178338
                  ],
                  "worst": -2.0168067226890756
                },
                "D2-U": {
                  "mean": 6.973389355742297,
                  "min_loo": 5.564519140989729,
                  "people": [
                    7.226890756302521,
                    11.2,
                    0.8,
                    8.666666666666666
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    6.573062558356676,
                    9.29014939309057,
                    4.689309056956116,
                    6.640756302521009,
                    7.673669467787115
                  ],
                  "worst": 0.8
                },
                "D2_ACC": {
                  "mean": 85.64556489262371,
                  "min_loo": 84.12741985683162,
                  "people": [
                    84.53781512605042,
                    83.4,
                    90.2,
                    84.44444444444444
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    85.7063492063492,
                    86.62301587301587,
                    83.97362278244631,
                    85.49976657329599,
                    86.4250700280112
                  ],
                  "worst": 83.4
                },
                "D2_AUC": {
                  "mean": 0.9325611424984306,
                  "min_loo": 0.9176281899979074,
                  "people": [
                    0.9237853107344632,
                    0.9058400000000001,
                    0.97736,
                    0.9232592592592592
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.94466907302783,
                    0.9323150868382507,
                    0.9183836576689683,
                    0.9305832600962545,
                    0.9368546348608495
                  ],
                  "worst": 0.9058400000000001
                },
                "D2_F1": {
                  "mean": 0.855880670166097,
                  "min_loo": 0.8407804445697448,
                  "people": [
                    0.8449740000594316,
                    0.8336572046375418,
                    0.9011813469551543,
                    0.8437101290122608
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8560101980556236,
                    0.8654858435737336,
                    0.8393544959450145,
                    0.8545621486132475,
                    0.8639906646428664
                  ],
                  "worst": 0.8336572046375418
                },
                "D2_Kappa": {
                  "mean": 0.7128678094334455,
                  "min_loo": 0.6824904125779273,
                  "people": [
                    0.6905823488448927,
                    0.6679999999999999,
                    0.804,
                    0.6888888888888889
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7140512433825031,
                    0.7324047899489595,
                    0.6793699828769814,
                    0.7100285463328941,
                    0.7284844846258889
                  ],
                  "worst": 0.6679999999999999
                },
                "D2_L": {
                  "mean": 0.8406666666666667,
                  "min_loo": 0.8297777777777778,
                  "people": [
                    0.8733333333333334,
                    0.8160000000000001,
                    0.82,
                    0.8533333333333333
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8875,
                    0.8305555555555555,
                    0.836111111111111,
                    0.815,
                    0.8341666666666666
                  ],
                  "worst": 0.8160000000000001
                },
                "D2_R": {
                  "mean": 0.8721261770244821,
                  "min_loo": 0.8348349026993095,
                  "people": [
                    0.816949152542373,
                    0.852,
                    0.984,
                    0.8355555555555554
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8263747645951036,
                    0.901723163841808,
                    0.8431073446327684,
                    0.8951318267419963,
                    0.8942937853107344
                  ],
                  "worst": 0.816949152542373
                },
                "H-C": {
                  "mean": 5.958450046685341,
                  "min_loo": 4.907563025210084,
                  "people": [
                    6.722689075630252,
                    8.8,
                    -0.8,
                    9.11111111111111
                  ],
                  "positive_people": 3,
                  "positive_seeds": 5,
                  "seeds": [
                    6.857843137254902,
                    5.536647992530345,
                    3.8333333333333335,
                    6.415032679738562,
                    7.1493930905695615
                  ],
                  "worst": -0.8
                },
                "H-D2": {
                  "mean": -0.4992997198879552,
                  "min_loo": -0.8879551820728291,
                  "people": [
                    0.33613445378151263,
                    -2.2,
                    -0.8,
                    0.6666666666666666
                  ],
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "seeds": [
                    1.5469187675070029,
                    -2.5399159663865545,
                    -1.145891690009337,
                    -0.8333333333333334,
                    0.4757236227824463
                  ],
                  "worst": -2.2
                },
                "H-M4": {
                  "mean": 6.413305322128852,
                  "min_loo": 4.995518207282913,
                  "people": [
                    6.38655462184874,
                    8.4,
                    0.2,
                    10.666666666666666
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    8.286647992530346,
                    5.347338935574229,
                    4.293417366946779,
                    6.239729225023343,
                    7.8993930905695615
                  ],
                  "worst": 0.2
                },
                "H-P": {
                  "mean": -0.28818860877684405,
                  "min_loo": -0.7546218487394958,
                  "people": [
                    0.33613445378151263,
                    -1.4,
                    -1.2,
                    1.1111111111111112
                  ],
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "seeds": [
                    -0.7222222222222222,
                    0.7413632119514473,
                    -2.145891690009337,
                    -0.2222222222222222,
                    0.9080298786181139
                  ],
                  "worst": -1.4
                },
                "H-R": {
                  "mean": 4.69421101774043,
                  "min_loo": 2.8515406162464987,
                  "people": [
                    6.554621848739496,
                    1.8,
                    0.2,
                    10.222222222222221
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    8.314425770308123,
                    3.2362278244631186,
                    1.8888888888888888,
                    4.557422969187675,
                    5.474089635854342
                  ],
                  "worst": 0.2
                },
                "H-T": {
                  "mean": -1.042390289449113,
                  "min_loo": -1.7602240896358543,
                  "people": [
                    -1.680672268907563,
                    -2.4,
                    -1.2,
                    1.1111111111111112
                  ],
                  "positive_people": 1,
                  "positive_seeds": 2,
                  "seeds": [
                    2.411531279178338,
                    -1.9166666666666667,
                    -3.541783380018674,
                    -2.2292250233426705,
                    0.0641923436041083
                  ],
                  "worst": -2.4
                },
                "H-U": {
                  "mean": 6.474089635854342,
                  "min_loo": 5.5210084033613445,
                  "people": [
                    7.563025210084033,
                    9.0,
                    0.0,
                    9.333333333333334
                  ],
                  "positive_people": 3,
                  "positive_seeds": 5,
                  "seeds": [
                    8.119981325863678,
                    6.750233426704015,
                    3.5434173669467786,
                    5.807422969187675,
                    8.14939309056956
                  ],
                  "worst": 0.0
                },
                "H_ACC": {
                  "mean": 85.14626517273577,
                  "min_loo": 83.72835356364769,
                  "people": [
                    84.87394957983193,
                    81.2,
                    89.4,
                    85.11111111111111
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    87.25326797385621,
                    84.08309990662931,
                    82.82773109243698,
                    84.66643323996266,
                    86.90079365079364
                  ],
                  "worst": 81.2
                },
                "H_AUC": {
                  "mean": 0.9314788491316175,
                  "min_loo": 0.91546513217549,
                  "people": [
                    0.9156497175141244,
                    0.8984,
                    0.9795200000000002,
                    0.9323456790123457
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.9455196484620213,
                    0.9314835111948105,
                    0.9108791378949571,
                    0.9299470182046454,
                    0.9395649299016531
                  ],
                  "worst": 0.8984
                },
                "H_F1": {
                  "mean": 0.8501045369394392,
                  "min_loo": 0.8359434052404197,
                  "people": [
                    0.8485337162940428,
                    0.8098771402390199,
                    0.8925879320364979,
                    0.8494193591881961
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8718162157484792,
                    0.8390562122315881,
                    0.8264579981779006,
                    0.8448380305975158,
                    0.8683542279417122
                  ],
                  "worst": 0.8098771402390199
                },
                "H_Kappa": {
                  "mean": 0.7029598068610651,
                  "min_loo": 0.6746130758147535,
                  "people": [
                    0.6976170052220383,
                    0.624,
                    0.788,
                    0.7022222222222222
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7450612052730696,
                    0.6816952129995608,
                    0.6565626323965542,
                    0.6934187431437079,
                    0.7380612404924332
                  ],
                  "worst": 0.624
                },
                "H_L": {
                  "mean": 0.772611111111111,
                  "min_loo": 0.7579259259259259,
                  "people": [
                    0.8166666666666667,
                    0.708,
                    0.7879999999999999,
                    0.7777777777777778
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8280555555555555,
                    0.7483333333333333,
                    0.7383333333333333,
                    0.7425,
                    0.8058333333333333
                  ],
                  "worst": 0.708
                },
                "H_R": {
                  "mean": 0.9304500941619587,
                  "min_loo": 0.9072667922159449,
                  "people": [
                    0.8813559322033899,
                    0.916,
                    1.0,
                    0.9244444444444445
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.9170056497175142,
                    0.9334651600753296,
                    0.9182485875706214,
                    0.9511770244821093,
                    0.9323540489642185
                  ],
                  "worst": 0.8813559322033899
                },
                "I": {
                  "mean": -0.22745098039215686,
                  "min_loo": -0.7032679738562092,
                  "people": [
                    -1.1764705882352942,
                    1.2,
                    0.4,
                    -1.3333333333333333
                  ],
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "seeds": [
                    -0.5399159663865546,
                    -1.9549486461251167,
                    2.4358076563958915,
                    0.8298319327731093,
                    -1.908029878618114
                  ],
                  "worst": -1.3333333333333333
                },
                "M4-C": {
                  "mean": -0.45485527544351073,
                  "min_loo": -0.739807033924681,
                  "people": [
                    0.33613445378151263,
                    0.4,
                    -1.0,
                    -1.5555555555555556
                  ],
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "seeds": [
                    -1.4288048552754435,
                    0.18930905695611577,
                    -0.46008403361344535,
                    0.1753034547152194,
                    -0.75
                  ],
                  "worst": -1.5555555555555556
                },
                "M4-D2": {
                  "mean": -6.912605042016807,
                  "min_loo": -8.883473389355743,
                  "people": [
                    -6.050420168067227,
                    -10.6,
                    -1.0,
                    -10.0
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -6.739729225023343,
                    -7.887254901960785,
                    -5.439309056956116,
                    -7.073062558356676,
                    -7.423669467787115
                  ],
                  "worst": -10.6
                },
                "M4-H": {
                  "mean": -6.413305322128852,
                  "min_loo": -8.484407096171802,
                  "people": [
                    -6.38655462184874,
                    -8.4,
                    -0.2,
                    -10.666666666666666
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -8.286647992530346,
                    -5.347338935574229,
                    -4.293417366946779,
                    -6.239729225023343,
                    -7.8993930905695615
                  ],
                  "worst": -10.666666666666666
                },
                "M4-P": {
                  "mean": -6.701493930905696,
                  "min_loo": -8.468658574540928,
                  "people": [
                    -6.050420168067227,
                    -9.8,
                    -1.4,
                    -9.555555555555555
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -9.008870214752568,
                    -4.605975723622782,
                    -6.439309056956116,
                    -6.461951447245565,
                    -6.991363211951447
                  ],
                  "worst": -9.8
                },
                "M4-R": {
                  "mean": -1.7190943043884221,
                  "min_loo": -2.348148148148148,
                  "people": [
                    0.16806722689075632,
                    -6.6,
                    0.0,
                    -0.4444444444444444
                  ],
                  "positive_people": 1,
                  "positive_seeds": 1,
                  "seeds": [
                    0.027777777777777776,
                    -2.111111111111111,
                    -2.4045284780578897,
                    -1.6823062558356676,
                    -2.4253034547152192
                  ],
                  "worst": -6.6
                },
                "M4-T": {
                  "mean": -7.455695611577965,
                  "min_loo": -9.474260815437287,
                  "people": [
                    -8.067226890756302,
                    -10.8,
                    -1.4,
                    -9.555555555555555
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -5.875116713352008,
                    -7.264005602240896,
                    -7.8352007469654525,
                    -8.468954248366012,
                    -7.8352007469654525
                  ],
                  "worst": -10.8
                },
                "M4-U": {
                  "mean": 0.060784313725490195,
                  "min_loo": -0.3111111111111111,
                  "people": [
                    1.1764705882352942,
                    0.6,
                    -0.2,
                    -1.3333333333333333
                  ],
                  "positive_people": 2,
                  "positive_seeds": 2,
                  "seeds": [
                    -0.16666666666666666,
                    1.4028944911297851,
                    -0.75,
                    -0.4323062558356676,
                    0.25
                  ],
                  "worst": -1.3333333333333333
                },
                "M4_ACC": {
                  "mean": 78.7329598506069,
                  "min_loo": 75.24394646747588,
                  "people": [
                    78.4873949579832,
                    72.8,
                    89.2,
                    74.44444444444444
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    78.96661998132586,
                    78.73576097105509,
                    78.5343137254902,
                    78.4267040149393,
                    79.00140056022408
                  ],
                  "worst": 72.8
                },
                "M4_AUC": {
                  "mean": 0.8456455492780917,
                  "min_loo": 0.8053140657041222,
                  "people": [
                    0.827909604519774,
                    0.78744,
                    0.9666399999999999,
                    0.8005925925925925
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8418744297970286,
                    0.8403801422891819,
                    0.8483843691148776,
                    0.8347331031596569,
                    0.8628557020297133
                  ],
                  "worst": 0.78744
                },
                "M4_F1": {
                  "mean": 0.784641240956625,
                  "min_loo": 0.7490898453707769,
                  "people": [
                    0.7822848587189963,
                    0.7220417850705994,
                    0.8912954277141697,
                    0.7429428923227348
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7883466950229558,
                    0.7847160501260387,
                    0.783539996995523,
                    0.7806236377771936,
                    0.7859798248614139
                  ],
                  "worst": 0.7220417850705994
                },
                "M4_Kappa": {
                  "mean": 0.5744810751142237,
                  "min_loo": 0.5046414334856316,
                  "people": [
                    0.5690354115680059,
                    0.45600000000000007,
                    0.784,
                    0.48888888888888893
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.5791156863669953,
                    0.5744510525818938,
                    0.5705448717948718,
                    0.568340879079419,
                    0.5799528857479388
                  ],
                  "worst": 0.45600000000000007
                },
                "M4_L": {
                  "mean": 0.7786666666666667,
                  "min_loo": 0.7448888888888888,
                  "people": [
                    0.8799999999999999,
                    0.6,
                    0.8480000000000001,
                    0.7866666666666666
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8063888888888888,
                    0.7813888888888889,
                    0.7355555555555555,
                    0.7713888888888889,
                    0.7986111111111112
                  ],
                  "worst": 0.6
                },
                "M4_R": {
                  "mean": 0.7955894538606403,
                  "min_loo": 0.7487859384808537,
                  "people": [
                    0.6881355932203389,
                    0.8560000000000001,
                    0.9359999999999999,
                    0.7022222222222223
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7724764595103579,
                    0.792683615819209,
                    0.8348399246704331,
                    0.7967137476459509,
                    0.7812335216572505
                  ],
                  "worst": 0.6881355932203389
                },
                "P-C": {
                  "mean": 6.246638655462185,
                  "min_loo": 4.928851540616247,
                  "people": [
                    6.38655462184874,
                    10.2,
                    0.4,
                    8.0
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    7.580065359477124,
                    4.795284780578898,
                    5.9792250233426705,
                    6.637254901960785,
                    6.241363211951447
                  ],
                  "worst": 0.4
                },
                "P-D2": {
                  "mean": -0.2111111111111111,
                  "min_loo": -0.4148148148148148,
                  "people": [
                    0.0,
                    -0.8,
                    0.4,
                    -0.4444444444444444
                  ],
                  "positive_people": 1,
                  "positive_seeds": 2,
                  "seeds": [
                    2.269140989729225,
                    -3.2812791783380018,
                    1.0,
                    -0.6111111111111112,
                    -0.4323062558356676
                  ],
                  "worst": -0.8
                },
                "P-H": {
                  "mean": 0.28818860877684405,
                  "min_loo": -0.08241518829754124,
                  "people": [
                    -0.33613445378151263,
                    1.4,
                    1.2,
                    -1.1111111111111112
                  ],
                  "positive_people": 2,
                  "positive_seeds": 3,
                  "seeds": [
                    0.7222222222222222,
                    -0.7413632119514473,
                    2.145891690009337,
                    0.2222222222222222,
                    -0.9080298786181139
                  ],
                  "worst": -1.1111111111111112
                },
                "P-M4": {
                  "mean": 6.701493930905696,
                  "min_loo": 5.6686585745409275,
                  "people": [
                    6.050420168067227,
                    9.8,
                    1.4,
                    9.555555555555555
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    9.008870214752568,
                    4.605975723622782,
                    6.439309056956116,
                    6.461951447245565,
                    6.991363211951447
                  ],
                  "worst": 1.4
                },
                "P-R": {
                  "mean": 4.982399626517274,
                  "min_loo": 3.6061624649859945,
                  "people": [
                    6.218487394957983,
                    3.2,
                    1.4,
                    9.11111111111111
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    9.036647992530346,
                    2.4948646125116714,
                    4.034780578898226,
                    4.779645191409897,
                    4.566059757236228
                  ],
                  "worst": 1.4
                },
                "P-T": {
                  "mean": -0.7542016806722689,
                  "min_loo": -1.0056022408963585,
                  "people": [
                    -2.0168067226890756,
                    -1.0,
                    0.0,
                    0.0
                  ],
                  "positive_people": 0,
                  "positive_seeds": 1,
                  "seeds": [
                    3.13375350140056,
                    -2.658029878618114,
                    -1.395891690009337,
                    -2.007002801120448,
                    -0.8438375350140056
                  ],
                  "worst": -2.0168067226890756
                },
                "P-U": {
                  "mean": 6.762278244631186,
                  "min_loo": 5.549704326174915,
                  "people": [
                    7.226890756302521,
                    10.4,
                    1.2,
                    8.222222222222221
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    8.842203548085902,
                    6.008870214752568,
                    5.689309056956116,
                    6.029645191409897,
                    7.241363211951447
                  ],
                  "worst": 1.2
                },
                "P_ACC": {
                  "mean": 85.4344537815126,
                  "min_loo": 83.7126050420168,
                  "people": [
                    84.53781512605042,
                    82.6,
                    90.6,
                    84.0
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    87.97549019607843,
                    83.34173669467788,
                    84.97362278244631,
                    84.88865546218487,
                    85.99276377217554
                  ],
                  "worst": 82.6
                },
                "P_AUC": {
                  "mean": 0.9282491650973007,
                  "min_loo": 0.910678886796401,
                  "people": [
                    0.9219774011299435,
                    0.9028,
                    0.9809599999999999,
                    0.9072592592592592
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.9472744925716677,
                    0.91739012345679,
                    0.9153167608286252,
                    0.9308914835739694,
                    0.930372965055451
                  ],
                  "worst": 0.9028
                },
                "P_F1": {
                  "mean": 0.8537959715645399,
                  "min_loo": 0.8366636509263609,
                  "people": [
                    0.8448573944388589,
                    0.825596722226026,
                    0.905192933479077,
                    0.8395368361141978
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.879446114510843,
                    0.8323124768488666,
                    0.8492124061417978,
                    0.8484071756130119,
                    0.8596016847081804
                  ],
                  "worst": 0.825596722226026
                },
                "P_Kappa": {
                  "mean": 0.7086356028852809,
                  "min_loo": 0.6741808038470415,
                  "people": [
                    0.6905424115411243,
                    0.6519999999999999,
                    0.8119999999999999,
                    0.6799999999999999
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7594723949500659,
                    0.6667274784330364,
                    0.6993699828769814,
                    0.6978063241106719,
                    0.7198018340556498
                  ],
                  "worst": 0.6519999999999999
                },
                "P_L": {
                  "mean": 0.8305555555555555,
                  "min_loo": 0.8140740740740741,
                  "people": [
                    0.8800000000000001,
                    0.7959999999999999,
                    0.8240000000000001,
                    0.8222222222222222
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.9025000000000001,
                    0.793611111111111,
                    0.8255555555555555,
                    0.7922222222222222,
                    0.8388888888888889
                  ],
                  "worst": 0.7959999999999999
                },
                "P_R": {
                  "mean": 0.8779868173258004,
                  "min_loo": 0.8413157564344006,
                  "people": [
                    0.8101694915254237,
                    0.8560000000000001,
                    0.9879999999999999,
                    0.8577777777777778
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8568644067796609,
                    0.8729001883239171,
                    0.8736629001883239,
                    0.9056873822975519,
                    0.880819209039548
                  ],
                  "worst": 0.8101694915254237
                },
                "R-C": {
                  "mean": 1.2642390289449112,
                  "min_loo": -0.6476812947401183,
                  "people": [
                    0.16806722689075632,
                    7.0,
                    -1.0,
                    -1.1111111111111112
                  ],
                  "positive_people": 2,
                  "positive_seeds": 4,
                  "seeds": [
                    -1.4565826330532212,
                    2.3004201680672267,
                    1.9444444444444444,
                    1.857609710550887,
                    1.6753034547152195
                  ],
                  "worst": -1.1111111111111112
                },
                "R-D2": {
                  "mean": -5.193510737628385,
                  "min_loo": -6.59134765017118,
                  "people": [
                    -6.218487394957983,
                    -4.0,
                    -1.0,
                    -9.555555555555555
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -6.76750700280112,
                    -5.776143790849673,
                    -3.034780578898226,
                    -5.390756302521009,
                    -4.998366013071895
                  ],
                  "worst": -9.555555555555555
                },
                "R-H": {
                  "mean": -4.69421101774043,
                  "min_loo": -6.192281356987239,
                  "people": [
                    -6.554621848739496,
                    -1.8,
                    -0.2,
                    -10.222222222222221
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -8.314425770308123,
                    -3.2362278244631186,
                    -1.8888888888888888,
                    -4.557422969187675,
                    -5.474089635854342
                  ],
                  "worst": -10.222222222222221
                },
                "R-M4": {
                  "mean": 1.7190943043884221,
                  "min_loo": 0.09212573918456271,
                  "people": [
                    -0.16806722689075632,
                    6.6,
                    0.0,
                    0.4444444444444444
                  ],
                  "positive_people": 2,
                  "positive_seeds": 4,
                  "seeds": [
                    -0.027777777777777776,
                    2.111111111111111,
                    2.4045284780578897,
                    1.6823062558356676,
                    2.4253034547152192
                  ],
                  "worst": -0.16806722689075632
                },
                "R-P": {
                  "mean": -4.982399626517274,
                  "min_loo": -6.176532835356364,
                  "people": [
                    -6.218487394957983,
                    -3.2,
                    -1.4,
                    -9.11111111111111
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -9.036647992530346,
                    -2.4948646125116714,
                    -4.034780578898226,
                    -4.779645191409897,
                    -4.566059757236228
                  ],
                  "worst": -9.11111111111111
                },
                "R-T": {
                  "mean": -5.7366013071895425,
                  "min_loo": -7.182135076252723,
                  "people": [
                    -8.235294117647058,
                    -4.2,
                    -1.4,
                    -9.11111111111111
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -5.902894491129786,
                    -5.152894491129786,
                    -5.430672268907563,
                    -6.786647992530345,
                    -5.409897292250234
                  ],
                  "worst": -9.11111111111111
                },
                "R-U": {
                  "mean": 1.7798786181139121,
                  "min_loo": -0.02682850918145036,
                  "people": [
                    1.0084033613445378,
                    7.2,
                    -0.2,
                    -0.8888888888888888
                  ],
                  "positive_people": 2,
                  "positive_seeds": 4,
                  "seeds": [
                    -0.19444444444444445,
                    3.5140056022408963,
                    1.6545284780578897,
                    1.25,
                    2.6753034547152192
                  ],
                  "worst": -0.8888888888888888
                },
                "R_ACC": {
                  "mean": 80.45205415499534,
                  "min_loo": 77.53607220666044,
                  "people": [
                    78.31932773109244,
                    79.4,
                    89.2,
                    74.88888888888889
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    78.93884220354809,
                    80.8468720821662,
                    80.93884220354809,
                    80.10901027077497,
                    81.4267040149393
                  ],
                  "worst": 74.88888888888889
                },
                "R_AUC": {
                  "mean": 0.8771387152123875,
                  "min_loo": 0.8439716202831834,
                  "people": [
                    0.8466101694915255,
                    0.8632799999999999,
                    0.9766400000000001,
                    0.8220246913580247
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8729198577108181,
                    0.8879929273906675,
                    0.8797625444653694,
                    0.863269470600544,
                    0.8817487758945386
                  ],
                  "worst": 0.8220246913580247
                },
                "R_F1": {
                  "mean": 0.8032122814443559,
                  "min_loo": 0.7739576740972648,
                  "people": [
                    0.7824247494871502,
                    0.7921159134303541,
                    0.8909761034856292,
                    0.74733235937429
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7869492357601682,
                    0.8075412769833121,
                    0.8088825007884253,
                    0.7996750221235732,
                    0.8130133715663006
                  ],
                  "worst": 0.74733235937429
                },
                "R_Kappa": {
                  "mean": 0.6089437283798134,
                  "min_loo": 0.5505916378397512,
                  "people": [
                    0.5659971357414758,
                    0.5880000000000001,
                    0.784,
                    0.49777777777777776
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.578624428416537,
                    0.6168733119778909,
                    0.6186886533176286,
                    0.6020985473105616,
                    0.628433700876449
                  ],
                  "worst": 0.49777777777777776
                },
                "R_L": {
                  "mean": 0.7887777777777778,
                  "min_loo": 0.7739259259259259,
                  "people": [
                    0.8333333333333334,
                    0.7,
                    0.804,
                    0.8177777777777777
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7841666666666667,
                    0.7727777777777778,
                    0.798611111111111,
                    0.778888888888889,
                    0.8094444444444444
                  ],
                  "worst": 0.7
                },
                "R_R": {
                  "mean": 0.8200508474576271,
                  "min_loo": 0.7667344632768361,
                  "people": [
                    0.7322033898305085,
                    0.8880000000000001,
                    0.9800000000000001,
                    0.6799999999999999
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7942843691148777,
                    0.8440112994350283,
                    0.8199811676082862,
                    0.8231073446327684,
                    0.818870056497175
                  ],
                  "worst": 0.6799999999999999
                },
                "T-C": {
                  "mean": 7.000840336134454,
                  "min_loo": 5.601120448179271,
                  "people": [
                    8.403361344537815,
                    11.2,
                    0.4,
                    8.0
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    4.446311858076564,
                    7.453314659197012,
                    7.375116713352008,
                    8.644257703081232,
                    7.0852007469654525
                  ],
                  "worst": 0.4
                },
                "T-D2": {
                  "mean": 0.5430905695611578,
                  "min_loo": 0.05185185185185185,
                  "people": [
                    2.0168067226890756,
                    0.2,
                    0.4,
                    -0.4444444444444444
                  ],
                  "positive_people": 3,
                  "positive_seeds": 3,
                  "seeds": [
                    -0.8646125116713352,
                    -0.623249299719888,
                    2.395891690009337,
                    1.395891690009337,
                    0.411531279178338
                  ],
                  "worst": -0.4444444444444444
                },
                "T-H": {
                  "mean": 1.042390289449113,
                  "min_loo": 0.589853719265484,
                  "people": [
                    1.680672268907563,
                    2.4,
                    1.2,
                    -1.1111111111111112
                  ],
                  "positive_people": 3,
                  "positive_seeds": 3,
                  "seeds": [
                    -2.411531279178338,
                    1.9166666666666667,
                    3.541783380018674,
                    2.2292250233426705,
                    -0.0641923436041083
                  ],
                  "worst": -1.1111111111111112
                },
                "T-M4": {
                  "mean": 7.455695611577965,
                  "min_loo": 6.340927482103953,
                  "people": [
                    8.067226890756302,
                    10.8,
                    1.4,
                    9.555555555555555
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    5.875116713352008,
                    7.264005602240896,
                    7.8352007469654525,
                    8.468954248366012,
                    7.8352007469654525
                  ],
                  "worst": 1.4
                },
                "T-P": {
                  "mean": 0.7542016806722689,
                  "min_loo": 0.3333333333333333,
                  "people": [
                    2.0168067226890756,
                    1.0,
                    0.0,
                    0.0
                  ],
                  "positive_people": 2,
                  "positive_seeds": 4,
                  "seeds": [
                    -3.13375350140056,
                    2.658029878618114,
                    1.395891690009337,
                    2.007002801120448,
                    0.8438375350140056
                  ],
                  "worst": 0.0
                },
                "T-R": {
                  "mean": 5.7366013071895425,
                  "min_loo": 4.6117647058823525,
                  "people": [
                    8.235294117647058,
                    4.2,
                    1.4,
                    9.11111111111111
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    5.902894491129786,
                    5.152894491129786,
                    5.430672268907563,
                    6.786647992530345,
                    5.409897292250234
                  ],
                  "worst": 1.4
                },
                "T-U": {
                  "mean": 7.516479925303455,
                  "min_loo": 6.221973233737939,
                  "people": [
                    9.243697478991596,
                    11.4,
                    1.2,
                    8.222222222222221
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    5.708450046685341,
                    8.666900093370682,
                    7.0852007469654525,
                    8.036647992530346,
                    8.085200746965453
                  ],
                  "worst": 1.2
                },
                "T_ACC": {
                  "mean": 86.18865546218487,
                  "min_loo": 84.71820728291317,
                  "people": [
                    86.5546218487395,
                    83.6,
                    90.6,
                    84.0
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    84.84173669467788,
                    85.99976657329599,
                    86.36951447245565,
                    86.89565826330532,
                    86.83660130718954
                  ],
                  "worst": 83.6
                },
                "T_AUC": {
                  "mean": 0.930091123666039,
                  "min_loo": 0.9163881648880517,
                  "people": [
                    0.9341807909604519,
                    0.90328,
                    0.9712,
                    0.9117037037037037
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.9278336053567693,
                    0.9272734044779243,
                    0.9353889725884077,
                    0.9251412010880936,
                    0.9348184348189998
                  ],
                  "worst": 0.90328
                },
                "T_F1": {
                  "mean": 0.8614004540677359,
                  "min_loo": 0.8466818893138167,
                  "people": [
                    0.8651884358973787,
                    0.8351263455697918,
                    0.9055561483294934,
                    0.8397308864742797
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8476379682911285,
                    0.85945600124165,
                    0.8635523434431339,
                    0.8684058797394847,
                    0.8679500776232824
                  ],
                  "worst": 0.8351263455697918
                },
                "T_Kappa": {
                  "mean": 0.7237588193304321,
                  "min_loo": 0.694345092440576,
                  "people": [
                    0.7310352773217283,
                    0.672,
                    0.812,
                    0.6799999999999999
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.6967274784330364,
                    0.7199525783556311,
                    0.7273959265012788,
                    0.7379238444883743,
                    0.7367942688738399
                  ],
                  "worst": 0.672
                },
                "T_L": {
                  "mean": 0.8326111111111111,
                  "min_loo": 0.8201481481481482,
                  "people": [
                    0.8699999999999999,
                    0.768,
                    0.8480000000000001,
                    0.8444444444444444
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8569444444444444,
                    0.8261111111111111,
                    0.8333333333333333,
                    0.8225,
                    0.8241666666666667
                  ],
                  "worst": 0.768
                },
                "T_R": {
                  "mean": 0.8911431261770245,
                  "min_loo": 0.866857501569366,
                  "people": [
                    0.8610169491525423,
                    0.9039999999999999,
                    0.9640000000000001,
                    0.8355555555555556
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8395668549905838,
                    0.8937382297551789,
                    0.8940866290018832,
                    0.9154802259887006,
                    0.9128436911487758
                  ],
                  "worst": 0.8355555555555556
                },
                "U-C": {
                  "mean": -0.515639589169001,
                  "min_loo": -0.620852785558668,
                  "people": [
                    -0.8403361344537815,
                    -0.2,
                    -0.8,
                    -0.2222222222222222
                  ],
                  "positive_people": 0,
                  "positive_seeds": 2,
                  "seeds": [
                    -1.2621381886087768,
                    -1.2135854341736694,
                    0.28991596638655465,
                    0.607609710550887,
                    -1.0
                  ],
                  "worst": -0.8403361344537815
                },
                "U-D2": {
                  "mean": -6.973389355742297,
                  "min_loo": -9.031185807656396,
                  "people": [
                    -7.226890756302521,
                    -11.2,
                    -0.8,
                    -8.666666666666666
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -6.573062558356676,
                    -9.29014939309057,
                    -4.689309056956116,
                    -6.640756302521009,
                    -7.673669467787115
                  ],
                  "worst": -11.2
                },
                "U-H": {
                  "mean": -6.474089635854342,
                  "min_loo": -8.632119514472455,
                  "people": [
                    -7.563025210084033,
                    -9.0,
                    0.0,
                    -9.333333333333334
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -8.119981325863678,
                    -6.750233426704015,
                    -3.5434173669467786,
                    -5.807422969187675,
                    -8.14939309056956
                  ],
                  "worst": -9.333333333333334
                },
                "U-M4": {
                  "mean": -0.060784313725490195,
                  "min_loo": -0.5254901960784314,
                  "people": [
                    -1.1764705882352942,
                    -0.6,
                    0.2,
                    1.3333333333333333
                  ],
                  "positive_people": 2,
                  "positive_seeds": 3,
                  "seeds": [
                    0.16666666666666666,
                    -1.4028944911297851,
                    0.75,
                    0.4323062558356676,
                    -0.25
                  ],
                  "worst": -1.1764705882352942
                },
                "U-P": {
                  "mean": -6.762278244631186,
                  "min_loo": -8.616370992841581,
                  "people": [
                    -7.226890756302521,
                    -10.4,
                    -1.2,
                    -8.222222222222221
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -8.842203548085902,
                    -6.008870214752568,
                    -5.689309056956116,
                    -6.029645191409897,
                    -7.241363211951447
                  ],
                  "worst": -10.4
                },
                "U-R": {
                  "mean": -1.7798786181139121,
                  "min_loo": -2.669467787114846,
                  "people": [
                    -1.0084033613445378,
                    -7.2,
                    0.2,
                    0.8888888888888888
                  ],
                  "positive_people": 2,
                  "positive_seeds": 1,
                  "seeds": [
                    0.19444444444444445,
                    -3.5140056022408963,
                    -1.6545284780578897,
                    -1.25,
                    -2.6753034547152192
                  ],
                  "worst": -7.2
                },
                "U-T": {
                  "mean": -7.516479925303455,
                  "min_loo": -9.62197323373794,
                  "people": [
                    -9.243697478991596,
                    -11.4,
                    -1.2,
                    -8.222222222222221
                  ],
                  "positive_people": 0,
                  "positive_seeds": 0,
                  "seeds": [
                    -5.708450046685341,
                    -8.666900093370682,
                    -7.0852007469654525,
                    -8.036647992530346,
                    -8.085200746965453
                  ],
                  "worst": -11.4
                },
                "U_ACC": {
                  "mean": 78.67217553688143,
                  "min_loo": 75.09623404917522,
                  "people": [
                    77.3109243697479,
                    72.2,
                    89.4,
                    75.77777777777777
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    79.13328664799253,
                    77.3328664799253,
                    79.2843137254902,
                    78.85901027077497,
                    78.75140056022408
                  ],
                  "worst": 72.2
                },
                "U_AUC": {
                  "mean": 0.849823352165725,
                  "min_loo": 0.8109644695543001,
                  "people": [
                    0.8296045197740114,
                    0.7864,
                    0.9663999999999999,
                    0.816888888888889
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.8472652856246077,
                    0.8506955011508683,
                    0.850560661226198,
                    0.8376633396107973,
                    0.862931973216154
                  ],
                  "worst": 0.7864
                },
                "U_F1": {
                  "mean": 0.7836422584369602,
                  "min_loo": 0.7471000560239052,
                  "people": [
                    0.7694080421080396,
                    0.7153554455367875,
                    0.8932688656761254,
                    0.7565366804268882
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7894161434922962,
                    0.7687632434984736,
                    0.7913504091665822,
                    0.7858502487529969,
                    0.7828312472744521
                  ],
                  "worst": 0.7153554455367875
                },
                "U_Kappa": {
                  "mean": 0.5732260192256102,
                  "min_loo": 0.5016346923008136,
                  "people": [
                    0.5453485213468853,
                    0.44399999999999995,
                    0.7879999999999999,
                    0.5155555555555555
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.5824490197003287,
                    0.5462287081641006,
                    0.5855448717948718,
                    0.5770093208217413,
                    0.5748981756470088
                  ],
                  "worst": 0.44399999999999995
                },
                "U_L": {
                  "mean": 0.7737777777777779,
                  "min_loo": 0.7383703703703702,
                  "people": [
                    0.8800000000000001,
                    0.576,
                    0.8480000000000001,
                    0.7911111111111111
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.7825000000000001,
                    0.7630555555555556,
                    0.7455555555555555,
                    0.7758333333333334,
                    0.8019444444444445
                  ],
                  "worst": 0.576
                },
                "U_R": {
                  "mean": 0.7992128060263654,
                  "min_loo": 0.7522837413684872,
                  "people": [
                    0.6644067796610169,
                    0.868,
                    0.9400000000000001,
                    0.7244444444444444
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    0.79969868173258,
                    0.7828154425612053,
                    0.8398399246704332,
                    0.8009510357815444,
                    0.772758945386064
                  ],
                  "worst": 0.6644067796610169
                },
                "augmentation": {
                  "mean": 6.360364145658263,
                  "min_loo": 5.280485527544351,
                  "people": [
                    6.974789915966387,
                    9.6,
                    0.2,
                    8.666666666666666
                  ],
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "seeds": [
                    7.850023342670402,
                    5.772759103641457,
                    4.761321195144725,
                    6.222338935574229,
                    7.195378151260504
                  ],
                  "worst": 0.2
                },
                "bn": {
                  "mean": 0.4019140989729225,
                  "min_loo": 0.20255213196389668,
                  "people": [
                    0.25210084033613445,
                    0.8,
                    1.0,
                    -0.4444444444444444
                  ],
                  "positive_people": 3,
                  "positive_seeds": 4,
                  "seeds": [
                    0.9921802054154996,
                    0.2361111111111111,
                    0.9279878618113913,
                    -0.1926937441643324,
                    0.04598506069094305
                  ],
                  "worst": -0.4444444444444444
                },
                "mirror_x_temporal": {
                  "mean": -2.01844070961718,
                  "min_loo": -3.0616246498599438,
                  "people": [
                    -2.1848739495798317,
                    -8.0,
                    1.0,
                    1.1111111111111112
                  ],
                  "positive_people": 2,
                  "positive_seeds": 1,
                  "seeds": [
                    4.590336134453781,
                    -4.958450046685341,
                    -3.3403361344537816,
                    -3.8646125116713352,
                    -2.519140989729225
                  ],
                  "worst": -8.0
                }
              },
              "development_review": {
                "flags": [],
                "fresh": 120,
                "matched_training_and_evaluation": true,
                "old_run": "2026-12-23_mvcnet_zhou_clock_lab10-full-w1",
                "scope": "CURRENT_WITH_EXACT_REFERENCES",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "C": {
                    "selected": {
                      "gradient_l2": 9.713461422920227,
                      "train_acc": 0.980842103210124,
                      "train_loss": 0.3943756675347686,
                      "val_acc": 0.8893440628476086,
                      "val_ce_original": 0.39017693549394605
                    },
                    "selected_epoch_median": 71.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.617218606472015,
                        "train_acc": 0.7482845775403557,
                        "train_loss": 2.1265993508696557,
                        "val_acc": 0.6160643770856506,
                        "val_ce_original": 0.675826422572136
                      },
                      "11-20": {
                        "gradient_l2": 12.334307289123535,
                        "train_acc": 0.8904619658347773,
                        "train_loss": 1.3256350592523813,
                        "val_acc": 0.7690958704115685,
                        "val_ce_original": 0.5325963218510151
                      },
                      "21-30": {
                        "gradient_l2": 13.118667187690736,
                        "train_acc": 0.9391192658761117,
                        "train_loss": 0.9282064256817101,
                        "val_acc": 0.8164648220244718,
                        "val_ce_original": 0.441633617579937
                      },
                      "81-90": {
                        "gradient_l2": 9.90248339533806,
                        "train_acc": 0.9857406559580415,
                        "train_loss": 0.30632499570026994,
                        "val_acc": 0.85884194243604,
                        "val_ce_original": 0.4238372346013783
                      },
                      "91-100": {
                        "gradient_l2": 9.662924449443818,
                        "train_acc": 0.9855325255328993,
                        "train_loss": 0.27982504691928634,
                        "val_acc": 0.8595027461067852,
                        "val_ce_original": 0.4303807624429464
                      }
                    }
                  },
                  "D2": {
                    "selected": {
                      "gradient_l2": 9.683507227897644,
                      "train_acc": 0.9483817130789214,
                      "train_loss": 0.7339497394859791,
                      "val_acc": 0.9610365684093436,
                      "val_ce_original": 0.1966132629662752
                    },
                    "selected_epoch_median": 75.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.750346868038176,
                        "train_acc": 0.7009681855012003,
                        "train_loss": 2.4418903420865536,
                        "val_acc": 0.579696190211346,
                        "val_ce_original": 0.6841965132951737
                      },
                      "11-20": {
                        "gradient_l2": 7.0811339974403396,
                        "train_acc": 0.878269158228697,
                        "train_loss": 1.6562060590088368,
                        "val_acc": 0.8581025792547272,
                        "val_ce_original": 0.49358062312006956
                      },
                      "21-30": {
                        "gradient_l2": 8.298175039291381,
                        "train_acc": 0.9193491136367993,
                        "train_loss": 1.1802197615802288,
                        "val_acc": 0.9180585198832036,
                        "val_ce_original": 0.29315127186477186
                      },
                      "81-90": {
                        "gradient_l2": 9.60667831659317,
                        "train_acc": 0.9547950459605874,
                        "train_loss": 0.6097583761438728,
                        "val_acc": 0.9317985261401558,
                        "val_ce_original": 0.19321751657873393
                      },
                      "91-100": {
                        "gradient_l2": 9.646301470994949,
                        "train_acc": 0.9559440777497654,
                        "train_loss": 0.5847595710121095,
                        "val_acc": 0.9322113980812012,
                        "val_ce_original": 0.19367879785597325
                      }
                    }
                  },
                  "H": {
                    "selected": {
                      "gradient_l2": 9.240028524398804,
                      "train_acc": 0.9462055552361948,
                      "train_loss": 0.737075961753726,
                      "val_acc": 0.949543763904338,
                      "val_ce_original": 0.21015602797269822
                    },
                    "selected_epoch_median": 82.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.7498024606704705,
                        "train_acc": 0.7009814039604394,
                        "train_loss": 2.4422686161100864,
                        "val_acc": 0.7162149784482759,
                        "val_ce_original": 0.5957686500251294
                      },
                      "11-20": {
                        "gradient_l2": 7.084326815605164,
                        "train_acc": 0.8778986690865095,
                        "train_loss": 1.6572544677555558,
                        "val_acc": 0.8854150444938822,
                        "val_ce_original": 0.39412099882960316
                      },
                      "21-30": {
                        "gradient_l2": 8.293855190277098,
                        "train_acc": 0.9191343861291548,
                        "train_loss": 1.1815567908436062,
                        "val_acc": 0.9076846669911014,
                        "val_ce_original": 0.29571756564080715
                      },
                      "81-90": {
                        "gradient_l2": 9.711327412128448,
                        "train_acc": 0.9547250638493565,
                        "train_loss": 0.6149495568498968,
                        "val_acc": 0.9144990093159067,
                        "val_ce_original": 0.2148059839010239
                      },
                      "91-100": {
                        "gradient_l2": 9.951155664920808,
                        "train_acc": 0.9558475307476055,
                        "train_loss": 0.5924148872680962,
                        "val_acc": 0.9169118464961068,
                        "val_ce_original": 0.2162436357140541
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 10.506042885780335,
                      "train_acc": 0.9794635901268227,
                      "train_loss": 0.40040584541857244,
                      "val_acc": 0.887786776974416,
                      "val_ce_original": 0.38649448826909066
                    },
                    "selected_epoch_median": 68.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.63134087562561,
                        "train_acc": 0.7481297746726778,
                        "train_loss": 2.1260125829279426,
                        "val_acc": 0.6162911916017797,
                        "val_ce_original": 0.675769815146923
                      },
                      "11-20": {
                        "gradient_l2": 12.37941502571106,
                        "train_acc": 0.89018376159622,
                        "train_loss": 1.322761251181364,
                        "val_acc": 0.7689153747219133,
                        "val_ce_original": 0.532297443151474
                      },
                      "21-30": {
                        "gradient_l2": 13.199658896923063,
                        "train_acc": 0.939041469575405,
                        "train_loss": 0.9238522906601428,
                        "val_acc": 0.8166514008620689,
                        "val_ce_original": 0.4420685164630413
                      },
                      "81-90": {
                        "gradient_l2": 9.878815665245055,
                        "train_acc": 0.98608211485767,
                        "train_loss": 0.30141788106411693,
                        "val_acc": 0.857996558676307,
                        "val_ce_original": 0.42563762381672854
                      },
                      "91-100": {
                        "gradient_l2": 9.735023140907286,
                        "train_acc": 0.9857793669401307,
                        "train_loss": 0.2743167573679238,
                        "val_acc": 0.858017762791991,
                        "val_ce_original": 0.43178617589175705
                      }
                    }
                  },
                  "P": {
                    "selected": {
                      "gradient_l2": 9.285829901695251,
                      "train_acc": 0.9497061834645907,
                      "train_loss": 0.7182411581277848,
                      "val_acc": 0.9610669841490544,
                      "val_ce_original": 0.1958201438188553
                    },
                    "selected_epoch_median": 83.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 6.751290519237517,
                        "train_acc": 0.7011739446721029,
                        "train_loss": 2.440863384306431,
                        "val_acc": 0.5796019014182424,
                        "val_ce_original": 0.6841652318835257
                      },
                      "11-20": {
                        "gradient_l2": 7.063104939460755,
                        "train_acc": 0.8783056645944711,
                        "train_loss": 1.6556918537616727,
                        "val_acc": 0.8562320112625139,
                        "val_ce_original": 0.49325851246714586
                      },
                      "21-30": {
                        "gradient_l2": 8.240912041664123,
                        "train_acc": 0.9204107114994541,
                        "train_loss": 1.1807589197903874,
                        "val_acc": 0.9192818409343717,
                        "val_ce_original": 0.29213570185005666
                      },
                      "81-90": {
                        "gradient_l2": 9.41212914466858,
                        "train_acc": 0.95639337704927,
                        "train_loss": 0.6023757575824857,
                        "val_acc": 0.9337060275305896,
                        "val_ce_original": 0.1921887008100748
                      },
                      "91-100": {
                        "gradient_l2": 9.520398224592208,
                        "train_acc": 0.9577616735511739,
                        "train_loss": 0.5773021171800792,
                        "val_acc": 0.9352070008342602,
                        "val_ce_original": 0.19048204582184552
                      }
                    }
                  },
                  "R": {
                    "selected": {
                      "gradient_l2": 10.480545163154602,
                      "train_acc": 0.9712407339733324,
                      "train_loss": 0.5657844409346581,
                      "val_acc": 0.9322137444382645,
                      "val_ce_original": 0.2566530525684357
                    },
                    "selected_epoch_median": 80.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.441923315525056,
                        "train_acc": 0.7548786277110315,
                        "train_loss": 2.211462400406599,
                        "val_acc": 0.6277369820634038,
                        "val_ce_original": 0.6725887444615365
                      },
                      "11-20": {
                        "gradient_l2": 9.131145660877225,
                        "train_acc": 0.8927193245928832,
                        "train_loss": 1.45774196267128,
                        "val_acc": 0.8116056034482758,
                        "val_ce_original": 0.48177559763193134
                      },
                      "21-30": {
                        "gradient_l2": 9.978399047851564,
                        "train_acc": 0.936419488219691,
                        "train_loss": 1.0745178654044867,
                        "val_acc": 0.8750291991101223,
                        "val_ce_original": 0.3435521178692579
                      },
                      "81-90": {
                        "gradient_l2": 9.849841101169588,
                        "train_acc": 0.9754990757925395,
                        "train_loss": 0.5041106063500047,
                        "val_acc": 0.905244977057842,
                        "val_ce_original": 0.2862962029129267
                      },
                      "91-100": {
                        "gradient_l2": 10.134528107643128,
                        "train_acc": 0.9762460503048072,
                        "train_loss": 0.4775743530504406,
                        "val_acc": 0.9061300750834258,
                        "val_ce_original": 0.28081730589270587
                      }
                    }
                  },
                  "T": {
                    "selected": {
                      "gradient_l2": 18.23567306995392,
                      "train_acc": 0.969511405288068,
                      "train_loss": 0.5552957154810428,
                      "val_acc": 0.9487677280311455,
                      "val_ce_original": 0.23957756981253625
                    },
                    "selected_epoch_median": 78.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.91860515117645,
                        "train_acc": 0.7290567140370038,
                        "train_loss": 2.405308001190424,
                        "val_acc": 0.5715413827864294,
                        "val_ce_original": 0.6849466946721077
                      },
                      "11-20": {
                        "gradient_l2": 16.819321823120116,
                        "train_acc": 0.8971763723847769,
                        "train_loss": 1.6569428887218236,
                        "val_acc": 0.8071077238598443,
                        "val_ce_original": 0.5262271194159985
                      },
                      "21-30": {
                        "gradient_l2": 19.315356245040896,
                        "train_acc": 0.9390851858543223,
                        "train_loss": 1.1632394943386317,
                        "val_acc": 0.8865705818965518,
                        "val_ce_original": 0.3440053006261587
                      },
                      "81-90": {
                        "gradient_l2": 17.57894553184509,
                        "train_acc": 0.9762599202601605,
                        "train_loss": 0.483168712258339,
                        "val_acc": 0.9164939342324805,
                        "val_ce_original": 0.24861454017460347
                      },
                      "91-100": {
                        "gradient_l2": 15.59700699329376,
                        "train_acc": 0.9764196569106494,
                        "train_loss": 0.45259986059740187,
                        "val_acc": 0.9187219306173526,
                        "val_ce_original": 0.24360021062195303
                      }
                    }
                  },
                  "U": {
                    "selected": {
                      "gradient_l2": 11.123699831962586,
                      "train_acc": 0.9800017929830037,
                      "train_loss": 0.3788704924285412,
                      "val_acc": 0.891123818131257,
                      "val_ce_original": 0.38677599281072617
                    },
                    "selected_epoch_median": 68.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.631340024471282,
                        "train_acc": 0.7481297746726778,
                        "train_loss": 2.1260125851631164,
                        "val_acc": 0.6934636575361512,
                        "val_ce_original": 0.5966593313217163
                      },
                      "11-20": {
                        "gradient_l2": 12.379414188861848,
                        "train_acc": 0.89018376159622,
                        "train_loss": 1.3227612355351446,
                        "val_acc": 0.7879742248331479,
                        "val_ce_original": 0.48407110735774045
                      },
                      "21-30": {
                        "gradient_l2": 13.199671776294707,
                        "train_acc": 0.9390630212995429,
                        "train_loss": 0.9238524681329728,
                        "val_acc": 0.8188409865127919,
                        "val_ce_original": 0.44188354283571246
                      },
                      "81-90": {
                        "gradient_l2": 9.878756800889969,
                        "train_acc": 0.9861036665818078,
                        "train_loss": 0.3014197531808167,
                        "val_acc": 0.8584487972747498,
                        "val_ce_original": 0.4261486817896366
                      },
                      "91-100": {
                        "gradient_l2": 9.735070927143097,
                        "train_acc": 0.9857793669401307,
                        "train_loss": 0.27431771920062603,
                        "val_acc": 0.858491031701891,
                        "val_ce_original": 0.4300483565032482
                      }
                    }
                  }
                },
                "verified_historical": 40
              },
              "old_run": "2026-12-23_mvcnet_zhou_clock_lab10-full-w1",
              "reference_count": 40,
              "target_provenance": "local historical M4 P, six new arms; four people, repeated trials"
            }
          },
          "disposition": "NO_ADVANTAGE_OVER_SIMPLER vs T | development only. No automatic promotion, further run or paper claim.",
          "fit_count": 120,
          "fit_seal_sha256": "f679de9541ff4b43903d443b3a49c26122c22ea28e59a6a5d226fbcdd0db6db3",
          "gates": {
            "gain": false,
            "harm": true,
            "loo": false,
            "people": false,
            "seed": false
          },
          "hosts_sha256": "cf17feeb91c4a14e36954f88a7221ce2b2cfb291f2d435636621ee73797412a5",
          "intake_proof": {
            "analysis_receipt_sha256": "7ca82add304c4cf8a66ad79af9633a8254250441f37cb132b63544d87cc9cbda",
            "artifact_manifest_sha256": "2a141e52919c8f95dd8ef6ed56ec0ecb40ccce1300ca98e641680cb26fa76d28",
            "contract_sha256": "ee1e84bad1fe940c5f00bef083c0530ecf39a8c5c56ef0de8e15b1d618590205",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-24_mvcnet_zhou_factor_lab10-full-w1",
            "transaction_id": "2026-12-24_mvcnet_zhou_factor_lab10-tx",
            "transfer_bytes": 27434027,
            "verified": true
          },
          "interaction_checks": {
            "loo": false,
            "mean": false,
            "over_repeated": true,
            "over_shared": false,
            "people": false,
            "seeds": false
          },
          "interaction_support": false,
          "leave_one_reselect_sensitivity": [
            {
              "control": "T",
              "gain": -0.3333333333333333,
              "removed_zero_based": 0
            },
            {
              "control": "T",
              "gain": -0.6722689075630253,
              "removed_zero_based": 1
            },
            {
              "control": "T",
              "gain": -1.0056022408963585,
              "removed_zero_based": 2
            },
            {
              "control": "T",
              "gain": -1.0056022408963585,
              "removed_zero_based": 3
            }
          ],
          "outcome": "NO_SIGNAL",
          "primary": {
            "mean": -0.7542016806722689,
            "min_loo": -1.0056022408963585,
            "people": [
              -2.0168067226890756,
              -1.0,
              0.0,
              0.0
            ],
            "positive_people": 0,
            "positive_seeds": 1,
            "seeds": [
              3.13375350140056,
              -2.658029878618114,
              -1.395891690009337,
              -2.007002801120448,
              -0.8438375350140056
            ],
            "worst": -2.0168067226890756
          },
          "round_id": "mvcnet-zhou-factor-v1",
          "run_id": "2026-12-24_mvcnet_zhou_factor_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "strongest_control": "T",
          "transaction_id": "2026-12-24_mvcnet_zhou_factor_lab10-tx",
          "utility_pass": false
        },
        "next_training_authorized": false,
        "reason": "NO_ADVANTAGE_OVER_SIMPLER vs T | development only. No automatic promotion, further run or paper claim.",
        "round_id": "mvcnet-zhou-factor-v1",
        "run_action": "STOP"
      },
      "closing_round": "mvcnet-zhou-factor-v1",
      "closing_run": {
        "analysis_receipt_sha256": "7ca82add304c4cf8a66ad79af9633a8254250441f37cb132b63544d87cc9cbda",
        "artifact_manifest_sha256": "2a141e52919c8f95dd8ef6ed56ec0ecb40ccce1300ca98e641680cb26fa76d28",
        "contract_sha256": "ee1e84bad1fe940c5f00bef083c0530ecf39a8c5c56ef0de8e15b1d618590205",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-24_mvcnet_zhou_factor_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-24_mvcnet_zhou_factor_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-24_mvcnet_zhou_factor_lab10-tx",
        "transfer_bytes": 27434027,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User delegated one Zhou mechanism study: isolate polarity, frequency and BN for T, with earlier P closed. See ai4s/programs/mvcnet/research/zhou_temporal_20261224/AUTHORITY.md"
    },
    {
      "campaign_id": "mvcnet-zhou-temporal-20261224",
      "closed_at": "2026-12-24T03:13:05.164837+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_zhou_temporal_analysis": {
          "check_count": 120,
          "contract_sha256": "2e32a879b7b4ea756f5167b96a47098b07fe77034522713ef573aa171d0dbafc",
          "datasets": {
            "Zhou2016": {
              "cells": [
                {
                  "costs": {
                    "F": [
                      43.038,
                      1573,
                      false,
                      4
                    ],
                    "G": [
                      42.432,
                      1573,
                      false,
                      8
                    ],
                    "N": [
                      25.784,
                      1573,
                      false,
                      2
                    ],
                    "SF": [
                      40.705,
                      1573,
                      false,
                      7
                    ],
                    "SN": [
                      31.705,
                      1573,
                      false,
                      3
                    ],
                    "ST": [
                      45.306,
                      1573,
                      false,
                      9
                    ]
                  },
                  "outer": 0,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 0,
                      "left": 44,
                      "lost": 1,
                      "n": 60,
                      "right": 45
                    },
                    "C vs U B": {
                      "fixed": 0,
                      "left": 47,
                      "lost": 0,
                      "n": 59,
                      "right": 47
                    },
                    "C vs U all": {
                      "fixed": 0,
                      "left": 91,
                      "lost": 1,
                      "n": 119,
                      "right": 92
                    },
                    "F vs C A": {
                      "fixed": 5,
                      "left": 46,
                      "lost": 3,
                      "n": 60,
                      "right": 44
                    },
                    "F vs C B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "F vs C all": {
                      "fixed": 7,
                      "left": 94,
                      "lost": 4,
                      "n": 119,
                      "right": 91
                    },
                    "F vs N A": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 8,
                      "n": 60,
                      "right": 52
                    },
                    "F vs N B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 5,
                      "n": 59,
                      "right": 51
                    },
                    "F vs N all": {
                      "fixed": 4,
                      "left": 94,
                      "lost": 13,
                      "n": 119,
                      "right": 103
                    },
                    "F vs SF A": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 2,
                      "n": 60,
                      "right": 46
                    },
                    "F vs SF B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 0,
                      "n": 59,
                      "right": 46
                    },
                    "F vs SF all": {
                      "fixed": 4,
                      "left": 94,
                      "lost": 2,
                      "n": 119,
                      "right": 92
                    },
                    "F vs SN A": {
                      "fixed": 3,
                      "left": 46,
                      "lost": 10,
                      "n": 60,
                      "right": 53
                    },
                    "F vs SN B": {
                      "fixed": 3,
                      "left": 48,
                      "lost": 6,
                      "n": 59,
                      "right": 51
                    },
                    "F vs SN all": {
                      "fixed": 6,
                      "left": 94,
                      "lost": 16,
                      "n": 119,
                      "right": 104
                    },
                    "F vs ST A": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 10,
                      "n": 60,
                      "right": 54
                    },
                    "F vs ST B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 4,
                      "n": 59,
                      "right": 50
                    },
                    "F vs ST all": {
                      "fixed": 4,
                      "left": 94,
                      "lost": 14,
                      "n": 119,
                      "right": 104
                    },
                    "F vs U A": {
                      "fixed": 5,
                      "left": 46,
                      "lost": 4,
                      "n": 60,
                      "right": 45
                    },
                    "F vs U B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "F vs U all": {
                      "fixed": 7,
                      "left": 94,
                      "lost": 5,
                      "n": 119,
                      "right": 92
                    },
                    "G vs C A": {
                      "fixed": 10,
                      "left": 50,
                      "lost": 4,
                      "n": 60,
                      "right": 44
                    },
                    "G vs C B": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "G vs C all": {
                      "fixed": 15,
                      "left": 99,
                      "lost": 7,
                      "n": 119,
                      "right": 91
                    },
                    "G vs F A": {
                      "fixed": 8,
                      "left": 50,
                      "lost": 4,
                      "n": 60,
                      "right": 46
                    },
                    "G vs F B": {
                      "fixed": 3,
                      "left": 49,
                      "lost": 2,
                      "n": 59,
                      "right": 48
                    },
                    "G vs F all": {
                      "fixed": 11,
                      "left": 99,
                      "lost": 6,
                      "n": 119,
                      "right": 94
                    },
                    "G vs N A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 5,
                      "n": 60,
                      "right": 52
                    },
                    "G vs N B": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "G vs N all": {
                      "fixed": 3,
                      "left": 99,
                      "lost": 7,
                      "n": 119,
                      "right": 103
                    },
                    "G vs SF A": {
                      "fixed": 9,
                      "left": 50,
                      "lost": 5,
                      "n": 60,
                      "right": 46
                    },
                    "G vs SF B": {
                      "fixed": 4,
                      "left": 49,
                      "lost": 1,
                      "n": 59,
                      "right": 46
                    },
                    "G vs SF all": {
                      "fixed": 13,
                      "left": 99,
                      "lost": 6,
                      "n": 119,
                      "right": 92
                    },
                    "G vs SN A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 6,
                      "n": 60,
                      "right": 53
                    },
                    "G vs SN B": {
                      "fixed": 2,
                      "left": 49,
                      "lost": 4,
                      "n": 59,
                      "right": 51
                    },
                    "G vs SN all": {
                      "fixed": 5,
                      "left": 99,
                      "lost": 10,
                      "n": 119,
                      "right": 104
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 50,
                      "lost": 4,
                      "n": 60,
                      "right": 54
                    },
                    "G vs ST B": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "G vs ST all": {
                      "fixed": 0,
                      "left": 99,
                      "lost": 5,
                      "n": 119,
                      "right": 104
                    },
                    "G vs U A": {
                      "fixed": 9,
                      "left": 50,
                      "lost": 4,
                      "n": 60,
                      "right": 45
                    },
                    "G vs U B": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "G vs U all": {
                      "fixed": 14,
                      "left": 99,
                      "lost": 7,
                      "n": 119,
                      "right": 92
                    },
                    "N vs C A": {
                      "fixed": 9,
                      "left": 52,
                      "lost": 1,
                      "n": 60,
                      "right": 44
                    },
                    "N vs C B": {
                      "fixed": 6,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 47
                    },
                    "N vs C all": {
                      "fixed": 15,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 91
                    },
                    "N vs SF A": {
                      "fixed": 10,
                      "left": 52,
                      "lost": 4,
                      "n": 60,
                      "right": 46
                    },
                    "N vs SF B": {
                      "fixed": 6,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 46
                    },
                    "N vs SF all": {
                      "fixed": 16,
                      "left": 103,
                      "lost": 5,
                      "n": 119,
                      "right": 92
                    },
                    "N vs SN A": {
                      "fixed": 2,
                      "left": 52,
                      "lost": 3,
                      "n": 60,
                      "right": 53
                    },
                    "N vs SN B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "N vs SN all": {
                      "fixed": 4,
                      "left": 103,
                      "lost": 5,
                      "n": 119,
                      "right": 104
                    },
                    "N vs ST A": {
                      "fixed": 3,
                      "left": 52,
                      "lost": 5,
                      "n": 60,
                      "right": 54
                    },
                    "N vs ST B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "N vs ST all": {
                      "fixed": 5,
                      "left": 103,
                      "lost": 6,
                      "n": 119,
                      "right": 104
                    },
                    "N vs U A": {
                      "fixed": 8,
                      "left": 52,
                      "lost": 1,
                      "n": 60,
                      "right": 45
                    },
                    "N vs U B": {
                      "fixed": 6,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 47
                    },
                    "N vs U all": {
                      "fixed": 14,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 92
                    },
                    "SF vs C A": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 5,
                      "n": 60,
                      "right": 44
                    },
                    "SF vs C B": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "SF vs C all": {
                      "fixed": 9,
                      "left": 92,
                      "lost": 8,
                      "n": 119,
                      "right": 91
                    },
                    "SF vs SN A": {
                      "fixed": 5,
                      "left": 46,
                      "lost": 12,
                      "n": 60,
                      "right": 53
                    },
                    "SF vs SN B": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 7,
                      "n": 59,
                      "right": 51
                    },
                    "SF vs SN all": {
                      "fixed": 7,
                      "left": 92,
                      "lost": 19,
                      "n": 119,
                      "right": 104
                    },
                    "SF vs U A": {
                      "fixed": 7,
                      "left": 46,
                      "lost": 6,
                      "n": 60,
                      "right": 45
                    },
                    "SF vs U B": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "SF vs U all": {
                      "fixed": 9,
                      "left": 92,
                      "lost": 9,
                      "n": 119,
                      "right": 92
                    },
                    "SN vs C A": {
                      "fixed": 12,
                      "left": 53,
                      "lost": 3,
                      "n": 60,
                      "right": 44
                    },
                    "SN vs C B": {
                      "fixed": 7,
                      "left": 51,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "SN vs C all": {
                      "fixed": 19,
                      "left": 104,
                      "lost": 6,
                      "n": 119,
                      "right": 91
                    },
                    "SN vs U A": {
                      "fixed": 11,
                      "left": 53,
                      "lost": 3,
                      "n": 60,
                      "right": 45
                    },
                    "SN vs U B": {
                      "fixed": 7,
                      "left": 51,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "SN vs U all": {
                      "fixed": 18,
                      "left": 104,
                      "lost": 6,
                      "n": 119,
                      "right": 92
                    },
                    "ST vs C A": {
                      "fixed": 13,
                      "left": 54,
                      "lost": 3,
                      "n": 60,
                      "right": 44
                    },
                    "ST vs C B": {
                      "fixed": 6,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "ST vs C all": {
                      "fixed": 19,
                      "left": 104,
                      "lost": 6,
                      "n": 119,
                      "right": 91
                    },
                    "ST vs SF A": {
                      "fixed": 10,
                      "left": 54,
                      "lost": 2,
                      "n": 60,
                      "right": 46
                    },
                    "ST vs SF B": {
                      "fixed": 5,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 46
                    },
                    "ST vs SF all": {
                      "fixed": 15,
                      "left": 104,
                      "lost": 3,
                      "n": 119,
                      "right": 92
                    },
                    "ST vs SN A": {
                      "fixed": 4,
                      "left": 54,
                      "lost": 3,
                      "n": 60,
                      "right": 53
                    },
                    "ST vs SN B": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 51
                    },
                    "ST vs SN all": {
                      "fixed": 7,
                      "left": 104,
                      "lost": 7,
                      "n": 119,
                      "right": 104
                    },
                    "ST vs U A": {
                      "fixed": 12,
                      "left": 54,
                      "lost": 3,
                      "n": 60,
                      "right": 45
                    },
                    "ST vs U B": {
                      "fixed": 6,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "ST vs U all": {
                      "fixed": 18,
                      "left": 104,
                      "lost": 6,
                      "n": 119,
                      "right": 92
                    },
                    "T vs C A": {
                      "fixed": 8,
                      "left": 50,
                      "lost": 2,
                      "n": 60,
                      "right": 44
                    },
                    "T vs C B": {
                      "fixed": 5,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 47
                    },
                    "T vs C all": {
                      "fixed": 13,
                      "left": 100,
                      "lost": 4,
                      "n": 119,
                      "right": 91
                    },
                    "T vs F A": {
                      "fixed": 6,
                      "left": 50,
                      "lost": 2,
                      "n": 60,
                      "right": 46
                    },
                    "T vs F B": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 48
                    },
                    "T vs F all": {
                      "fixed": 9,
                      "left": 100,
                      "lost": 3,
                      "n": 119,
                      "right": 94
                    },
                    "T vs G A": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 2,
                      "n": 60,
                      "right": 50
                    },
                    "T vs G B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 49
                    },
                    "T vs G all": {
                      "fixed": 3,
                      "left": 100,
                      "lost": 2,
                      "n": 119,
                      "right": 99
                    },
                    "T vs N A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 5,
                      "n": 60,
                      "right": 52
                    },
                    "T vs N B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "T vs N all": {
                      "fixed": 4,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 103
                    },
                    "T vs SF A": {
                      "fixed": 7,
                      "left": 50,
                      "lost": 3,
                      "n": 60,
                      "right": 46
                    },
                    "T vs SF B": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 46
                    },
                    "T vs SF all": {
                      "fixed": 11,
                      "left": 100,
                      "lost": 3,
                      "n": 119,
                      "right": 92
                    },
                    "T vs SN A": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 6,
                      "n": 60,
                      "right": 53
                    },
                    "T vs SN B": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 51
                    },
                    "T vs SN all": {
                      "fixed": 6,
                      "left": 100,
                      "lost": 10,
                      "n": 119,
                      "right": 104
                    },
                    "T vs ST A": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 5,
                      "n": 60,
                      "right": 54
                    },
                    "T vs ST B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "T vs ST all": {
                      "fixed": 2,
                      "left": 100,
                      "lost": 6,
                      "n": 119,
                      "right": 104
                    },
                    "T vs U A": {
                      "fixed": 8,
                      "left": 50,
                      "lost": 3,
                      "n": 60,
                      "right": 45
                    },
                    "T vs U B": {
                      "fixed": 5,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 47
                    },
                    "T vs U all": {
                      "fixed": 13,
                      "left": 100,
                      "lost": 5,
                      "n": 119,
                      "right": 92
                    }
                  },
                  "seed": 0,
                  "stats": {
                    "C": {
                      "ACC": 76.47058823529412,
                      "AUC": 0.8101694915254237,
                      "F1": 0.7609070034443168,
                      "Kappa": 0.5284460798188507,
                      "L": 0.8833333333333333,
                      "R": 0.6440677966101694
                    },
                    "F": {
                      "ACC": 78.99159663865547,
                      "AUC": 0.8641242937853107,
                      "F1": 0.7869674185463659,
                      "Kappa": 0.5790292910711758,
                      "L": 0.9,
                      "R": 0.6779661016949152
                    },
                    "G": {
                      "ACC": 83.19327731092437,
                      "AUC": 0.9355932203389831,
                      "F1": 0.8316355404640634,
                      "Kappa": 0.6636517806670437,
                      "L": 0.8666666666666667,
                      "R": 0.7966101694915254
                    },
                    "N": {
                      "ACC": 86.5546218487395,
                      "AUC": 0.9228813559322034,
                      "F1": 0.8654607122668174,
                      "Kappa": 0.7309974569087313,
                      "L": 0.8833333333333333,
                      "R": 0.847457627118644
                    },
                    "SF": {
                      "ACC": 77.3109243697479,
                      "AUC": 0.8559322033898306,
                      "F1": 0.7665140614780903,
                      "Kappa": 0.5449653023651042,
                      "L": 0.9333333333333333,
                      "R": 0.6101694915254238
                    },
                    "SN": {
                      "ACC": 87.39495798319328,
                      "AUC": 0.9310734463276836,
                      "F1": 0.8736283185840708,
                      "Kappa": 0.7481303795682235,
                      "L": 0.8166666666666667,
                      "R": 0.9322033898305084
                    },
                    "ST": {
                      "ACC": 87.39495798319328,
                      "AUC": 0.9463276836158192,
                      "F1": 0.8738069989395546,
                      "Kappa": 0.7477744807121661,
                      "L": 0.9,
                      "R": 0.847457627118644
                    },
                    "T": {
                      "ACC": 84.03361344537815,
                      "AUC": 0.9350282485875706,
                      "F1": 0.8392006258445346,
                      "Kappa": 0.6802432470654787,
                      "L": 0.9166666666666666,
                      "R": 0.7627118644067796
                    },
                    "U": {
                      "ACC": 77.3109243697479,
                      "AUC": 0.8067796610169492,
                      "F1": 0.7699248120300752,
                      "Kappa": 0.5453516343568701,
                      "L": 0.8833333333333333,
                      "R": 0.6610169491525424
                    }
                  },
                  "values": {
                    "C-F": -2.5210084033613445,
                    "C-G": -6.722689075630252,
                    "C-N": -10.084033613445378,
                    "C-SF": -0.8403361344537815,
                    "C-SN": -10.92436974789916,
                    "C-ST": -10.92436974789916,
                    "C-T": -7.563025210084033,
                    "C-U": -0.8403361344537815,
                    "C_ACC": 76.47058823529412,
                    "C_AUC": 0.8101694915254237,
                    "C_F1": 0.7609070034443168,
                    "C_Kappa": 0.5284460798188507,
                    "C_L": 0.8833333333333333,
                    "C_R": 0.6440677966101694,
                    "F-C": 2.5210084033613445,
                    "F-G": -4.201680672268908,
                    "F-N": -7.563025210084033,
                    "F-SF": 1.680672268907563,
                    "F-SN": -8.403361344537815,
                    "F-ST": -8.403361344537815,
                    "F-T": -5.042016806722689,
                    "F-U": 1.680672268907563,
                    "F_ACC": 78.99159663865547,
                    "F_AUC": 0.8641242937853107,
                    "F_F1": 0.7869674185463659,
                    "F_Kappa": 0.5790292910711758,
                    "F_L": 0.9,
                    "F_R": 0.6779661016949152,
                    "G-C": 6.722689075630252,
                    "G-F": 4.201680672268908,
                    "G-N": -3.361344537815126,
                    "G-SF": 5.882352941176471,
                    "G-SN": -4.201680672268908,
                    "G-ST": -4.201680672268908,
                    "G-T": -0.8403361344537815,
                    "G-U": 5.882352941176471,
                    "G_ACC": 83.19327731092437,
                    "G_AUC": 0.9355932203389831,
                    "G_F1": 0.8316355404640634,
                    "G_Kappa": 0.6636517806670437,
                    "G_L": 0.8666666666666667,
                    "G_R": 0.7966101694915254,
                    "N-C": 10.084033613445378,
                    "N-F": 7.563025210084033,
                    "N-G": 3.361344537815126,
                    "N-SF": 9.243697478991596,
                    "N-SN": -0.8403361344537815,
                    "N-ST": -0.8403361344537815,
                    "N-T": 2.5210084033613445,
                    "N-U": 9.243697478991596,
                    "N_ACC": 86.5546218487395,
                    "N_AUC": 0.9228813559322034,
                    "N_F1": 0.8654607122668174,
                    "N_Kappa": 0.7309974569087313,
                    "N_L": 0.8833333333333333,
                    "N_R": 0.847457627118644,
                    "SF-C": 0.8403361344537815,
                    "SF-F": -1.680672268907563,
                    "SF-G": -5.882352941176471,
                    "SF-N": -9.243697478991596,
                    "SF-SN": -10.084033613445378,
                    "SF-ST": -10.084033613445378,
                    "SF-T": -6.722689075630252,
                    "SF-U": 0.0,
                    "SF_ACC": 77.3109243697479,
                    "SF_AUC": 0.8559322033898306,
                    "SF_F1": 0.7665140614780903,
                    "SF_Kappa": 0.5449653023651042,
                    "SF_L": 0.9333333333333333,
                    "SF_R": 0.6101694915254238,
                    "SN-C": 10.92436974789916,
                    "SN-F": 8.403361344537815,
                    "SN-G": 4.201680672268908,
                    "SN-N": 0.8403361344537815,
                    "SN-SF": 10.084033613445378,
                    "SN-ST": 0.0,
                    "SN-T": 3.361344537815126,
                    "SN-U": 10.084033613445378,
                    "SN_ACC": 87.39495798319328,
                    "SN_AUC": 0.9310734463276836,
                    "SN_F1": 0.8736283185840708,
                    "SN_Kappa": 0.7481303795682235,
                    "SN_L": 0.8166666666666667,
                    "SN_R": 0.9322033898305084,
                    "ST-C": 10.92436974789916,
                    "ST-F": 8.403361344537815,
                    "ST-G": 4.201680672268908,
                    "ST-N": 0.8403361344537815,
                    "ST-SF": 10.084033613445378,
                    "ST-SN": 0.0,
                    "ST-T": 3.361344537815126,
                    "ST-U": 10.084033613445378,
                    "ST_ACC": 87.39495798319328,
                    "ST_AUC": 0.9463276836158192,
                    "ST_F1": 0.8738069989395546,
                    "ST_Kappa": 0.7477744807121661,
                    "ST_L": 0.9,
                    "ST_R": 0.847457627118644,
                    "T-C": 7.563025210084033,
                    "T-F": 5.042016806722689,
                    "T-G": 0.8403361344537815,
                    "T-N": -2.5210084033613445,
                    "T-SF": 6.722689075630252,
                    "T-SN": -3.361344537815126,
                    "T-ST": -3.361344537815126,
                    "T-U": 6.722689075630252,
                    "T_ACC": 84.03361344537815,
                    "T_AUC": 0.9350282485875706,
                    "T_F1": 0.8392006258445346,
                    "T_Kappa": 0.6802432470654787,
                    "T_L": 0.9166666666666666,
                    "T_R": 0.7627118644067796,
                    "U-C": 0.8403361344537815,
                    "U-F": -1.680672268907563,
                    "U-G": -5.882352941176471,
                    "U-N": -9.243697478991596,
                    "U-SF": 0.0,
                    "U-SN": -10.084033613445378,
                    "U-ST": -10.084033613445378,
                    "U-T": -6.722689075630252,
                    "U_ACC": 77.3109243697479,
                    "U_AUC": 0.8067796610169492,
                    "U_F1": 0.7699248120300752,
                    "U_Kappa": 0.5453516343568701,
                    "U_L": 0.8833333333333333,
                    "U_R": 0.6610169491525424,
                    "bn_specificity": -2.5210084033613445,
                    "neg_shared": 10.084033613445378,
                    "neg_split": 7.563025210084033,
                    "shared_interaction": 0.0,
                    "shift_shared": 0.0,
                    "shift_split": 0.0,
                    "split_interaction": -5.042016806722689,
                    "three_way": -5.042016806722689
                  }
                },
                {
                  "costs": {
                    "F": [
                      59.191,
                      1573,
                      false,
                      6
                    ],
                    "G": [
                      65.047,
                      1573,
                      false,
                      7
                    ],
                    "N": [
                      42.911,
                      1573,
                      false,
                      2
                    ],
                    "SF": [
                      49.822,
                      1573,
                      false,
                      4
                    ],
                    "SN": [
                      34.05,
                      1573,
                      false,
                      3
                    ],
                    "ST": [
                      47.116,
                      1573,
                      false,
                      6
                    ]
                  },
                  "outer": 1,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 4,
                      "left": 37,
                      "lost": 1,
                      "n": 50,
                      "right": 34
                    },
                    "C vs U B": {
                      "fixed": 3,
                      "left": 37,
                      "lost": 0,
                      "n": 50,
                      "right": 34
                    },
                    "C vs U all": {
                      "fixed": 7,
                      "left": 74,
                      "lost": 1,
                      "n": 100,
                      "right": 68
                    },
                    "F vs C A": {
                      "fixed": 4,
                      "left": 37,
                      "lost": 4,
                      "n": 50,
                      "right": 37
                    },
                    "F vs C B": {
                      "fixed": 2,
                      "left": 37,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "F vs C all": {
                      "fixed": 6,
                      "left": 74,
                      "lost": 6,
                      "n": 100,
                      "right": 74
                    },
                    "F vs N A": {
                      "fixed": 2,
                      "left": 37,
                      "lost": 7,
                      "n": 50,
                      "right": 42
                    },
                    "F vs N B": {
                      "fixed": 5,
                      "left": 37,
                      "lost": 8,
                      "n": 50,
                      "right": 40
                    },
                    "F vs N all": {
                      "fixed": 7,
                      "left": 74,
                      "lost": 15,
                      "n": 100,
                      "right": 82
                    },
                    "F vs SF A": {
                      "fixed": 0,
                      "left": 37,
                      "lost": 2,
                      "n": 50,
                      "right": 39
                    },
                    "F vs SF B": {
                      "fixed": 1,
                      "left": 37,
                      "lost": 0,
                      "n": 50,
                      "right": 36
                    },
                    "F vs SF all": {
                      "fixed": 1,
                      "left": 74,
                      "lost": 2,
                      "n": 100,
                      "right": 75
                    },
                    "F vs SN A": {
                      "fixed": 2,
                      "left": 37,
                      "lost": 8,
                      "n": 50,
                      "right": 43
                    },
                    "F vs SN B": {
                      "fixed": 5,
                      "left": 37,
                      "lost": 8,
                      "n": 50,
                      "right": 40
                    },
                    "F vs SN all": {
                      "fixed": 7,
                      "left": 74,
                      "lost": 16,
                      "n": 100,
                      "right": 83
                    },
                    "F vs ST A": {
                      "fixed": 1,
                      "left": 37,
                      "lost": 7,
                      "n": 50,
                      "right": 43
                    },
                    "F vs ST B": {
                      "fixed": 5,
                      "left": 37,
                      "lost": 6,
                      "n": 50,
                      "right": 38
                    },
                    "F vs ST all": {
                      "fixed": 6,
                      "left": 74,
                      "lost": 13,
                      "n": 100,
                      "right": 81
                    },
                    "F vs U A": {
                      "fixed": 4,
                      "left": 37,
                      "lost": 1,
                      "n": 50,
                      "right": 34
                    },
                    "F vs U B": {
                      "fixed": 4,
                      "left": 37,
                      "lost": 1,
                      "n": 50,
                      "right": 34
                    },
                    "F vs U all": {
                      "fixed": 8,
                      "left": 74,
                      "lost": 2,
                      "n": 100,
                      "right": 68
                    },
                    "G vs C A": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "G vs C B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "G vs C all": {
                      "fixed": 14,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 74
                    },
                    "G vs F A": {
                      "fixed": 7,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "G vs F B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "G vs F all": {
                      "fixed": 13,
                      "left": 82,
                      "lost": 5,
                      "n": 100,
                      "right": 74
                    },
                    "G vs N A": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "G vs N B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "G vs N all": {
                      "fixed": 5,
                      "left": 82,
                      "lost": 5,
                      "n": 100,
                      "right": 82
                    },
                    "G vs SF A": {
                      "fixed": 5,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 39
                    },
                    "G vs SF B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "G vs SF all": {
                      "fixed": 11,
                      "left": 82,
                      "lost": 4,
                      "n": 100,
                      "right": 75
                    },
                    "G vs SN A": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "G vs SN B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "G vs SN all": {
                      "fixed": 5,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 83
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "G vs ST B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 38
                    },
                    "G vs ST all": {
                      "fixed": 2,
                      "left": 82,
                      "lost": 1,
                      "n": 100,
                      "right": 81
                    },
                    "G vs U A": {
                      "fixed": 11,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 34
                    },
                    "G vs U B": {
                      "fixed": 8,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 34
                    },
                    "G vs U all": {
                      "fixed": 19,
                      "left": 82,
                      "lost": 5,
                      "n": 100,
                      "right": 68
                    },
                    "N vs C A": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "N vs C B": {
                      "fixed": 7,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 37
                    },
                    "N vs C all": {
                      "fixed": 15,
                      "left": 82,
                      "lost": 7,
                      "n": 100,
                      "right": 74
                    },
                    "N vs SF A": {
                      "fixed": 5,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 39
                    },
                    "N vs SF B": {
                      "fixed": 8,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 36
                    },
                    "N vs SF all": {
                      "fixed": 13,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 75
                    },
                    "N vs SN A": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "N vs SN B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "N vs SN all": {
                      "fixed": 0,
                      "left": 82,
                      "lost": 1,
                      "n": 100,
                      "right": 83
                    },
                    "N vs ST A": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 43
                    },
                    "N vs ST B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 38
                    },
                    "N vs ST all": {
                      "fixed": 4,
                      "left": 82,
                      "lost": 3,
                      "n": 100,
                      "right": 81
                    },
                    "N vs U A": {
                      "fixed": 11,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 34
                    },
                    "N vs U B": {
                      "fixed": 10,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 34
                    },
                    "N vs U all": {
                      "fixed": 21,
                      "left": 82,
                      "lost": 7,
                      "n": 100,
                      "right": 68
                    },
                    "SF vs C A": {
                      "fixed": 4,
                      "left": 39,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "SF vs C B": {
                      "fixed": 2,
                      "left": 36,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "SF vs C all": {
                      "fixed": 6,
                      "left": 75,
                      "lost": 5,
                      "n": 100,
                      "right": 74
                    },
                    "SF vs SN A": {
                      "fixed": 2,
                      "left": 39,
                      "lost": 6,
                      "n": 50,
                      "right": 43
                    },
                    "SF vs SN B": {
                      "fixed": 4,
                      "left": 36,
                      "lost": 8,
                      "n": 50,
                      "right": 40
                    },
                    "SF vs SN all": {
                      "fixed": 6,
                      "left": 75,
                      "lost": 14,
                      "n": 100,
                      "right": 83
                    },
                    "SF vs U A": {
                      "fixed": 6,
                      "left": 39,
                      "lost": 1,
                      "n": 50,
                      "right": 34
                    },
                    "SF vs U B": {
                      "fixed": 4,
                      "left": 36,
                      "lost": 2,
                      "n": 50,
                      "right": 34
                    },
                    "SF vs U all": {
                      "fixed": 10,
                      "left": 75,
                      "lost": 3,
                      "n": 100,
                      "right": 68
                    },
                    "SN vs C A": {
                      "fixed": 9,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "SN vs C B": {
                      "fixed": 7,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 37
                    },
                    "SN vs C all": {
                      "fixed": 16,
                      "left": 83,
                      "lost": 7,
                      "n": 100,
                      "right": 74
                    },
                    "SN vs U A": {
                      "fixed": 12,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 34
                    },
                    "SN vs U B": {
                      "fixed": 10,
                      "left": 40,
                      "lost": 4,
                      "n": 50,
                      "right": 34
                    },
                    "SN vs U all": {
                      "fixed": 22,
                      "left": 83,
                      "lost": 7,
                      "n": 100,
                      "right": 68
                    },
                    "ST vs C A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "ST vs C B": {
                      "fixed": 6,
                      "left": 38,
                      "lost": 5,
                      "n": 50,
                      "right": 37
                    },
                    "ST vs C all": {
                      "fixed": 14,
                      "left": 81,
                      "lost": 7,
                      "n": 100,
                      "right": 74
                    },
                    "ST vs SF A": {
                      "fixed": 5,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 39
                    },
                    "ST vs SF B": {
                      "fixed": 6,
                      "left": 38,
                      "lost": 4,
                      "n": 50,
                      "right": 36
                    },
                    "ST vs SF all": {
                      "fixed": 11,
                      "left": 81,
                      "lost": 5,
                      "n": 100,
                      "right": 75
                    },
                    "ST vs SN A": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 43
                    },
                    "ST vs SN B": {
                      "fixed": 0,
                      "left": 38,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "ST vs SN all": {
                      "fixed": 3,
                      "left": 81,
                      "lost": 5,
                      "n": 100,
                      "right": 83
                    },
                    "ST vs U A": {
                      "fixed": 11,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 34
                    },
                    "ST vs U B": {
                      "fixed": 8,
                      "left": 38,
                      "lost": 4,
                      "n": 50,
                      "right": 34
                    },
                    "ST vs U all": {
                      "fixed": 19,
                      "left": 81,
                      "lost": 6,
                      "n": 100,
                      "right": 68
                    },
                    "T vs C A": {
                      "fixed": 9,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "T vs C B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "T vs C all": {
                      "fixed": 15,
                      "left": 83,
                      "lost": 6,
                      "n": 100,
                      "right": 74
                    },
                    "T vs F A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "T vs F B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 37
                    },
                    "T vs F all": {
                      "fixed": 14,
                      "left": 83,
                      "lost": 5,
                      "n": 100,
                      "right": 74
                    },
                    "T vs G A": {
                      "fixed": 1,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "T vs G B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "T vs G all": {
                      "fixed": 1,
                      "left": 83,
                      "lost": 0,
                      "n": 100,
                      "right": 82
                    },
                    "T vs N A": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "T vs N B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "T vs N all": {
                      "fixed": 5,
                      "left": 83,
                      "lost": 4,
                      "n": 100,
                      "right": 82
                    },
                    "T vs SF A": {
                      "fixed": 6,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 39
                    },
                    "T vs SF B": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "T vs SF all": {
                      "fixed": 12,
                      "left": 83,
                      "lost": 4,
                      "n": 100,
                      "right": 75
                    },
                    "T vs SN A": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 43
                    },
                    "T vs SN B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "T vs SN all": {
                      "fixed": 5,
                      "left": 83,
                      "lost": 5,
                      "n": 100,
                      "right": 83
                    },
                    "T vs ST A": {
                      "fixed": 1,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "T vs ST B": {
                      "fixed": 2,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 38
                    },
                    "T vs ST all": {
                      "fixed": 3,
                      "left": 83,
                      "lost": 1,
                      "n": 100,
                      "right": 81
                    },
                    "T vs U A": {
                      "fixed": 12,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 34
                    },
                    "T vs U B": {
                      "fixed": 8,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 34
                    },
                    "T vs U all": {
                      "fixed": 20,
                      "left": 83,
                      "lost": 5,
                      "n": 100,
                      "right": 68
                    }
                  },
                  "seed": 0,
                  "stats": {
                    "C": {
                      "ACC": 74.0,
                      "AUC": 0.7672,
                      "F1": 0.7395833333333333,
                      "Kappa": 0.48,
                      "L": 0.7,
                      "R": 0.78
                    },
                    "F": {
                      "ACC": 74.0,
                      "AUC": 0.7656,
                      "F1": 0.7362012987012987,
                      "Kappa": 0.48,
                      "L": 0.62,
                      "R": 0.86
                    },
                    "G": {
                      "ACC": 82.0,
                      "AUC": 0.8852,
                      "F1": 0.8193496587715776,
                      "Kappa": 0.6399999999999999,
                      "L": 0.76,
                      "R": 0.88
                    },
                    "N": {
                      "ACC": 82.0,
                      "AUC": 0.8832,
                      "F1": 0.8197115384615384,
                      "Kappa": 0.6399999999999999,
                      "L": 0.86,
                      "R": 0.78
                    },
                    "SF": {
                      "ACC": 75.0,
                      "AUC": 0.7984,
                      "F1": 0.7469379491851402,
                      "Kappa": 0.5,
                      "L": 0.64,
                      "R": 0.86
                    },
                    "SN": {
                      "ACC": 83.0,
                      "AUC": 0.8964,
                      "F1": 0.8295739348370927,
                      "Kappa": 0.6599999999999999,
                      "L": 0.88,
                      "R": 0.78
                    },
                    "ST": {
                      "ACC": 81.0,
                      "AUC": 0.8892,
                      "F1": 0.8098288459613652,
                      "Kappa": 0.6200000000000001,
                      "L": 0.78,
                      "R": 0.84
                    },
                    "T": {
                      "ACC": 83.0,
                      "AUC": 0.8908,
                      "F1": 0.8295739348370927,
                      "Kappa": 0.6599999999999999,
                      "L": 0.78,
                      "R": 0.88
                    },
                    "U": {
                      "ACC": 68.0,
                      "AUC": 0.7328,
                      "F1": 0.6767676767676768,
                      "Kappa": 0.3600000000000001,
                      "L": 0.58,
                      "R": 0.78
                    }
                  },
                  "values": {
                    "C-F": 0.0,
                    "C-G": -8.0,
                    "C-N": -8.0,
                    "C-SF": -1.0,
                    "C-SN": -9.0,
                    "C-ST": -7.0,
                    "C-T": -9.0,
                    "C-U": 6.0,
                    "C_ACC": 74.0,
                    "C_AUC": 0.7672,
                    "C_F1": 0.7395833333333333,
                    "C_Kappa": 0.48,
                    "C_L": 0.7,
                    "C_R": 0.78,
                    "F-C": 0.0,
                    "F-G": -8.0,
                    "F-N": -8.0,
                    "F-SF": -1.0,
                    "F-SN": -9.0,
                    "F-ST": -7.0,
                    "F-T": -9.0,
                    "F-U": 6.0,
                    "F_ACC": 74.0,
                    "F_AUC": 0.7656,
                    "F_F1": 0.7362012987012987,
                    "F_Kappa": 0.48,
                    "F_L": 0.62,
                    "F_R": 0.86,
                    "G-C": 8.0,
                    "G-F": 8.0,
                    "G-N": 0.0,
                    "G-SF": 7.0,
                    "G-SN": -1.0,
                    "G-ST": 1.0,
                    "G-T": -1.0,
                    "G-U": 14.0,
                    "G_ACC": 82.0,
                    "G_AUC": 0.8852,
                    "G_F1": 0.8193496587715776,
                    "G_Kappa": 0.6399999999999999,
                    "G_L": 0.76,
                    "G_R": 0.88,
                    "N-C": 8.0,
                    "N-F": 8.0,
                    "N-G": 0.0,
                    "N-SF": 7.0,
                    "N-SN": -1.0,
                    "N-ST": 1.0,
                    "N-T": -1.0,
                    "N-U": 14.0,
                    "N_ACC": 82.0,
                    "N_AUC": 0.8832,
                    "N_F1": 0.8197115384615384,
                    "N_Kappa": 0.6399999999999999,
                    "N_L": 0.86,
                    "N_R": 0.78,
                    "SF-C": 1.0,
                    "SF-F": 1.0,
                    "SF-G": -7.0,
                    "SF-N": -7.0,
                    "SF-SN": -8.0,
                    "SF-ST": -6.0,
                    "SF-T": -8.0,
                    "SF-U": 7.0,
                    "SF_ACC": 75.0,
                    "SF_AUC": 0.7984,
                    "SF_F1": 0.7469379491851402,
                    "SF_Kappa": 0.5,
                    "SF_L": 0.64,
                    "SF_R": 0.86,
                    "SN-C": 9.0,
                    "SN-F": 9.0,
                    "SN-G": 1.0,
                    "SN-N": 1.0,
                    "SN-SF": 8.0,
                    "SN-ST": 2.0,
                    "SN-T": 0.0,
                    "SN-U": 15.0,
                    "SN_ACC": 83.0,
                    "SN_AUC": 0.8964,
                    "SN_F1": 0.8295739348370927,
                    "SN_Kappa": 0.6599999999999999,
                    "SN_L": 0.88,
                    "SN_R": 0.78,
                    "ST-C": 7.0,
                    "ST-F": 7.0,
                    "ST-G": -1.0,
                    "ST-N": -1.0,
                    "ST-SF": 6.0,
                    "ST-SN": -2.0,
                    "ST-T": -2.0,
                    "ST-U": 13.0,
                    "ST_ACC": 81.0,
                    "ST_AUC": 0.8892,
                    "ST_F1": 0.8098288459613652,
                    "ST_Kappa": 0.6200000000000001,
                    "ST_L": 0.78,
                    "ST_R": 0.84,
                    "T-C": 9.0,
                    "T-F": 9.0,
                    "T-G": 1.0,
                    "T-N": 1.0,
                    "T-SF": 8.0,
                    "T-SN": 0.0,
                    "T-ST": 2.0,
                    "T-U": 15.0,
                    "T_ACC": 83.0,
                    "T_AUC": 0.8908,
                    "T_F1": 0.8295739348370927,
                    "T_Kappa": 0.6599999999999999,
                    "T_L": 0.78,
                    "T_R": 0.88,
                    "U-C": -6.0,
                    "U-F": -6.0,
                    "U-G": -14.0,
                    "U-N": -14.0,
                    "U-SF": -7.0,
                    "U-SN": -15.0,
                    "U-ST": -13.0,
                    "U-T": -15.0,
                    "U_ACC": 68.0,
                    "U_AUC": 0.7328,
                    "U_F1": 0.6767676767676768,
                    "U_Kappa": 0.3600000000000001,
                    "U_L": 0.58,
                    "U_R": 0.78,
                    "bn_specificity": -4.0,
                    "neg_shared": 10.5,
                    "neg_split": 8.5,
                    "shared_interaction": -9.0,
                    "shift_shared": 2.5,
                    "shift_split": 0.5,
                    "split_interaction": 1.0,
                    "three_way": 10.0
                  }
                },
                {
                  "costs": {
                    "F": [
                      55.906,
                      1573,
                      false,
                      3
                    ],
                    "G": [
                      55.739,
                      1573,
                      false,
                      8
                    ],
                    "N": [
                      40.12,
                      1573,
                      false,
                      5
                    ],
                    "SF": [
                      62.17,
                      1573,
                      false,
                      1
                    ],
                    "SN": [
                      30.871,
                      933,
                      false,
                      5
                    ],
                    "ST": [
                      59.067,
                      1573,
                      false,
                      9
                    ]
                  },
                  "outer": 2,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "C vs U B": {
                      "fixed": 1,
                      "left": 41,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "C vs U all": {
                      "fixed": 2,
                      "left": 90,
                      "lost": 1,
                      "n": 100,
                      "right": 89
                    },
                    "F vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "F vs C B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "F vs C all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 90
                    },
                    "F vs N A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "F vs N B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "F vs N all": {
                      "fixed": 1,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "F vs SF A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "F vs SF B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "F vs SF all": {
                      "fixed": 0,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 91
                    },
                    "F vs SN A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "F vs SN B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "F vs SN all": {
                      "fixed": 0,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 91
                    },
                    "F vs ST A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "F vs ST B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "F vs ST all": {
                      "fixed": 1,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 90
                    },
                    "F vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "F vs U B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "F vs U all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    },
                    "G vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "G vs C B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "G vs C all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 3,
                      "n": 100,
                      "right": 90
                    },
                    "G vs F A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "G vs F B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "G vs F all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 91
                    },
                    "G vs N A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "G vs N B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 43
                    },
                    "G vs N all": {
                      "fixed": 1,
                      "left": 89,
                      "lost": 3,
                      "n": 100,
                      "right": 91
                    },
                    "G vs SF A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "G vs SF B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "G vs SF all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 91
                    },
                    "G vs SN A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "G vs SN B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "G vs SN all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 91
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "G vs ST B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "G vs ST all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 1,
                      "n": 100,
                      "right": 90
                    },
                    "G vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "G vs U B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "G vs U all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    },
                    "N vs C A": {
                      "fixed": 1,
                      "left": 48,
                      "lost": 2,
                      "n": 50,
                      "right": 49
                    },
                    "N vs C B": {
                      "fixed": 2,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "N vs C all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 90
                    },
                    "N vs SF A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs SF B": {
                      "fixed": 1,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "N vs SF all": {
                      "fixed": 1,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "N vs SN A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs SN B": {
                      "fixed": 1,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "N vs SN all": {
                      "fixed": 1,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "N vs ST A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs ST B": {
                      "fixed": 2,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "N vs ST all": {
                      "fixed": 2,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 90
                    },
                    "N vs U A": {
                      "fixed": 1,
                      "left": 48,
                      "lost": 2,
                      "n": 50,
                      "right": 49
                    },
                    "N vs U B": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "N vs U all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    },
                    "SF vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "SF vs C B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "SF vs C all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 90
                    },
                    "SF vs SN A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "SF vs SN B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "SF vs SN all": {
                      "fixed": 0,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 91
                    },
                    "SF vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "SF vs U B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "SF vs U all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    },
                    "SN vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "SN vs C B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "SN vs C all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 90
                    },
                    "SN vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "SN vs U B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "SN vs U all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    },
                    "ST vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs C B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "ST vs C all": {
                      "fixed": 3,
                      "left": 90,
                      "lost": 3,
                      "n": 100,
                      "right": 90
                    },
                    "ST vs SF A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs SF B": {
                      "fixed": 0,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "ST vs SF all": {
                      "fixed": 0,
                      "left": 90,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "ST vs SN A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs SN B": {
                      "fixed": 0,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "ST vs SN all": {
                      "fixed": 0,
                      "left": 90,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "ST vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs U B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "ST vs U all": {
                      "fixed": 3,
                      "left": 90,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    },
                    "T vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "T vs C B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "T vs C all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 3,
                      "n": 100,
                      "right": 90
                    },
                    "T vs F A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs F B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "T vs F all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 91
                    },
                    "T vs G A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs G B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "T vs G all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 0,
                      "n": 100,
                      "right": 89
                    },
                    "T vs N A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "T vs N B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 43
                    },
                    "T vs N all": {
                      "fixed": 1,
                      "left": 89,
                      "lost": 3,
                      "n": 100,
                      "right": 91
                    },
                    "T vs SF A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs SF B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "T vs SF all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 91
                    },
                    "T vs SN A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs SN B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "T vs SN all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 91
                    },
                    "T vs ST A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs ST B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "T vs ST all": {
                      "fixed": 0,
                      "left": 89,
                      "lost": 1,
                      "n": 100,
                      "right": 90
                    },
                    "T vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "T vs U B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "T vs U all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 2,
                      "n": 100,
                      "right": 89
                    }
                  },
                  "seed": 0,
                  "stats": {
                    "C": {
                      "ACC": 90.0,
                      "AUC": 0.9692,
                      "F1": 0.8996386993175431,
                      "Kappa": 0.8,
                      "L": 0.84,
                      "R": 0.96
                    },
                    "F": {
                      "ACC": 91.0,
                      "AUC": 0.9624,
                      "F1": 0.9097744360902256,
                      "Kappa": 0.8200000000000001,
                      "L": 0.86,
                      "R": 0.96
                    },
                    "G": {
                      "ACC": 89.0,
                      "AUC": 0.9656,
                      "F1": 0.8894583458948849,
                      "Kappa": 0.78,
                      "L": 0.82,
                      "R": 0.96
                    },
                    "N": {
                      "ACC": 91.0,
                      "AUC": 0.982,
                      "F1": 0.9099189270343309,
                      "Kappa": 0.8200000000000001,
                      "L": 0.88,
                      "R": 0.94
                    },
                    "SF": {
                      "ACC": 91.0,
                      "AUC": 0.9596,
                      "F1": 0.9097744360902256,
                      "Kappa": 0.8200000000000001,
                      "L": 0.86,
                      "R": 0.96
                    },
                    "SN": {
                      "ACC": 91.0,
                      "AUC": 0.9828,
                      "F1": 0.9097744360902256,
                      "Kappa": 0.8200000000000001,
                      "L": 0.86,
                      "R": 0.96
                    },
                    "ST": {
                      "ACC": 90.0,
                      "AUC": 0.9712,
                      "F1": 0.8996386993175431,
                      "Kappa": 0.8,
                      "L": 0.84,
                      "R": 0.96
                    },
                    "T": {
                      "ACC": 89.0,
                      "AUC": 0.966,
                      "F1": 0.8894583458948849,
                      "Kappa": 0.78,
                      "L": 0.82,
                      "R": 0.96
                    },
                    "U": {
                      "ACC": 89.0,
                      "AUC": 0.968,
                      "F1": 0.8891017239641092,
                      "Kappa": 0.78,
                      "L": 0.8,
                      "R": 0.98
                    }
                  },
                  "values": {
                    "C-F": -1.0,
                    "C-G": 1.0,
                    "C-N": -1.0,
                    "C-SF": -1.0,
                    "C-SN": -1.0,
                    "C-ST": 0.0,
                    "C-T": 1.0,
                    "C-U": 1.0,
                    "C_ACC": 90.0,
                    "C_AUC": 0.9692,
                    "C_F1": 0.8996386993175431,
                    "C_Kappa": 0.8,
                    "C_L": 0.84,
                    "C_R": 0.96,
                    "F-C": 1.0,
                    "F-G": 2.0,
                    "F-N": 0.0,
                    "F-SF": 0.0,
                    "F-SN": 0.0,
                    "F-ST": 1.0,
                    "F-T": 2.0,
                    "F-U": 2.0,
                    "F_ACC": 91.0,
                    "F_AUC": 0.9624,
                    "F_F1": 0.9097744360902256,
                    "F_Kappa": 0.8200000000000001,
                    "F_L": 0.86,
                    "F_R": 0.96,
                    "G-C": -1.0,
                    "G-F": -2.0,
                    "G-N": -2.0,
                    "G-SF": -2.0,
                    "G-SN": -2.0,
                    "G-ST": -1.0,
                    "G-T": 0.0,
                    "G-U": 0.0,
                    "G_ACC": 89.0,
                    "G_AUC": 0.9656,
                    "G_F1": 0.8894583458948849,
                    "G_Kappa": 0.78,
                    "G_L": 0.82,
                    "G_R": 0.96,
                    "N-C": 1.0,
                    "N-F": 0.0,
                    "N-G": 2.0,
                    "N-SF": 0.0,
                    "N-SN": 0.0,
                    "N-ST": 1.0,
                    "N-T": 2.0,
                    "N-U": 2.0,
                    "N_ACC": 91.0,
                    "N_AUC": 0.982,
                    "N_F1": 0.9099189270343309,
                    "N_Kappa": 0.8200000000000001,
                    "N_L": 0.88,
                    "N_R": 0.94,
                    "SF-C": 1.0,
                    "SF-F": 0.0,
                    "SF-G": 2.0,
                    "SF-N": 0.0,
                    "SF-SN": 0.0,
                    "SF-ST": 1.0,
                    "SF-T": 2.0,
                    "SF-U": 2.0,
                    "SF_ACC": 91.0,
                    "SF_AUC": 0.9596,
                    "SF_F1": 0.9097744360902256,
                    "SF_Kappa": 0.8200000000000001,
                    "SF_L": 0.86,
                    "SF_R": 0.96,
                    "SN-C": 1.0,
                    "SN-F": 0.0,
                    "SN-G": 2.0,
                    "SN-N": 0.0,
                    "SN-SF": 0.0,
                    "SN-ST": 1.0,
                    "SN-T": 2.0,
                    "SN-U": 2.0,
                    "SN_ACC": 91.0,
                    "SN_AUC": 0.9828,
                    "SN_F1": 0.9097744360902256,
                    "SN_Kappa": 0.8200000000000001,
                    "SN_L": 0.86,
                    "SN_R": 0.96,
                    "ST-C": 0.0,
                    "ST-F": -1.0,
                    "ST-G": 1.0,
                    "ST-N": -1.0,
                    "ST-SF": -1.0,
                    "ST-SN": -1.0,
                    "ST-T": 1.0,
                    "ST-U": 1.0,
                    "ST_ACC": 90.0,
                    "ST_AUC": 0.9712,
                    "ST_F1": 0.8996386993175431,
                    "ST_Kappa": 0.8,
                    "ST_L": 0.84,
                    "ST_R": 0.96,
                    "T-C": -1.0,
                    "T-F": -2.0,
                    "T-G": 0.0,
                    "T-N": -2.0,
                    "T-SF": -2.0,
                    "T-SN": -2.0,
                    "T-ST": -1.0,
                    "T-U": 0.0,
                    "T_ACC": 89.0,
                    "T_AUC": 0.966,
                    "T_F1": 0.8894583458948849,
                    "T_Kappa": 0.78,
                    "T_L": 0.82,
                    "T_R": 0.96,
                    "U-C": -1.0,
                    "U-F": -2.0,
                    "U-G": 0.0,
                    "U-N": -2.0,
                    "U-SF": -2.0,
                    "U-SN": -2.0,
                    "U-ST": -1.0,
                    "U-T": 0.0,
                    "U_ACC": 89.0,
                    "U_AUC": 0.968,
                    "U_F1": 0.8891017239641092,
                    "U_Kappa": 0.78,
                    "U_L": 0.8,
                    "U_R": 0.98,
                    "bn_specificity": -2.0,
                    "neg_shared": 0.5,
                    "neg_split": -0.5,
                    "shared_interaction": -3.0,
                    "shift_shared": 0.5,
                    "shift_split": -0.5,
                    "split_interaction": -3.0,
                    "three_way": 0.0
                  }
                },
                {
                  "costs": {
                    "F": [
                      50.697,
                      1573,
                      false,
                      4
                    ],
                    "G": [
                      53.943,
                      1573,
                      false,
                      5
                    ],
                    "N": [
                      30.439,
                      1261,
                      false,
                      2
                    ],
                    "SF": [
                      47.175,
                      1259,
                      false,
                      3
                    ],
                    "SN": [
                      45.122,
                      1573,
                      false,
                      9
                    ],
                    "ST": [
                      56.859,
                      1573,
                      false,
                      2
                    ]
                  },
                  "outer": 3,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 4,
                      "left": 28,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "C vs U B": {
                      "fixed": 0,
                      "left": 45,
                      "lost": 3,
                      "n": 50,
                      "right": 48
                    },
                    "C vs U all": {
                      "fixed": 4,
                      "left": 73,
                      "lost": 5,
                      "n": 90,
                      "right": 74
                    },
                    "F vs C A": {
                      "fixed": 3,
                      "left": 27,
                      "lost": 4,
                      "n": 40,
                      "right": 28
                    },
                    "F vs C B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 45
                    },
                    "F vs C all": {
                      "fixed": 5,
                      "left": 74,
                      "lost": 4,
                      "n": 90,
                      "right": 73
                    },
                    "F vs N A": {
                      "fixed": 1,
                      "left": 27,
                      "lost": 5,
                      "n": 40,
                      "right": 31
                    },
                    "F vs N B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 48
                    },
                    "F vs N all": {
                      "fixed": 2,
                      "left": 74,
                      "lost": 7,
                      "n": 90,
                      "right": 79
                    },
                    "F vs SF A": {
                      "fixed": 0,
                      "left": 27,
                      "lost": 3,
                      "n": 40,
                      "right": 30
                    },
                    "F vs SF B": {
                      "fixed": 0,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 47
                    },
                    "F vs SF all": {
                      "fixed": 0,
                      "left": 74,
                      "lost": 3,
                      "n": 90,
                      "right": 77
                    },
                    "F vs SN A": {
                      "fixed": 0,
                      "left": 27,
                      "lost": 4,
                      "n": 40,
                      "right": 31
                    },
                    "F vs SN B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "F vs SN all": {
                      "fixed": 1,
                      "left": 74,
                      "lost": 4,
                      "n": 90,
                      "right": 77
                    },
                    "F vs ST A": {
                      "fixed": 2,
                      "left": 27,
                      "lost": 8,
                      "n": 40,
                      "right": 33
                    },
                    "F vs ST B": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 3,
                      "n": 50,
                      "right": 47
                    },
                    "F vs ST all": {
                      "fixed": 5,
                      "left": 74,
                      "lost": 11,
                      "n": 90,
                      "right": 80
                    },
                    "F vs U A": {
                      "fixed": 2,
                      "left": 27,
                      "lost": 1,
                      "n": 40,
                      "right": 26
                    },
                    "F vs U B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 48
                    },
                    "F vs U all": {
                      "fixed": 3,
                      "left": 74,
                      "lost": 3,
                      "n": 90,
                      "right": 74
                    },
                    "G vs C A": {
                      "fixed": 6,
                      "left": 29,
                      "lost": 5,
                      "n": 40,
                      "right": 28
                    },
                    "G vs C B": {
                      "fixed": 4,
                      "left": 46,
                      "lost": 3,
                      "n": 50,
                      "right": 45
                    },
                    "G vs C all": {
                      "fixed": 10,
                      "left": 75,
                      "lost": 8,
                      "n": 90,
                      "right": 73
                    },
                    "G vs F A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 3,
                      "n": 40,
                      "right": 27
                    },
                    "G vs F B": {
                      "fixed": 3,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 47
                    },
                    "G vs F all": {
                      "fixed": 8,
                      "left": 75,
                      "lost": 7,
                      "n": 90,
                      "right": 74
                    },
                    "G vs N A": {
                      "fixed": 2,
                      "left": 29,
                      "lost": 4,
                      "n": 40,
                      "right": 31
                    },
                    "G vs N B": {
                      "fixed": 1,
                      "left": 46,
                      "lost": 3,
                      "n": 50,
                      "right": 48
                    },
                    "G vs N all": {
                      "fixed": 3,
                      "left": 75,
                      "lost": 7,
                      "n": 90,
                      "right": 79
                    },
                    "G vs SF A": {
                      "fixed": 3,
                      "left": 29,
                      "lost": 4,
                      "n": 40,
                      "right": 30
                    },
                    "G vs SF B": {
                      "fixed": 3,
                      "left": 46,
                      "lost": 4,
                      "n": 50,
                      "right": 47
                    },
                    "G vs SF all": {
                      "fixed": 6,
                      "left": 75,
                      "lost": 8,
                      "n": 90,
                      "right": 77
                    },
                    "G vs SN A": {
                      "fixed": 2,
                      "left": 29,
                      "lost": 4,
                      "n": 40,
                      "right": 31
                    },
                    "G vs SN B": {
                      "fixed": 3,
                      "left": 46,
                      "lost": 3,
                      "n": 50,
                      "right": 46
                    },
                    "G vs SN all": {
                      "fixed": 5,
                      "left": 75,
                      "lost": 7,
                      "n": 90,
                      "right": 77
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 29,
                      "lost": 4,
                      "n": 40,
                      "right": 33
                    },
                    "G vs ST B": {
                      "fixed": 0,
                      "left": 46,
                      "lost": 1,
                      "n": 50,
                      "right": 47
                    },
                    "G vs ST all": {
                      "fixed": 0,
                      "left": 75,
                      "lost": 5,
                      "n": 90,
                      "right": 80
                    },
                    "G vs U A": {
                      "fixed": 7,
                      "left": 29,
                      "lost": 4,
                      "n": 40,
                      "right": 26
                    },
                    "G vs U B": {
                      "fixed": 1,
                      "left": 46,
                      "lost": 3,
                      "n": 50,
                      "right": 48
                    },
                    "G vs U all": {
                      "fixed": 8,
                      "left": 75,
                      "lost": 7,
                      "n": 90,
                      "right": 74
                    },
                    "N vs C A": {
                      "fixed": 6,
                      "left": 31,
                      "lost": 3,
                      "n": 40,
                      "right": 28
                    },
                    "N vs C B": {
                      "fixed": 3,
                      "left": 48,
                      "lost": 0,
                      "n": 50,
                      "right": 45
                    },
                    "N vs C all": {
                      "fixed": 9,
                      "left": 79,
                      "lost": 3,
                      "n": 90,
                      "right": 73
                    },
                    "N vs SF A": {
                      "fixed": 3,
                      "left": 31,
                      "lost": 2,
                      "n": 40,
                      "right": 30
                    },
                    "N vs SF B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 47
                    },
                    "N vs SF all": {
                      "fixed": 5,
                      "left": 79,
                      "lost": 3,
                      "n": 90,
                      "right": 77
                    },
                    "N vs SN A": {
                      "fixed": 1,
                      "left": 31,
                      "lost": 1,
                      "n": 40,
                      "right": 31
                    },
                    "N vs SN B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "N vs SN all": {
                      "fixed": 3,
                      "left": 79,
                      "lost": 1,
                      "n": 90,
                      "right": 77
                    },
                    "N vs ST A": {
                      "fixed": 1,
                      "left": 31,
                      "lost": 3,
                      "n": 40,
                      "right": 33
                    },
                    "N vs ST B": {
                      "fixed": 2,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 47
                    },
                    "N vs ST all": {
                      "fixed": 3,
                      "left": 79,
                      "lost": 4,
                      "n": 90,
                      "right": 80
                    },
                    "N vs U A": {
                      "fixed": 7,
                      "left": 31,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "N vs U B": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "N vs U all": {
                      "fixed": 7,
                      "left": 79,
                      "lost": 2,
                      "n": 90,
                      "right": 74
                    },
                    "SF vs C A": {
                      "fixed": 5,
                      "left": 30,
                      "lost": 3,
                      "n": 40,
                      "right": 28
                    },
                    "SF vs C B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 45
                    },
                    "SF vs C all": {
                      "fixed": 7,
                      "left": 77,
                      "lost": 3,
                      "n": 90,
                      "right": 73
                    },
                    "SF vs SN A": {
                      "fixed": 1,
                      "left": 30,
                      "lost": 2,
                      "n": 40,
                      "right": 31
                    },
                    "SF vs SN B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 46
                    },
                    "SF vs SN all": {
                      "fixed": 2,
                      "left": 77,
                      "lost": 2,
                      "n": 90,
                      "right": 77
                    },
                    "SF vs U A": {
                      "fixed": 5,
                      "left": 30,
                      "lost": 1,
                      "n": 40,
                      "right": 26
                    },
                    "SF vs U B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 48
                    },
                    "SF vs U all": {
                      "fixed": 6,
                      "left": 77,
                      "lost": 3,
                      "n": 90,
                      "right": 74
                    },
                    "SN vs C A": {
                      "fixed": 5,
                      "left": 31,
                      "lost": 2,
                      "n": 40,
                      "right": 28
                    },
                    "SN vs C B": {
                      "fixed": 1,
                      "left": 46,
                      "lost": 0,
                      "n": 50,
                      "right": 45
                    },
                    "SN vs C all": {
                      "fixed": 6,
                      "left": 77,
                      "lost": 2,
                      "n": 90,
                      "right": 73
                    },
                    "SN vs U A": {
                      "fixed": 6,
                      "left": 31,
                      "lost": 1,
                      "n": 40,
                      "right": 26
                    },
                    "SN vs U B": {
                      "fixed": 0,
                      "left": 46,
                      "lost": 2,
                      "n": 50,
                      "right": 48
                    },
                    "SN vs U all": {
                      "fixed": 6,
                      "left": 77,
                      "lost": 3,
                      "n": 90,
                      "right": 74
                    },
                    "ST vs C A": {
                      "fixed": 9,
                      "left": 33,
                      "lost": 4,
                      "n": 40,
                      "right": 28
                    },
                    "ST vs C B": {
                      "fixed": 4,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 45
                    },
                    "ST vs C all": {
                      "fixed": 13,
                      "left": 80,
                      "lost": 6,
                      "n": 90,
                      "right": 73
                    },
                    "ST vs SF A": {
                      "fixed": 5,
                      "left": 33,
                      "lost": 2,
                      "n": 40,
                      "right": 30
                    },
                    "ST vs SF B": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 3,
                      "n": 50,
                      "right": 47
                    },
                    "ST vs SF all": {
                      "fixed": 8,
                      "left": 80,
                      "lost": 5,
                      "n": 90,
                      "right": 77
                    },
                    "ST vs SN A": {
                      "fixed": 4,
                      "left": 33,
                      "lost": 2,
                      "n": 40,
                      "right": 31
                    },
                    "ST vs SN B": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 46
                    },
                    "ST vs SN all": {
                      "fixed": 7,
                      "left": 80,
                      "lost": 4,
                      "n": 90,
                      "right": 77
                    },
                    "ST vs U A": {
                      "fixed": 10,
                      "left": 33,
                      "lost": 3,
                      "n": 40,
                      "right": 26
                    },
                    "ST vs U B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 48
                    },
                    "ST vs U all": {
                      "fixed": 11,
                      "left": 80,
                      "lost": 5,
                      "n": 90,
                      "right": 74
                    },
                    "T vs C A": {
                      "fixed": 6,
                      "left": 28,
                      "lost": 6,
                      "n": 40,
                      "right": 28
                    },
                    "T vs C B": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 45
                    },
                    "T vs C all": {
                      "fixed": 9,
                      "left": 75,
                      "lost": 7,
                      "n": 90,
                      "right": 73
                    },
                    "T vs F A": {
                      "fixed": 5,
                      "left": 28,
                      "lost": 4,
                      "n": 40,
                      "right": 27
                    },
                    "T vs F B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 47
                    },
                    "T vs F all": {
                      "fixed": 7,
                      "left": 75,
                      "lost": 6,
                      "n": 90,
                      "right": 74
                    },
                    "T vs G A": {
                      "fixed": 1,
                      "left": 28,
                      "lost": 2,
                      "n": 40,
                      "right": 29
                    },
                    "T vs G B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "T vs G all": {
                      "fixed": 3,
                      "left": 75,
                      "lost": 3,
                      "n": 90,
                      "right": 75
                    },
                    "T vs N A": {
                      "fixed": 1,
                      "left": 28,
                      "lost": 4,
                      "n": 40,
                      "right": 31
                    },
                    "T vs N B": {
                      "fixed": 0,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 48
                    },
                    "T vs N all": {
                      "fixed": 1,
                      "left": 75,
                      "lost": 5,
                      "n": 90,
                      "right": 79
                    },
                    "T vs SF A": {
                      "fixed": 2,
                      "left": 28,
                      "lost": 4,
                      "n": 40,
                      "right": 30
                    },
                    "T vs SF B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 47
                    },
                    "T vs SF all": {
                      "fixed": 4,
                      "left": 75,
                      "lost": 6,
                      "n": 90,
                      "right": 77
                    },
                    "T vs SN A": {
                      "fixed": 1,
                      "left": 28,
                      "lost": 4,
                      "n": 40,
                      "right": 31
                    },
                    "T vs SN B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 46
                    },
                    "T vs SN all": {
                      "fixed": 3,
                      "left": 75,
                      "lost": 5,
                      "n": 90,
                      "right": 77
                    },
                    "T vs ST A": {
                      "fixed": 0,
                      "left": 28,
                      "lost": 5,
                      "n": 40,
                      "right": 33
                    },
                    "T vs ST B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 47
                    },
                    "T vs ST all": {
                      "fixed": 1,
                      "left": 75,
                      "lost": 6,
                      "n": 90,
                      "right": 80
                    },
                    "T vs U A": {
                      "fixed": 7,
                      "left": 28,
                      "lost": 5,
                      "n": 40,
                      "right": 26
                    },
                    "T vs U B": {
                      "fixed": 0,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 48
                    },
                    "T vs U all": {
                      "fixed": 7,
                      "left": 75,
                      "lost": 6,
                      "n": 90,
                      "right": 74
                    }
                  },
                  "seed": 0,
                  "stats": {
                    "C": {
                      "ACC": 81.11111111111111,
                      "AUC": 0.8651851851851852,
                      "F1": 0.8105263157894738,
                      "Kappa": 0.6222222222222222,
                      "L": 0.7555555555555555,
                      "R": 0.8666666666666667
                    },
                    "F": {
                      "ACC": 82.22222222222223,
                      "AUC": 0.8770370370370371,
                      "F1": 0.8221343873517787,
                      "Kappa": 0.6444444444444444,
                      "L": 0.8444444444444444,
                      "R": 0.8
                    },
                    "G": {
                      "ACC": 83.33333333333333,
                      "AUC": 0.928395061728395,
                      "F1": 0.8308058653966662,
                      "Kappa": 0.6666666666666667,
                      "L": 0.9555555555555556,
                      "R": 0.7111111111111111
                    },
                    "N": {
                      "ACC": 87.77777777777777,
                      "AUC": 0.9318518518518518,
                      "F1": 0.8773993808049536,
                      "Kappa": 0.7555555555555555,
                      "L": 0.9333333333333333,
                      "R": 0.8222222222222222
                    },
                    "SF": {
                      "ACC": 85.55555555555556,
                      "AUC": 0.8740740740740741,
                      "F1": 0.85553772070626,
                      "Kappa": 0.711111111111111,
                      "L": 0.8444444444444444,
                      "R": 0.8666666666666667
                    },
                    "SN": {
                      "ACC": 85.55555555555556,
                      "AUC": 0.9402469135802469,
                      "F1": 0.85553772070626,
                      "Kappa": 0.711111111111111,
                      "L": 0.8666666666666667,
                      "R": 0.8444444444444444
                    },
                    "ST": {
                      "ACC": 88.88888888888889,
                      "AUC": 0.9432098765432099,
                      "F1": 0.8880039820806371,
                      "Kappa": 0.7777777777777777,
                      "L": 0.9777777777777777,
                      "R": 0.8
                    },
                    "T": {
                      "ACC": 83.33333333333333,
                      "AUC": 0.9195061728395062,
                      "F1": 0.8323189665880015,
                      "Kappa": 0.6666666666666667,
                      "L": 0.9111111111111111,
                      "R": 0.7555555555555555
                    },
                    "U": {
                      "ACC": 82.22222222222223,
                      "AUC": 0.8814814814814815,
                      "F1": 0.821870361207323,
                      "Kappa": 0.6444444444444444,
                      "L": 0.8666666666666667,
                      "R": 0.7777777777777778
                    }
                  },
                  "values": {
                    "C-F": -1.1111111111111112,
                    "C-G": -2.2222222222222223,
                    "C-N": -6.666666666666667,
                    "C-SF": -4.444444444444445,
                    "C-SN": -4.444444444444445,
                    "C-ST": -7.777777777777778,
                    "C-T": -2.2222222222222223,
                    "C-U": -1.1111111111111112,
                    "C_ACC": 81.11111111111111,
                    "C_AUC": 0.8651851851851852,
                    "C_F1": 0.8105263157894738,
                    "C_Kappa": 0.6222222222222222,
                    "C_L": 0.7555555555555555,
                    "C_R": 0.8666666666666667,
                    "F-C": 1.1111111111111112,
                    "F-G": -1.1111111111111112,
                    "F-N": -5.555555555555555,
                    "F-SF": -3.3333333333333335,
                    "F-SN": -3.3333333333333335,
                    "F-ST": -6.666666666666667,
                    "F-T": -1.1111111111111112,
                    "F-U": 0.0,
                    "F_ACC": 82.22222222222223,
                    "F_AUC": 0.8770370370370371,
                    "F_F1": 0.8221343873517787,
                    "F_Kappa": 0.6444444444444444,
                    "F_L": 0.8444444444444444,
                    "F_R": 0.8,
                    "G-C": 2.2222222222222223,
                    "G-F": 1.1111111111111112,
                    "G-N": -4.444444444444445,
                    "G-SF": -2.2222222222222223,
                    "G-SN": -2.2222222222222223,
                    "G-ST": -5.555555555555555,
                    "G-T": 0.0,
                    "G-U": 1.1111111111111112,
                    "G_ACC": 83.33333333333333,
                    "G_AUC": 0.928395061728395,
                    "G_F1": 0.8308058653966662,
                    "G_Kappa": 0.6666666666666667,
                    "G_L": 0.9555555555555556,
                    "G_R": 0.7111111111111111,
                    "N-C": 6.666666666666667,
                    "N-F": 5.555555555555555,
                    "N-G": 4.444444444444445,
                    "N-SF": 2.2222222222222223,
                    "N-SN": 2.2222222222222223,
                    "N-ST": -1.1111111111111112,
                    "N-T": 4.444444444444445,
                    "N-U": 5.555555555555555,
                    "N_ACC": 87.77777777777777,
                    "N_AUC": 0.9318518518518518,
                    "N_F1": 0.8773993808049536,
                    "N_Kappa": 0.7555555555555555,
                    "N_L": 0.9333333333333333,
                    "N_R": 0.8222222222222222,
                    "SF-C": 4.444444444444445,
                    "SF-F": 3.3333333333333335,
                    "SF-G": 2.2222222222222223,
                    "SF-N": -2.2222222222222223,
                    "SF-SN": 0.0,
                    "SF-ST": -3.3333333333333335,
                    "SF-T": 2.2222222222222223,
                    "SF-U": 3.3333333333333335,
                    "SF_ACC": 85.55555555555556,
                    "SF_AUC": 0.8740740740740741,
                    "SF_F1": 0.85553772070626,
                    "SF_Kappa": 0.711111111111111,
                    "SF_L": 0.8444444444444444,
                    "SF_R": 0.8666666666666667,
                    "SN-C": 4.444444444444445,
                    "SN-F": 3.3333333333333335,
                    "SN-G": 2.2222222222222223,
                    "SN-N": -2.2222222222222223,
                    "SN-SF": 0.0,
                    "SN-ST": -3.3333333333333335,
                    "SN-T": 2.2222222222222223,
                    "SN-U": 3.3333333333333335,
                    "SN_ACC": 85.55555555555556,
                    "SN_AUC": 0.9402469135802469,
                    "SN_F1": 0.85553772070626,
                    "SN_Kappa": 0.711111111111111,
                    "SN_L": 0.8666666666666667,
                    "SN_R": 0.8444444444444444,
                    "ST-C": 7.777777777777778,
                    "ST-F": 6.666666666666667,
                    "ST-G": 5.555555555555555,
                    "ST-N": 1.1111111111111112,
                    "ST-SF": 3.3333333333333335,
                    "ST-SN": 3.3333333333333335,
                    "ST-T": 5.555555555555555,
                    "ST-U": 6.666666666666667,
                    "ST_ACC": 88.88888888888889,
                    "ST_AUC": 0.9432098765432099,
                    "ST_F1": 0.8880039820806371,
                    "ST_Kappa": 0.7777777777777777,
                    "ST_L": 0.9777777777777777,
                    "ST_R": 0.8,
                    "T-C": 2.2222222222222223,
                    "T-F": 1.1111111111111112,
                    "T-G": 0.0,
                    "T-N": -4.444444444444445,
                    "T-SF": -2.2222222222222223,
                    "T-SN": -2.2222222222222223,
                    "T-ST": -5.555555555555555,
                    "T-U": 1.1111111111111112,
                    "T_ACC": 83.33333333333333,
                    "T_AUC": 0.9195061728395062,
                    "T_F1": 0.8323189665880015,
                    "T_Kappa": 0.6666666666666667,
                    "T_L": 0.9111111111111111,
                    "T_R": 0.7555555555555555,
                    "U-C": 1.1111111111111112,
                    "U-F": 0.0,
                    "U-G": -1.1111111111111112,
                    "U-N": -5.555555555555555,
                    "U-SF": -3.3333333333333335,
                    "U-SN": -3.3333333333333335,
                    "U-ST": -6.666666666666667,
                    "U-T": -1.1111111111111112,
                    "U_ACC": 82.22222222222223,
                    "U_AUC": 0.8814814814814815,
                    "U_F1": 0.821870361207323,
                    "U_Kappa": 0.6444444444444444,
                    "U_L": 0.8666666666666667,
                    "U_R": 0.7777777777777778,
                    "bn_specificity": -4.444444444444445,
                    "neg_shared": 3.3333333333333335,
                    "neg_split": 3.888888888888889,
                    "shared_interaction": 0.0,
                    "shift_shared": 3.3333333333333335,
                    "shift_split": -1.6666666666666667,
                    "split_interaction": -5.555555555555555,
                    "three_way": -5.555555555555555
                  }
                },
                {
                  "costs": {
                    "F": [
                      69.668,
                      1357,
                      false,
                      6
                    ],
                    "G": [
                      49.725,
                      1573,
                      false,
                      9
                    ],
                    "N": [
                      41.411,
                      1573,
                      false,
                      8
                    ],
                    "SF": [
                      66.505,
                      1573,
                      false,
                      5
                    ],
                    "SN": [
                      37.731,
                      1573,
                      false,
                      5
                    ],
                    "ST": [
                      50.891,
                      1573,
                      false,
                      1
                    ]
                  },
                  "outer": 0,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 2,
                      "left": 46,
                      "lost": 0,
                      "n": 60,
                      "right": 44
                    },
                    "C vs U B": {
                      "fixed": 2,
                      "left": 44,
                      "lost": 1,
                      "n": 59,
                      "right": 43
                    },
                    "C vs U all": {
                      "fixed": 4,
                      "left": 90,
                      "lost": 1,
                      "n": 119,
                      "right": 87
                    },
                    "F vs C A": {
                      "fixed": 4,
                      "left": 49,
                      "lost": 1,
                      "n": 60,
                      "right": 46
                    },
                    "F vs C B": {
                      "fixed": 8,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 44
                    },
                    "F vs C all": {
                      "fixed": 12,
                      "left": 100,
                      "lost": 2,
                      "n": 119,
                      "right": 90
                    },
                    "F vs N A": {
                      "fixed": 2,
                      "left": 49,
                      "lost": 6,
                      "n": 60,
                      "right": 53
                    },
                    "F vs N B": {
                      "fixed": 3,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 49
                    },
                    "F vs N all": {
                      "fixed": 5,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 102
                    },
                    "F vs SF A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 1,
                      "n": 60,
                      "right": 50
                    },
                    "F vs SF B": {
                      "fixed": 1,
                      "left": 51,
                      "lost": 0,
                      "n": 59,
                      "right": 50
                    },
                    "F vs SF all": {
                      "fixed": 1,
                      "left": 100,
                      "lost": 1,
                      "n": 119,
                      "right": 100
                    },
                    "F vs SN A": {
                      "fixed": 2,
                      "left": 49,
                      "lost": 7,
                      "n": 60,
                      "right": 54
                    },
                    "F vs SN B": {
                      "fixed": 5,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "F vs SN all": {
                      "fixed": 7,
                      "left": 100,
                      "lost": 8,
                      "n": 119,
                      "right": 101
                    },
                    "F vs ST A": {
                      "fixed": 2,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 52
                    },
                    "F vs ST B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "F vs ST all": {
                      "fixed": 4,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 103
                    },
                    "F vs U A": {
                      "fixed": 6,
                      "left": 49,
                      "lost": 1,
                      "n": 60,
                      "right": 44
                    },
                    "F vs U B": {
                      "fixed": 8,
                      "left": 51,
                      "lost": 0,
                      "n": 59,
                      "right": 43
                    },
                    "F vs U all": {
                      "fixed": 14,
                      "left": 100,
                      "lost": 1,
                      "n": 119,
                      "right": 87
                    },
                    "G vs C A": {
                      "fixed": 8,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 46
                    },
                    "G vs C B": {
                      "fixed": 8,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 44
                    },
                    "G vs C all": {
                      "fixed": 16,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 90
                    },
                    "G vs F A": {
                      "fixed": 5,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 49
                    },
                    "G vs F B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "G vs F all": {
                      "fixed": 7,
                      "left": 103,
                      "lost": 4,
                      "n": 119,
                      "right": 100
                    },
                    "G vs N A": {
                      "fixed": 2,
                      "left": 52,
                      "lost": 3,
                      "n": 60,
                      "right": 53
                    },
                    "G vs N B": {
                      "fixed": 3,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 49
                    },
                    "G vs N all": {
                      "fixed": 5,
                      "left": 103,
                      "lost": 4,
                      "n": 119,
                      "right": 102
                    },
                    "G vs SF A": {
                      "fixed": 4,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 50
                    },
                    "G vs SF B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "G vs SF all": {
                      "fixed": 6,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 100
                    },
                    "G vs SN A": {
                      "fixed": 1,
                      "left": 52,
                      "lost": 3,
                      "n": 60,
                      "right": 54
                    },
                    "G vs SN B": {
                      "fixed": 5,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "G vs SN all": {
                      "fixed": 6,
                      "left": 103,
                      "lost": 4,
                      "n": 119,
                      "right": 101
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 52,
                      "lost": 0,
                      "n": 60,
                      "right": 52
                    },
                    "G vs ST B": {
                      "fixed": 1,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 51
                    },
                    "G vs ST all": {
                      "fixed": 1,
                      "left": 103,
                      "lost": 1,
                      "n": 119,
                      "right": 103
                    },
                    "G vs U A": {
                      "fixed": 10,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 44
                    },
                    "G vs U B": {
                      "fixed": 8,
                      "left": 51,
                      "lost": 0,
                      "n": 59,
                      "right": 43
                    },
                    "G vs U all": {
                      "fixed": 18,
                      "left": 103,
                      "lost": 2,
                      "n": 119,
                      "right": 87
                    },
                    "N vs C A": {
                      "fixed": 8,
                      "left": 53,
                      "lost": 1,
                      "n": 60,
                      "right": 46
                    },
                    "N vs C B": {
                      "fixed": 6,
                      "left": 49,
                      "lost": 1,
                      "n": 59,
                      "right": 44
                    },
                    "N vs C all": {
                      "fixed": 14,
                      "left": 102,
                      "lost": 2,
                      "n": 119,
                      "right": 90
                    },
                    "N vs SF A": {
                      "fixed": 5,
                      "left": 53,
                      "lost": 2,
                      "n": 60,
                      "right": 50
                    },
                    "N vs SF B": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 2,
                      "n": 59,
                      "right": 50
                    },
                    "N vs SF all": {
                      "fixed": 6,
                      "left": 102,
                      "lost": 4,
                      "n": 119,
                      "right": 100
                    },
                    "N vs SN A": {
                      "fixed": 1,
                      "left": 53,
                      "lost": 2,
                      "n": 60,
                      "right": 54
                    },
                    "N vs SN B": {
                      "fixed": 2,
                      "left": 49,
                      "lost": 0,
                      "n": 59,
                      "right": 47
                    },
                    "N vs SN all": {
                      "fixed": 3,
                      "left": 102,
                      "lost": 2,
                      "n": 119,
                      "right": 101
                    },
                    "N vs ST A": {
                      "fixed": 3,
                      "left": 53,
                      "lost": 2,
                      "n": 60,
                      "right": 52
                    },
                    "N vs ST B": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 3,
                      "n": 59,
                      "right": 51
                    },
                    "N vs ST all": {
                      "fixed": 4,
                      "left": 102,
                      "lost": 5,
                      "n": 119,
                      "right": 103
                    },
                    "N vs U A": {
                      "fixed": 10,
                      "left": 53,
                      "lost": 1,
                      "n": 60,
                      "right": 44
                    },
                    "N vs U B": {
                      "fixed": 7,
                      "left": 49,
                      "lost": 1,
                      "n": 59,
                      "right": 43
                    },
                    "N vs U all": {
                      "fixed": 17,
                      "left": 102,
                      "lost": 2,
                      "n": 119,
                      "right": 87
                    },
                    "SF vs C A": {
                      "fixed": 5,
                      "left": 50,
                      "lost": 1,
                      "n": 60,
                      "right": 46
                    },
                    "SF vs C B": {
                      "fixed": 7,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 44
                    },
                    "SF vs C all": {
                      "fixed": 12,
                      "left": 100,
                      "lost": 2,
                      "n": 119,
                      "right": 90
                    },
                    "SF vs SN A": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 6,
                      "n": 60,
                      "right": 54
                    },
                    "SF vs SN B": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "SF vs SN all": {
                      "fixed": 6,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 101
                    },
                    "SF vs U A": {
                      "fixed": 7,
                      "left": 50,
                      "lost": 1,
                      "n": 60,
                      "right": 44
                    },
                    "SF vs U B": {
                      "fixed": 7,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 43
                    },
                    "SF vs U all": {
                      "fixed": 14,
                      "left": 100,
                      "lost": 1,
                      "n": 119,
                      "right": 87
                    },
                    "SN vs C A": {
                      "fixed": 10,
                      "left": 54,
                      "lost": 2,
                      "n": 60,
                      "right": 46
                    },
                    "SN vs C B": {
                      "fixed": 6,
                      "left": 47,
                      "lost": 3,
                      "n": 59,
                      "right": 44
                    },
                    "SN vs C all": {
                      "fixed": 16,
                      "left": 101,
                      "lost": 5,
                      "n": 119,
                      "right": 90
                    },
                    "SN vs U A": {
                      "fixed": 12,
                      "left": 54,
                      "lost": 2,
                      "n": 60,
                      "right": 44
                    },
                    "SN vs U B": {
                      "fixed": 7,
                      "left": 47,
                      "lost": 3,
                      "n": 59,
                      "right": 43
                    },
                    "SN vs U all": {
                      "fixed": 19,
                      "left": 101,
                      "lost": 5,
                      "n": 119,
                      "right": 87
                    },
                    "ST vs C A": {
                      "fixed": 8,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 46
                    },
                    "ST vs C B": {
                      "fixed": 8,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 44
                    },
                    "ST vs C all": {
                      "fixed": 16,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 90
                    },
                    "ST vs SF A": {
                      "fixed": 4,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 50
                    },
                    "ST vs SF B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "ST vs SF all": {
                      "fixed": 6,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 100
                    },
                    "ST vs SN A": {
                      "fixed": 1,
                      "left": 52,
                      "lost": 3,
                      "n": 60,
                      "right": 54
                    },
                    "ST vs SN B": {
                      "fixed": 5,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "ST vs SN all": {
                      "fixed": 6,
                      "left": 103,
                      "lost": 4,
                      "n": 119,
                      "right": 101
                    },
                    "ST vs U A": {
                      "fixed": 10,
                      "left": 52,
                      "lost": 2,
                      "n": 60,
                      "right": 44
                    },
                    "ST vs U B": {
                      "fixed": 8,
                      "left": 51,
                      "lost": 0,
                      "n": 59,
                      "right": 43
                    },
                    "ST vs U all": {
                      "fixed": 18,
                      "left": 103,
                      "lost": 2,
                      "n": 119,
                      "right": 87
                    },
                    "T vs C A": {
                      "fixed": 8,
                      "left": 53,
                      "lost": 1,
                      "n": 60,
                      "right": 46
                    },
                    "T vs C B": {
                      "fixed": 8,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 44
                    },
                    "T vs C all": {
                      "fixed": 16,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 90
                    },
                    "T vs F A": {
                      "fixed": 5,
                      "left": 53,
                      "lost": 1,
                      "n": 60,
                      "right": 49
                    },
                    "T vs F B": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 51
                    },
                    "T vs F all": {
                      "fixed": 7,
                      "left": 103,
                      "lost": 4,
                      "n": 119,
                      "right": 100
                    },
                    "T vs G A": {
                      "fixed": 1,
                      "left": 53,
                      "lost": 0,
                      "n": 60,
                      "right": 52
                    },
                    "T vs G B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "T vs G all": {
                      "fixed": 2,
                      "left": 103,
                      "lost": 2,
                      "n": 119,
                      "right": 103
                    },
                    "T vs N A": {
                      "fixed": 2,
                      "left": 53,
                      "lost": 2,
                      "n": 60,
                      "right": 53
                    },
                    "T vs N B": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 49
                    },
                    "T vs N all": {
                      "fixed": 4,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 102
                    },
                    "T vs SF A": {
                      "fixed": 4,
                      "left": 53,
                      "lost": 1,
                      "n": 60,
                      "right": 50
                    },
                    "T vs SF B": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 50
                    },
                    "T vs SF all": {
                      "fixed": 6,
                      "left": 103,
                      "lost": 3,
                      "n": 119,
                      "right": 100
                    },
                    "T vs SN A": {
                      "fixed": 1,
                      "left": 53,
                      "lost": 2,
                      "n": 60,
                      "right": 54
                    },
                    "T vs SN B": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 47
                    },
                    "T vs SN all": {
                      "fixed": 4,
                      "left": 103,
                      "lost": 2,
                      "n": 119,
                      "right": 101
                    },
                    "T vs ST A": {
                      "fixed": 1,
                      "left": 53,
                      "lost": 0,
                      "n": 60,
                      "right": 52
                    },
                    "T vs ST B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "T vs ST all": {
                      "fixed": 2,
                      "left": 103,
                      "lost": 2,
                      "n": 119,
                      "right": 103
                    },
                    "T vs U A": {
                      "fixed": 10,
                      "left": 53,
                      "lost": 1,
                      "n": 60,
                      "right": 44
                    },
                    "T vs U B": {
                      "fixed": 8,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 43
                    },
                    "T vs U all": {
                      "fixed": 18,
                      "left": 103,
                      "lost": 2,
                      "n": 119,
                      "right": 87
                    }
                  },
                  "seed": 1,
                  "stats": {
                    "C": {
                      "ACC": 75.63025210084034,
                      "AUC": 0.8370056497175141,
                      "F1": 0.7476785844849017,
                      "Kappa": 0.5111205553194503,
                      "L": 0.9333333333333333,
                      "R": 0.576271186440678
                    },
                    "F": {
                      "ACC": 84.03361344537815,
                      "AUC": 0.8985875706214689,
                      "F1": 0.838095238095238,
                      "Kappa": 0.6800622612140937,
                      "L": 0.95,
                      "R": 0.7288135593220338
                    },
                    "G": {
                      "ACC": 86.5546218487395,
                      "AUC": 0.9302259887005649,
                      "F1": 0.8653084323712508,
                      "Kappa": 0.730921424533635,
                      "L": 0.9,
                      "R": 0.8305084745762712
                    },
                    "N": {
                      "ACC": 85.71428571428571,
                      "AUC": 0.9310734463276836,
                      "F1": 0.8564942895651557,
                      "Kappa": 0.7139827513077901,
                      "L": 0.9166666666666666,
                      "R": 0.7966101694915254
                    },
                    "SF": {
                      "ACC": 84.03361344537815,
                      "AUC": 0.9056497175141243,
                      "F1": 0.838095238095238,
                      "Kappa": 0.6800622612140937,
                      "L": 0.95,
                      "R": 0.7288135593220338
                    },
                    "SN": {
                      "ACC": 84.87394957983193,
                      "AUC": 0.9293785310734464,
                      "F1": 0.8486433013001695,
                      "Kappa": 0.6973721390223226,
                      "L": 0.8666666666666667,
                      "R": 0.8305084745762712
                    },
                    "ST": {
                      "ACC": 86.5546218487395,
                      "AUC": 0.9474576271186441,
                      "F1": 0.8653084323712508,
                      "Kappa": 0.730921424533635,
                      "L": 0.9,
                      "R": 0.8305084745762712
                    },
                    "T": {
                      "ACC": 86.5546218487395,
                      "AUC": 0.938135593220339,
                      "F1": 0.8653084323712508,
                      "Kappa": 0.730921424533635,
                      "L": 0.9,
                      "R": 0.8305084745762712
                    },
                    "U": {
                      "ACC": 73.10924369747899,
                      "AUC": 0.8296610169491525,
                      "F1": 0.7206572769953051,
                      "Kappa": 0.46047038821195796,
                      "L": 0.9166666666666666,
                      "R": 0.5423728813559322
                    }
                  },
                  "values": {
                    "C-F": -8.403361344537815,
                    "C-G": -10.92436974789916,
                    "C-N": -10.084033613445378,
                    "C-SF": -8.403361344537815,
                    "C-SN": -9.243697478991596,
                    "C-ST": -10.92436974789916,
                    "C-T": -10.92436974789916,
                    "C-U": 2.5210084033613445,
                    "C_ACC": 75.63025210084034,
                    "C_AUC": 0.8370056497175141,
                    "C_F1": 0.7476785844849017,
                    "C_Kappa": 0.5111205553194503,
                    "C_L": 0.9333333333333333,
                    "C_R": 0.576271186440678,
                    "F-C": 8.403361344537815,
                    "F-G": -2.5210084033613445,
                    "F-N": -1.680672268907563,
                    "F-SF": 0.0,
                    "F-SN": -0.8403361344537815,
                    "F-ST": -2.5210084033613445,
                    "F-T": -2.5210084033613445,
                    "F-U": 10.92436974789916,
                    "F_ACC": 84.03361344537815,
                    "F_AUC": 0.8985875706214689,
                    "F_F1": 0.838095238095238,
                    "F_Kappa": 0.6800622612140937,
                    "F_L": 0.95,
                    "F_R": 0.7288135593220338,
                    "G-C": 10.92436974789916,
                    "G-F": 2.5210084033613445,
                    "G-N": 0.8403361344537815,
                    "G-SF": 2.5210084033613445,
                    "G-SN": 1.680672268907563,
                    "G-ST": 0.0,
                    "G-T": 0.0,
                    "G-U": 13.445378151260504,
                    "G_ACC": 86.5546218487395,
                    "G_AUC": 0.9302259887005649,
                    "G_F1": 0.8653084323712508,
                    "G_Kappa": 0.730921424533635,
                    "G_L": 0.9,
                    "G_R": 0.8305084745762712,
                    "N-C": 10.084033613445378,
                    "N-F": 1.680672268907563,
                    "N-G": -0.8403361344537815,
                    "N-SF": 1.680672268907563,
                    "N-SN": 0.8403361344537815,
                    "N-ST": -0.8403361344537815,
                    "N-T": -0.8403361344537815,
                    "N-U": 12.605042016806722,
                    "N_ACC": 85.71428571428571,
                    "N_AUC": 0.9310734463276836,
                    "N_F1": 0.8564942895651557,
                    "N_Kappa": 0.7139827513077901,
                    "N_L": 0.9166666666666666,
                    "N_R": 0.7966101694915254,
                    "SF-C": 8.403361344537815,
                    "SF-F": 0.0,
                    "SF-G": -2.5210084033613445,
                    "SF-N": -1.680672268907563,
                    "SF-SN": -0.8403361344537815,
                    "SF-ST": -2.5210084033613445,
                    "SF-T": -2.5210084033613445,
                    "SF-U": 10.92436974789916,
                    "SF_ACC": 84.03361344537815,
                    "SF_AUC": 0.9056497175141243,
                    "SF_F1": 0.838095238095238,
                    "SF_Kappa": 0.6800622612140937,
                    "SF_L": 0.95,
                    "SF_R": 0.7288135593220338,
                    "SN-C": 9.243697478991596,
                    "SN-F": 0.8403361344537815,
                    "SN-G": -1.680672268907563,
                    "SN-N": -0.8403361344537815,
                    "SN-SF": 0.8403361344537815,
                    "SN-ST": -1.680672268907563,
                    "SN-T": -1.680672268907563,
                    "SN-U": 11.764705882352942,
                    "SN_ACC": 84.87394957983193,
                    "SN_AUC": 0.9293785310734464,
                    "SN_F1": 0.8486433013001695,
                    "SN_Kappa": 0.6973721390223226,
                    "SN_L": 0.8666666666666667,
                    "SN_R": 0.8305084745762712,
                    "ST-C": 10.92436974789916,
                    "ST-F": 2.5210084033613445,
                    "ST-G": 0.0,
                    "ST-N": 0.8403361344537815,
                    "ST-SF": 2.5210084033613445,
                    "ST-SN": 1.680672268907563,
                    "ST-T": 0.0,
                    "ST-U": 13.445378151260504,
                    "ST_ACC": 86.5546218487395,
                    "ST_AUC": 0.9474576271186441,
                    "ST_F1": 0.8653084323712508,
                    "ST_Kappa": 0.730921424533635,
                    "ST_L": 0.9,
                    "ST_R": 0.8305084745762712,
                    "T-C": 10.92436974789916,
                    "T-F": 2.5210084033613445,
                    "T-G": 0.0,
                    "T-N": 0.8403361344537815,
                    "T-SF": 2.5210084033613445,
                    "T-SN": 1.680672268907563,
                    "T-ST": 0.0,
                    "T-U": 13.445378151260504,
                    "T_ACC": 86.5546218487395,
                    "T_AUC": 0.938135593220339,
                    "T_F1": 0.8653084323712508,
                    "T_Kappa": 0.730921424533635,
                    "T_L": 0.9,
                    "T_R": 0.8305084745762712,
                    "U-C": -2.5210084033613445,
                    "U-F": -10.92436974789916,
                    "U-G": -13.445378151260504,
                    "U-N": -12.605042016806722,
                    "U-SF": -10.92436974789916,
                    "U-SN": -11.764705882352942,
                    "U-ST": -13.445378151260504,
                    "U-T": -13.445378151260504,
                    "U_ACC": 73.10924369747899,
                    "U_AUC": 0.8296610169491525,
                    "U_F1": 0.7206572769953051,
                    "U_Kappa": 0.46047038821195796,
                    "U_L": 0.9166666666666666,
                    "U_R": 0.5423728813559322,
                    "bn_specificity": -2.5210084033613445,
                    "neg_shared": 7.142857142857143,
                    "neg_split": 6.302521008403361,
                    "shared_interaction": -9.243697478991596,
                    "shift_shared": 6.302521008403361,
                    "shift_split": 4.621848739495798,
                    "split_interaction": -7.563025210084033,
                    "three_way": 1.680672268907563
                  }
                },
                {
                  "costs": {
                    "F": [
                      63.571,
                      1573,
                      false,
                      0
                    ],
                    "G": [
                      68.911,
                      1573,
                      false,
                      7
                    ],
                    "N": [
                      33.766,
                      1573,
                      false,
                      1
                    ],
                    "SF": [
                      76.534,
                      1573,
                      false,
                      8
                    ],
                    "SN": [
                      31.721,
                      1259,
                      false,
                      7
                    ],
                    "ST": [
                      72.809,
                      1573,
                      false,
                      6
                    ]
                  },
                  "outer": 1,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 2,
                      "n": 50,
                      "right": 39
                    },
                    "C vs U B": {
                      "fixed": 1,
                      "left": 37,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "C vs U all": {
                      "fixed": 2,
                      "left": 75,
                      "lost": 3,
                      "n": 100,
                      "right": 76
                    },
                    "F vs C A": {
                      "fixed": 2,
                      "left": 36,
                      "lost": 4,
                      "n": 50,
                      "right": 38
                    },
                    "F vs C B": {
                      "fixed": 2,
                      "left": 38,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "F vs C all": {
                      "fixed": 4,
                      "left": 74,
                      "lost": 5,
                      "n": 100,
                      "right": 75
                    },
                    "F vs N A": {
                      "fixed": 1,
                      "left": 36,
                      "lost": 9,
                      "n": 50,
                      "right": 44
                    },
                    "F vs N B": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 6,
                      "n": 50,
                      "right": 43
                    },
                    "F vs N all": {
                      "fixed": 2,
                      "left": 74,
                      "lost": 15,
                      "n": 100,
                      "right": 87
                    },
                    "F vs SF A": {
                      "fixed": 1,
                      "left": 36,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "F vs SF B": {
                      "fixed": 0,
                      "left": 38,
                      "lost": 0,
                      "n": 50,
                      "right": 38
                    },
                    "F vs SF all": {
                      "fixed": 1,
                      "left": 74,
                      "lost": 3,
                      "n": 100,
                      "right": 76
                    },
                    "F vs SN A": {
                      "fixed": 3,
                      "left": 36,
                      "lost": 9,
                      "n": 50,
                      "right": 42
                    },
                    "F vs SN B": {
                      "fixed": 3,
                      "left": 38,
                      "lost": 8,
                      "n": 50,
                      "right": 43
                    },
                    "F vs SN all": {
                      "fixed": 6,
                      "left": 74,
                      "lost": 17,
                      "n": 100,
                      "right": 85
                    },
                    "F vs ST A": {
                      "fixed": 2,
                      "left": 36,
                      "lost": 6,
                      "n": 50,
                      "right": 40
                    },
                    "F vs ST B": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 4,
                      "n": 50,
                      "right": 41
                    },
                    "F vs ST all": {
                      "fixed": 3,
                      "left": 74,
                      "lost": 10,
                      "n": 100,
                      "right": 81
                    },
                    "F vs U A": {
                      "fixed": 1,
                      "left": 36,
                      "lost": 4,
                      "n": 50,
                      "right": 39
                    },
                    "F vs U B": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 0,
                      "n": 50,
                      "right": 37
                    },
                    "F vs U all": {
                      "fixed": 2,
                      "left": 74,
                      "lost": 4,
                      "n": 100,
                      "right": 76
                    },
                    "G vs C A": {
                      "fixed": 9,
                      "left": 43,
                      "lost": 4,
                      "n": 50,
                      "right": 38
                    },
                    "G vs C B": {
                      "fixed": 7,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "G vs C all": {
                      "fixed": 16,
                      "left": 85,
                      "lost": 6,
                      "n": 100,
                      "right": 75
                    },
                    "G vs F A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 36
                    },
                    "G vs F B": {
                      "fixed": 6,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "G vs F all": {
                      "fixed": 14,
                      "left": 85,
                      "lost": 3,
                      "n": 100,
                      "right": 74
                    },
                    "G vs N A": {
                      "fixed": 0,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 44
                    },
                    "G vs N B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "G vs N all": {
                      "fixed": 0,
                      "left": 85,
                      "lost": 2,
                      "n": 100,
                      "right": 87
                    },
                    "G vs SF A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "G vs SF B": {
                      "fixed": 6,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "G vs SF all": {
                      "fixed": 14,
                      "left": 85,
                      "lost": 5,
                      "n": 100,
                      "right": 76
                    },
                    "G vs SN A": {
                      "fixed": 2,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "G vs SN B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 43
                    },
                    "G vs SN all": {
                      "fixed": 3,
                      "left": 85,
                      "lost": 3,
                      "n": 100,
                      "right": 85
                    },
                    "G vs ST A": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "G vs ST B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "G vs ST all": {
                      "fixed": 5,
                      "left": 85,
                      "lost": 1,
                      "n": 100,
                      "right": 81
                    },
                    "G vs U A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 4,
                      "n": 50,
                      "right": 39
                    },
                    "G vs U B": {
                      "fixed": 7,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "G vs U all": {
                      "fixed": 15,
                      "left": 85,
                      "lost": 6,
                      "n": 100,
                      "right": 76
                    },
                    "N vs C A": {
                      "fixed": 9,
                      "left": 44,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "N vs C B": {
                      "fixed": 7,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "N vs C all": {
                      "fixed": 16,
                      "left": 87,
                      "lost": 4,
                      "n": 100,
                      "right": 75
                    },
                    "N vs SF A": {
                      "fixed": 8,
                      "left": 44,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "N vs SF B": {
                      "fixed": 6,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 38
                    },
                    "N vs SF all": {
                      "fixed": 14,
                      "left": 87,
                      "lost": 3,
                      "n": 100,
                      "right": 76
                    },
                    "N vs SN A": {
                      "fixed": 2,
                      "left": 44,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "N vs SN B": {
                      "fixed": 2,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 43
                    },
                    "N vs SN all": {
                      "fixed": 4,
                      "left": 87,
                      "lost": 2,
                      "n": 100,
                      "right": 85
                    },
                    "N vs ST A": {
                      "fixed": 4,
                      "left": 44,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "N vs ST B": {
                      "fixed": 3,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "N vs ST all": {
                      "fixed": 7,
                      "left": 87,
                      "lost": 1,
                      "n": 100,
                      "right": 81
                    },
                    "N vs U A": {
                      "fixed": 8,
                      "left": 44,
                      "lost": 3,
                      "n": 50,
                      "right": 39
                    },
                    "N vs U B": {
                      "fixed": 7,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "N vs U all": {
                      "fixed": 15,
                      "left": 87,
                      "lost": 4,
                      "n": 100,
                      "right": 76
                    },
                    "SF vs C A": {
                      "fixed": 2,
                      "left": 38,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "SF vs C B": {
                      "fixed": 2,
                      "left": 38,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "SF vs C all": {
                      "fixed": 4,
                      "left": 76,
                      "lost": 3,
                      "n": 100,
                      "right": 75
                    },
                    "SF vs SN A": {
                      "fixed": 3,
                      "left": 38,
                      "lost": 7,
                      "n": 50,
                      "right": 42
                    },
                    "SF vs SN B": {
                      "fixed": 3,
                      "left": 38,
                      "lost": 8,
                      "n": 50,
                      "right": 43
                    },
                    "SF vs SN all": {
                      "fixed": 6,
                      "left": 76,
                      "lost": 15,
                      "n": 100,
                      "right": 85
                    },
                    "SF vs U A": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 2,
                      "n": 50,
                      "right": 39
                    },
                    "SF vs U B": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 0,
                      "n": 50,
                      "right": 37
                    },
                    "SF vs U all": {
                      "fixed": 2,
                      "left": 76,
                      "lost": 2,
                      "n": 100,
                      "right": 76
                    },
                    "SN vs C A": {
                      "fixed": 9,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 38
                    },
                    "SN vs C B": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "SN vs C all": {
                      "fixed": 17,
                      "left": 85,
                      "lost": 7,
                      "n": 100,
                      "right": 75
                    },
                    "SN vs U A": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 39
                    },
                    "SN vs U B": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 37
                    },
                    "SN vs U all": {
                      "fixed": 16,
                      "left": 85,
                      "lost": 7,
                      "n": 100,
                      "right": 76
                    },
                    "ST vs C A": {
                      "fixed": 7,
                      "left": 40,
                      "lost": 5,
                      "n": 50,
                      "right": 38
                    },
                    "ST vs C B": {
                      "fixed": 5,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "ST vs C all": {
                      "fixed": 12,
                      "left": 81,
                      "lost": 6,
                      "n": 100,
                      "right": 75
                    },
                    "ST vs SF A": {
                      "fixed": 5,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "ST vs SF B": {
                      "fixed": 4,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 38
                    },
                    "ST vs SF all": {
                      "fixed": 9,
                      "left": 81,
                      "lost": 4,
                      "n": 100,
                      "right": 76
                    },
                    "ST vs SN A": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "ST vs SN B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "ST vs SN all": {
                      "fixed": 3,
                      "left": 81,
                      "lost": 7,
                      "n": 100,
                      "right": 85
                    },
                    "ST vs U A": {
                      "fixed": 6,
                      "left": 40,
                      "lost": 5,
                      "n": 50,
                      "right": 39
                    },
                    "ST vs U B": {
                      "fixed": 5,
                      "left": 41,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "ST vs U all": {
                      "fixed": 11,
                      "left": 81,
                      "lost": 6,
                      "n": 100,
                      "right": 76
                    },
                    "T vs C A": {
                      "fixed": 9,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 38
                    },
                    "T vs C B": {
                      "fixed": 6,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "T vs C all": {
                      "fixed": 15,
                      "left": 84,
                      "lost": 6,
                      "n": 100,
                      "right": 75
                    },
                    "T vs F A": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "T vs F B": {
                      "fixed": 5,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 38
                    },
                    "T vs F all": {
                      "fixed": 13,
                      "left": 84,
                      "lost": 3,
                      "n": 100,
                      "right": 74
                    },
                    "T vs G A": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "T vs G B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "T vs G all": {
                      "fixed": 1,
                      "left": 84,
                      "lost": 2,
                      "n": 100,
                      "right": 85
                    },
                    "T vs N A": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 44
                    },
                    "T vs N B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 43
                    },
                    "T vs N all": {
                      "fixed": 1,
                      "left": 84,
                      "lost": 4,
                      "n": 100,
                      "right": 87
                    },
                    "T vs SF A": {
                      "fixed": 7,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "T vs SF B": {
                      "fixed": 5,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 38
                    },
                    "T vs SF all": {
                      "fixed": 12,
                      "left": 84,
                      "lost": 4,
                      "n": 100,
                      "right": 76
                    },
                    "T vs SN A": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "T vs SN B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 43
                    },
                    "T vs SN all": {
                      "fixed": 3,
                      "left": 84,
                      "lost": 4,
                      "n": 100,
                      "right": 85
                    },
                    "T vs ST A": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "T vs ST B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "T vs ST all": {
                      "fixed": 3,
                      "left": 84,
                      "lost": 0,
                      "n": 100,
                      "right": 81
                    },
                    "T vs U A": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 5,
                      "n": 50,
                      "right": 39
                    },
                    "T vs U B": {
                      "fixed": 6,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 37
                    },
                    "T vs U all": {
                      "fixed": 14,
                      "left": 84,
                      "lost": 6,
                      "n": 100,
                      "right": 76
                    }
                  },
                  "seed": 1,
                  "stats": {
                    "C": {
                      "ACC": 75.0,
                      "AUC": 0.8236,
                      "F1": 0.7469379491851402,
                      "Kappa": 0.5,
                      "L": 0.64,
                      "R": 0.86
                    },
                    "F": {
                      "ACC": 74.0,
                      "AUC": 0.8548,
                      "F1": 0.7291666666666667,
                      "Kappa": 0.48,
                      "L": 0.54,
                      "R": 0.94
                    },
                    "G": {
                      "ACC": 85.0,
                      "AUC": 0.9092,
                      "F1": 0.849624060150376,
                      "Kappa": 0.7,
                      "L": 0.8,
                      "R": 0.9
                    },
                    "N": {
                      "ACC": 87.0,
                      "AUC": 0.9252,
                      "F1": 0.8698828946051447,
                      "Kappa": 0.74,
                      "L": 0.84,
                      "R": 0.9
                    },
                    "SF": {
                      "ACC": 76.0,
                      "AUC": 0.8332,
                      "F1": 0.7519636213311285,
                      "Kappa": 0.52,
                      "L": 0.58,
                      "R": 0.94
                    },
                    "SN": {
                      "ACC": 85.0,
                      "AUC": 0.9148,
                      "F1": 0.84998499849985,
                      "Kappa": 0.7,
                      "L": 0.84,
                      "R": 0.86
                    },
                    "ST": {
                      "ACC": 81.0,
                      "AUC": 0.9004,
                      "F1": 0.8076728413807066,
                      "Kappa": 0.6200000000000001,
                      "L": 0.7,
                      "R": 0.92
                    },
                    "T": {
                      "ACC": 84.0,
                      "AUC": 0.9084,
                      "F1": 0.8389694041867954,
                      "Kappa": 0.6799999999999999,
                      "L": 0.76,
                      "R": 0.92
                    },
                    "U": {
                      "ACC": 76.0,
                      "AUC": 0.8464,
                      "F1": 0.7536945812807883,
                      "Kappa": 0.52,
                      "L": 0.6,
                      "R": 0.92
                    }
                  },
                  "values": {
                    "C-F": 1.0,
                    "C-G": -10.0,
                    "C-N": -12.0,
                    "C-SF": -1.0,
                    "C-SN": -10.0,
                    "C-ST": -6.0,
                    "C-T": -9.0,
                    "C-U": -1.0,
                    "C_ACC": 75.0,
                    "C_AUC": 0.8236,
                    "C_F1": 0.7469379491851402,
                    "C_Kappa": 0.5,
                    "C_L": 0.64,
                    "C_R": 0.86,
                    "F-C": -1.0,
                    "F-G": -11.0,
                    "F-N": -13.0,
                    "F-SF": -2.0,
                    "F-SN": -11.0,
                    "F-ST": -7.0,
                    "F-T": -10.0,
                    "F-U": -2.0,
                    "F_ACC": 74.0,
                    "F_AUC": 0.8548,
                    "F_F1": 0.7291666666666667,
                    "F_Kappa": 0.48,
                    "F_L": 0.54,
                    "F_R": 0.94,
                    "G-C": 10.0,
                    "G-F": 11.0,
                    "G-N": -2.0,
                    "G-SF": 9.0,
                    "G-SN": 0.0,
                    "G-ST": 4.0,
                    "G-T": 1.0,
                    "G-U": 9.0,
                    "G_ACC": 85.0,
                    "G_AUC": 0.9092,
                    "G_F1": 0.849624060150376,
                    "G_Kappa": 0.7,
                    "G_L": 0.8,
                    "G_R": 0.9,
                    "N-C": 12.0,
                    "N-F": 13.0,
                    "N-G": 2.0,
                    "N-SF": 11.0,
                    "N-SN": 2.0,
                    "N-ST": 6.0,
                    "N-T": 3.0,
                    "N-U": 11.0,
                    "N_ACC": 87.0,
                    "N_AUC": 0.9252,
                    "N_F1": 0.8698828946051447,
                    "N_Kappa": 0.74,
                    "N_L": 0.84,
                    "N_R": 0.9,
                    "SF-C": 1.0,
                    "SF-F": 2.0,
                    "SF-G": -9.0,
                    "SF-N": -11.0,
                    "SF-SN": -9.0,
                    "SF-ST": -5.0,
                    "SF-T": -8.0,
                    "SF-U": 0.0,
                    "SF_ACC": 76.0,
                    "SF_AUC": 0.8332,
                    "SF_F1": 0.7519636213311285,
                    "SF_Kappa": 0.52,
                    "SF_L": 0.58,
                    "SF_R": 0.94,
                    "SN-C": 10.0,
                    "SN-F": 11.0,
                    "SN-G": 0.0,
                    "SN-N": -2.0,
                    "SN-SF": 9.0,
                    "SN-ST": 4.0,
                    "SN-T": 1.0,
                    "SN-U": 9.0,
                    "SN_ACC": 85.0,
                    "SN_AUC": 0.9148,
                    "SN_F1": 0.84998499849985,
                    "SN_Kappa": 0.7,
                    "SN_L": 0.84,
                    "SN_R": 0.86,
                    "ST-C": 6.0,
                    "ST-F": 7.0,
                    "ST-G": -4.0,
                    "ST-N": -6.0,
                    "ST-SF": 5.0,
                    "ST-SN": -4.0,
                    "ST-T": -3.0,
                    "ST-U": 5.0,
                    "ST_ACC": 81.0,
                    "ST_AUC": 0.9004,
                    "ST_F1": 0.8076728413807066,
                    "ST_Kappa": 0.6200000000000001,
                    "ST_L": 0.7,
                    "ST_R": 0.92,
                    "T-C": 9.0,
                    "T-F": 10.0,
                    "T-G": -1.0,
                    "T-N": -3.0,
                    "T-SF": 8.0,
                    "T-SN": -1.0,
                    "T-ST": 3.0,
                    "T-U": 8.0,
                    "T_ACC": 84.0,
                    "T_AUC": 0.9084,
                    "T_F1": 0.8389694041867954,
                    "T_Kappa": 0.6799999999999999,
                    "T_L": 0.76,
                    "T_R": 0.92,
                    "U-C": 1.0,
                    "U-F": 2.0,
                    "U-G": -9.0,
                    "U-N": -11.0,
                    "U-SF": 0.0,
                    "U-SN": -9.0,
                    "U-ST": -5.0,
                    "U-T": -8.0,
                    "U_ACC": 76.0,
                    "U_AUC": 0.8464,
                    "U_F1": 0.7536945812807883,
                    "U_Kappa": 0.52,
                    "U_L": 0.6,
                    "U_R": 0.92,
                    "bn_specificity": 4.0,
                    "neg_shared": 7.0,
                    "neg_split": 11.0,
                    "shared_interaction": -4.0,
                    "shift_shared": -2.0,
                    "shift_split": -2.0,
                    "split_interaction": -2.0,
                    "three_way": 2.0
                  }
                },
                {
                  "costs": {
                    "F": [
                      52.9,
                      1573,
                      false,
                      4
                    ],
                    "G": [
                      72.266,
                      1573,
                      false,
                      3
                    ],
                    "N": [
                      60.481,
                      1573,
                      false,
                      4
                    ],
                    "SF": [
                      49.37,
                      1573,
                      false,
                      7
                    ],
                    "SN": [
                      56.277,
                      1573,
                      false,
                      3
                    ],
                    "ST": [
                      45.732,
                      1573,
                      false,
                      9
                    ]
                  },
                  "outer": 2,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "C vs U B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "C vs U all": {
                      "fixed": 0,
                      "left": 88,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "F vs C A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "F vs C B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "F vs C all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "F vs N A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "F vs N B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "F vs N all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "F vs SF A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "F vs SF B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "F vs SF all": {
                      "fixed": 0,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 91
                    },
                    "F vs SN A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "F vs SN B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "F vs SN all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "F vs ST A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "F vs ST B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "F vs ST all": {
                      "fixed": 1,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "F vs U A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "F vs U B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "F vs U all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "G vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "G vs C B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "G vs C all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "G vs F A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "G vs F B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "G vs F all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 4,
                      "n": 100,
                      "right": 91
                    },
                    "G vs N A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "G vs N B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "G vs N all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "G vs SF A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "G vs SF B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "G vs SF all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 4,
                      "n": 100,
                      "right": 91
                    },
                    "G vs SN A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "G vs SN B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "G vs SN all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "G vs ST B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "G vs ST all": {
                      "fixed": 0,
                      "left": 88,
                      "lost": 3,
                      "n": 100,
                      "right": 91
                    },
                    "G vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "G vs U B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "G vs U all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "N vs C A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs C B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "N vs C all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "N vs SF A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs SF B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "N vs SF all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 4,
                      "n": 100,
                      "right": 91
                    },
                    "N vs SN A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "N vs SN B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "N vs SN all": {
                      "fixed": 0,
                      "left": 88,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "N vs ST A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs ST B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "N vs ST all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 4,
                      "n": 100,
                      "right": 91
                    },
                    "N vs U A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "N vs U B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "N vs U all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "SF vs C A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "SF vs C B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "SF vs C all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "SF vs SN A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "SF vs SN B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "SF vs SN all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "SF vs U A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "SF vs U B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "SF vs U all": {
                      "fixed": 3,
                      "left": 91,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "SN vs C A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "SN vs C B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "SN vs C all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "SN vs U A": {
                      "fixed": 0,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "SN vs U B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "SN vs U all": {
                      "fixed": 1,
                      "left": 88,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "ST vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs C B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "ST vs C all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "ST vs SF A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs SF B": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 42
                    },
                    "ST vs SF all": {
                      "fixed": 1,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 91
                    },
                    "ST vs SN A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "ST vs SN B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 40
                    },
                    "ST vs SN all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "ST vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "ST vs U B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "ST vs U all": {
                      "fixed": 4,
                      "left": 91,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "T vs C A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "T vs C B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "T vs C all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    },
                    "T vs F A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "T vs F B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "T vs F all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 4,
                      "n": 100,
                      "right": 91
                    },
                    "T vs G A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs G B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "T vs G all": {
                      "fixed": 1,
                      "left": 89,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "T vs N A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "T vs N B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "T vs N all": {
                      "fixed": 1,
                      "left": 89,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "T vs SF A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "T vs SF B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "T vs SF all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 4,
                      "n": 100,
                      "right": 91
                    },
                    "T vs SN A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 48
                    },
                    "T vs SN B": {
                      "fixed": 0,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "T vs SN all": {
                      "fixed": 1,
                      "left": 89,
                      "lost": 0,
                      "n": 100,
                      "right": 88
                    },
                    "T vs ST A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 50,
                      "right": 49
                    },
                    "T vs ST B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "T vs ST all": {
                      "fixed": 1,
                      "left": 89,
                      "lost": 3,
                      "n": 100,
                      "right": 91
                    },
                    "T vs U A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 50,
                      "right": 49
                    },
                    "T vs U B": {
                      "fixed": 1,
                      "left": 40,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "T vs U all": {
                      "fixed": 2,
                      "left": 89,
                      "lost": 1,
                      "n": 100,
                      "right": 88
                    }
                  },
                  "seed": 1,
                  "stats": {
                    "C": {
                      "ACC": 88.0,
                      "AUC": 0.9568,
                      "F1": 0.8787878787878788,
                      "Kappa": 0.76,
                      "L": 0.78,
                      "R": 0.98
                    },
                    "F": {
                      "ACC": 91.0,
                      "AUC": 0.972,
                      "F1": 0.9095568284594513,
                      "Kappa": 0.8200000000000001,
                      "L": 0.84,
                      "R": 0.98
                    },
                    "G": {
                      "ACC": 88.0,
                      "AUC": 0.97,
                      "F1": 0.8792270531400965,
                      "Kappa": 0.76,
                      "L": 0.8,
                      "R": 0.96
                    },
                    "N": {
                      "ACC": 88.0,
                      "AUC": 0.9548,
                      "F1": 0.8787878787878788,
                      "Kappa": 0.76,
                      "L": 0.78,
                      "R": 0.98
                    },
                    "SF": {
                      "ACC": 91.0,
                      "AUC": 0.966,
                      "F1": 0.9095568284594513,
                      "Kappa": 0.8200000000000001,
                      "L": 0.84,
                      "R": 0.98
                    },
                    "SN": {
                      "ACC": 88.0,
                      "AUC": 0.9472,
                      "F1": 0.8787878787878788,
                      "Kappa": 0.76,
                      "L": 0.78,
                      "R": 0.98
                    },
                    "ST": {
                      "ACC": 91.0,
                      "AUC": 0.978,
                      "F1": 0.9097744360902256,
                      "Kappa": 0.8200000000000001,
                      "L": 0.86,
                      "R": 0.96
                    },
                    "T": {
                      "ACC": 89.0,
                      "AUC": 0.9712,
                      "F1": 0.8891017239641092,
                      "Kappa": 0.78,
                      "L": 0.8,
                      "R": 0.98
                    },
                    "U": {
                      "ACC": 88.0,
                      "AUC": 0.9524,
                      "F1": 0.8787878787878788,
                      "Kappa": 0.76,
                      "L": 0.78,
                      "R": 0.98
                    }
                  },
                  "values": {
                    "C-F": -3.0,
                    "C-G": 0.0,
                    "C-N": 0.0,
                    "C-SF": -3.0,
                    "C-SN": 0.0,
                    "C-ST": -3.0,
                    "C-T": -1.0,
                    "C-U": 0.0,
                    "C_ACC": 88.0,
                    "C_AUC": 0.9568,
                    "C_F1": 0.8787878787878788,
                    "C_Kappa": 0.76,
                    "C_L": 0.78,
                    "C_R": 0.98,
                    "F-C": 3.0,
                    "F-G": 3.0,
                    "F-N": 3.0,
                    "F-SF": 0.0,
                    "F-SN": 3.0,
                    "F-ST": 0.0,
                    "F-T": 2.0,
                    "F-U": 3.0,
                    "F_ACC": 91.0,
                    "F_AUC": 0.972,
                    "F_F1": 0.9095568284594513,
                    "F_Kappa": 0.8200000000000001,
                    "F_L": 0.84,
                    "F_R": 0.98,
                    "G-C": 0.0,
                    "G-F": -3.0,
                    "G-N": 0.0,
                    "G-SF": -3.0,
                    "G-SN": 0.0,
                    "G-ST": -3.0,
                    "G-T": -1.0,
                    "G-U": 0.0,
                    "G_ACC": 88.0,
                    "G_AUC": 0.97,
                    "G_F1": 0.8792270531400965,
                    "G_Kappa": 0.76,
                    "G_L": 0.8,
                    "G_R": 0.96,
                    "N-C": 0.0,
                    "N-F": -3.0,
                    "N-G": 0.0,
                    "N-SF": -3.0,
                    "N-SN": 0.0,
                    "N-ST": -3.0,
                    "N-T": -1.0,
                    "N-U": 0.0,
                    "N_ACC": 88.0,
                    "N_AUC": 0.9548,
                    "N_F1": 0.8787878787878788,
                    "N_Kappa": 0.76,
                    "N_L": 0.78,
                    "N_R": 0.98,
                    "SF-C": 3.0,
                    "SF-F": 0.0,
                    "SF-G": 3.0,
                    "SF-N": 3.0,
                    "SF-SN": 3.0,
                    "SF-ST": 0.0,
                    "SF-T": 2.0,
                    "SF-U": 3.0,
                    "SF_ACC": 91.0,
                    "SF_AUC": 0.966,
                    "SF_F1": 0.9095568284594513,
                    "SF_Kappa": 0.8200000000000001,
                    "SF_L": 0.84,
                    "SF_R": 0.98,
                    "SN-C": 0.0,
                    "SN-F": -3.0,
                    "SN-G": 0.0,
                    "SN-N": 0.0,
                    "SN-SF": -3.0,
                    "SN-ST": -3.0,
                    "SN-T": -1.0,
                    "SN-U": 0.0,
                    "SN_ACC": 88.0,
                    "SN_AUC": 0.9472,
                    "SN_F1": 0.8787878787878788,
                    "SN_Kappa": 0.76,
                    "SN_L": 0.78,
                    "SN_R": 0.98,
                    "ST-C": 3.0,
                    "ST-F": 0.0,
                    "ST-G": 3.0,
                    "ST-N": 3.0,
                    "ST-SF": 0.0,
                    "ST-SN": 3.0,
                    "ST-T": 2.0,
                    "ST-U": 3.0,
                    "ST_ACC": 91.0,
                    "ST_AUC": 0.978,
                    "ST_F1": 0.9097744360902256,
                    "ST_Kappa": 0.8200000000000001,
                    "ST_L": 0.86,
                    "ST_R": 0.96,
                    "T-C": 1.0,
                    "T-F": -2.0,
                    "T-G": 1.0,
                    "T-N": 1.0,
                    "T-SF": -2.0,
                    "T-SN": 1.0,
                    "T-ST": -2.0,
                    "T-U": 1.0,
                    "T_ACC": 89.0,
                    "T_AUC": 0.9712,
                    "T_F1": 0.8891017239641092,
                    "T_Kappa": 0.78,
                    "T_L": 0.8,
                    "T_R": 0.98,
                    "U-C": 0.0,
                    "U-F": -3.0,
                    "U-G": 0.0,
                    "U-N": 0.0,
                    "U-SF": -3.0,
                    "U-SN": 0.0,
                    "U-ST": -3.0,
                    "U-T": -1.0,
                    "U_ACC": 88.0,
                    "U_AUC": 0.9524,
                    "U_F1": 0.8787878787878788,
                    "U_Kappa": 0.76,
                    "U_L": 0.78,
                    "U_R": 0.98,
                    "bn_specificity": -2.0,
                    "neg_shared": 0.0,
                    "neg_split": -1.0,
                    "shared_interaction": 0.0,
                    "shift_shared": 3.0,
                    "shift_split": 2.0,
                    "split_interaction": -2.0,
                    "three_way": -2.0
                  }
                },
                {
                  "costs": {
                    "F": [
                      57.956,
                      1573,
                      false,
                      2
                    ],
                    "G": [
                      47.497,
                      1573,
                      false,
                      3
                    ],
                    "N": [
                      35.677,
                      201,
                      false,
                      1
                    ],
                    "SF": [
                      54.421,
                      1573,
                      false,
                      5
                    ],
                    "SN": [
                      32.347,
                      273,
                      false,
                      0
                    ],
                    "ST": [
                      50.91,
                      1573,
                      false,
                      1
                    ]
                  },
                  "outer": 3,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 3,
                      "left": 26,
                      "lost": 1,
                      "n": 40,
                      "right": 24
                    },
                    "C vs U B": {
                      "fixed": 2,
                      "left": 42,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "C vs U all": {
                      "fixed": 5,
                      "left": 68,
                      "lost": 2,
                      "n": 90,
                      "right": 65
                    },
                    "F vs C A": {
                      "fixed": 2,
                      "left": 25,
                      "lost": 3,
                      "n": 40,
                      "right": 26
                    },
                    "F vs C B": {
                      "fixed": 1,
                      "left": 39,
                      "lost": 4,
                      "n": 50,
                      "right": 42
                    },
                    "F vs C all": {
                      "fixed": 3,
                      "left": 64,
                      "lost": 7,
                      "n": 90,
                      "right": 68
                    },
                    "F vs N A": {
                      "fixed": 1,
                      "left": 25,
                      "lost": 4,
                      "n": 40,
                      "right": 28
                    },
                    "F vs N B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 6,
                      "n": 50,
                      "right": 45
                    },
                    "F vs N all": {
                      "fixed": 1,
                      "left": 64,
                      "lost": 10,
                      "n": 90,
                      "right": 73
                    },
                    "F vs SF A": {
                      "fixed": 1,
                      "left": 25,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "F vs SF B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "F vs SF all": {
                      "fixed": 1,
                      "left": 64,
                      "lost": 4,
                      "n": 90,
                      "right": 67
                    },
                    "F vs SN A": {
                      "fixed": 2,
                      "left": 25,
                      "lost": 5,
                      "n": 40,
                      "right": 28
                    },
                    "F vs SN B": {
                      "fixed": 1,
                      "left": 39,
                      "lost": 7,
                      "n": 50,
                      "right": 45
                    },
                    "F vs SN all": {
                      "fixed": 3,
                      "left": 64,
                      "lost": 12,
                      "n": 90,
                      "right": 73
                    },
                    "F vs ST A": {
                      "fixed": 1,
                      "left": 25,
                      "lost": 6,
                      "n": 40,
                      "right": 30
                    },
                    "F vs ST B": {
                      "fixed": 1,
                      "left": 39,
                      "lost": 10,
                      "n": 50,
                      "right": 48
                    },
                    "F vs ST all": {
                      "fixed": 2,
                      "left": 64,
                      "lost": 16,
                      "n": 90,
                      "right": 78
                    },
                    "F vs U A": {
                      "fixed": 2,
                      "left": 25,
                      "lost": 1,
                      "n": 40,
                      "right": 24
                    },
                    "F vs U B": {
                      "fixed": 0,
                      "left": 39,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "F vs U all": {
                      "fixed": 2,
                      "left": 64,
                      "lost": 3,
                      "n": 90,
                      "right": 65
                    },
                    "G vs C A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "G vs C B": {
                      "fixed": 6,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "G vs C all": {
                      "fixed": 11,
                      "left": 76,
                      "lost": 3,
                      "n": 90,
                      "right": 68
                    },
                    "G vs F A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 25
                    },
                    "G vs F B": {
                      "fixed": 8,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 39
                    },
                    "G vs F all": {
                      "fixed": 13,
                      "left": 76,
                      "lost": 1,
                      "n": 90,
                      "right": 64
                    },
                    "G vs N A": {
                      "fixed": 1,
                      "left": 29,
                      "lost": 0,
                      "n": 40,
                      "right": 28
                    },
                    "G vs N B": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 45
                    },
                    "G vs N all": {
                      "fixed": 4,
                      "left": 76,
                      "lost": 1,
                      "n": 90,
                      "right": 73
                    },
                    "G vs SF A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "G vs SF B": {
                      "fixed": 6,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "G vs SF all": {
                      "fixed": 11,
                      "left": 76,
                      "lost": 2,
                      "n": 90,
                      "right": 67
                    },
                    "G vs SN A": {
                      "fixed": 2,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 28
                    },
                    "G vs SN B": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 45
                    },
                    "G vs SN all": {
                      "fixed": 5,
                      "left": 76,
                      "lost": 2,
                      "n": 90,
                      "right": 73
                    },
                    "G vs ST A": {
                      "fixed": 0,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 30
                    },
                    "G vs ST B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 48
                    },
                    "G vs ST all": {
                      "fixed": 1,
                      "left": 76,
                      "lost": 3,
                      "n": 90,
                      "right": 78
                    },
                    "G vs U A": {
                      "fixed": 6,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 24
                    },
                    "G vs U B": {
                      "fixed": 6,
                      "left": 47,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "G vs U all": {
                      "fixed": 12,
                      "left": 76,
                      "lost": 1,
                      "n": 90,
                      "right": 65
                    },
                    "N vs C A": {
                      "fixed": 5,
                      "left": 28,
                      "lost": 3,
                      "n": 40,
                      "right": 26
                    },
                    "N vs C B": {
                      "fixed": 5,
                      "left": 45,
                      "lost": 2,
                      "n": 50,
                      "right": 42
                    },
                    "N vs C all": {
                      "fixed": 10,
                      "left": 73,
                      "lost": 5,
                      "n": 90,
                      "right": 68
                    },
                    "N vs SF A": {
                      "fixed": 5,
                      "left": 28,
                      "lost": 3,
                      "n": 40,
                      "right": 26
                    },
                    "N vs SF B": {
                      "fixed": 5,
                      "left": 45,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "N vs SF all": {
                      "fixed": 10,
                      "left": 73,
                      "lost": 4,
                      "n": 90,
                      "right": 67
                    },
                    "N vs SN A": {
                      "fixed": 1,
                      "left": 28,
                      "lost": 1,
                      "n": 40,
                      "right": 28
                    },
                    "N vs SN B": {
                      "fixed": 1,
                      "left": 45,
                      "lost": 1,
                      "n": 50,
                      "right": 45
                    },
                    "N vs SN all": {
                      "fixed": 2,
                      "left": 73,
                      "lost": 2,
                      "n": 90,
                      "right": 73
                    },
                    "N vs ST A": {
                      "fixed": 0,
                      "left": 28,
                      "lost": 2,
                      "n": 40,
                      "right": 30
                    },
                    "N vs ST B": {
                      "fixed": 1,
                      "left": 45,
                      "lost": 4,
                      "n": 50,
                      "right": 48
                    },
                    "N vs ST all": {
                      "fixed": 1,
                      "left": 73,
                      "lost": 6,
                      "n": 90,
                      "right": 78
                    },
                    "N vs U A": {
                      "fixed": 5,
                      "left": 28,
                      "lost": 1,
                      "n": 40,
                      "right": 24
                    },
                    "N vs U B": {
                      "fixed": 4,
                      "left": 45,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "N vs U all": {
                      "fixed": 9,
                      "left": 73,
                      "lost": 1,
                      "n": 90,
                      "right": 65
                    },
                    "SF vs C A": {
                      "fixed": 2,
                      "left": 26,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "SF vs C B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "SF vs C all": {
                      "fixed": 4,
                      "left": 67,
                      "lost": 5,
                      "n": 90,
                      "right": 68
                    },
                    "SF vs SN A": {
                      "fixed": 3,
                      "left": 26,
                      "lost": 5,
                      "n": 40,
                      "right": 28
                    },
                    "SF vs SN B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 6,
                      "n": 50,
                      "right": 45
                    },
                    "SF vs SN all": {
                      "fixed": 5,
                      "left": 67,
                      "lost": 11,
                      "n": 90,
                      "right": 73
                    },
                    "SF vs U A": {
                      "fixed": 4,
                      "left": 26,
                      "lost": 2,
                      "n": 40,
                      "right": 24
                    },
                    "SF vs U B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "SF vs U all": {
                      "fixed": 6,
                      "left": 67,
                      "lost": 4,
                      "n": 90,
                      "right": 65
                    },
                    "SN vs C A": {
                      "fixed": 6,
                      "left": 28,
                      "lost": 4,
                      "n": 40,
                      "right": 26
                    },
                    "SN vs C B": {
                      "fixed": 6,
                      "left": 45,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "SN vs C all": {
                      "fixed": 12,
                      "left": 73,
                      "lost": 7,
                      "n": 90,
                      "right": 68
                    },
                    "SN vs U A": {
                      "fixed": 6,
                      "left": 28,
                      "lost": 2,
                      "n": 40,
                      "right": 24
                    },
                    "SN vs U B": {
                      "fixed": 5,
                      "left": 45,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "SN vs U all": {
                      "fixed": 11,
                      "left": 73,
                      "lost": 3,
                      "n": 90,
                      "right": 65
                    },
                    "ST vs C A": {
                      "fixed": 6,
                      "left": 30,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "ST vs C B": {
                      "fixed": 7,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "ST vs C all": {
                      "fixed": 13,
                      "left": 78,
                      "lost": 3,
                      "n": 90,
                      "right": 68
                    },
                    "ST vs SF A": {
                      "fixed": 6,
                      "left": 30,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "ST vs SF B": {
                      "fixed": 8,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "ST vs SF all": {
                      "fixed": 14,
                      "left": 78,
                      "lost": 3,
                      "n": 90,
                      "right": 67
                    },
                    "ST vs SN A": {
                      "fixed": 3,
                      "left": 30,
                      "lost": 1,
                      "n": 40,
                      "right": 28
                    },
                    "ST vs SN B": {
                      "fixed": 4,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 45
                    },
                    "ST vs SN all": {
                      "fixed": 7,
                      "left": 78,
                      "lost": 2,
                      "n": 90,
                      "right": 73
                    },
                    "ST vs U A": {
                      "fixed": 7,
                      "left": 30,
                      "lost": 1,
                      "n": 40,
                      "right": 24
                    },
                    "ST vs U B": {
                      "fixed": 8,
                      "left": 48,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "ST vs U all": {
                      "fixed": 15,
                      "left": 78,
                      "lost": 2,
                      "n": 90,
                      "right": 65
                    },
                    "T vs C A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "T vs C B": {
                      "fixed": 6,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 42
                    },
                    "T vs C all": {
                      "fixed": 11,
                      "left": 76,
                      "lost": 3,
                      "n": 90,
                      "right": 68
                    },
                    "T vs F A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 25
                    },
                    "T vs F B": {
                      "fixed": 9,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 39
                    },
                    "T vs F all": {
                      "fixed": 14,
                      "left": 76,
                      "lost": 2,
                      "n": 90,
                      "right": 64
                    },
                    "T vs G A": {
                      "fixed": 0,
                      "left": 29,
                      "lost": 0,
                      "n": 40,
                      "right": 29
                    },
                    "T vs G B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 47
                    },
                    "T vs G all": {
                      "fixed": 1,
                      "left": 76,
                      "lost": 1,
                      "n": 90,
                      "right": 76
                    },
                    "T vs N A": {
                      "fixed": 1,
                      "left": 29,
                      "lost": 0,
                      "n": 40,
                      "right": 28
                    },
                    "T vs N B": {
                      "fixed": 4,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 45
                    },
                    "T vs N all": {
                      "fixed": 5,
                      "left": 76,
                      "lost": 2,
                      "n": 90,
                      "right": 73
                    },
                    "T vs SF A": {
                      "fixed": 5,
                      "left": 29,
                      "lost": 2,
                      "n": 40,
                      "right": 26
                    },
                    "T vs SF B": {
                      "fixed": 7,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "T vs SF all": {
                      "fixed": 12,
                      "left": 76,
                      "lost": 3,
                      "n": 90,
                      "right": 67
                    },
                    "T vs SN A": {
                      "fixed": 2,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 28
                    },
                    "T vs SN B": {
                      "fixed": 4,
                      "left": 47,
                      "lost": 2,
                      "n": 50,
                      "right": 45
                    },
                    "T vs SN all": {
                      "fixed": 6,
                      "left": 76,
                      "lost": 3,
                      "n": 90,
                      "right": 73
                    },
                    "T vs ST A": {
                      "fixed": 0,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 30
                    },
                    "T vs ST B": {
                      "fixed": 0,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 48
                    },
                    "T vs ST all": {
                      "fixed": 0,
                      "left": 76,
                      "lost": 2,
                      "n": 90,
                      "right": 78
                    },
                    "T vs U A": {
                      "fixed": 6,
                      "left": 29,
                      "lost": 1,
                      "n": 40,
                      "right": 24
                    },
                    "T vs U B": {
                      "fixed": 7,
                      "left": 47,
                      "lost": 1,
                      "n": 50,
                      "right": 41
                    },
                    "T vs U all": {
                      "fixed": 13,
                      "left": 76,
                      "lost": 2,
                      "n": 90,
                      "right": 65
                    }
                  },
                  "seed": 1,
                  "stats": {
                    "C": {
                      "ACC": 75.55555555555556,
                      "AUC": 0.7609876543209877,
                      "F1": 0.7525,
                      "Kappa": 0.5111111111111111,
                      "L": 0.8666666666666667,
                      "R": 0.6444444444444445
                    },
                    "F": {
                      "ACC": 71.11111111111111,
                      "AUC": 0.7688888888888888,
                      "F1": 0.7105393369619001,
                      "Kappa": 0.4222222222222223,
                      "L": 0.7555555555555555,
                      "R": 0.6666666666666666
                    },
                    "G": {
                      "ACC": 84.44444444444444,
                      "AUC": 0.8992592592592593,
                      "F1": 0.8443675889328064,
                      "Kappa": 0.6888888888888889,
                      "L": 0.8222222222222222,
                      "R": 0.8666666666666667
                    },
                    "N": {
                      "ACC": 81.11111111111111,
                      "AUC": 0.8864197530864197,
                      "F1": 0.8110877886158785,
                      "Kappa": 0.6222222222222222,
                      "L": 0.8,
                      "R": 0.8222222222222222
                    },
                    "SF": {
                      "ACC": 74.44444444444444,
                      "AUC": 0.777283950617284,
                      "F1": 0.7436532507739938,
                      "Kappa": 0.48888888888888893,
                      "L": 0.8,
                      "R": 0.6888888888888889
                    },
                    "SN": {
                      "ACC": 81.11111111111111,
                      "AUC": 0.8953086419753087,
                      "F1": 0.8105263157894738,
                      "Kappa": 0.6222222222222222,
                      "L": 0.7555555555555555,
                      "R": 0.8666666666666667
                    },
                    "ST": {
                      "ACC": 86.66666666666667,
                      "AUC": 0.8977777777777778,
                      "F1": 0.866600790513834,
                      "Kappa": 0.7333333333333334,
                      "L": 0.8888888888888888,
                      "R": 0.8444444444444444
                    },
                    "T": {
                      "ACC": 84.44444444444444,
                      "AUC": 0.891358024691358,
                      "F1": 0.8444444444444444,
                      "Kappa": 0.6888888888888889,
                      "L": 0.8444444444444444,
                      "R": 0.8444444444444444
                    },
                    "U": {
                      "ACC": 72.22222222222223,
                      "AUC": 0.774320987654321,
                      "F1": 0.7219132369299222,
                      "Kappa": 0.4444444444444444,
                      "L": 0.7555555555555555,
                      "R": 0.6888888888888889
                    }
                  },
                  "values": {
                    "C-F": 4.444444444444445,
                    "C-G": -8.88888888888889,
                    "C-N": -5.555555555555555,
                    "C-SF": 1.1111111111111112,
                    "C-SN": -5.555555555555555,
                    "C-ST": -11.11111111111111,
                    "C-T": -8.88888888888889,
                    "C-U": 3.3333333333333335,
                    "C_ACC": 75.55555555555556,
                    "C_AUC": 0.7609876543209877,
                    "C_F1": 0.7525,
                    "C_Kappa": 0.5111111111111111,
                    "C_L": 0.8666666666666667,
                    "C_R": 0.6444444444444445,
                    "F-C": -4.444444444444445,
                    "F-G": -13.333333333333334,
                    "F-N": -10.0,
                    "F-SF": -3.3333333333333335,
                    "F-SN": -10.0,
                    "F-ST": -15.555555555555555,
                    "F-T": -13.333333333333334,
                    "F-U": -1.1111111111111112,
                    "F_ACC": 71.11111111111111,
                    "F_AUC": 0.7688888888888888,
                    "F_F1": 0.7105393369619001,
                    "F_Kappa": 0.4222222222222223,
                    "F_L": 0.7555555555555555,
                    "F_R": 0.6666666666666666,
                    "G-C": 8.88888888888889,
                    "G-F": 13.333333333333334,
                    "G-N": 3.3333333333333335,
                    "G-SF": 10.0,
                    "G-SN": 3.3333333333333335,
                    "G-ST": -2.2222222222222223,
                    "G-T": 0.0,
                    "G-U": 12.222222222222221,
                    "G_ACC": 84.44444444444444,
                    "G_AUC": 0.8992592592592593,
                    "G_F1": 0.8443675889328064,
                    "G_Kappa": 0.6888888888888889,
                    "G_L": 0.8222222222222222,
                    "G_R": 0.8666666666666667,
                    "N-C": 5.555555555555555,
                    "N-F": 10.0,
                    "N-G": -3.3333333333333335,
                    "N-SF": 6.666666666666667,
                    "N-SN": 0.0,
                    "N-ST": -5.555555555555555,
                    "N-T": -3.3333333333333335,
                    "N-U": 8.88888888888889,
                    "N_ACC": 81.11111111111111,
                    "N_AUC": 0.8864197530864197,
                    "N_F1": 0.8110877886158785,
                    "N_Kappa": 0.6222222222222222,
                    "N_L": 0.8,
                    "N_R": 0.8222222222222222,
                    "SF-C": -1.1111111111111112,
                    "SF-F": 3.3333333333333335,
                    "SF-G": -10.0,
                    "SF-N": -6.666666666666667,
                    "SF-SN": -6.666666666666667,
                    "SF-ST": -12.222222222222221,
                    "SF-T": -10.0,
                    "SF-U": 2.2222222222222223,
                    "SF_ACC": 74.44444444444444,
                    "SF_AUC": 0.777283950617284,
                    "SF_F1": 0.7436532507739938,
                    "SF_Kappa": 0.48888888888888893,
                    "SF_L": 0.8,
                    "SF_R": 0.6888888888888889,
                    "SN-C": 5.555555555555555,
                    "SN-F": 10.0,
                    "SN-G": -3.3333333333333335,
                    "SN-N": 0.0,
                    "SN-SF": 6.666666666666667,
                    "SN-ST": -5.555555555555555,
                    "SN-T": -3.3333333333333335,
                    "SN-U": 8.88888888888889,
                    "SN_ACC": 81.11111111111111,
                    "SN_AUC": 0.8953086419753087,
                    "SN_F1": 0.8105263157894738,
                    "SN_Kappa": 0.6222222222222222,
                    "SN_L": 0.7555555555555555,
                    "SN_R": 0.8666666666666667,
                    "ST-C": 11.11111111111111,
                    "ST-F": 15.555555555555555,
                    "ST-G": 2.2222222222222223,
                    "ST-N": 5.555555555555555,
                    "ST-SF": 12.222222222222221,
                    "ST-SN": 5.555555555555555,
                    "ST-T": 2.2222222222222223,
                    "ST-U": 14.444444444444445,
                    "ST_ACC": 86.66666666666667,
                    "ST_AUC": 0.8977777777777778,
                    "ST_F1": 0.866600790513834,
                    "ST_Kappa": 0.7333333333333334,
                    "ST_L": 0.8888888888888888,
                    "ST_R": 0.8444444444444444,
                    "T-C": 8.88888888888889,
                    "T-F": 13.333333333333334,
                    "T-G": 0.0,
                    "T-N": 3.3333333333333335,
                    "T-SF": 10.0,
                    "T-SN": 3.3333333333333335,
                    "T-ST": -2.2222222222222223,
                    "T-U": 12.222222222222221,
                    "T_ACC": 84.44444444444444,
                    "T_AUC": 0.891358024691358,
                    "T_F1": 0.8444444444444444,
                    "T_Kappa": 0.6888888888888889,
                    "T_L": 0.8444444444444444,
                    "T_R": 0.8444444444444444,
                    "U-C": -3.3333333333333335,
                    "U-F": 1.1111111111111112,
                    "U-G": -12.222222222222221,
                    "U-N": -8.88888888888889,
                    "U-SF": -2.2222222222222223,
                    "U-SN": -8.88888888888889,
                    "U-ST": -14.444444444444445,
                    "U-T": -12.222222222222221,
                    "U_ACC": 72.22222222222223,
                    "U_AUC": 0.774320987654321,
                    "U_F1": 0.7219132369299222,
                    "U_Kappa": 0.4444444444444444,
                    "U_L": 0.7555555555555555,
                    "U_R": 0.6888888888888889,
                    "bn_specificity": -5.555555555555555,
                    "neg_shared": 10.555555555555555,
                    "neg_split": 9.444444444444445,
                    "shared_interaction": 3.3333333333333335,
                    "shift_shared": 3.888888888888889,
                    "shift_split": -0.5555555555555556,
                    "split_interaction": 7.777777777777778,
                    "three_way": 4.444444444444445
                  }
                },
                {
                  "costs": {
                    "F": [
                      74.308,
                      1573,
                      false,
                      6
                    ],
                    "G": [
                      56.192,
                      1573,
                      false,
                      8
                    ],
                    "N": [
                      43.923,
                      1071,
                      false,
                      4
                    ],
                    "SF": [
                      67.494,
                      1573,
                      false,
                      0
                    ],
                    "SN": [
                      36.609,
                      237,
                      false,
                      8
                    ],
                    "ST": [
                      60.253,
                      1573,
                      false,
                      6
                    ]
                  },
                  "outer": 0,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 0,
                      "left": 42,
                      "lost": 0,
                      "n": 60,
                      "right": 42
                    },
                    "C vs U B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 49
                    },
                    "C vs U all": {
                      "fixed": 1,
                      "left": 92,
                      "lost": 0,
                      "n": 119,
                      "right": 91
                    },
                    "F vs C A": {
                      "fixed": 7,
                      "left": 49,
                      "lost": 0,
                      "n": 60,
                      "right": 42
                    },
                    "F vs C B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "F vs C all": {
                      "fixed": 8,
                      "left": 99,
                      "lost": 1,
                      "n": 119,
                      "right": 92
                    },
                    "F vs N A": {
                      "fixed": 8,
                      "left": 49,
                      "lost": 6,
                      "n": 60,
                      "right": 47
                    },
                    "F vs N B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 52
                    },
                    "F vs N all": {
                      "fixed": 9,
                      "left": 99,
                      "lost": 9,
                      "n": 119,
                      "right": 99
                    },
                    "F vs SF A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 1,
                      "n": 60,
                      "right": 49
                    },
                    "F vs SF B": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 47
                    },
                    "F vs SF all": {
                      "fixed": 4,
                      "left": 99,
                      "lost": 1,
                      "n": 119,
                      "right": 96
                    },
                    "F vs SN A": {
                      "fixed": 6,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 48
                    },
                    "F vs SN B": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 51
                    },
                    "F vs SN all": {
                      "fixed": 8,
                      "left": 99,
                      "lost": 8,
                      "n": 119,
                      "right": 99
                    },
                    "F vs ST A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "F vs ST B": {
                      "fixed": 3,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 50
                    },
                    "F vs ST all": {
                      "fixed": 8,
                      "left": 99,
                      "lost": 8,
                      "n": 119,
                      "right": 99
                    },
                    "F vs U A": {
                      "fixed": 7,
                      "left": 49,
                      "lost": 0,
                      "n": 60,
                      "right": 42
                    },
                    "F vs U B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 0,
                      "n": 59,
                      "right": 49
                    },
                    "F vs U all": {
                      "fixed": 8,
                      "left": 99,
                      "lost": 0,
                      "n": 119,
                      "right": 91
                    },
                    "G vs C A": {
                      "fixed": 13,
                      "left": 51,
                      "lost": 4,
                      "n": 60,
                      "right": 42
                    },
                    "G vs C B": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 50
                    },
                    "G vs C all": {
                      "fixed": 17,
                      "left": 101,
                      "lost": 8,
                      "n": 119,
                      "right": 92
                    },
                    "G vs F A": {
                      "fixed": 7,
                      "left": 51,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "G vs F B": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 50
                    },
                    "G vs F all": {
                      "fixed": 11,
                      "left": 101,
                      "lost": 9,
                      "n": 119,
                      "right": 99
                    },
                    "G vs N A": {
                      "fixed": 6,
                      "left": 51,
                      "lost": 2,
                      "n": 60,
                      "right": 47
                    },
                    "G vs N B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 52
                    },
                    "G vs N all": {
                      "fixed": 7,
                      "left": 101,
                      "lost": 5,
                      "n": 119,
                      "right": 99
                    },
                    "G vs SF A": {
                      "fixed": 7,
                      "left": 51,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "G vs SF B": {
                      "fixed": 7,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 47
                    },
                    "G vs SF all": {
                      "fixed": 14,
                      "left": 101,
                      "lost": 9,
                      "n": 119,
                      "right": 96
                    },
                    "G vs SN A": {
                      "fixed": 6,
                      "left": 51,
                      "lost": 3,
                      "n": 60,
                      "right": 48
                    },
                    "G vs SN B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "G vs SN all": {
                      "fixed": 7,
                      "left": 101,
                      "lost": 5,
                      "n": 119,
                      "right": 99
                    },
                    "G vs ST A": {
                      "fixed": 3,
                      "left": 51,
                      "lost": 1,
                      "n": 60,
                      "right": 49
                    },
                    "G vs ST B": {
                      "fixed": 2,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 50
                    },
                    "G vs ST all": {
                      "fixed": 5,
                      "left": 101,
                      "lost": 3,
                      "n": 119,
                      "right": 99
                    },
                    "G vs U A": {
                      "fixed": 13,
                      "left": 51,
                      "lost": 4,
                      "n": 60,
                      "right": 42
                    },
                    "G vs U B": {
                      "fixed": 5,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 49
                    },
                    "G vs U all": {
                      "fixed": 18,
                      "left": 101,
                      "lost": 8,
                      "n": 119,
                      "right": 91
                    },
                    "N vs C A": {
                      "fixed": 10,
                      "left": 47,
                      "lost": 5,
                      "n": 60,
                      "right": 42
                    },
                    "N vs C B": {
                      "fixed": 3,
                      "left": 52,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "N vs C all": {
                      "fixed": 13,
                      "left": 99,
                      "lost": 6,
                      "n": 119,
                      "right": 92
                    },
                    "N vs SF A": {
                      "fixed": 5,
                      "left": 47,
                      "lost": 7,
                      "n": 60,
                      "right": 49
                    },
                    "N vs SF B": {
                      "fixed": 6,
                      "left": 52,
                      "lost": 1,
                      "n": 59,
                      "right": 47
                    },
                    "N vs SF all": {
                      "fixed": 11,
                      "left": 99,
                      "lost": 8,
                      "n": 119,
                      "right": 96
                    },
                    "N vs SN A": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 3,
                      "n": 60,
                      "right": 48
                    },
                    "N vs SN B": {
                      "fixed": 1,
                      "left": 52,
                      "lost": 0,
                      "n": 59,
                      "right": 51
                    },
                    "N vs SN all": {
                      "fixed": 3,
                      "left": 99,
                      "lost": 3,
                      "n": 119,
                      "right": 99
                    },
                    "N vs ST A": {
                      "fixed": 3,
                      "left": 47,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "N vs ST B": {
                      "fixed": 3,
                      "left": 52,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "N vs ST all": {
                      "fixed": 6,
                      "left": 99,
                      "lost": 6,
                      "n": 119,
                      "right": 99
                    },
                    "N vs U A": {
                      "fixed": 10,
                      "left": 47,
                      "lost": 5,
                      "n": 60,
                      "right": 42
                    },
                    "N vs U B": {
                      "fixed": 4,
                      "left": 52,
                      "lost": 1,
                      "n": 59,
                      "right": 49
                    },
                    "N vs U all": {
                      "fixed": 14,
                      "left": 99,
                      "lost": 6,
                      "n": 119,
                      "right": 91
                    },
                    "SF vs C A": {
                      "fixed": 7,
                      "left": 49,
                      "lost": 0,
                      "n": 60,
                      "right": 42
                    },
                    "SF vs C B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 4,
                      "n": 59,
                      "right": 50
                    },
                    "SF vs C all": {
                      "fixed": 8,
                      "left": 96,
                      "lost": 4,
                      "n": 119,
                      "right": 92
                    },
                    "SF vs SN A": {
                      "fixed": 6,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 48
                    },
                    "SF vs SN B": {
                      "fixed": 2,
                      "left": 47,
                      "lost": 6,
                      "n": 59,
                      "right": 51
                    },
                    "SF vs SN all": {
                      "fixed": 8,
                      "left": 96,
                      "lost": 11,
                      "n": 119,
                      "right": 99
                    },
                    "SF vs U A": {
                      "fixed": 7,
                      "left": 49,
                      "lost": 0,
                      "n": 60,
                      "right": 42
                    },
                    "SF vs U B": {
                      "fixed": 1,
                      "left": 47,
                      "lost": 3,
                      "n": 59,
                      "right": 49
                    },
                    "SF vs U all": {
                      "fixed": 8,
                      "left": 96,
                      "lost": 3,
                      "n": 119,
                      "right": 91
                    },
                    "SN vs C A": {
                      "fixed": 9,
                      "left": 48,
                      "lost": 3,
                      "n": 60,
                      "right": 42
                    },
                    "SN vs C B": {
                      "fixed": 3,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 50
                    },
                    "SN vs C all": {
                      "fixed": 12,
                      "left": 99,
                      "lost": 5,
                      "n": 119,
                      "right": 92
                    },
                    "SN vs U A": {
                      "fixed": 9,
                      "left": 48,
                      "lost": 3,
                      "n": 60,
                      "right": 42
                    },
                    "SN vs U B": {
                      "fixed": 4,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 49
                    },
                    "SN vs U all": {
                      "fixed": 13,
                      "left": 99,
                      "lost": 5,
                      "n": 119,
                      "right": 91
                    },
                    "ST vs C A": {
                      "fixed": 12,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 42
                    },
                    "ST vs C B": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 4,
                      "n": 59,
                      "right": 50
                    },
                    "ST vs C all": {
                      "fixed": 16,
                      "left": 99,
                      "lost": 9,
                      "n": 119,
                      "right": 92
                    },
                    "ST vs SF A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "ST vs SF B": {
                      "fixed": 6,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 47
                    },
                    "ST vs SF all": {
                      "fixed": 11,
                      "left": 99,
                      "lost": 8,
                      "n": 119,
                      "right": 96
                    },
                    "ST vs SN A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 4,
                      "n": 60,
                      "right": 48
                    },
                    "ST vs SN B": {
                      "fixed": 1,
                      "left": 50,
                      "lost": 2,
                      "n": 59,
                      "right": 51
                    },
                    "ST vs SN all": {
                      "fixed": 6,
                      "left": 99,
                      "lost": 6,
                      "n": 119,
                      "right": 99
                    },
                    "ST vs U A": {
                      "fixed": 12,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 42
                    },
                    "ST vs U B": {
                      "fixed": 4,
                      "left": 50,
                      "lost": 3,
                      "n": 59,
                      "right": 49
                    },
                    "ST vs U all": {
                      "fixed": 16,
                      "left": 99,
                      "lost": 8,
                      "n": 119,
                      "right": 91
                    },
                    "T vs C A": {
                      "fixed": 12,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 42
                    },
                    "T vs C B": {
                      "fixed": 3,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 50
                    },
                    "T vs C all": {
                      "fixed": 15,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 92
                    },
                    "T vs F A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "T vs F B": {
                      "fixed": 3,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 50
                    },
                    "T vs F all": {
                      "fixed": 8,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 99
                    },
                    "T vs G A": {
                      "fixed": 1,
                      "left": 49,
                      "lost": 3,
                      "n": 60,
                      "right": 51
                    },
                    "T vs G B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "T vs G all": {
                      "fixed": 3,
                      "left": 100,
                      "lost": 4,
                      "n": 119,
                      "right": 101
                    },
                    "T vs N A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 3,
                      "n": 60,
                      "right": 47
                    },
                    "T vs N B": {
                      "fixed": 0,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 52
                    },
                    "T vs N all": {
                      "fixed": 5,
                      "left": 100,
                      "lost": 4,
                      "n": 119,
                      "right": 99
                    },
                    "T vs SF A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 49
                    },
                    "T vs SF B": {
                      "fixed": 6,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 47
                    },
                    "T vs SF all": {
                      "fixed": 11,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 96
                    },
                    "T vs SN A": {
                      "fixed": 5,
                      "left": 49,
                      "lost": 4,
                      "n": 60,
                      "right": 48
                    },
                    "T vs SN B": {
                      "fixed": 0,
                      "left": 51,
                      "lost": 0,
                      "n": 59,
                      "right": 51
                    },
                    "T vs SN all": {
                      "fixed": 5,
                      "left": 100,
                      "lost": 4,
                      "n": 119,
                      "right": 99
                    },
                    "T vs ST A": {
                      "fixed": 0,
                      "left": 49,
                      "lost": 0,
                      "n": 60,
                      "right": 49
                    },
                    "T vs ST B": {
                      "fixed": 2,
                      "left": 51,
                      "lost": 1,
                      "n": 59,
                      "right": 50
                    },
                    "T vs ST all": {
                      "fixed": 2,
                      "left": 100,
                      "lost": 1,
                      "n": 119,
                      "right": 99
                    },
                    "T vs U A": {
                      "fixed": 12,
                      "left": 49,
                      "lost": 5,
                      "n": 60,
                      "right": 42
                    },
                    "T vs U B": {
                      "fixed": 4,
                      "left": 51,
                      "lost": 2,
                      "n": 59,
                      "right": 49
                    },
                    "T vs U all": {
                      "fixed": 16,
                      "left": 100,
                      "lost": 7,
                      "n": 119,
                      "right": 91
                    }
                  },
                  "seed": 2,
                  "stats": {
                    "C": {
                      "ACC": 77.3109243697479,
                      "AUC": 0.8449152542372881,
                      "F1": 0.7720791657799533,
                      "Kappa": 0.545737310900608,
                      "L": 0.8333333333333334,
                      "R": 0.711864406779661
                    },
                    "F": {
                      "ACC": 83.19327731092437,
                      "AUC": 0.8745762711864407,
                      "F1": 0.8309659090909092,
                      "Kappa": 0.6634615384615385,
                      "L": 0.9,
                      "R": 0.7627118644067796
                    },
                    "G": {
                      "ACC": 84.87394957983193,
                      "AUC": 0.9384180790960452,
                      "F1": 0.8482142857142857,
                      "Kappa": 0.6977990970654627,
                      "L": 0.7833333333333333,
                      "R": 0.9152542372881356
                    },
                    "N": {
                      "ACC": 83.19327731092437,
                      "AUC": 0.9186440677966101,
                      "F1": 0.8316355404640634,
                      "Kappa": 0.6641264465142535,
                      "L": 0.7833333333333333,
                      "R": 0.8813559322033898
                    },
                    "SF": {
                      "ACC": 80.67226890756302,
                      "AUC": 0.8717514124293785,
                      "F1": 0.8053481260223313,
                      "Kappa": 0.612926035921369,
                      "L": 0.8833333333333333,
                      "R": 0.7288135593220338
                    },
                    "SN": {
                      "ACC": 83.19327731092437,
                      "AUC": 0.9302259887005649,
                      "F1": 0.8319209039548023,
                      "Kappa": 0.6638418079096046,
                      "L": 0.8333333333333334,
                      "R": 0.8305084745762712
                    },
                    "ST": {
                      "ACC": 83.19327731092437,
                      "AUC": 0.9387005649717514,
                      "F1": 0.8319209039548023,
                      "Kappa": 0.6638418079096046,
                      "L": 0.8333333333333334,
                      "R": 0.8305084745762712
                    },
                    "T": {
                      "ACC": 84.03361344537815,
                      "AUC": 0.922316384180791,
                      "F1": 0.8403361344537815,
                      "Kappa": 0.6806948171162266,
                      "L": 0.8333333333333334,
                      "R": 0.847457627118644
                    },
                    "U": {
                      "ACC": 76.47058823529412,
                      "AUC": 0.844632768361582,
                      "F1": 0.7633522727272728,
                      "Kappa": 0.5288461538461537,
                      "L": 0.8333333333333334,
                      "R": 0.6949152542372882
                    }
                  },
                  "values": {
                    "C-F": -5.882352941176471,
                    "C-G": -7.563025210084033,
                    "C-N": -5.882352941176471,
                    "C-SF": -3.361344537815126,
                    "C-SN": -5.882352941176471,
                    "C-ST": -5.882352941176471,
                    "C-T": -6.722689075630252,
                    "C-U": 0.8403361344537815,
                    "C_ACC": 77.3109243697479,
                    "C_AUC": 0.8449152542372881,
                    "C_F1": 0.7720791657799533,
                    "C_Kappa": 0.545737310900608,
                    "C_L": 0.8333333333333334,
                    "C_R": 0.711864406779661,
                    "F-C": 5.882352941176471,
                    "F-G": -1.680672268907563,
                    "F-N": 0.0,
                    "F-SF": 2.5210084033613445,
                    "F-SN": 0.0,
                    "F-ST": 0.0,
                    "F-T": -0.8403361344537815,
                    "F-U": 6.722689075630252,
                    "F_ACC": 83.19327731092437,
                    "F_AUC": 0.8745762711864407,
                    "F_F1": 0.8309659090909092,
                    "F_Kappa": 0.6634615384615385,
                    "F_L": 0.9,
                    "F_R": 0.7627118644067796,
                    "G-C": 7.563025210084033,
                    "G-F": 1.680672268907563,
                    "G-N": 1.680672268907563,
                    "G-SF": 4.201680672268908,
                    "G-SN": 1.680672268907563,
                    "G-ST": 1.680672268907563,
                    "G-T": 0.8403361344537815,
                    "G-U": 8.403361344537815,
                    "G_ACC": 84.87394957983193,
                    "G_AUC": 0.9384180790960452,
                    "G_F1": 0.8482142857142857,
                    "G_Kappa": 0.6977990970654627,
                    "G_L": 0.7833333333333333,
                    "G_R": 0.9152542372881356,
                    "N-C": 5.882352941176471,
                    "N-F": 0.0,
                    "N-G": -1.680672268907563,
                    "N-SF": 2.5210084033613445,
                    "N-SN": 0.0,
                    "N-ST": 0.0,
                    "N-T": -0.8403361344537815,
                    "N-U": 6.722689075630252,
                    "N_ACC": 83.19327731092437,
                    "N_AUC": 0.9186440677966101,
                    "N_F1": 0.8316355404640634,
                    "N_Kappa": 0.6641264465142535,
                    "N_L": 0.7833333333333333,
                    "N_R": 0.8813559322033898,
                    "SF-C": 3.361344537815126,
                    "SF-F": -2.5210084033613445,
                    "SF-G": -4.201680672268908,
                    "SF-N": -2.5210084033613445,
                    "SF-SN": -2.5210084033613445,
                    "SF-ST": -2.5210084033613445,
                    "SF-T": -3.361344537815126,
                    "SF-U": 4.201680672268908,
                    "SF_ACC": 80.67226890756302,
                    "SF_AUC": 0.8717514124293785,
                    "SF_F1": 0.8053481260223313,
                    "SF_Kappa": 0.612926035921369,
                    "SF_L": 0.8833333333333333,
                    "SF_R": 0.7288135593220338,
                    "SN-C": 5.882352941176471,
                    "SN-F": 0.0,
                    "SN-G": -1.680672268907563,
                    "SN-N": 0.0,
                    "SN-SF": 2.5210084033613445,
                    "SN-ST": 0.0,
                    "SN-T": -0.8403361344537815,
                    "SN-U": 6.722689075630252,
                    "SN_ACC": 83.19327731092437,
                    "SN_AUC": 0.9302259887005649,
                    "SN_F1": 0.8319209039548023,
                    "SN_Kappa": 0.6638418079096046,
                    "SN_L": 0.8333333333333334,
                    "SN_R": 0.8305084745762712,
                    "ST-C": 5.882352941176471,
                    "ST-F": 0.0,
                    "ST-G": -1.680672268907563,
                    "ST-N": 0.0,
                    "ST-SF": 2.5210084033613445,
                    "ST-SN": 0.0,
                    "ST-T": -0.8403361344537815,
                    "ST-U": 6.722689075630252,
                    "ST_ACC": 83.19327731092437,
                    "ST_AUC": 0.9387005649717514,
                    "ST_F1": 0.8319209039548023,
                    "ST_Kappa": 0.6638418079096046,
                    "ST_L": 0.8333333333333334,
                    "ST_R": 0.8305084745762712,
                    "T-C": 6.722689075630252,
                    "T-F": 0.8403361344537815,
                    "T-G": -0.8403361344537815,
                    "T-N": 0.8403361344537815,
                    "T-SF": 3.361344537815126,
                    "T-SN": 0.8403361344537815,
                    "T-ST": 0.8403361344537815,
                    "T-U": 7.563025210084033,
                    "T_ACC": 84.03361344537815,
                    "T_AUC": 0.922316384180791,
                    "T_F1": 0.8403361344537815,
                    "T_Kappa": 0.6806948171162266,
                    "T_L": 0.8333333333333334,
                    "T_R": 0.847457627118644,
                    "U-C": -0.8403361344537815,
                    "U-F": -6.722689075630252,
                    "U-G": -8.403361344537815,
                    "U-N": -6.722689075630252,
                    "U-SF": -4.201680672268908,
                    "U-SN": -6.722689075630252,
                    "U-ST": -6.722689075630252,
                    "U-T": -7.563025210084033,
                    "U_ACC": 76.47058823529412,
                    "U_AUC": 0.844632768361582,
                    "U_F1": 0.7633522727272728,
                    "U_Kappa": 0.5288461538461537,
                    "U_L": 0.8333333333333334,
                    "U_R": 0.6949152542372882,
                    "bn_specificity": 0.0,
                    "neg_shared": 4.621848739495798,
                    "neg_split": 3.361344537815126,
                    "shared_interaction": -4.201680672268908,
                    "shift_shared": 2.100840336134454,
                    "shift_split": 3.361344537815126,
                    "split_interaction": -5.042016806722689,
                    "three_way": -0.8403361344537815
                  }
                },
                {
                  "costs": {
                    "F": [
                      48.878,
                      1573,
                      false,
                      9
                    ],
                    "G": [
                      55.582,
                      1573,
                      false,
                      2
                    ],
                    "N": [
                      52.698,
                      1573,
                      false,
                      7
                    ],
                    "SF": [
                      70.402,
                      1573,
                      false,
                      1
                    ],
                    "SN": [
                      45.235,
                      1543,
                      false,
                      4
                    ],
                    "ST": [
                      66.676,
                      1573,
                      false,
                      5
                    ]
                  },
                  "outer": 1,
                  "pairs": {
                    "C vs U A": {
                      "fixed": 0,
                      "left": 36,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "C vs U B": {
                      "fixed": 1,
                      "left": 38,
                      "lost": 1,
                      "n": 50,
                      "right": 38
                    },
                    "C vs U all": {
                      "fixed": 1,
                      "left": 74,
                      "lost": 3,
                      "n": 100,
                      "right": 76
                    },
                    "F vs C A": {
                      "fixed": 2,
                      "left": 36,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "F vs C B": {
                      "fixed": 1,
                      "left": 36,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "F vs C all": {
                      "fixed": 3,
                      "left": 72,
                      "lost": 5,
                      "n": 100,
                      "right": 74
                    },
                    "F vs N A": {
                      "fixed": 3,
                      "left": 36,
                      "lost": 8,
                      "n": 50,
                      "right": 41
                    },
                    "F vs N B": {
                      "fixed": 3,
                      "left": 36,
                      "lost": 8,
                      "n": 50,
                      "right": 41
                    },
                    "F vs N all": {
                      "fixed": 6,
                      "left": 72,
                      "lost": 16,
                      "n": 100,
                      "right": 82
                    },
                    "F vs SF A": {
                      "fixed": 0,
                      "left": 36,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "F vs SF B": {
                      "fixed": 0,
                      "left": 36,
                      "lost": 0,
                      "n": 50,
                      "right": 36
                    },
                    "F vs SF all": {
                      "fixed": 0,
                      "left": 72,
                      "lost": 2,
                      "n": 100,
                      "right": 74
                    },
                    "F vs SN A": {
                      "fixed": 4,
                      "left": 36,
                      "lost": 10,
                      "n": 50,
                      "right": 42
                    },
                    "F vs SN B": {
                      "fixed": 3,
                      "left": 36,
                      "lost": 7,
                      "n": 50,
                      "right": 40
                    },
                    "F vs SN all": {
                      "fixed": 7,
                      "left": 72,
                      "lost": 17,
                      "n": 100,
                      "right": 82
                    },
                    "F vs ST A": {
                      "fixed": 1,
                      "left": 36,
                      "lost": 8,
                      "n": 50,
                      "right": 43
                    },
                    "F vs ST B": {
                      "fixed": 3,
                      "left": 36,
                      "lost": 8,
                      "n": 50,
                      "right": 41
                    },
                    "F vs ST all": {
                      "fixed": 4,
                      "left": 72,
                      "lost": 16,
                      "n": 100,
                      "right": 84
                    },
                    "F vs U A": {
                      "fixed": 2,
                      "left": 36,
                      "lost": 4,
                      "n": 50,
                      "right": 38
                    },
                    "F vs U B": {
                      "fixed": 0,
                      "left": 36,
                      "lost": 2,
                      "n": 50,
                      "right": 38
                    },
                    "F vs U all": {
                      "fixed": 2,
                      "left": 72,
                      "lost": 6,
                      "n": 100,
                      "right": 76
                    },
                    "G vs C A": {
                      "fixed": 9,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "G vs C B": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 4,
                      "n": 50,
                      "right": 38
                    },
                    "G vs C all": {
                      "fixed": 17,
                      "left": 85,
                      "lost": 6,
                      "n": 100,
                      "right": 74
                    },
                    "G vs F A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 36
                    },
                    "G vs F B": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "G vs F all": {
                      "fixed": 16,
                      "left": 85,
                      "lost": 3,
                      "n": 100,
                      "right": 72
                    },
                    "G vs N A": {
                      "fixed": 4,
                      "left": 43,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "G vs N B": {
                      "fixed": 3,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "G vs N all": {
                      "fixed": 7,
                      "left": 85,
                      "lost": 4,
                      "n": 100,
                      "right": 82
                    },
                    "G vs SF A": {
                      "fixed": 6,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 38
                    },
                    "G vs SF B": {
                      "fixed": 8,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "G vs SF all": {
                      "fixed": 14,
                      "left": 85,
                      "lost": 3,
                      "n": 100,
                      "right": 74
                    },
                    "G vs SN A": {
                      "fixed": 4,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "G vs SN B": {
                      "fixed": 4,
                      "left": 42,
                      "lost": 2,
                      "n": 50,
                      "right": 40
                    },
                    "G vs SN all": {
                      "fixed": 8,
                      "left": 85,
                      "lost": 5,
                      "n": 100,
                      "right": 82
                    },
                    "G vs ST A": {
                      "fixed": 1,
                      "left": 43,
                      "lost": 1,
                      "n": 50,
                      "right": 43
                    },
                    "G vs ST B": {
                      "fixed": 1,
                      "left": 42,
                      "lost": 0,
                      "n": 50,
                      "right": 41
                    },
                    "G vs ST all": {
                      "fixed": 2,
                      "left": 85,
                      "lost": 1,
                      "n": 100,
                      "right": 84
                    },
                    "G vs U A": {
                      "fixed": 8,
                      "left": 43,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "G vs U B": {
                      "fixed": 7,
                      "left": 42,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "G vs U all": {
                      "fixed": 15,
                      "left": 85,
                      "lost": 6,
                      "n": 100,
                      "right": 76
                    },
                    "N vs C A": {
                      "fixed": 7,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 36
                    },
                    "N vs C B": {
                      "fixed": 7,
                      "left": 41,
                      "lost": 4,
                      "n": 50,
                      "right": 38
                    },
                    "N vs C all": {
                      "fixed": 14,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 74
                    },
                    "N vs SF A": {
                      "fixed": 6,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "N vs SF B": {
                      "fixed": 8,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 36
                    },
                    "N vs SF all": {
                      "fixed": 14,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 74
                    },
                    "N vs SN A": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 42
                    },
                    "N vs SN B": {
                      "fixed": 1,
                      "left": 41,
                      "lost": 0,
                      "n": 50,
                      "right": 40
                    },
                    "N vs SN all": {
                      "fixed": 3,
                      "left": 82,
                      "lost": 3,
                      "n": 100,
                      "right": 82
                    },
                    "N vs ST A": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 4,
                      "n": 50,
                      "right": 43
                    },
                    "N vs ST B": {
                      "fixed": 2,
                      "left": 41,
                      "lost": 2,
                      "n": 50,
                      "right": 41
                    },
                    "N vs ST all": {
                      "fixed": 4,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 84
                    },
                    "N vs U A": {
                      "fixed": 6,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "N vs U B": {
                      "fixed": 6,
                      "left": 41,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "N vs U all": {
                      "fixed": 12,
                      "left": 82,
                      "lost": 6,
                      "n": 100,
                      "right": 76
                    },
                    "SF vs C A": {
                      "fixed": 3,
                      "left": 38,
                      "lost": 1,
                      "n": 50,
                      "right": 36
                    },
                    "SF vs C B": {
                      "fixed": 1,
                      "left": 36,
                      "lost": 3,
                      "n": 50,
                      "right": 38
                    },
                    "SF vs C all": {
                      "fixed": 4,
                      "left": 74,
                      "lost": 4,
                      "n": 100,
                      "right": 74
                    },
                    "SF vs SN A": {
                      "fixed": 4,
                      "left": 38,
                      "lost": 8,
                      "n": 50,
                      "right": 42
                    },
                    "SF vs SN B": {
                      "fixed": 3,
     
```
