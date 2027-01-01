# State 阅读分段 66

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`b33e7c73ae8f99cedf1826b019198b5cbb302b9510022e3b30aa4e40fac38f82`。UTF-8 字节范围：[32500000, 33000000) / 34406103。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
bf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "9e540644c2fdb6fdd7231c0fc659d8f737f1121a0ec9897ca0190161e3fb90d4",
            "artifact_manifest_sha256": "d74a840d0b853dfd9c5525e9819ea40fe988bb8ad46f089b9e27657ff9242c8d",
            "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
            "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
            "transfer_bytes": 54313017,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-axisgain-v1-repair1",
          "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-axisgain-v1-repair1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-axisgain-v1-repair1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-axisgain-v1-repair1",
      "round_id": "mvcnet-md5-axisgain-v1-repair1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-26T16:55:23.609359+00:00",
        "round_id": "mvcnet-md5-axisgain-v1-repair1",
        "run_prefix": "2026-12-27_mvcnet_axisgain_lab10_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T04:45:35.971632+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T04:46:22.541801+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T04:47:26.625858+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
                "execution_seconds": 60.33946490287781,
                "queue_seconds": 0.9640862941741943,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 61.303551197052
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T05:16:25.908650+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
                "execution_seconds": 1797.8460838794708,
                "queue_seconds": 2.778092622756958,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1800.6241765022278
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T05:29:28.197519+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
                "execution_seconds": 2324.985331058502,
                "queue_seconds": 2.778092622756958,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2327.763423681259
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T05:37:54.325853+00:00",
            "result": {
              "analysis_receipt_sha256": "9e540644c2fdb6fdd7231c0fc659d8f737f1121a0ec9897ca0190161e3fb90d4",
              "artifact_manifest_sha256": "d74a840d0b853dfd9c5525e9819ea40fe988bb8ad46f089b9e27657ff9242c8d",
              "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
              "transfer_bytes": 54313017,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  0.26041666666666674,
                  -9.114583333333332,
                  -0.6944444444444444,
                  -1.3020833333333333,
                  -6.597222222222222,
                  -6.25,
                  -6.857638888888889,
                  -8.59375,
                  -1.996527777777778
                ],
                "by_seed_pp": [
                  -3.7808641975308643,
                  -5.362654320987654
                ],
                "fixed_trial_seed": 928,
                "harmed": 5,
                "left": "Clock",
                "lost_trial_seed": 1402,
                "mean_pp": -4.5717592592592595,
                "person_seed_pp": [
                  [
                    -1.2152777777777777,
                    1.7361111111111112
                  ],
                  [
                    -7.986111111111111,
                    -10.243055555555555
                  ],
                  [
                    -2.7777777777777777,
                    1.3888888888888888
                  ],
                  [
                    -3.125,
                    0.5208333333333334
                  ],
                  [
                    -6.597222222222222,
                    -6.597222222222222
                  ],
                  [
                    -2.4305555555555554,
                    -10.069444444444445
                  ],
                  [
                    -6.25,
                    -7.465277777777778
                  ],
                  [
                    -6.597222222222222,
                    -10.590277777777779
                  ],
                  [
                    2.951388888888889,
                    -6.944444444444445
                  ]
                ],
                "right": "Half",
                "risk_pass": false,
                "severe": 0,
                "wins": 1
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.8645833333333335,
                      -1.0416666666666667,
                      1.1284722222222223,
                      1.6493055555555556,
                      -2.951388888888889,
                      0.08680555555555558,
                      0.1736111111111111,
                      -1.3888888888888888,
                      0.6944444444444444
                    ],
                    "by_seed_pp": [
                      0.19290123456790123,
                      0.07716049382716052
                    ],
                    "fixed_trial_seed": 993,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 979,
                    "mean_pp": 0.13503086419753094,
                    "person_seed_pp": [
                      [
                        -0.5208333333333334,
                        6.25
                      ],
                      [
                        -0.1736111111111111,
                        -1.9097222222222223
                      ],
                      [
                        0.6944444444444444,
                        1.5625
                      ],
                      [
                        0.0,
                        3.298611111111111
                      ],
                      [
                        -0.5208333333333334,
                        -5.381944444444445
                      ],
                      [
                        -0.6944444444444444,
                        0.8680555555555556
                      ],
                      [
                        -0.3472222222222222,
                        0.6944444444444444
                      ],
                      [
                        -0.1736111111111111,
                        -2.6041666666666665
                      ],
                      [
                        3.4722222222222223,
                        -2.0833333333333335
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.604166666666667,
                      -8.072916666666668,
                      -1.8229166666666667,
                      -2.951388888888889,
                      -3.6458333333333335,
                      -6.336805555555555,
                      -7.03125,
                      -7.204861111111111,
                      -2.690972222222222
                    ],
                    "by_seed_pp": [
                      -3.973765432098766,
                      -5.439814814814816
                    ],
                    "fixed_trial_seed": 950,
                    "harmed": 4,
                    "left": "Uniform",
                    "lost_trial_seed": 1438,
                    "mean_pp": -4.70679012345679,
                    "person_seed_pp": [
                      [
                        -0.6944444444444444,
                        -4.513888888888889
                      ],
                      [
                        -7.8125,
                        -8.333333333333334
                      ],
                      [
                        -3.4722222222222223,
                        -0.1736111111111111
                      ],
                      [
                        -3.125,
                        -2.7777777777777777
                      ],
                      [
                        -6.076388888888889,
                        -1.2152777777777777
                      ],
                      [
                        -1.7361111111111112,
                        -10.9375
                      ],
                      [
                        -5.902777777777778,
                        -8.159722222222221
                      ],
                      [
                        -6.423611111111111,
                        -7.986111111111111
                      ],
                      [
                        -0.5208333333333334,
                        -4.861111111111111
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 0
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Clock": {
                    "selected": {
                      "gradient_l2": 30.48818514082167,
                      "train_acc": 0.7649758454106279,
                      "train_loss": 2.4321576610378832,
                      "val_acc": 0.7568247126436782,
                      "val_ce_original": 0.6520010249482261
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {
                      "fit-Clock-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          99
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.213300662570532,
                        "train_acc": 0.6061730072463768,
                        "train_loss": 3.799380616803736,
                        "val_acc": 0.62919061302682,
                        "val_ce_original": 0.9142901498962333
                      },
                      "11-20": {
                        "gradient_l2": 31.534426922268338,
                        "train_acc": 0.6840021135265701,
                        "train_loss": 3.163710622243954,
                        "val_acc": 0.6886613984674329,
                        "val_ce_original": 0.7854483288747294
                      },
                      "21-30": {
                        "gradient_l2": 31.756128321753604,
                        "train_acc": 0.7089855072463768,
                        "train_loss": 2.9542027508276174,
                        "val_acc": 0.6964559386973179,
                        "val_ce_original": 0.7683589315855944
                      },
                      "81-90": {
                        "gradient_l2": 28.124074480268693,
                        "train_acc": 0.7621376811594203,
                        "train_loss": 2.445266697267463,
                        "val_acc": 0.7292564655172414,
                        "val_ce_original": 0.7017221338991766
                      },
                      "91-100": {
                        "gradient_l2": 31.080538039737277,
                        "train_acc": 0.7657457729468599,
                        "train_loss": 2.409229314852492,
                        "val_acc": 0.7286937260536398,
                        "val_ce_original": 0.7134370472585715
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 29.219921112060547,
                      "train_acc": 0.7451690821256037,
                      "train_loss": 2.5925966626839623,
                      "val_acc": 0.7443127394636015,
                      "val_ce_original": 0.6889571631396258
                    },
                    "selected_epoch_median": 88.5,
                    "spikes": {
                      "fit-Uniform-BNCI2014001-seed0-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          29
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 30.74250283771091,
                        "train_acc": 0.5861518719806763,
                        "train_loss": 3.9722904968535766,
                        "val_acc": 0.6112966954022989,
                        "val_ce_original": 0.9623626117463466
                      },
                      "11-20": {
                        "gradient_l2": 32.69954356087579,
                        "train_acc": 0.6704996980676329,
                        "train_loss": 3.301188907381219,
                        "val_acc": 0.6756764846743294,
                        "val_ce_original": 0.8206744915909236
                      },
                      "21-30": {
                        "gradient_l2": 33.69727324379815,
                        "train_acc": 0.6942330917874396,
                        "train_loss": 3.078782945448868,
                        "val_acc": 0.6819264846743294,
                        "val_ce_original": 0.8121372854820004
                      },
                      "81-90": {
                        "gradient_l2": 28.730626085069446,
                        "train_acc": 0.750486111111111,
                        "train_loss": 2.561979146535826,
                        "val_acc": 0.7141822318007663,
                        "val_ce_original": 0.7385804494222005
                      },
                      "91-100": {
                        "gradient_l2": 31.63451902601454,
                        "train_acc": 0.7527732487922705,
                        "train_loss": 2.5280624701373875,
                        "val_acc": 0.7211027298850574,
                        "val_ce_original": 0.7201572077583384
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 22.15467747382641,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Clock": {
                  "accuracy_pp": 57.773919753086425,
                  "kappa": 0.4369855967078189,
                  "macro_f1": 0.5585870821410883,
                  "nll": 1.2353973655448116,
                  "parameters": 9220,
                  "recall": [
                    0.599922839506173,
                    0.5675154320987654,
                    0.5389660493827161,
                    0.6045524691358025
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 57.63888888888888,
                  "kappa": 0.43518518518518523,
                  "macro_f1": 0.5562769072547284,
                  "nll": 1.2010990413661995,
                  "parameters": 9220,
                  "recall": [
                    0.5601851851851852,
                    0.5979938271604939,
                    0.5358796296296295,
                    0.6114969135802469
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.5,
                  3.75,
                  8.125,
                  -1.875,
                  1.25,
                  2.1875,
                  -1.875,
                  -4.0625,
                  1.5625,
                  -2.1875,
                  2.5,
                  5.9375,
                  -0.3125,
                  0.0
                ],
                "by_seed_pp": [
                  0.35714285714285715,
                  1.4285714285714286
                ],
                "fixed_trial_seed": 357,
                "harmed": 0,
                "left": "Clock",
                "lost_trial_seed": 317,
                "mean_pp": 0.8928571428571429,
                "person_seed_pp": [
                  [
                    -1.25,
                    -3.75
                  ],
                  [
                    3.75,
                    3.75
                  ],
                  [
                    11.25,
                    5.0
                  ],
                  [
                    -2.5,
                    -1.25
                  ],
                  [
                    0.0,
                    2.5
                  ],
                  [
                    3.125,
                    1.25
                  ],
                  [
                    -2.5,
                    -1.25
                  ],
                  [
                    -7.5,
                    -0.625
                  ],
                  [
                    3.75,
                    -0.625
                  ],
                  [
                    -3.75,
                    -0.625
                  ],
                  [
                    -3.75,
                    8.75
                  ],
                  [
                    3.75,
                    8.125
                  ],
                  [
                    -1.25,
                    0.625
                  ],
                  [
                    1.875,
                    -1.875
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 7
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.8125,
                      5.0,
                      2.1875,
                      -3.75,
                      6.5625,
                      -1.5625,
                      -4.0625,
                      -3.75,
                      -0.3125,
                      -3.4375,
                      0.625,
                      2.8125,
                      -1.5625,
                      2.1875
                    ],
                    "by_seed_pp": [
                      -1.3839285714285714,
                      1.1160714285714286
                    ],
                    "fixed_trial_seed": 270,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 276,
                    "mean_pp": -0.13392857142857142,
                    "person_seed_pp": [
                      [
                        -5.0,
                        -0.625
                      ],
                      [
                        6.875,
                        3.125
                      ],
                      [
                        -0.625,
                        5.0
                      ],
                      [
                        -6.25,
                        -1.25
                      ],
                      [
                        4.375,
                        8.75
                      ],
                      [
                        -4.375,
                        1.25
                      ],
                      [
                        -4.375,
                        -3.75
                      ],
                      [
                        -8.125,
                        0.625
                      ],
                      [
                        -1.875,
                        1.25
                      ],
                      [
                        -3.125,
                        -3.75
                      ],
                      [
                        -5.0,
                        6.25
                      ],
                      [
                        5.0,
                        0.625
                      ],
                      [
                        -3.75,
                        0.625
                      ],
                      [
                        6.875,
                        -2.5
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.3125,
                      -1.25,
                      5.9375,
                      1.875,
                      -5.3125,
                      3.75,
                      2.1875,
                      -0.3125,
                      1.875,
                      1.25,
                      1.875,
                      3.125,
                      1.25,
                      -2.1875
                    ],
                    "by_seed_pp": [
                      1.7410714285714286,
                      0.3125
                    ],
                    "fixed_trial_seed": 337,
                    "harmed": 1,
                    "left": "Uniform",
                    "lost_trial_seed": 291,
                    "mean_pp": 1.0267857142857142,
                    "person_seed_pp": [
                      [
                        3.75,
                        -3.125
                      ],
                      [
                        -3.125,
                        0.625
                      ],
                      [
                        11.875,
                        0.0
                      ],
                      [
                        3.75,
                        0.0
                      ],
                      [
                        -4.375,
                        -6.25
                      ],
                      [
                        7.5,
                        0.0
                      ],
                      [
                        1.875,
                        2.5
                      ],
                      [
                        0.625,
                        -1.25
                      ],
                      [
                        5.625,
                        -1.875
                      ],
                      [
                        -0.625,
                        3.125
                      ],
                      [
                        1.25,
                        2.5
                      ],
                      [
                        -1.25,
                        7.5
                      ],
                      [
                        2.5,
                        0.0
                      ],
                      [
                        -5.0,
                        0.625
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 10
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Clock": {
                    "selected": {
                      "gradient_l2": 18.58754587173462,
                      "train_acc": 0.8717591002747251,
                      "train_loss": 1.1735772269849594,
                      "val_acc": 0.8118131868131868,
                      "val_ce_original": 0.4971325744931795
                    },
                    "selected_epoch_median": 77.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.67293519633157,
                        "train_acc": 0.7630623282967033,
                        "train_loss": 1.933795391023159,
                        "val_acc": 0.6774381868131868,
                        "val_ce_original": 1.3529299470310918
                      },
                      "11-20": {
                        "gradient_l2": 24.151419155938292,
                        "train_acc": 0.8274016998626373,
                        "train_loss": 1.530083781112354,
                        "val_acc": 0.7483688186813187,
                        "val_ce_original": 0.5632381408342294
                      },
                      "21-30": {
                        "gradient_l2": 21.825148286138255,
                        "train_acc": 0.8400476476648352,
                        "train_loss": 1.420536748835674,
                        "val_acc": 0.759632554945055,
                        "val_ce_original": 0.5428252048714429
                      },
                      "81-90": {
                        "gradient_l2": 19.17160551207406,
                        "train_acc": 0.8802090487637365,
                        "train_loss": 1.1197873923640984,
                        "val_acc": 0.7761761675824176,
                        "val_ce_original": 0.5595693563814371
                      },
                      "91-100": {
                        "gradient_l2": 17.85984299182892,
                        "train_acc": 0.8847827953296703,
                        "train_loss": 1.074786838099033,
                        "val_acc": 0.7789234203296703,
                        "val_ce_original": 0.5551595903210798
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 18.733308826174056,
                      "train_acc": 0.8718234890109889,
                      "train_loss": 1.1814941270174562,
                      "val_acc": 0.8113839285714287,
                      "val_ce_original": 0.49691646899647857
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.394710326194765,
                        "train_acc": 0.7655520260989013,
                        "train_loss": 1.9167694725833098,
                        "val_acc": 0.6778159340659341,
                        "val_ce_original": 1.3716423419589288
                      },
                      "11-20": {
                        "gradient_l2": 23.732991286686488,
                        "train_acc": 0.8281614869505493,
                        "train_loss": 1.515087088836091,
                        "val_acc": 0.7493389423076923,
                        "val_ce_original": 0.5570461869771991
                      },
                      "21-30": {
                        "gradient_l2": 22.06263117449624,
                        "train_acc": 0.8425931490384616,
                        "train_loss": 1.403900899918197,
                        "val_acc": 0.7603880494505496,
                        "val_ce_original": 0.5493948986259649
                      },
                      "81-90": {
                        "gradient_l2": 18.426841119357515,
                        "train_acc": 0.8821857829670331,
                        "train_loss": 1.0983690207025834,
                        "val_acc": 0.7735662774725275,
                        "val_ce_original": 0.5762188679101514
                      },
                      "91-100": {
                        "gradient_l2": 17.795947303090777,
                        "train_acc": 0.8872038118131867,
                        "train_loss": 1.0516119538059274,
                        "val_acc": 0.7801425137362638,
                        "val_ce_original": 0.567089335821873
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 18.457101658255226,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Clock": {
                  "accuracy_pp": 72.79017857142857,
                  "kappa": 0.4558035714285714,
                  "macro_f1": 0.7092913081237091,
                  "nll": 0.7365524286596484,
                  "parameters": 6786,
                  "recall": [
                    0.753125,
                    0.7026785714285715
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 72.92410714285714,
                  "kappa": 0.4584821428571429,
                  "macro_f1": 0.7092924361054099,
                  "nll": 0.7005174376624289,
                  "parameters": 6786,
                  "recall": [
                    0.7366071428571427,
                    0.7218749999999999
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  2.986111111111111,
                  -2.8676470588235294,
                  -1.25,
                  4.121621621621622,
                  0.7432432432432432,
                  1.5972222222222223,
                  -0.06944444444444453,
                  -1.1842105263157894,
                  0.6944444444444444
                ],
                "by_seed_pp": [
                  0.16795045819813623,
                  0.892347455814948
                ],
                "fixed_trial_seed": 881,
                "harmed": 0,
                "left": "Clock",
                "lost_trial_seed": 809,
                "mean_pp": 0.5301489570065422,
                "person_seed_pp": [
                  [
                    3.4722222222222223,
                    2.5
                  ],
                  [
                    -3.3823529411764706,
                    -2.3529411764705883
                  ],
                  [
                    -2.5,
                    0.0
                  ],
                  [
                    3.918918918918919,
                    4.324324324324325
                  ],
                  [
                    1.2162162162162162,
                    0.2702702702702703
                  ],
                  [
                    0.0,
                    3.1944444444444446
                  ],
                  [
                    -1.6666666666666667,
                    1.5277777777777777
                  ],
                  [
                    -0.6578947368421053,
                    -1.7105263157894737
                  ],
                  [
                    1.1111111111111112,
                    0.2777777777777778
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      4.236111111111111,
                      0.9558823529411765,
                      1.9444444444444444,
                      0.9459459459459459,
                      -0.5405405405405406,
                      2.013888888888889,
                      1.0416666666666665,
                      4.407894736842105,
                      1.6666666666666667
                    ],
                    "by_seed_pp": [
                      1.8853515538242058,
                      1.8195285068350084
                    ],
                    "fixed_trial_seed": 950,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 707,
                    "mean_pp": 1.8524400303296074,
                    "person_seed_pp": [
                      [
                        4.305555555555555,
                        4.166666666666667
                      ],
                      [
                        0.4411764705882353,
                        1.4705882352941178
                      ],
                      [
                        2.361111111111111,
                        1.5277777777777777
                      ],
                      [
                        0.5405405405405406,
                        1.3513513513513513
                      ],
                      [
                        0.5405405405405406,
                        -1.6216216216216217
                      ],
                      [
                        0.9722222222222222,
                        3.0555555555555554
                      ],
                      [
                        -0.8333333333333334,
                        2.9166666666666665
                      ],
                      [
                        6.973684210526316,
                        1.8421052631578947
                      ],
                      [
                        1.6666666666666667,
                        1.6666666666666667
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.25,
                      -3.823529411764706,
                      -3.194444444444444,
                      3.1756756756756754,
                      1.2837837837837838,
                      -0.41666666666666663,
                      -1.1111111111111112,
                      -5.592105263157895,
                      -0.9722222222222222
                    ],
                    "by_seed_pp": [
                      -1.7174010956260697,
                      -0.9271810510200604
                    ],
                    "fixed_trial_seed": 997,
                    "harmed": 1,
                    "left": "Uniform",
                    "lost_trial_seed": 1168,
                    "mean_pp": -1.3222910733230653,
                    "person_seed_pp": [
                      [
                        -0.8333333333333334,
                        -1.6666666666666667
                      ],
                      [
                        -3.823529411764706,
                        -3.823529411764706
                      ],
                      [
                        -4.861111111111111,
                        -1.5277777777777777
                      ],
                      [
                        3.3783783783783785,
                        2.972972972972973
                      ],
                      [
                        0.6756756756756757,
                        1.8918918918918919
                      ],
                      [
                        -0.9722222222222222,
                        0.1388888888888889
                      ],
                      [
                        -0.8333333333333334,
                        -1.3888888888888888
                      ],
                      [
                        -7.631578947368421,
                        -3.5526315789473686
                      ],
                      [
                        -0.5555555555555556,
                        -1.3888888888888888
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Clock": {
                    "selected": {
                      "gradient_l2": 12.815612898932564,
                      "train_acc": 0.7583324141239357,
                      "train_loss": 1.9816858476362071,
                      "val_acc": 0.7694968391751742,
                      "val_ce_original": 0.5019666524948897
                    },
                    "selected_epoch_median": 63.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.554961665471396,
                        "train_acc": 0.7255040954186214,
                        "train_loss": 2.1561122902351326,
                        "val_acc": 0.738683203804956,
                        "val_ce_original": 0.5269457832937351
                      },
                      "11-20": {
                        "gradient_l2": 15.123864075872635,
                        "train_acc": 0.7481769039347406,
                        "train_loss": 2.0371260798411654,
                        "val_acc": 0.7511935997120065,
                        "val_ce_original": 0.5096790057249352
                      },
                      "21-30": {
                        "gradient_l2": 14.227485148111978,
                        "train_acc": 0.7524745088102239,
                        "train_loss": 2.011288625893129,
                        "val_acc": 0.7530810230836666,
                        "val_ce_original": 0.5082297309671538
                      },
                      "81-90": {
                        "gradient_l2": 12.004647750324672,
                        "train_acc": 0.7627354445114376,
                        "train_loss": 1.954250302284568,
                        "val_acc": 0.7506419396523095,
                        "val_ce_original": 0.5137778254614355
                      },
                      "91-100": {
                        "gradient_l2": 12.050232768058775,
                        "train_acc": 0.763683996570644,
                        "train_loss": 1.949293230316995,
                        "val_acc": 0.7505488386316748,
                        "val_ce_original": 0.5129005549193552
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 14.232035530938042,
                      "train_acc": 0.748312814805414,
                      "train_loss": 2.04378479496136,
                      "val_acc": 0.7546853980265857,
                      "val_ce_original": 0.5252568488232573
                    },
                    "selected_epoch_median": 69.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.825564363267688,
                        "train_acc": 0.7105474601155313,
                        "train_loss": 2.2358996769695914,
                        "val_acc": 0.7219061199659536,
                        "val_ce_original": 0.556193891312392
                      },
                      "11-20": {
                        "gradient_l2": 16.100396887461347,
                        "train_acc": 0.7347685088176971,
                        "train_loss": 2.113040974824416,
                        "val_acc": 0.7361871205075184,
                        "val_ce_original": 0.5370110787765945
                      },
                      "21-30": {
                        "gradient_l2": 15.143883819050258,
                        "train_acc": 0.7406900046924545,
                        "train_loss": 2.083621061396855,
                        "val_acc": 0.738298375083273,
                        "val_ce_original": 0.5353566066989502
                      },
                      "81-90": {
                        "gradient_l2": 12.566048304239908,
                        "train_acc": 0.7518617642501558,
                        "train_loss": 2.024750282421252,
                        "val_acc": 0.731195388834517,
                        "val_ce_original": 0.545081689548597
                      },
                      "91-100": {
                        "gradient_l2": 12.411605260107253,
                        "train_acc": 0.751892576454452,
                        "train_loss": 2.0207181350656733,
                        "val_acc": 0.7306638905738854,
                        "val_ce_original": 0.5466433459172743
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 25.416997617156472,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Clock": {
                  "accuracy_pp": 72.62194470011808,
                  "kappa": 0.45243889400236154,
                  "macro_f1": 0.7240777484758484,
                  "nll": 0.5426606177126895,
                  "parameters": 5634,
                  "recall": [
                    0.7045959401093559,
                    0.7478429538930055
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 70.76950466978846,
                  "kappa": 0.4153900933957694,
                  "macro_f1": 0.7049330593571846,
                  "nll": 0.5728149168184434,
                  "parameters": 5634,
                  "recall": [
                    0.6961294498833198,
                    0.7192606435124494
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -1.680672268907563,
                  2.0,
                  0.0,
                  3.8888888888888893
                ],
                "by_seed_pp": [
                  -1.272642390289449,
                  3.376750700280112
                ],
                "fixed_trial_seed": 68,
                "harmed": 0,
                "left": "Clock",
                "lost_trial_seed": 61,
                "mean_pp": 1.0520541549953315,
                "person_seed_pp": [
                  [
                    -4.201680672268908,
                    0.8403361344537815
                  ],
                  [
                    -1.0,
                    5.0
                  ],
                  [
                    -1.0,
                    1.0
                  ],
                  [
                    1.1111111111111112,
                    6.666666666666667
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.5210084033613445,
                      -1.5,
                      -0.5,
                      1.1111111111111112
                    ],
                    "by_seed_pp": [
                      -1.1701680672268908,
                      -0.5347805788982261
                    ],
                    "fixed_trial_seed": 42,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 50,
                    "mean_pp": -0.8524743230625583,
                    "person_seed_pp": [
                      [
                        -1.680672268907563,
                        -3.361344537815126
                      ],
                      [
                        -1.0,
                        -2.0
                      ],
                      [
                        -2.0,
                        1.0
                      ],
                      [
                        0.0,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 1
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.8403361344537816,
                      3.5,
                      0.5,
                      2.7777777777777777
                    ],
                    "by_seed_pp": [
                      -0.10247432306255833,
                      3.911531279178338
                    ],
                    "fixed_trial_seed": 51,
                    "harmed": 0,
                    "left": "Uniform",
                    "lost_trial_seed": 36,
                    "mean_pp": 1.90452847805789,
                    "person_seed_pp": [
                      [
                        -2.5210084033613445,
                        4.201680672268908
                      ],
                      [
                        0.0,
                        7.0
                      ],
                      [
                        1.0,
                        0.0
                      ],
                      [
                        1.1111111111111112,
                        4.444444444444445
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Clock": {
                    "selected": {
                      "gradient_l2": 7.794969737529755,
                      "train_acc": 0.997974741865195,
                      "train_loss": 0.11158814531518146,
                      "val_acc": 0.9243017415183536,
                      "val_ce_original": 0.24640005361288786
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {
                      "fit-Clock-Zhou2016-seed1-outer0": {
                        "train_loss": [
                          98
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.770047235488892,
                        "train_acc": 0.8351587636834714,
                        "train_loss": 1.5209164742380379,
                        "val_acc": 0.5189453125000001,
                        "val_ce_original": 4.75865156687796
                      },
                      "11-20": {
                        "gradient_l2": 13.807873344421386,
                        "train_acc": 0.9761917853662476,
                        "train_loss": 0.46959955701604483,
                        "val_acc": 0.6856161794354838,
                        "val_ce_original": 1.2458391658961774
                      },
                      "21-30": {
                        "gradient_l2": 10.471344435214995,
                        "train_acc": 0.9915667455031713,
                        "train_loss": 0.23781636394560335,
                        "val_acc": 0.8581668433676308,
                        "val_ce_original": 0.31776057099923494
                      },
                      "81-90": {
                        "gradient_l2": 5.998003026843071,
                        "train_acc": 0.9981709169602505,
                        "train_loss": 0.05561913756537251,
                        "val_acc": 0.8763884785177976,
                        "val_ce_original": 0.292286962363869
                      },
                      "91-100": {
                        "gradient_l2": 6.860322196781635,
                        "train_acc": 0.9978871346283872,
                        "train_loss": 0.05860372000315693,
                        "val_acc": 0.8724770143909899,
                        "val_ce_original": 0.3151710512116551
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 4.9446426928043365,
                      "train_acc": 0.9957878158592768,
                      "train_loss": 0.05935261712875217,
                      "val_acc": 0.9345974694104561,
                      "val_ce_original": 0.25313510466367006
                    },
                    "selected_epoch_median": 84.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 21.3417587518692,
                        "train_acc": 0.8555705715030673,
                        "train_loss": 1.3796276612207294,
                        "val_acc": 0.5080078125,
                        "val_ce_original": 5.020291768759489
                      },
                      "11-20": {
                        "gradient_l2": 11.039034485816956,
                        "train_acc": 0.9837749238324396,
                        "train_loss": 0.3745473406277597,
                        "val_acc": 0.6549054070494994,
                        "val_ce_original": 1.5192673435434698
                      },
                      "21-30": {
                        "gradient_l2": 8.638311526179313,
                        "train_acc": 0.9930124193157649,
                        "train_loss": 0.19107457282952964,
                        "val_acc": 0.8571904981229144,
                        "val_ce_original": 0.3253210041671991
                      },
                      "81-90": {
                        "gradient_l2": 4.717679685354232,
                        "train_acc": 0.9989892486032524,
                        "train_loss": 0.044705699358019046,
                        "val_acc": 0.8780278868882091,
                        "val_ce_original": 0.28202296011149885
                      },
                      "91-100": {
                        "gradient_l2": 5.5340340524911875,
                        "train_acc": 0.9983541972910901,
                        "train_loss": 0.04906569060112815,
                        "val_acc": 0.8752454984705228,
                        "val_ce_original": 0.3063832184299827
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 24.800193751513685,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Clock": {
                  "accuracy_pp": 81.66456582633053,
                  "kappa": 0.6334450637658802,
                  "macro_f1": 0.8152231960717476,
                  "nll": 0.4922911287687216,
                  "parameters": 6210,
                  "recall": [
                    0.7683333333333332,
                    0.8653389830508473
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 82.5170401493931,
                  "kappa": 0.6502842457312785,
                  "macro_f1": 0.8235861601464209,
                  "nll": 0.5422797373225386,
                  "parameters": 6690,
                  "recall": [
                    0.7831944444444444,
                    0.8670338983050847
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.5241747511000607,
          "fit_count": 216,
          "fit_seal_sha256": "da9f33cf189b5a1befb27020464c0b73615d2ea32ee4a4e04e7e848795a37ad6",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "0e727c46cb5808e85bc168fcc0d82b14d39c81f09f1c64b153fa6e40d61b93ce",
            "artifact_manifest_sha256": "ab4a1369b65ed33492d5e80a78538e9ddae451c4f77396b301a4b60f6d509813",
            "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
            "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
            "transfer_bytes": 54350238,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-clock-v1-pack1",
          "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Clock",
              "outer": 7,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 86,
              "task_id": "fit-Clock-BNCI2014001-seed0-outer7"
            },
            {
              "arm": "Uniform",
              "outer": 0,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 40,
              "seed": 0,
              "source_only_shadow_epoch": 43,
              "task_id": "fit-Uniform-BNCI2014002-seed0-outer0"
            },
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Uniform",
              "outer": 4,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 79,
              "seed": 0,
              "source_only_shadow_epoch": 88,
              "task_id": "fit-Uniform-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            },
            {
              "arm": "Clock",
              "outer": 2,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 75,
              "seed": 1,
              "source_only_shadow_epoch": 43,
              "task_id": "fit-Clock-BNCI2014004-seed1-outer2"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-clock-v1-pack1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-clock-v1-pack1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-clock-v1-pack1",
      "round_id": "mvcnet-md5-clock-v1-pack1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_clock_lab10_pack1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-27T06:26:55.275951+00:00",
        "round_id": "mvcnet-md5-clock-v1-pack1",
        "run_prefix": "2026-12-27_mvcnet_clock_lab10_pack1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T06:30:43.802026+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T06:31:33.096555+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T06:32:35.773033+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 58.638458251953125,
                "queue_seconds": 0.8593850135803223,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.49784326553345
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:02:53.994175+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 1874.9656624794006,
                "queue_seconds": 2.776806354522705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1877.7424688339233
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:10:41.711509+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 2342.6874811649323,
                "queue_seconds": 2.776806354522705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2345.464287519455
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:14:28.080572+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 2369.067907810211,
                "queue_seconds": 2.776806354522705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2371.844714164734
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T07:23:43.761874+00:00",
            "result": {
              "analysis_receipt_sha256": "0e727c46cb5808e85bc168fcc0d82b14d39c81f09f1c64b153fa6e40d61b93ce",
              "artifact_manifest_sha256": "ab4a1369b65ed33492d5e80a78538e9ddae451c4f77396b301a4b60f6d509813",
              "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
              "transfer_bytes": 54350238,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -3.0381944444444446,
                  -4.513888888888889,
                  -9.809027777777779,
                  0.1736111111111111,
                  0.6076388888888888,
                  1.3020833333333335,
                  -4.774305555555555,
                  -10.15625,
                  -6.076388888888889
                ],
                "by_seed_pp": [
                  -2.7777777777777772,
                  -5.285493827160494
                ],
                "fixed_trial_seed": 813,
                "harmed": 3,
                "left": "Order",
                "lost_trial_seed": 1231,
                "mean_pp": -4.031635802469136,
                "person_seed_pp": [
                  [
                    -3.4722222222222223,
                    -2.6041666666666665
                  ],
                  [
                    -3.4722222222222223,
                    -5.555555555555555
                  ],
                  [
                    -10.243055555555555,
                    -9.375
                  ],
                  [
                    0.8680555555555556,
                    -0.5208333333333334
                  ],
                  [
                    2.7777777777777777,
                    -1.5625
                  ],
                  [
                    8.333333333333334,
                    -5.729166666666667
                  ],
                  [
                    -2.4305555555555554,
                    -7.118055555555555
                  ],
                  [
                    -13.88888888888889,
                    -6.423611111111111
                  ],
                  [
                    -3.4722222222222223,
                    -8.680555555555555
                  ]
                ],
                "right": "Half",
                "risk_pass": false,
                "severe": 1,
                "wins": 3
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.08680555555555558,
                      0.17361111111111116,
                      -6.25,
                      2.8645833333333335,
                      -1.2152777777777777,
                      2.951388888888889,
                      -0.17361111111111116,
                      0.6076388888888888,
                      -1.3888888888888888
                    ],
                    "by_seed_pp": [
                      0.3665123456790124,
                      -0.9259259259259258
                    ],
                    "fixed_trial_seed": 938,
                    "harmed": 1,
                    "left": "Order",
                    "lost_trial_seed": 967,
                    "mean_pp": -0.27970679012345673,
                    "person_seed_pp": [
                      [
                        -1.3888888888888888,
                        1.2152777777777777
                      ],
                      [
                        -0.6944444444444444,
                        1.0416666666666667
                      ],
                      [
                        -7.465277777777778,
                        -5.034722222222222
                      ],
                      [
                        5.729166666666667,
                        0.0
                      ],
                      [
                        1.0416666666666667,
                        -3.4722222222222223
                      ],
                      [
                        6.423611111111111,
                        -0.5208333333333334
                      ],
                      [
                        0.6944444444444444,
                        -1.0416666666666667
                      ],
                      [
                        -1.7361111111111112,
                        2.951388888888889
                      ],
                      [
                        0.6944444444444444,
                        -3.4722222222222223
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.9513888888888893,
                      -4.6875,
                      -3.5590277777777777,
                      -2.690972222222222,
                      1.8229166666666667,
                      -1.6493055555555554,
                      -4.600694444444445,
                      -10.76388888888889,
                      -4.6875
                    ],
                    "by_seed_pp": [
                      -3.1442901234567904,
                      -4.359567901234568
                    ],
                    "fixed_trial_seed": 775,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 1164,
                    "mean_pp": -3.751929012345679,
                    "person_seed_pp": [
                      [
                        -2.0833333333333335,
                        -3.8194444444444446
                      ],
                      [
                        -2.7777777777777777,
                        -6.597222222222222
                      ],
                      [
                        -2.7777777777777777,
                        -4.340277777777778
                      ],
                      [
                        -4.861111111111111,
                        -0.5208333333333334
                      ],
                      [
                        1.7361111111111112,
                        1.9097222222222223
                      ],
                      [
                        1.9097222222222223,
                        -5.208333333333333
                      ],
                      [
                        -3.125,
                        -6.076388888888889
                      ],
                      [
                        -12.152777777777779,
                        -9.375
                      ],
                      [
                        -4.166666666666667,
                        -5.208333333333333
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 1
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Even": {
                    "selected": {
                      "gradient_l2": 36.8780460357666,
                      "train_acc": 0.83743961352657,
                      "train_loss": 1.6840539196099358,
                      "val_acc": 0.7449113984674329,
                      "val_ce_original": 0.7460660637528808
                    },
                    "selected_epoch_median": 39.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 44.762977218627924,
                        "train_acc": 0.6292059178743962,
                        "train_loss": 3.613098162389806,
                        "val_acc": 0.6199952107279694,
                        "val_ce_original": 0.9425164283867237
                      },
                      "11-20": {
                        "gradient_l2": 43.534023422665065,
                        "train_acc": 0.7650075483091787,
                        "train_loss": 2.4296706056115274,
                        "val_acc": 0.7054837164750958,
                        "val_ce_original": 0.7629533902141783
                      },
                      "21-30": {
                        "gradient_l2": 40.43395104938083,
                        "train_acc": 0.8066727053140096,
                        "train_loss": 2.0186931063388958,
                        "val_acc": 0.7187080938697318,
                        "val_ce_original": 0.7495162808122457
                      },
                      "81-90": {
                        "gradient_l2": 28.783771853976777,
                        "train_acc": 0.8873112922705315,
                        "train_loss": 1.1873138556449576,
                        "val_acc": 0.7033644636015325,
                        "val_ce_original": 0.9562089328302277
                      },
                      "91-100": {
                        "gradient_l2": 30.80458868874444,
                        "train_acc": 0.8912892512077294,
                        "train_loss": 1.1375741306992095,
                        "val_acc": 0.7015684865900383,
                        "val_ce_original": 0.9911694272028073
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 36.81099955240885,
                      "train_acc": 0.8526419082125605,
                      "train_loss": 1.5528626382008366,
                      "val_acc": 0.7558668582375478,
                      "val_ce_original": 0.7332017747340378
                    },
                    "selected_epoch_median": 63.5,
                    "spikes": {
                      "fit-Order-BNCI2014001-seed1-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          66
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.041737747192386,
                        "train_acc": 0.6279347826086956,
                        "train_loss": 3.6250280868276326,
                        "val_acc": 0.6269276819923372,
                        "val_ce_original": 0.9316522036437634
                      },
                      "11-20": {
                        "gradient_l2": 43.440897348192,
                        "train_acc": 0.7608922101449275,
                        "train_loss": 2.4711682805156343,
                        "val_acc": 0.712978927203065,
                        "val_ce_original": 0.7433849325996857
                      },
                      "21-30": {
                        "gradient_l2": 41.02892423205905,
                        "train_acc": 0.7993780193236715,
                        "train_loss": 2.0908222081161094,
                        "val_acc": 0.7257483237547893,
                        "val_ce_original": 0.7295420011546877
                      },
                      "81-90": {
                        "gradient_l2": 30.264056195153128,
                        "train_acc": 0.871724033816425,
                        "train_loss": 1.3442242873811172,
                        "val_acc": 0.7171455938697318,
                        "val_ce_original": 0.886788600175469
                      },
                      "91-100": {
                        "gradient_l2": 33.29310860104031,
                        "train_acc": 0.8763239734299516,
                        "train_loss": 1.3010354584603931,
                        "val_acc": 0.7153376436781609,
                        "val_ce_original": 0.9038713818457391
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -32.28638973319824,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Even": {
                  "accuracy_pp": 58.59375,
                  "kappa": 0.4479166666666667,
                  "macro_f1": 0.5735150411322246,
                  "nll": 1.3114973879293885,
                  "parameters": 15668,
                  "recall": [
                    0.5790895061728395,
                    0.6118827160493826,
                    0.5949074074074074,
                    0.5578703703703703
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Order": {
                  "accuracy_pp": 58.314043209876544,
                  "kappa": 0.4441872427983539,
                  "macro_f1": 0.5679499102617668,
                  "nll": 1.4056508193567634,
                  "parameters": 15668,
                  "recall": [
                    0.5810185185185186,
                    0.6045524691358025,
                    0.5844907407407408,
                    0.5625
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.1875,
                  -3.75,
                  5.0,
                  -3.4375,
                  0.0,
                  -1.25,
                  -0.625,
                  3.125,
                  2.1875,
                  2.1875,
                  -0.9375,
                  2.8125,
                  4.6875,
                  -1.875
                ],
                "by_seed_pp": [
                  -0.17857142857142858,
                  1.0267857142857142
                ],
                "fixed_trial_seed": 353,
                "harmed": 0,
                "left": "Order",
                "lost_trial_seed": 334,
                "mean_pp": 0.42410714285714285,
                "person_seed_pp": [
                  [
                    -1.875,
                    -2.5
                  ],
                  [
                    -3.125,
                    -4.375
                  ],
                  [
                    10.625,
                    -0.625
                  ],
                  [
                    -4.375,
                    -2.5
                  ],
                  [
                    -3.75,
                    3.75
                  ],
                  [
                    -1.875,
                    -0.625
                  ],
                  [
                    1.25,
                    -2.5
                  ],
                  [
                    0.0,
                    6.25
                  ],
                  [
                    5.0,
                    -0.625
                  ],
                  [
                    -1.25,
                    5.625
                  ],
                  [
                    -1.875,
                    0.0
                  ],
                  [
                    1.25,
                    4.375
                  ],
                  [
                    2.5,
                    6.875
                  ],
                  [
                    -5.0,
                    1.25
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.8125,
                      0.9375,
                      2.1875,
                      -2.5,
                      0.3125,
                      -1.5625,
                      2.5,
                      7.5,
                      3.75,
                      5.3125,
                      3.75,
                      11.25,
                      4.6875,
                      -3.125
                    ],
                    "by_seed_pp": [
                      2.3660714285714284,
                      2.232142857142857
                    ],
                    "fixed_trial_seed": 387,
                    "harmed": 0,
                    "left": "Order",
                    "lost_trial_seed": 284,
                    "mean_pp": 2.299107142857143,
                    "person_seed_pp": [
                      [
                        -2.5,
                        -3.125
                      ],
                      [
                        1.25,
                        0.625
                      ],
                      [
                        3.75,
                        0.625
                      ],
                      [
                        -3.75,
                        -1.25
                      ],
                      [
                        -2.5,
                        3.125
                      ],
                      [
                        0.0,
                        -3.125
                      ],
                      [
                        2.5,
                        2.5
                      ],
                      [
                        6.875,
                        8.125
                      ],
                      [
                        3.125,
                        4.375
                      ],
                      [
                        3.125,
                        7.5
                      ],
                      [
                        8.75,
                        -1.25
                      ],
                      [
                        11.25,
                        11.25
                      ],
                      [
                        5.625,
                        3.75
                      ],
                      [
                        -4.375,
                        -1.875
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 10
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.625,
                      -4.6875,
                      2.8125,
                      -0.9375,
                      -0.3125,
                      0.3125,
                      -3.125,
                      -4.375,
                      -1.5625,
                      -3.125,
                      -4.6875,
                      -8.4375,
                      0.0,
                      1.25
                    ],
                    "by_seed_pp": [
                      -2.544642857142857,
                      -1.2053571428571428
                    ],
                    "fixed_trial_seed": 286,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 370,
                    "mean_pp": -1.875,
                    "person_seed_pp": [
                      [
                        0.625,
                        0.625
                      ],
                      [
                        -4.375,
                        -5.0
                      ],
                      [
                        6.875,
                        -1.25
                      ],
                      [
                        -0.625,
                        -1.25
                      ],
                      [
                        -1.25,
                        0.625
                      ],
                      [
                        -1.875,
                        2.5
                      ],
                      [
                        -1.25,
                        -5.0
                      ],
                      [
                        -6.875,
                        -1.875
                      ],
                      [
                        1.875,
                        -5.0
                      ],
                      [
                        -4.375,
                        -1.875
                      ],
                      [
                        -10.625,
                        1.25
                      ],
                      [
                        -10.0,
                        -6.875
                      ],
                      [
                        -3.125,
                        3.125
                      ],
                      [
                        -0.625,
                        3.125
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Even": {
                    "selected": {
                      "gradient_l2": 18.27463047845023,
                      "train_acc": 0.8966775412087911,
                      "train_loss": 0.9626238487742759,
                      "val_acc": 0.7920673076923077,
                      "val_ce_original": 0.5889035050510143
                    },
                    "selected_epoch_median": 56.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.526948118209837,
                        "train_acc": 0.7598836710164836,
                        "train_loss": 1.9612493219938905,
                        "val_acc": 0.6761589972527471,
                        "val_ce_original": 1.2740102359758954
                      },
                      "11-20": {
                        "gradient_l2": 24.547681696074353,
                        "train_acc": 0.8321707589285714,
                        "train_loss": 1.4833728210202284,
                        "val_acc": 0.7431747939560439,
                        "val_ce_original": 0.5778798707057627
                      },
                      "21-30": {
                        "gradient_l2": 23.67327574321202,
                        "train_acc": 0.8584327781593408,
                        "train_loss": 1.2812637316247266,
                        "val_acc": 0.7586796016483516,
                        "val_ce_original": 0.5652649246384295
                      },
                      "81-90": {
                        "gradient_l2": 18.212280804770334,
                        "train_acc": 0.9214393028846153,
                        "train_loss": 0.7608983276718921,
                        "val_acc": 0.7607057005494505,
                        "val_ce_original": 0.7010890029484822
                      },
                      "91-100": {
                        "gradient_l2": 17.16460441521236,
                        "train_acc": 0.9282430460164834,
                        "train_loss": 0.7057230629252045,
                        "val_acc": 0.7594608516483518,
                        "val_ce_original": 0.7307842532248826
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 20.75789455005101,
                      "train_acc": 0.8920630151098903,
                      "train_loss": 1.0014773502454652,
                      "val_acc": 0.8009958791208793,
                      "val_ce_original": 0.5515719089200909
                    },
                    "selected_epoch_median": 49.0,
                    "spikes": {
                      "fit-Order-BNCI2014002-seed0-outer12": {
                        "train_loss": [],
                        "val_ce_original": [
                          82
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.505324098042077,
                        "train_acc": 0.7603258070054945,
                        "train_loss": 1.9545508889379086,
                        "val_acc": 0.6799021291208792,
                        "val_ce_original": 1.2814701673251636
                      },
                      "11-20": {
                        "gradient_l2": 24.84085838113512,
                        "train_acc": 0.8336323832417581,
                        "train_loss": 1.4762862794674358,
                        "val_acc": 0.74635989010989,
                        "val_ce_original": 0.5656984693693872
                      },
                      "21-30": {
                        "gradient_l2": 23.19137585163116,
                        "train_acc": 0.8584091689560439,
                        "train_loss": 1.2805174946375604,
                        "val_acc": 0.7613839285714284,
                        "val_ce_original": 0.5577017352061003
                      },
                      "81-90": {
                        "gradient_l2": 19.102601197787695,
                        "train_acc": 0.9164727850274726,
                        "train_loss": 0.8009964580637412,
                        "val_acc": 0.7646377060439561,
                        "val_ce_original": 0.6836552762255376
                      },
                      "91-100": {
                        "gradient_l2": 18.00517510686602,
                        "train_acc": 0.9231434581043955,
                        "train_loss": 0.746009886084677,
                        "val_acc": 0.7682778159340661,
                        "val_ce_original": 0.685765051461604
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -10.862773371785629,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 70.02232142857143,
                  "kappa": 0.40044642857142854,
                  "macro_f1": 0.6814432117306095,
                  "nll": 0.8916402193830998,
                  "parameters": 9226,
                  "recall": [
                    0.7566964285714287,
                    0.64375
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Order": {
                  "accuracy_pp": 72.32142857142857,
                  "kappa": 0.4464285714285715,
                  "macro_f1": 0.7040784904425251,
                  "nll": 0.8099605344676553,
                  "parameters": 9226,
                  "recall": [
                    0.7486607142857143,
                    0.697767857142857
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  3.333333333333333,
                  -3.6029411764705883,
                  -1.8055555555555554,
                  -1.2162162162162162,
                  0.13513513513513514,
                  1.388888888888889,
                  0.7638888888888888,
                  -2.6973684210526314,
                  0.7638888888888888
                ],
                "by_seed_pp": [
                  -0.8913906166228147,
                  0.2387358979206244
                ],
                "fixed_trial_seed": 771,
                "harmed": 0,
                "left": "Order",
                "lost_trial_seed": 813,
                "mean_pp": -0.32632735935109514,
                "person_seed_pp": [
                  [
                    2.7777777777777777,
                    3.888888888888889
                  ],
                  [
                    -3.235294117647059,
                    -3.9705882352941178
                  ],
                  [
                    -4.305555555555555,
                    0.6944444444444444
                  ],
                  [
                    -1.0810810810810811,
                    -1.3513513513513513
                  ],
                  [
                    0.0,
                    0.2702702702702703
                  ],
                  [
                    -0.4166666666666667,
                    3.1944444444444446
                  ],
                  [
                    0.1388888888888889,
                    1.3888888888888888
                  ],
                  [
                    -3.289473684210526,
                    -2.1052631578947367
                  ],
                  [
                    1.3888888888888888,
                    0.1388888888888889
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.9722222222222222,
                      -1.7647058823529411,
                      -1.8055555555555556,
                      -0.27027027027027023,
                      1.689189189189189,
                      0.13888888888888895,
                      0.2777777777777778,
                      -2.039473684210526,
                      1.1111111111111112
                    ],
                    "by_seed_pp": [
                      -0.5570456937845997,
                      0.18130875974013227
                    ],
                    "fixed_trial_seed": 813,
                    "harmed": 0,
                    "left": "Order",
                    "lost_trial_seed": 837,
                    "mean_pp": -0.1878684670222338,
                    "person_seed_pp": [
                      [
                        2.5,
                        -0.5555555555555556
                      ],
                      [
                        -1.6176470588235294,
                        -1.911764705882353
                      ],
                      [
                        -2.7777777777777777,
                        -0.8333333333333334
                      ],
                      [
                        -1.4864864864864864,
                        0.9459459459459459
                      ],
                      [
                        1.8918918918918919,
                        1.4864864864864864
                      ],
                      [
                        -1.9444444444444444,
                        2.2222222222222223
                      ],
                      [
                        0.8333333333333334,
                        -0.2777777777777778
                      ],
                      [
                        -4.078947368421052,
                        0.0
                      ],
                      [
                        1.6666666666666667,
                        0.5555555555555556
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.361111111111111,
                      -1.838235294117647,
                      0.0,
                      -0.9459459459459459,
                      -1.554054054054054,
                      1.25,
                      0.48611111111111116,
                      -0.6578947368421052,
                      -0.3472222222222222
                    ],
                    "by_seed_pp": [
                      -0.3343449228382149,
                      0.05742713818049218
                    ],
                    "fixed_trial_seed": 759,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 777,
                    "mean_pp": -0.13845889232886133,
                    "person_seed_pp": [
                      [
                        0.2777777777777778,
                        4.444444444444445
                      ],
                      [
                        -1.6176470588235294,
                        -2.0588235294117645
                      ],
                      [
                        -1.5277777777777777,
                        1.5277777777777777
                      ],
                      [
                        0.40540540540540543,
                        -2.2972972972972974
                      ],
                      [
                        -1.8918918918918919,
                        -1.2162162162162162
                      ],
                      [
                        1.5277777777777777,
                        0.9722222222222222
                      ],
                      [
                        -0.6944444444444444,
                        1.6666666666666667
                      ],
                      [
                        0.7894736842105263,
                        -2.1052631578947367
                      ],
                      [
                        -0.2777777777777778,
                        -0.4166666666666667
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Even": {
                    "selected": {
                      "gradient_l2": 18.24085235595703,
                      "train_acc": 0.7674087121761821,
                      "train_loss": 1.9433975402481884,
                      "val_acc": 0.7596708099174245,
                      "val_ce_original": 0.5206011271490301
                    },
                    "selected_epoch_median": 61.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.94452279938592,
                        "train_acc": 0.7212855764466779,
                        "train_loss": 2.220064069000563,
                        "val_acc": 0.7208292599830366,
                        "val_ce_original": 0.5575471023641057
                      },
                      "11-20": {
                        "gradient_l2": 23.03712179925707,
                        "train_acc": 0.7473091375211297,
                        "train_loss": 2.074974571472343,
                        "val_acc": 0.7358772293529969,
                        "val_ce_original": 0.5387950633832237
                      },
                      "21-30": {
                        "gradient_l2": 22.234888675477766,
                        "train_acc": 0.7540424666211465,
                        "train_loss": 2.036049086293724,
                        "val_acc": 0.7386874733472155,
                        "val_ce_original": 0.540035454909026
                      },
                      "81-90": {
                        "gradient_l2": 19.324618275960287,
                        "train_acc": 0.7723543821402239,
                        "train_loss": 1.9091489026476371,
                        "val_acc": 0.7387886967876194,
                        "val_ce_original": 0.5465335137348155
                      },
                      "91-100": {
                        "gradient_l2": 17.65144513448079,
                        "train_acc": 0.7734142352764636,
                        "train_loss": 1.9016165509792264,
                        "val_acc": 0.734590988086325,
                        "val_ce_original": 0.5552421209228705
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 17.832672331068252,
                      "train_acc": 0.7682868196651707,
                      "train_loss": 1.9254725980598393,
                      "val_acc": 0.7624960196599853,
                      "val_ce_original": 0.5188679287889083
                    },
                    "selected_epoch_median": 72.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.77606879870097,
                        "train_acc": 0.7216272741408868,
                        "train_loss": 2.2175727572285155,
                        "val_acc": 0.721898148468172,
                        "val_ce_original": 0.5570193427270538
                      },
                      "11-20": {
                        "gradient_l2": 23.065461598502267,
                        "train_acc": 0.748060963057704,
                        "train_loss": 2.073860572382075,
                        "val_acc": 0.7365755601923261,
                        "val_ce_original": 0.537445794315579
                      },
                      "21-30": {
                        "gradient_l2": 22.224962075551346,
                        "train_acc": 0.7535850132439994,
                        "train_loss": 2.0379332037808613,
                        "val_acc": 0.7405706528731127,
                        "val_ce_original": 0.5376295357245451
                      },
                      "81-90": {
                        "gradient_l2": 19.00739385286967,
                        "train_acc": 0.7720656650600184,
                        "train_loss": 1.9090411797724063,
                        "val_acc": 0.7376280316193732,
                        "val_ce_original": 0.5458120839867578
                      },
                      "91-100": {
                        "gradient_l2": 19.727618561850655,
                        "train_acc": 0.7727377076625791,
                        "train_loss": 1.9046931690804985,
                        "val_acc": 0.736316318090444,
                        "val_ce_original": 0.551154703388137
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -1.1649457241196717,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 71.95333685078268,
                  "kappa": 0.4390667370156534,
                  "macro_f1": 0.7172442227691253,
                  "nll": 0.5734066000660535,
                  "parameters": 7642,
                  "recall": [
                    0.7015823615152822,
                    0.7374843755003715
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Order": {
                  "accuracy_pp": 71.76546838376044,
                  "kappa": 0.4353093676752088,
                  "macro_f1": 0.7146692739736554,
                  "nll": 0.5740427445826632,
                  "parameters": 7642,
                  "recall": [
                    0.683852454105292,
                    0.7514569135699166
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -3.361344537815126,
                  -3.0,
                  0.5,
                  1.6666666666666667
                ],
                "by_seed_pp": [
                  -3.03828197945845,
                  0.9409430438842203
                ],
                "fixed_trial_seed": 37,
                "harmed": 0,
                "left": "Order",
                "lost_trial_seed": 47,
                "mean_pp": -1.048669467787115,
                "person_seed_pp": [
                  [
                    -5.042016806722689,
                    -1.680672268907563
                  ],
                  [
                    -5.0,
                    -1.0
                  ],
                  [
                    -1.0,
                    2.0
                  ],
                  [
                    -1.1111111111111112,
                    4.444444444444445
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.8403361344537815,
                      -0.5,
                      1.0,
                      1.6666666666666667
                    ],
                    "by_seed_pp": [
                      0.9878618113912232,
                      0.515639589169001
                    ],
                    "fixed_trial_seed": 44,
                    "harmed": 0,
                    "left": "Order",
                    "lost_trial_seed": 38,
                    "mean_pp": 0.751750700280112,
                    "person_seed_pp": [
                      [
                        0.8403361344537815,
                        0.8403361344537815
                      ],
                      [
                        0.0,
                        -1.0
                      ],
                      [
                        2.0,
                        0.0
                      ],
                      [
                        1.1111111111111112,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.201680672268908,
                      -2.5,
                      -0.5,
                      0.0
                    ],
                    "by_seed_pp": [
                      -4.026143790849673,
                      0.42530345471521946
                    ],
                    "fixed_trial_seed": 32,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 48,
                    "mean_pp": -1.800420168067227,
                    "person_seed_pp": [
                      [
                        -5.882352941176471,
                        -2.5210084033613445
                      ],
                      [
                        -5.0,
                        0.0
                      ],
                      [
                        -3.0,
                        2.0
                      ],
                      [
                        -2.2222222222222223,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 0
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Even": {
                    "selected": {
                      "gradient_l2": 5.273490935564041,
                      "train_acc": 0.9995098039215686,
                      "train_loss": 0.08385481566074304,
                      "val_acc": 0.8835989641268076,
                      "val_ce_original": 0.3513537812978029
                    },
                    "selected_epoch_median": 49.0,
                    "spikes": {
                      "fit-Even-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.55468863248825,
                        "train_acc": 0.8760909771209893,
                        "train_loss": 1.2044727991335094,
                        "val_acc": 0.5071320564516129,
                        "val_ce_original": 4.7581521511077876
                      },
                      "11-20": {
                        "gradient_l2": 9.311931949853896,
                        "train_acc": 0.9931548117641584,
                        "train_loss": 0.23998655439354477,
                        "val_acc": 0.6589752502780868,
                        "val_ce_original": 1.4548302061855791
                      },
                      "21-30": {
                        "gradient_l2": 6.429592089354992,
                        "train_acc": 0.9974637126245165,
                        "train_loss": 0.11326140915043653,
                        "val_acc": 0.8219810205784205,
                        "val_ce_original": 0.39741674382239583
                      },
                      "81-90": {
                        "gradient_l2": 3.089880522340536,
                        "train_acc": 0.999697847291227,
                        "train_loss": 0.02391725573834265,
                        "val_acc": 0.8297331236095662,
                        "val_ce_original": 0.43013640251010654
                      },
                      "91-100": {
                        "gradient_l2": 3.800353315472603,
                        "train_acc": 0.9991721422793605,
                        "train_loss": 0.026296271367755253,
                        "val_acc": 0.8328561683120133,
                        "val_ce_original": 0.4319665065035224
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 7.9628473818302155,
                      "train_acc": 0.9979588650691325,
                      "train_loss": 0.09138773026643321,
                      "val_acc": 0.8894453038097887,
                      "val_ce_original": 0.3477071151137352
                    },
                    "selected_epoch_median": 50.5,
                    "spikes": {
                      "fit-Order-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.658498191833495,
                        "train_acc": 0.8758375540290106,
                        "train_loss": 1.2065919543616475,
                        "val_acc": 0.5086126512096774,
                        "val_ce_original": 4.884103312343359
                      },
                      "11-20": {
                        "gradient_l2": 9.697167938947677,
                        "train_acc": 0.9929931738331239,
                        "train_loss": 0.24644412088673562,
                        "val_acc": 0.6570116970244717,
                        "val_ce_original": 1.5368503410369156
                      },
                      "21-30": {
                        "gradient_l2": 6.650029984116554,
                        "train_acc": 0.997213948210165,
                        "train_loss": 0.11705611197976395,
                        "val_acc": 0.8343782588292548,
                        "val_ce_original": 0.3935735020786524
                      },
                      "81-90": {
                        "gradient_l2": 3.1476147197186948,
                        "train_acc": 0.9995900886705373,
                        "train_loss": 0.024645463054184802,
                        "val_acc": 0.8396160664627363,
                        "val_ce_original": 0.43135379571467636
                      },
                      "91-100": {
                        "gradient_l2": 3.8217272538691756,
                        "train_acc": 0.9992324689718132,
                        "train_loss": 0.027100769249955192,
                        "val_acc": 0.8391148585233592,
                        "val_ce_original": 0.4286295108497143
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -9.590699927343183,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 78.81209150326796,
                  "kappa": 0.5760170880286675,
                  "macro_f1": 0.7851575852273114,
                  "nll": 0.5960852936612492,
                  "parameters": 9050,
                  "recall": [
                    0.7795833333333334,
                    0.7961911487758946
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Order": {
                  "accuracy_pp": 79.56384220354809,
                  "kappa": 0.5911726016325014,
                  "macro_f1": 0.794374572601912,
                  "nll": 0.5351204623470198,
                  "parameters": 9050,
                  "recall": [
                    0.79875,
                    0.7923069679849342
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -1.245631371687551,
          "fit_count": 216,
          "fit_seal_sha256": "fe75081c4e26319a4ef2a8621e59af07918856bb270704bad43c8e0ae9b82fda",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "27f621cd18de78b92140a7b8d5072f9cf539dc76e3c06dc2144f7cf48a2f42f8",
            "artifact_manifest_sha256": "2c1be822c5c12bb2c4615d59d796b8373214ca2a00c7b2201d15311868f7ea19",
            "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
            "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
            "transfer_bytes": 54280886,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-order-v1",
          "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Even",
              "outer": 2,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 46,
              "task_id": "fit-Even-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_order_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-order-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-order-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-order-v1",
      "round_id": "mvcnet-md5-order-v1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_order_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-27T07:52:55.000211+00:00",
        "round_id": "mvcnet-md5-order-v1",
        "run_prefix": "2026-12-27_mvcnet_order_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T07:56:48.952610+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T07:57:39.241686+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:58:48.882454+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 65.72417640686035,
                "queue_seconds": 0.8473904132843018,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 66.57156682014465
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T08:35:07.995455+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 2243.3195712566376,
                "queue_seconds": 1.7779710292816162,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2245.097542285919
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T08:46:01.723419+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 2896.896016597748,
                "queue_seconds": 2.5618770122528076,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2899.4578936100006
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T08:49:24.365025+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 2948.982497692108,
                "queue_seconds": 2.5618770122528076,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2951.544374704361
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T08:59:06.316124+00:00",
            "result": {
              "analysis_receipt_sha256": "27f621cd18de78b92140a7b8d5072f9cf539dc76e3c06dc2144f7cf48a2f42f8",
              "artifact_manifest_sha256": "2c1be822c5c12bb2c4615d59d796b8373214ca2a00c7b2201d15311868f7ea19",
              "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
              "transfer_bytes": 54280886,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.170138888888889,
                  -2.517361111111111,
                  -3.8194444444444446,
                  1.9097222222222223,
                  3.645833333333333,
                  -0.6076388888888888,
                  0.0,
                  -1.9965277777777777,
                  -0.6944444444444444
                ],
                "by_seed_pp": [
                  0.5015432098765432,
                  -1.8904320987654322
                ],
                "fixed_trial_seed": 707,
                "harmed": 0,
                "left": "Focus",
                "lost_trial_seed": 779,
                "mean_pp": -0.6944444444444444,
                "person_seed_pp": [
                  [
                    -3.9930555555555554,
                    -0.3472222222222222
                  ],
                  [
                    -1.9097222222222223,
                    -3.125
                  ],
                  [
                    -5.902777777777778,
                    -1.7361111111111112
                  ],
                  [
                    2.2569444444444446,
                    1.5625
                  ],
                  [
                    6.770833333333333,
                    0.5208333333333334
                  ],
                  [
                    3.8194444444444446,
                    -5.034722222222222
                  ],
                  [
                    1.5625,
                    -1.5625
                  ],
                  [
                    -1.0416666666666667,
                    -2.951388888888889
                  ],
                  [
                    2.951388888888889,
                    -4.340277777777778
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 36.07986471388075,
                      "train_acc": 0.8163647342995168,
                      "train_loss": 1.936537564143367,
                      "val_acc": 0.7771192528735632,
                      "val_ce_original": 0.611382716121497
                    },
                    "selected_epoch_median": 69.0,
                    "spikes": {
                      "fit-Focus-BNCI2014001-seed0-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          78
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.59962191051906,
                        "train_acc": 0.6090489130434783,
                        "train_loss": 3.7853624689967242,
                        "val_acc": 0.61821719348659,
                        "val_ce_original": 0.9425442259620735
                      },
                      "11-20": {
                        "gradient_l2": 46.11667745378282,
                        "train_acc": 0.732157306763285,
                        "train_loss": 2.7536282816837576,
                        "val_acc": 0.7162535919540229,
                        "val_ce_original": 0.7267518037336844
                      },
                      "21-30": {
                        "gradient_l2": 44.68033044603136,
                        "train_acc": 0.7629770531400966,
                        "train_loss": 2.460391152373219,
                        "val_acc": 0.7325730363984674,
                        "val_ce_original": 0.6902024713379366
                      },
                      "81-90": {
                        "gradient_l2": 33.77741129133436,
                        "train_acc": 0.8237605676328502,
                        "train_loss": 1.8509638898559915,
                        "val_acc": 0.7126676245210728,
                        "val_ce_original": 0.8297304091740537
                      },
                      "91-100": {
                        "gradient_l2": 36.929607137044265,
                        "train_acc": 0.8269414251207728,
                        "train_loss": 1.8193591944787693,
                        "val_acc": 0.6991977969348658,
                        "val_ce_original": 0.8913583151389051
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Focus": {
                  "accuracy_pp": 61.65123456790124,
                  "kappa": 0.48868312757201643,
                  "macro_f1": 0.603118208535036,
                  "nll": 1.1838115947888828,
                  "parameters": 11844,
                  "recall": [
                    0.59375,
                    0.636574074074074,
                    0.6010802469135803,
                    0.6346450617283952
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.1875,
                  -1.25,
                  5.9375,
                  0.625,
                  1.875,
                  0.0,
                  -5.9375,
                  -3.4375,
                  -0.3125,
                  -2.8125,
                  -0.9375,
                  5.0,
                  -1.5625,
                  -3.4375
                ],
                "by_seed_pp": [
                  -0.9821428571428571,
                  -0.22321428571428573
                ],
                "fixed_trial_seed": 261,
                "harmed": 1,
                "left": "Focus",
                "lost_trial_seed": 288,
                "mean_pp": -0.6026785714285714,
                "person_seed_pp": [
                  [
                    -0.625,
                    -3.75
                  ],
                  [
                    -0.625,
                    -1.875
                  ],
                  [
                    7.5,
                    4.375
                  ],
                  [
                    4.375,
                    -3.125
                  ],
                  [
                    1.875,
                    1.875
                  ],
                  [
                    -3.125,
                    3.125
                  ],
                  [
                    -4.375,
                    -7.5
                  ],
                  [
                    -6.25,
                    -0.625
                  ],
                  [
                    1.875,
                    -2.5
                  ],
                  [
                    -3.75,
                    -1.875
                  ],
                  [
                    -2.5,
                    0.625
                  ],
                  [
                    1.875,
                    8.125
                  ],
                  [
                    -4.375,
                    1.25
                  ],
                  [
                    -5.625,
                    -1.25
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 23.86823504311698,
                      "train_acc": 0.8685611263736265,
                      "train_loss": 1.2058013906845682,
                      "val_acc": 0.8064903846153845,
                      "val_ce_original": 0.5158552912501048
                    },
                    "selected_epoch_median": 64.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.12510209764753,
                        "train_acc": 0.7477206387362638,
                        "train_loss": 2.0448462225005524,
                        "val_acc": 0.670415521978022,
                        "val_ce_original": 1.4267821535087972
                      },
                      "11-20": {
                        "gradient_l2": 27.299554061889648,
                        "train_acc": 0.81361821771978,
                        "train_loss": 1.6232677300388993,
                        "val_acc": 0.743861607142857,
                        "val_ce_original": 0.5723370538378248
                      },
                      "21-30": {
                        "gradient_l2": 26.248649740219115,
                        "train_acc": 0.8340208619505495,
                        "train_loss": 1.4743573727843524,
                        "val_acc": 0.7587912087912089,
                        "val_ce_original": 0.5525818515721025
                      },
                      "81-90": {
                        "gradient_l2": 21.903306300299512,
                        "train_acc": 0.8859632554945055,
                        "train_loss": 1.0783108991990376,
                        "val_acc": 0.7664835164835164,
                        "val_ce_original": 0.6317490597578638
                      },
                      "91-100": {
                        "gradient_l2": 20.973915702956067,
                        "train_acc": 0.8914513221153845,
                        "train_loss": 1.0200842395138283,
                        "val_acc": 0.7649467719780221,
                        "val_ce_original": 0.6482032197204476
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Focus": {
                  "accuracy_pp": 71.29464285714286,
                  "kappa": 0.42589285714285713,
                  "macro_f1": 0.6922084051249507,
                  "nll": 0.7914233080935796,
                  "parameters": 8322,
                  "recall": [
                    0.744642857142857,
                    0.6812500000000002
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  2.083333333333333,
                  -1.1029411764705883,
                  1.25,
                  -0.33783783783783783,
                  0.7432432432432432,
                  0.2777777777777778,
                  0.7638888888888888,
                  -2.8289473684210527,
                  -0.1388888888888889
                ],
                "by_seed_pp": [
                  -0.27257908062861624,
                  0.4302741854341441
                ],
                "fixed_trial_seed": 765,
                "harmed": 0,
                "left": "Focus",
                "lost_trial_seed": 756,
                "mean_pp": 0.07884755240276393,
                "person_seed_pp": [
                  [
                    -0.6944444444444444,
                    4.861111111111111
                  ],
                  [
                    -1.3235294117647058,
                    -0.8823529411764706
                  ],
                  [
                    -0.2777777777777778,
                    2.7777777777777777
                  ],
                  [
                    -0.40540540540540543,
                    -0.2702702702702703
                  ],
                  [
                    0.8108108108108109,
                    0.6756756756756757
                  ],
                  [
                    -0.5555555555555556,
                    1.1111111111111112
                  ],
                  [
                    0.6944444444444444,
                    0.8333333333333334
                  ],
                  [
                    0.13157894736842105,
                    -5.7894736842105265
                  ],
                  [
                    -0.8333333333333334,
                    0.5555555555555556
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 16.85194990370009,
                      "train_acc": 0.7636237009424686,
                      "train_loss": 1.951908540593657,
                      "val_acc": 0.761492710453184,
                      "val_ce_original": 0.5115944885341976
                    },
                    "selected_epoch_median": 68.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.848275597890222,
                        "train_acc": 0.7195441738089591,
                        "train_loss": 2.2313682070574337,
                        "val_acc": 0.723345927719119,
                        "val_ce_original": 0.5541818133053685
                      },
                      "11-20": {
                        "gradient_l2": 22.987787511613632,
                        "train_acc": 0.7446923174613238,
                        "train_loss": 2.094419729098761,
                        "val_acc": 0.7366140895002705,
                        "val_ce_original": 0.5351550300102718
                      },
                      "21-30": {
                        "gradient_l2": 22.324130227830675,
                        "train_acc": 0.7496501343460762,
                        "train_loss": 2.0637835769047346,
                        "val_acc": 0.7406866143893233,
                        "val_ce_original": 0.534277826467017
                      },
                      "81-90": {
                        "gradient_l2": 18.677285867267184,
                        "train_acc": 0.7672347565810709,
                        "train_loss": 1.9367656991906363,
                        "val_acc": 0.7338852659209286,
                        "val_ce_original": 0.549464761028629
                      },
                      "91-100": {
                        "gradient_l2": 17.254961511823865,
                        "train_acc": 0.7672864693965421,
                        "train_loss": 1.9331185154897819,
                        "val_acc": 0.735617823510832,
                        "val_ce_original": 0.5453048359559118
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Focus": {
                  "accuracy_pp": 72.1706432955143,
                  "kappa": 0.4434128659102859,
                  "macro_f1": 0.7186732936460456,
                  "nll": 0.5603871720361018,
                  "parameters": 7554,
                  "recall": [
                    0.7048021318532154,
                    0.7386107340570705
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -1.680672268907563,
                  -6.0,
                  0.0,
                  1.6666666666666667
                ],
                "by_seed_pp": [
                  -2.534780578898226,
                  -0.4722222222222222
                ],
                "fixed_trial_seed": 38,
                "harmed": 1,
                "left": "Focus",
                "lost_trial_seed": 51,
                "mean_pp": -1.503501400560224,
                "person_seed_pp": [
                  [
                    -3.361344537815126,
                    0.0
                  ],
                  [
                    -9.0,
                    -3.0
                  ],
                  [
                    0.0,
                    0.0
                  ],
                  [
                    2.2222222222222223,
                    1.1111111111111112
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 1
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 7.504901170730591,
                      "train_acc": 0.9969467193201447,
                      "train_loss": 0.08306391665246338,
                      "val_acc": 0.8818609218576196,
                      "val_ce_original": 0.3505511675029993
                    },
                    "selected_epoch_median": 56.0,
                    "spikes": {
                      "fit-Focus-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.57111394405365,
                        "train_acc": 0.8525361137230266,
                        "train_loss": 1.3463416056707502,
                        "val_acc": 0.5088646673387097,
                        "val_ce_original": 5.0347527951002125
                      },
                      "11-20": {
                        "gradient_l2": 13.35628419518471,
                        "train_acc": 0.9838146466181056,
                        "train_loss": 0.33542555212043224,
                        "val_acc": 0.6517482532675195,
                        "val_ce_original": 1.6908893700689076
                      },
                      "21-30": {
                        "gradient_l2": 9.345688149333,
                        "train_acc": 0.993636392798778,
                        "train_loss": 0.1644602785469033,
                        "val_acc": 0.8339135497775305,
                        "val_ce_original": 0.398153673671186
                      },
                      "81-90": {
                        "gradient_l2": 5.365533190220594,
                        "train_acc": 0.9981514781502437,
                        "train_loss": 0.04206676135654561,
                        "val_acc": 0.8410962267102335,
                        "val_ce_original": 0.43304507713764906
                      },
                      "91-100": {
                        "gradient_l2": 5.736595705896615,
                        "train_acc": 0.9987703626752948,
                        "train_loss": 0.042267565180372904,
                        "val_acc": 0.8315778382230256,
                        "val_ce_original": 0.4462070178240537
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Focus": {
                  "accuracy_pp": 79.10901027077497,
                  "kappa": 0.5820686117753994,
                  "macro_f1": 0.7889375651534669,
                  "nll": 0.6452406218722363,
                  "parameters": 8258,
                  "recall": [
                    0.7747222222222222,
                    0.8072033898305084
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": -0.680444216007619,
          "fit_count": 144,
          "fit_seal_sha256": "b0b7e93ceaea343f1b3332c0f8a633613aa66852a40b8d9b271878f45b226344",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "2a75f6d8b02b06cbbf56e9063acd5071c5b063c845738563b7d57c68033568ee",
            "artifact_manifest_sha256": "31dca9f09696d3e31a9a658933221694e2e72941067c6d222ab755cf52c51593",
            "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
            "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
            "transfer_bytes": 36188621,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-focus-v1",
          "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            },
            {
              "arm": "Focus",
              "outer": 6,
              "primary_acc_ties": 1,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 45,
              "seed": 1,
              "source_only_shadow_epoch": 53,
              "task_id": "fit-Focus-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-focus-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-focus-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-focus-v1",
      "round_id": "mvcnet-md5-focus-v1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_focus_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.1,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-27T09:28:07.475735+00:00",
        "round_id": "mvcnet-md5-focus-v1",
        "run_prefix": "2026-12-27_mvcnet_focus_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T09:33:16.391680+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T09:34:07.431322+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T09:35:09.895547+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 57.47130560874939,
                "queue_seconds": 2.0502467155456543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.521552324295044
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T09:49:16.571790+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 904.1613595485687,
                "queue_seconds": 2.0502467155456543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 906.2116062641144
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T10:08:53.277184+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 2080.0464746952057,
                "queue_seconds": 2.886005401611328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2082.932480096817
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T10:10:40.143415+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 2126.2412939071655,
                "queue_seconds": 2.886005401611328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2129.127299308777
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T10:18:25.006370+00:00",
            "result": {
              "analysis_receipt_sha256": "2a75f6d8b02b06cbbf56e9063acd5071c5b063c845738563b7d57c68033568ee",
              "artifact_manifest_sha256": "31dca9f09696d3e31a9a658933221694e2e72941067c6d222ab755cf52c51593",
              "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
              "transfer_bytes": 36188621,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 270,
          "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
          "datasets": {
            "BNCI2014001": {
              "arm_means_pct": {
                "F": 60.74074074074074,
                "F4": 61.3966049382716,
                "F_E": 61.836419753086425,
                "Fa_E": 61.73996913580246,
                "M4": 59.84953703703704,
                "S": 61.994598765432094,
                "S4": 62.50385802469136,
                "S_E": 62.658179012345684
              },
              "beats_F": true,
              "bootstrap": {
                "meaning": "descriptive",
                "repeats": 10000,
                "seed": 20261223,
                "unit": "person"
              },
              "candidate_reference": {
                "by_class_net": [
                  107,
                  341,
                  98,
                  182
                ],
                "by_person_directions": [
                  [
                    -6,
                    -26
                  ],
                  [
                    60,
                    -108
                  ],
                  [
                    32,
                    7
                  ],
                  [
                    -100,
                    55
                  ],
                  [
                    2,
                    -87
                  ],
                  [
                    -153,
                    22
                  ],
                  [
                    -14,
                    -17
                  ],
                  [
                    -11,
                    53
                  ],
                  [
                    -76,
                    20
                  ]
                ],
                "by_person_net": [
                  96,
                  127,
                  10,
                  66,
                  116,
                  184,
                  73,
                  -14,
                  70
                ],
                "by_person_pp": [
                  3.3333333333333335,
                  4.409722222222222,
                  0.3472222222222222,
                  2.2916666666666665,
                  4.027777777777778,
                  6.388888888888889,
                  2.5347222222222223,
                  -0.4861111111111111,
                  2.4305555555555554
                ],
                "by_seed_directions": [
                  [
                    -76,
                    -5
                  ],
                  [
                    -68,
                    37
                  ],
                  [
                    -44,
                    -52
                  ],
                  [
                    -27,
                    -41
                  ],
                  [
                    -51,
                    -20
                  ]
                ],
                "by_seed_net": [
                  146,
                  113,
                  161,
                  116,
                  192
                ],
                "by_seed_pp": [
                  2.816358024691358,
                  2.179783950617284,
                  3.10570987654321,
                  2.2376543209876543,
                  3.7037037037037037
                ],
                "ci95_person_pp": [
                  1.539351851851852,
                  4.070216049382717
                ],
                "cross_delta": -347,
                "days_T_E": [
                  {
                    "directional_count_delta": [
                      -79,
                      -71
                    ],
                    "net": 299,
                    "pp": 2.307098765432099,
                    "right_to_wrong": 997,
                    "wrong_to_right": 1296
                  },
                  {
                    "directional_count_delta": [
                      -187,
                      -10
                    ],
                    "net": 429,
                    "pp": 3.3101851851851856,
                    "right_to_wrong": 996,
                    "wrong_to_right": 1425
                  }
                ],
                "direction_guard": true,
                "directional_count_delta": [
                  -266,
                  -81
                ],
                "directional_pp": [
                  -2.052469135802469,
                  -0.625
                ],
                "harmed_10": 0,
                "harmed_5": 0,
                "leave_one_min_net": 544,
                "leave_one_min_pp": 2.361111111111111,
                "mean_pp": 2.808641975308642,
                "net_correct": 728,
                "positive_people": 8,
                "positive_seeds": 5,
                "right_to_wrong": 1993,
                "wrong_to_right": 2721
              },
              "contrasts": {
                "F-M4": {
                  "by_class_net": [
                    -169,
                    207,
                    -17,
                    210
                  ],
                  "by_person_directions": [
                    [
                      12,
                      12
                    ],
                    [
                      27,
                      -109
                    ],
                    [
                      131,
                      14
                    ],
                    [
                      -52,
                      109
                    ],
                    [
                      0,
                      -77
                    ],
                    [
                      -125,
                      16
                    ],
                    [
                      32,
                      -96
                    ],
                    [
                      48,
                      75
                    ],
                    [
                      -68,
                      43
                    ]
                  ],
                  "by_person_net": [
                    41,
                    184,
                    -129,
                    -47,
                    73,
                    158,
                    110,
                    -168,
                    9
                  ],
                  "by_person_pp": [
                    1.4236111111111112,
                    6.388888888888889,
                    -4.479166666666667,
                    -1.6319444444444444,
                    2.5347222222222223,
                    5.486111111111111,
                    3.8194444444444446,
                    -5.833333333333333,
                    0.3125
                  ],
                  "by_seed_directions": [
                    [
                      -133,
                      114
                    ],
                    [
                      74,
                      -80
                    ],
                    [
                      34,
                      -36
                    ],
                    [
                      46,
                      -36
                    ],
                    [
                      -16,
                      25
                    ]
                  ],
                  "by_seed_net": [
                    24,
                    51,
                    45,
                    35,
                    76
                  ],
                  "by_seed_pp": [
                    0.46296296296296297,
                    0.9837962962962963,
                    0.8680555555555556,
                    0.6751543209876543,
                    1.4660493827160495
                  ],
                  "ci95_person_pp": [
                    -1.7632137345679013,
                    3.3989197530864197
                  ],
                  "cross_delta": -8,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -36,
                        -13
                      ],
                      "net": 93,
                      "pp": 0.7175925925925926,
                      "right_to_wrong": 1244,
                      "wrong_to_right": 1337
                    },
                    {
                      "directional_count_delta": [
                        41,
                        0
                      ],
                      "net": 138,
                      "pp": 1.0648148148148149,
                      "right_to_wrong": 1271,
                      "wrong_to_right": 1409
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    5,
                    -13
                  ],
                  "directional_pp": [
                    0.038580246913580245,
                    -0.10030864197530864
                  ],
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "leave_one_min_net": 47,
                  "leave_one_min_pp": 0.20399305555555555,
                  "mean_pp": 0.8912037037037037,
                  "net_correct": 231,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "right_to_wrong": 2515,
                  "wrong_to_right": 2746
                },
                "F4-F": {
                  "by_class_net": [
                    21,
                    22,
                    64,
                    63
                  ],
                  "by_person_directions": [
                    [
                      -7,
                      -23
                    ],
                    [
                      -8,
                      6
                    ],
                    [
                      10,
                      -8
                    ],
                    [
                      10,
                      -9
                    ],
                    [
                      -1,
                      -5
                    ],
                    [
                      22,
                      -9
                    ],
                    [
                      13,
                      -4
                    ],
                    [
                      -18,
                      20
                    ],
                    [
                      -10,
                      -6
                    ]
                  ],
                  "by_person_net": [
                    43,
                    18,
                    -4,
                    20,
                    10,
                    -14,
                    0,
                    55,
                    42
                  ],
                  "by_person_pp": [
                    1.4930555555555556,
                    0.625,
                    -0.1388888888888889,
                    0.6944444444444444,
                    0.3472222222222222,
                    -0.4861111111111111,
                    0.0,
                    1.9097222222222223,
                    1.4583333333333333
                  ],
                  "by_seed_directions": [
                    [
                      25,
                      -48
                    ],
                    [
                      -23,
                      8
                    ],
                    [
                      15,
                      10
                    ],
                    [
                      -10,
                      -1
                    ],
                    [
                      4,
                      -7
                    ]
                  ],
                  "by_seed_net": [
                    65,
                    44,
                    13,
                    39,
                    9
                  ],
                  "by_seed_pp": [
                    1.253858024691358,
                    0.8487654320987654,
                    0.2507716049382716,
                    0.7523148148148148,
                    0.1736111111111111
                  ],
                  "ci95_person_pp": [
                    0.16589506172839508,
                    1.169077932098764
                  ],
                  "cross_delta": -27,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        17,
                        -17
                      ],
                      "net": 74,
                      "pp": 0.5709876543209876,
                      "right_to_wrong": 408,
                      "wrong_to_right": 482
                    },
                    {
                      "directional_count_delta": [
                        -6,
                        -21
                      ],
                      "net": 96,
                      "pp": 0.7407407407407408,
                      "right_to_wrong": 407,
                      "wrong_to_right": 503
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    11,
                    -38
                  ],
                  "directional_pp": [
                    0.08487654320987655,
                    -0.2932098765432099
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 115,
                  "leave_one_min_pp": 0.4991319444444444,
                  "mean_pp": 0.6558641975308642,
                  "net_correct": 170,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "right_to_wrong": 815,
                  "wrong_to_right": 985
                },
                "F4-M4": {
                  "by_class_net": [
                    -148,
                    229,
                    47,
                    273
                  ],
                  "by_person_directions": [
                    [
                      5,
                      -11
                    ],
                    [
                      19,
                      -103
                    ],
                    [
                      141,
                      6
                    ],
                    [
                      -42,
                      100
                    ],
                    [
                      -1,
                      -82
                    ],
                    [
                      -103,
                      7
                    ],
                    [
                      45,
                      -100
                    ],
                    [
                      30,
                      95
                    ],
                    [
                      -78,
                      37
                    ]
                  ],
                  "by_person_net": [
                    84,
                    202,
                    -133,
                    -27,
                    83,
                    144,
                    110,
                    -113,
                    51
                  ],
                  "by_person_pp": [
                    2.9166666666666665,
                    7.013888888888889,
                    -4.618055555555555,
                    -0.9375,
                    2.8819444444444446,
                    5.0,
                    3.8194444444444446,
                    -3.923611111111111,
                    1.7708333333333333
                  ],
                  "by_seed_directions": [
                    [
                      -108,
                      66
                    ],
                    [
                      51,
                      -72
                    ],
                    [
                      49,
                      -26
                    ],
                    [
                      36,
                      -37
                    ],
                    [
                      -12,
                      18
                    ]
                  ],
                  "by_seed_net": [
                    89,
                    95,
                    58,
                    74,
                    85
                  ],
                  "by_seed_pp": [
                    1.716820987654321,
                    1.8325617283950617,
                    1.1188271604938271,
                    1.4274691358024691,
                    1.6396604938271604
                  ],
                  "ci95_person_pp": [
                    -0.952932098765432,
                    3.881558641975303
                  ],
                  "cross_delta": -35,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -19,
                        -30
                      ],
                      "net": 167,
                      "pp": 1.2885802469135803,
                      "right_to_wrong": 1120,
                      "wrong_to_right": 1287
                    },
                    {
                      "directional_count_delta": [
                        35,
                        -21
                      ],
                      "net": 234,
                      "pp": 1.8055555555555554,
                      "right_to_wrong": 1185,
                      "wrong_to_right": 1419
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    16,
                    -51
                  ],
                  "directional_pp": [
                    0.12345679012345678,
                    -0.39351851851851855
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 199,
                  "leave_one_min_pp": 0.8637152777777778,
                  "mean_pp": 1.5470679012345678,
                  "net_correct": 401,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "right_to_wrong": 2305,
                  "wrong_to_right": 2706
                },
                "F_E-F": {
                  "by_class_net": [
                    61,
                    265,
                    -37,
                    -5
                  ],
                  "by_person_directions": [
                    [
                      22,
                      -39
                    ],
                    [
                      -30,
                      40
                    ],
                    [
                      21,
                      -7
                    ],
                    [
                      -102,
                      69
                    ],
                    [
                      2,
                      -6
                    ],
                    [
                      -4,
                      1
                    ],
                    [
                      -42,
                      68
                    ],
                    [
                      -14,
                      -4
                    ],
                    [
                      -19,
                      20
                    ]
                  ],
                  "by_person_net": [
                    52,
                    8,
                    9,
                    87,
                    17,
                    5,
                    -16,
                    99,
                    23
                  ],
                  "by_person_pp": [
                    1.8055555555555556,
                    0.2777777777777778,
                    0.3125,
                    3.0208333333333335,
                    0.5902777777777778,
                    0.1736111111111111,
                    -0.5555555555555556,
                    3.4375,
                    0.7986111111111112
                  ],
                  "by_seed_directions": [
                    [
                      91,
                      -104
                    ],
                    [
                      -164,
                      146
                    ],
                    [
                      31,
                      2
                    ],
                    [
                      -130,
                      97
                    ],
                    [
                      6,
                      1
                    ]
                  ],
                  "by_seed_net": [
                    112,
                    23,
                    21,
                    81,
                    47
                  ],
                  "by_seed_pp": [
                    2.1604938271604937,
                    0.44367283950617287,
                    0.4050925925925926,
                    1.5625,
                    0.9066358024691358
                  ],
                  "ci95_person_pp": [
                    0.33179012345679015,
                    1.9868827160493825
                  ],
                  "cross_delta": -24,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -53,
                        42
                      ],
                      "net": 145,
                      "pp": 1.1188271604938271,
                      "right_to_wrong": 892,
                      "wrong_to_right": 1037
                    },
                    {
                      "directional_count_delta": [
                        -113,
                        100
                      ],
                      "net": 139,
                      "pp": 1.0725308641975309,
                      "right_to_wrong": 932,
                      "wrong_to_right": 1071
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    -166,
                    142
                  ],
                  "directional_pp": [
                    -1.2808641975308641,
                    1.095679012345679
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 185,
                  "leave_one_min_pp": 0.8029513888888888,
                  "mean_pp": 1.095679012345679,
                  "net_correct": 284,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 1824,
                  "wrong_to_right": 2108
                },
                "F_E-F4": {
                  "by_class_net": [
                    40,
                    243,
                    -101,
                    -68
                  ],
                  "by_person_directions": [
                    [
                      29,
                      -16
                    ],
                    [
                      -22,
                      34
                    ],
                    [
                      11,
                      1
                    ],
                    [
                      -112,
                      78
                    ],
                    [
                      3,
                      -1
                    ],
                    [
                      -26,
                      10
                    ],
                    [
                      -55,
                      72
                    ],
                    [
                      4,
                      -24
                    ],
                    [
                      -9,
                      26
                    ]
                  ],
                  "by_person_net": [
                    9,
                    -10,
                    13,
                    67,
                    7,
                    19,
                    -16,
                    44,
                    -19
                  ],
                  "by_person_pp": [
                    0.3125,
                    -0.3472222222222222,
                    0.4513888888888889,
                    2.326388888888889,
                    0.24305555555555555,
                    0.6597222222222222,
                    -0.5555555555555556,
                    1.5277777777777777,
                    -0.6597222222222222
                  ],
                  "by_seed_directions": [
                    [
                      66,
                      -56
                    ],
                    [
                      -141,
                      138
                    ],
                    [
                      16,
                      -8
                    ],
                    [
                      -120,
                      98
                    ],
                    [
                      2,
                      8
                    ]
                  ],
                  "by_seed_net": [
                    47,
                    -21,
                    8,
                    42,
                    38
                  ],
                  "by_seed_pp": [
                    0.9066358024691358,
                    -0.4050925925925926,
                    0.15432098765432098,
                    0.8101851851851852,
                    0.7330246913580247
                  ],
                  "ci95_person_pp": [
                    -0.1234567901234568,
                    1.084104938271605
                  ],
                  "cross_delta": 3,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -70,
                        59
                      ],
                      "net": 71,
                      "pp": 0.5478395061728395,
                      "right_to_wrong": 828,
                      "wrong_to_right": 899
                    },
                    {
                      "directional_count_delta": [
                        -107,
                        121
                      ],
                      "net": 43,
                      "pp": 0.33179012345679015,
                      "right_to_wrong": 924,
                      "wrong_to_right": 967
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    -177,
                    180
                  ],
                  "directional_pp": [
                    -1.3657407407407407,
                    1.3888888888888888
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 47,
                  "leave_one_min_pp": 0.20399305555555555,
                  "mean_pp": 0.4398148148148148,
                  "net_correct": 114,
                  "positive_people": 6,
                  "positive_seeds": 4,
                  "right_to_wrong": 1752,
                  "wrong_to_right": 1866
                },
                "F_E-M4": {
                  "by_class_net": [
                    -108,
                    472,
                    -54,
                    205
                  ],
                  "by_person_directions": [
                    [
                      34,
                      -27
                    ],
                    [
                      -3,
                      -69
                    ],
                    [
                      152,
                      7
                    ],
                    [
                      -154,
                      178
                    ],
                    [
                      2,
                      -83
                    ],
                    [
                      -129,
                      17
                    ],
                    [
                      -10,
                      -28
                    ],
                    [
                      34,
                      71
                    ],
                    [
                      -87,
                      63
                    ]
                  ],
                  "by_person_net": [
                    93,
                    192,
                    -120,
                    40,
                    90,
                    163,
                    94,
                    -69,
                    32
                  ],
                  "by_person_pp": [
                    3.2291666666666665,
                    6.666666666666667,
                    -4.166666666666667,
                    1.3888888888888888,
                    3.125,
                    5.659722222222222,
                    3.263888888888889,
                    -2.3958333333333335,
                    1.1111111111111112
                  ],
                  "by_seed_directions": [
                    [
                      -42,
                      10
                    ],
                    [
                      -90,
                      66
                    ],
                    [
                      65,
                      -34
                    ],
                    [
                      -84,
                      61
                    ],
                    [
                      -10,
                      26
                    ]
                  ],
                  "by_seed_net": [
                    136,
                    74,
                    66,
                    116,
                    123
                  ],
                  "by_seed_pp": [
                    2.623456790123457,
                    1.4274691358024691,
                    1.2731481481481481,
                    2.2376543209876543,
                    2.372685185185185
                  ],
                  "ci95_person_pp": [
                    -0.2126736111111109,
                    4.047164351851849
                  ],
                  "cross_delta": -32,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -89,
                        29
                      ],
                      "net": 238,
                      "pp": 1.83641975308642,
                      "right_to_wrong": 1060,
                      "wrong_to_right": 1298
                    },
                    {
                      "directional_count_delta": [
                        -72,
                        100
                      ],
                      "net": 277,
                      "pp": 2.1373456790123457,
                      "right_to_wrong": 1145,
                      "wrong_to_right": 1422
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -161,
                    129
                  ],
                  "directional_pp": [
                    -1.242283950617284,
                    0.9953703703703703
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 323,
                  "leave_one_min_pp": 1.4019097222222223,
                  "mean_pp": 1.9868827160493827,
                  "net_correct": 515,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 2205,
                  "wrong_to_right": 2720
                },
                "Fa_E-F": {
                  "by_class_net": [
                    66,
                    32,
                    95,
                    66
                  ],
                  "by_person_directions": [
                    [
                      28,
                      -42
                    ],
                    [
                      2,
                      4
                    ],
                    [
                      -38,
                      -19
                    ],
                    [
                      38,
                      -122
                    ],
                    [
                      4,
                      -15
                    ],
                    [
                      26,
                      -12
                    ],
                    [
                      -32,
                      44
                    ],
                    [
                      -61,
                      1
                    ],
                    [
                      9,
                      -25
                    ]
                  ],
                  "by_person_net": [
                    6,
                    -53,
                    63,
                    103,
                    23,
                    -32,
                    -3,
                    115,
                    37
                  ],
                  "by_person_pp": [
                    0.20833333333333334,
                    -1.8402777777777777,
                    2.1875,
                    3.576388888888889,
                    0.7986111111111112,
                    -1.1111111111111112,
                    -0.10416666666666667,
                    3.9930555555555554,
                    1.2847222222222223
                  ],
                  "by_seed_directions": [
                    [
                      112,
                      -102
                    ],
                    [
                      -18,
                      75
                    ],
                    [
                      -33,
                      -48
                    ],
                    [
                      -57,
                      -38
                    ],
                    [
                      -28,
                      -73
                    ]
                  ],
                  "by_seed_net": [
                    31,
                    -49,
                    78,
                    96,
                    103
                  ],
                  "by_seed_pp": [
                    0.5979938271604939,
                    -0.9452160493827161,
                    1.5046296296296295,
                    1.8518518518518519,
                    1.9868827160493827
                  ],
                  "ci95_person_pp": [
                    -0.20842978395061718,
                    2.2415123456790127
                  ],
                  "cross_delta": -210,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        49,
                        -102
                      ],
                      "net": 95,
                      "pp": 0.7330246913580246,
                      "right_to_wrong": 1040,
                      "wrong_to_right": 1135
                    },
                    {
                      "directional_count_delta": [
                        -73,
                        -84
                      ],
                      "net": 164,
                      "pp": 1.2654320987654322,
                      "right_to_wrong": 1026,
                      "wrong_to_right": 1190
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -24,
                    -186
                  ],
                  "directional_pp": [
                    -0.18518518518518517,
                    -1.4351851851851851
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 144,
                  "leave_one_min_pp": 0.625,
                  "mean_pp": 0.9992283950617284,
                  "net_correct": 259,
                  "positive_people": 6,
                  "positive_seeds": 4,
                  "right_to_wrong": 2066,
                  "wrong_to_right": 2325
                },
                "Fa_E-F_E": {
                  "by_class_net": [
                    5,
                    -233,
                    132,
                    71
                  ],
                  "by_person_directions": [
                    [
                      6,
                      -3
                    ],
                    [
                      32,
                      -36
                    ],
                    [
                      -59,
                      -12
                    ],
                    [
                      140,
                      -191
                    ],
                    [
                      2,
                      -9
                    ],
                    [
                      30,
                      -13
                    ],
                    [
                      10,
                      -24
                    ],
                    [
                      -47,
                      5
                    ],
                    [
                      28,
                      -45
                    ]
                  ],
                  "by_person_net": [
                    -46,
                    -61,
                    54,
                    16,
                    6,
                    -37,
                    13,
                    16,
                    14
                  ],
                  "by_person_pp": [
                    -1.5972222222222223,
                    -2.1180555555555554,
                    1.875,
                    0.5555555555555556,
                    0.20833333333333334,
                    -1.2847222222222223,
                    0.4513888888888889,
                    0.5555555555555556,
                    0.4861111111111111
                  ],
                  "by_seed_directions": [
                    [
                      21,
                      2
                    ],
                    [
                      146,
                      -71
                    ],
                    [
                      -64,
                      -50
                    ],
                    [
                      73,
                      -135
                    ],
                    [
                      -34,
                      -74
                    ]
                  ],
                  "by_seed_net": [
                    -81,
                    -72,
                    57,
                    15,
                    56
                  ],
                  "by_seed_pp": [
                    -1.5625,
                    -1.3888888888888888,
                    1.099537037037037,
                    0.28935185185185186,
                    1.0802469135802468
                  ],
                  "ci95_person_pp": [
                    -0.9066358024691357,
                    0.6713927469135789
                  ],
                  "cross_delta": -186,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        102,
                        -144
                      ],
                      "net": -50,
                      "pp": -0.38580246913580246,
                      "right_to_wrong": 969,
                      "wrong_to_right": 919
                    },
                    {
                      "directional_count_delta": [
                        40,
                        -184
                      ],
                      "net": 25,
                      "pp": 0.19290123456790123,
                      "right_to_wrong": 972,
                      "wrong_to_right": 997
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    142,
                    -328
                  ],
                  "directional_pp": [
                    1.095679012345679,
                    -2.5308641975308643
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -79,
                  "leave_one_min_pp": -0.3428819444444444,
                  "mean_pp": -0.09645061728395062,
                  "net_correct": -25,
                  "positive_people": 6,
                  "positive_seeds": 3,
                  "right_to_wrong": 1941,
                  "wrong_to_right": 1916
                },
                "Fa_E-M4": {
                  "by_class_net": [
                    -103,
                    239,
                    78,
                    276
                  ],
                  "by_person_directions": [
                    [
                      40,
                      -30
                    ],
                    [
                      29,
                      -105
                    ],
                    [
                      93,
                      -5
                    ],
                    [
                      -14,
                      -13
                    ],
                    [
                      4,
                      -92
                    ],
                    [
                      -99,
                      4
                    ],
                    [
                      0,
                      -52
                    ],
                    [
                      -13,
                      76
                    ],
                    [
                      -59,
                      18
                    ]
                  ],
                  "by_person_net": [
                    47,
                    131,
                    -66,
                    56,
                    96,
                    126,
                    107,
                    -53,
                    46
                  ],
                  "by_person_pp": [
                    1.6319444444444444,
                    4.548611111111111,
                    -2.2916666666666665,
                    1.9444444444444444,
                    3.3333333333333335,
                    4.375,
                    3.7152777777777777,
                    -1.8402777777777777,
                    1.5972222222222223
                  ],
                  "by_seed_directions": [
                    [
                      -21,
                      12
                    ],
                    [
                      56,
                      -5
                    ],
                    [
                      1,
                      -84
                    ],
                    [
                      -11,
                      -74
                    ],
                    [
                      -44,
                      -48
                    ]
                  ],
                  "by_seed_net": [
                    55,
                    2,
                    123,
                    131,
                    179
                  ],
                  "by_seed_pp": [
                    1.060956790123457,
                    0.038580246913580245,
                    2.372685185185185,
                    2.5270061728395063,
                    3.452932098765432
                  ],
                  "ci95_person_pp": [
                    0.29706790123456794,
                    3.3217592592592595
                  ],
                  "cross_delta": -218,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        13,
                        -115
                      ],
                      "net": 188,
                      "pp": 1.4506172839506173,
                      "right_to_wrong": 919,
                      "wrong_to_right": 1107
                    },
                    {
                      "directional_count_delta": [
                        -32,
                        -84
                      ],
                      "net": 302,
                      "pp": 2.330246913580247,
                      "right_to_wrong": 895,
                      "wrong_to_right": 1197
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -19,
                    -199
                  ],
                  "directional_pp": [
                    -0.14660493827160495,
                    -1.5354938271604939
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 359,
                  "leave_one_min_pp": 1.5581597222222223,
                  "mean_pp": 1.8904320987654322,
                  "net_correct": 490,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 1814,
                  "wrong_to_right": 2304
                },
                "S-F": {
                  "by_class_net": [
                    186,
                    -6,
                    162,
                    -17
                  ],
                  "by_person_directions": [
                    [
                      -1,
                      -29
                    ],
                    [
                      69,
                      -57
                    ],
                    [
                      -68,
                      -15
                    ],
                    [
                      -64,
                      -44
                    ],
                    [
                      9,
                      -84
                    ],
                    [
                      23,
                      -15
                    ],
                    [
                      -19,
                      56
                    ],
                    [
                      11,
                      -49
                    ],
                    [
                      39,
                      -38
                    ]
                  ],
                  "by_person_net": [
                    30,
                    -10,
                    131,
                    98,
                    102,
                    -24,
                    -66,
                    68,
                    -4
                  ],
                  "by_person_pp": [
                    1.0416666666666667,
                    -0.3472222222222222,
                    4.548611111111111,
                    3.4027777777777777,
                    3.5416666666666665,
                    -0.8333333333333334,
                    -2.2916666666666665,
                    2.361111111111111,
                    -0.1388888888888889
                  ],
                  "by_seed_directions": [
                    [
                      59,
                      -141
                    ],
                    [
                      -32,
                      5
                    ],
                    [
                      -3,
                      -46
                    ],
                    [
                      -33,
                      -60
                    ],
                    [
                      8,
                      -33
                    ]
                  ],
                  "by_seed_net": [
                    126,
                    25,
                    76,
                    82,
                    16
                  ],
                  "by_seed_pp": [
                    2.4305555555555554,
                    0.48225308641975306,
                    1.4660493827160495,
                    1.5817901234567902,
                    0.30864197530864196
                  ],
                  "ci95_person_pp": [
                    -0.1851851851851852,
                    2.689139660493826
                  ],
                  "cross_delta": -276,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        84,
                        -146
                      ],
                      "net": 71,
                      "pp": 0.5478395061728395,
                      "right_to_wrong": 1016,
                      "wrong_to_right": 1087
                    },
                    {
                      "directional_count_delta": [
                        -85,
                        -129
                      ],
                      "net": 254,
                      "pp": 1.9598765432098768,
                      "right_to_wrong": 982,
                      "wrong_to_right": 1236
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -1,
                    -275
                  ],
                  "directional_pp": [
                    -0.007716049382716049,
                    -2.121913580246914
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 194,
                  "leave_one_min_pp": 0.8420138888888888,
                  "mean_pp": 1.253858024691358,
                  "net_correct": 325,
                  "positive_people": 5,
                  "positive_seeds": 5,
                  "right_to_wrong": 1998,
                  "wrong_to_right": 2323
                },
                "S-Fa_E": {
                  "by_class_net": [
                    120,
                    -38,
                    67,
                    -83
                  ],
                  "by_person_directions": [
                    [
                      -29,
                      13
                    ],
                    [
                      67,
                      -61
                    ],
                    [
                      -30,
                      4
                    ],
                    [
                      -102,
                      78
                    ],
                    [
                      5,
                      -69
                    ],
                    [
                      -3,
                      -3
                    ],
                    [
                      13,
                      12
                    ],
                    [
                      72,
                      -50
                    ],
                    [
                      30,
                      -13
                    ]
                  ],
                  "by_person_net": [
                    24,
                    43,
                    68,
                    -5,
                    79,
                    8,
                    -63,
                    -47,
                    -41
                  ],
                  "by_person_pp": [
                    0.8333333333333334,
                    1.4930555555555556,
                    2.361111111111111,
                    -0.1736111111111111,
                    2.7430555555555554,
                    0.2777777777777778,
                    -2.1875,
                    -1.6319444444444444,
                    -1.4236111111111112
                  ],
                  "by_seed_directions": [
                    [
                      -53,
                      -39
                    ],
                    [
                      -14,
                      -70
                    ],
                    [
                      30,
                      2
                    ],
                    [
                      24,
                      -22
                    ],
                    [
                      36,
                      40
                    ]
                  ],
                  "by_seed_net": [
                    95,
                    74,
                    -2,
                    -14,
                    -87
                  ],
                  "by_seed_pp": [
                    1.8325617283950617,
                    1.4274691358024691,
                    -0.038580246913580245,
                    -0.2700617283950617,
                    -1.6782407407407407
                  ],
                  "ci95_person_pp": [
                    -0.8526234567901234,
                    1.3348765432098766
                  ],
                  "cross_delta": -66,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        35,
                        -44
                      ],
                      "net": -24,
                      "pp": -0.1851851851851852,
                      "right_to_wrong": 1074,
                      "wrong_to_right": 1050
                    },
                    {
                      "directional_count_delta": [
                        -12,
                        -45
                      ],
                      "net": 90,
                      "pp": 0.6944444444444444,
                      "right_to_wrong": 1094,
                      "wrong_to_right": 1184
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    23,
                    -89
                  ],
                  "directional_pp": [
                    0.17746913580246915,
                    -0.6867283950617284
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -13,
                  "leave_one_min_pp": -0.05642361111111111,
                  "mean_pp": 0.25462962962962965,
                  "net_correct": 66,
                  "positive_people": 5,
                  "positive_seeds": 2,
                  "right_to_wrong": 2168,
                  "wrong_to_right": 2234
                },
                "S-M4": {
                  "by_class_net": [
                    17,
                    201,
                    145,
                    193
                  ],
                  "by_person_directions": [
                    [
                      11,
                      -17
                    ],
                    [
                      96,
                      -166
                    ],
                    [
                      63,
                      -1
                    ],
                    [
                      -116,
                      65
                    ],
                    [
                      9,
                      -161
                    ],
                    [
                      -102,
                      1
                    ],
                    [
                      13,
                      -40
                    ],
                    [
                      59,
                      26
                    ],
                    [
                      -29,
                      5
                    ]
                  ],
                  "by_person_net": [
                    71,
                    174,
                    2,
                    51,
                    175,
                    134,
                    44,
                    -100,
                    5
                  ],
                  "by_person_pp": [
                    2.4652777777777777,
                    6.041666666666667,
                    0.06944444444444445,
                    1.7708333333333333,
                    6.076388888888889,
                    4.652777777777778,
                    1.5277777777777777,
                    -3.4722222222222223,
                    0.1736111111111111
                  ],
                  "by_seed_directions": [
                    [
                      -74,
                      -27
                    ],
                    [
                      42,
                      -75
                    ],
                    [
                      31,
                      -82
                    ],
                    [
                      13,
                      -96
                    ],
                    [
                      -8,
                      -8
                    ]
                  ],
                  "by_seed_net": [
                    150,
                    76,
                    121,
                    117,
                    92
                  ],
                  "by_seed_pp": [
                    2.8935185185185186,
                    1.4660493827160495,
                    2.334104938271605,
                    2.2569444444444446,
                    1.7746913580246915
                  ],
                  "ci95_person_pp": [
                    0.20823688271604948,
                    4.024016203703702
                  ],
                  "cross_delta": -284,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        48,
                        -159
                      ],
                      "net": 164,
                      "pp": 1.2654320987654322,
                      "right_to_wrong": 1114,
                      "wrong_to_right": 1278
                    },
                    {
                      "directional_count_delta": [
                        -44,
                        -129
                      ],
                      "net": 392,
                      "pp": 3.0246913580246915,
                      "right_to_wrong": 1040,
                      "wrong_to_right": 1432
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    4,
                    -288
                  ],
                  "directional_pp": [
                    0.030864197530864196,
                    -2.2222222222222223
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 381,
                  "leave_one_min_pp": 1.6536458333333333,
                  "mean_pp": 2.1450617283950617,
                  "net_correct": 556,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 2154,
                  "wrong_to_right": 2710
                },
                "S4-F4": {
                  "by_class_net": [
                    225,
                    8,
                    142,
                    -88
                  ],
                  "by_person_directions": [
                    [
                      -3,
                      -14
                    ],
                    [
                      65,
                      -45
                    ],
                    [
                      -79,
                      -10
                    ],
                    [
                      -89,
                      -4
                    ],
                    [
                      6,
                      -59
                    ],
                    [
                      -7,
                      -5
                    ],
                    [
                      -36,
                      46
                    ],
                    [
                      8,
                      -76
                    ],
                    [
                      38,
                      -40
                    ]
                  ],
                  "by_person_net": [
                    9,
                    -44,
                    137,
                    86,
                    84,
                    -2,
                    -23,
                    58,
                    -18
                  ],
                  "by_person_pp": [
                    0.3125,
                    -1.5277777777777777,
                    4.756944444444445,
                    2.986111111111111,
                    2.9166666666666665,
                    -0.06944444444444445,
                    -0.7986111111111112,
                    2.013888888888889,
                    -0.625
                  ],
                  "by_seed_directions": [
                    [
                      27,
                      -82
                    ],
                    [
                      -33,
                      -2
                    ],
                    [
                      -16,
                      -58
                    ],
                    [
                      -50,
                      -57
                    ],
                    [
                      -25,
                      -8
                    ]
                  ],
                  "by_seed_net": [
                    80,
                    29,
                    72,
                    77,
                    29
                  ],
                  "by_seed_pp": [
                    1.5432098765432098,
                    0.5594135802469136,
                    1.3888888888888888,
                    1.4853395061728396,
                    0.5594135802469136
                  ],
                  "ci95_person_pp": [
                    -0.158179012345679,
                    2.4652777777777777
                  ],
                  "cross_delta": -304,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        31,
                        -129
                      ],
                      "net": 79,
                      "pp": 0.6095679012345678,
                      "right_to_wrong": 916,
                      "wrong_to_right": 995
                    },
                    {
                      "directional_count_delta": [
                        -128,
                        -78
                      ],
                      "net": 208,
                      "pp": 1.6049382716049383,
                      "right_to_wrong": 955,
                      "wrong_to_right": 1163
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -97,
                    -207
                  ],
                  "directional_pp": [
                    -0.7484567901234568,
                    -1.5972222222222223
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 150,
                  "leave_one_min_pp": 0.6510416666666666,
                  "mean_pp": 1.1072530864197532,
                  "net_correct": 287,
                  "positive_people": 5,
                  "positive_seeds": 5,
                  "right_to_wrong": 1871,
                  "wrong_to_right": 2158
                },
                "S4-M4": {
                  "by_class_net": [
                    77,
                    237,
                    189,
                    185
                  ],
                  "by_person_directions": [
                    [
                      2,
                      -25
                    ],
                    [
                      84,
                      -148
                    ],
                    [
                      62,
                      -4
                    ],
                    [
                      -131,
                      96
                    ],
                    [
                      5,
                      -141
                    ],
                    [
                      -110,
                      2
                    ],
                    [
                      9,
                      -54
                    ],
                    [
                      38,
                      19
                    ],
                    [
                      -40,
                      -3
                    ]
                  ],
                  "by_person_net": [
                    93,
                    158,
                    4,
                    59,
                    167,
                    142,
                    87,
                    -55,
                    33
                  ],
                  "by_person_pp": [
                    3.2291666666666665,
                    5.486111111111111,
                    0.1388888888888889,
                    2.048611111111111,
                    5.798611111111111,
                    4.930555555555555,
                    3.0208333333333335,
                    -1.9097222222222223,
                    1.1458333333333333
                  ],
                  "by_seed_directions": [
                    [
                      -81,
                      -16
                    ],
                    [
                      18,
                      -74
                    ],
                    [
                      33,
                      -84
                    ],
                    [
                      -14,
                      -94
                    ],
                    [
                      -37,
                      10
                    ]
                  ],
                  "by_seed_net": [
                    169,
                    124,
                    130,
                    151,
                    114
                  ],
                  "by_seed_pp": [
                    3.260030864197531,
                    2.3919753086419755,
                    2.507716049382716,
                    2.9128086419753085,
                    2.199074074074074
                  ],
                  "ci95_person_pp": [
                    1.041570216049383,
                    4.193672839506172
                  ],
                  "cross_delta": -339,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        12,
                        -159
                      ],
                      "net": 246,
                      "pp": 1.8981481481481481,
                      "right_to_wrong": 1037,
                      "wrong_to_right": 1283
                    },
                    {
                      "directional_count_delta": [
                        -93,
                        -99
                      ],
                      "net": 442,
                      "pp": 3.410493827160494,
                      "right_to_wrong": 1015,
                      "wrong_to_right": 1457
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -81,
                    -258
                  ],
                  "directional_pp": [
                    -0.625,
                    -1.9907407407407407
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 521,
                  "leave_one_min_pp": 2.2612847222222223,
                  "mean_pp": 2.654320987654321,
                  "net_correct": 688,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 2052,
                  "wrong_to_right": 2740
                },
                "S4-S": {
                  "by_class_net": [
                    60,
                    36,
                    44,
                    -8
                  ],
                  "by_person_directions": [
                    [
                      -9,
                      -8
                    ],
                    [
                      -12,
                      18
                    ],
                    [
                      -1,
                      -3
                    ],
                    [
                      -15,
                      31
                    ],
                    [
                      -4,
                      20
                    ],
                    [
                      -8,
                      1
                    ],
                    [
                      -4,
                      -14
                    ],
                    [
                      -21,
                      -7
                    ],
                    [
                      -11,
                      -8
                    ]
                  ],
                  "by_person_net": [
                    22,
                    -16,
                    2,
                    8,
                    -8,
                    8,
                    43,
                    45,
                    28
                  ],
                  "by_person_pp": [
                    0.7638888888888888,
                    -0.5555555555555556,
                    0.06944444444444445,
                    0.2777777777777778,
                    -0.2777777777777778,
                    0.2777777777777778,
                    1.4930555555555556,
                    1.5625,
                    0.9722222222222222
                  ],
                  "by_seed_directions": [
                    [
                      -7,
                      11
                    ],
                    [
                      -24,
                      1
                    ],
                    [
                      2,
                      -2
                    ],
                    [
                      -27,
                      2
                    ],
                    [
                      -29,
                      18
                    ]
                  ],
                  "by_seed_net": [
                    19,
                    48,
                    9,
                    34,
                    22
                  ],
                  "by_seed_pp": [
                    0.36651234567901236,
                    0.9259259259259259,
                    0.1736111111111111,
                    0.6558641975308642,
                    0.4243827160493827
                  ],
                  "ci95_person_pp": [
                    0.06944444444444442,
                    0.9722222222222222
                  ],
                  "cross_delta": -55,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -36,
                        0
                      ],
                      "net": 82,
                      "pp": 0.6327160493827161,
                      "right_to_wrong": 342,
                      "wrong_to_right": 424
                    },
                    {
                      "directional_count_delta": [
                        -49,
                        30
                      ],
                      "net": 50,
                      "pp": 0.38580246913580246,
                      "right_to_wrong": 398,
                      "wrong_to_right": 448
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -85,
                    30
                  ],
                  "directional_pp": [
                    -0.6558641975308642,
                    0.23148148148148148
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 87,
                  "leave_one_min_pp": 0.3776041666666667,
                  "mean_pp": 0.5092592592592593,
                  "net_correct": 132,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 740,
                  "wrong_to_right": 872
                },
                "S_E-F": {
                  "by_class_net": [
                    276,
                    134,
                    115,
                    -28
                  ],
                  "by_person_directions": [
                    [
                      -18,
                      -38
                    ],
                    [
                      33,
                      1
                    ],
                    [
                      -99,
                      -7
                    ],
                    [
                      -48,
                      -54
                    ],
                    [
                      2,
                      -10
                    ],
                    [
                      -28,
                      6
                    ],
                    [
                      -46,
                      79
                    ],
                    [
                      -59,
                      -22
                    ],
                    [
                      -8,
                      -23
                    ]
                  ],
                  "by_person_net": [
                    55,
                    -57,
                    139,
                    113,
                    43,
                    26,
                    -37,
                    154,
                    61
                  ],
                  "by_person_pp": [
                    1.9097222222222223,
                    -1.9791666666666667,
                    4.826388888888889,
                    3.923611111111111,
                    1.4930555555555556,
                    0.9027777777777778,
                    -1.2847222222222223,
                    5.347222222222222,
                    2.1180555555555554
                  ],
                  "by_seed_directions": [
                    [
                      57,
                      -119
                    ],
                    [
                      -142,
                      117
                    ],
                    [
                      -78,
                      -16
                    ],
                    [
                      -73,
                      -5
                    ],
                    [
                      -35,
                      -45
                    ]
                  ],
                  "by_seed_net": [
                    122,
                    62,
                    116,
                    81,
                    116
                  ],
                  "by_seed_pp": [
                    2.353395061728395,
                    1.1959876543209877,
                    2.2376543209876543,
                    1.5625,
                    2.2376543209876543
                  ],
                  "ci95_person_pp": [
                    0.34326774691358025,
                    3.4375
                  ],
                  "cross_delta": -339,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -43,
                        -58
                      ],
                      "net": 206,
                      "pp": 1.5895061728395061,
                      "right_to_wrong": 988,
                      "wrong_to_right": 1194
                    },
                    {
                      "directional_count_delta": [
                        -228,
                        -10
                      ],
                      "net": 291,
                      "pp": 2.2453703703703707,
                      "right_to_wrong": 995,
                      "wrong_to_right": 1286
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -271,
                    -68
                  ],
                  "directional_pp": [
                    -2.0910493827160495,
                    -0.5246913580246914
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 343,
                  "leave_one_min_pp": 1.4887152777777777,
                  "mean_pp": 1.9174382716049383,
                  "net_correct": 497,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 1983,
                  "wrong_to_right": 2480
                },
                "S_E-F4": {
                  "by_class_net": [
                    255,
                    112,
                    51,
                    -91
                  ],
                  "by_person_directions": [
                    [
                      -11,
                      -15
                    ],
                    [
                      41,
                      -5
                    ],
                    [
                      -109,
                      1
                    ],
                    [
                      -58,
                      -45
                    ],
                    [
                      3,
                      -5
                    ],
                    [
                      -50,
                      15
                    ],
                    [
                      -59,
                      83
                    ],
                    [
                      -41,
                      -42
                    ],
                    [
                      2,
                      -17
                    ]
                  ],
                  "by_person_net": [
                    12,
                    -75,
                    143,
                    93,
                    33,
                    40,
                    -37,
                    99,
                    19
                  ],
                  "by_person_pp": [
                    0.4166666666666667,
                    -2.6041666666666665,
                    4.965277777777778,
                    3.2291666666666665,
                    1.1458333333333333,
                    1.3888888888888888,
                    -1.2847222222222223,
                    3.4375,
                    0.6597222222222222
                  ],
                  "by_seed_directions": [
                    [
                      32,
                      -71
                    ],
                    [
                      -119,
                      109
                    ],
                    [
                      -93,
                      -26
                    ],
                    [
                      -63,
                      -4
                    ],
                    [
                      -39,
                      -38
                    ]
                  ],
                  "by_seed_net": [
                    57,
                    18,
                    103,
                    42,
                    107
                  ],
                  "by_seed_pp": [
                    1.099537037037037,
                    0.3472222222222222,
                    1.9868827160493827,
                    0.8101851851851852,
                    2.064043209876543
                  ],
                  "ci95_person_pp": [
                    -0.2121913580246913,
                    2.739197530864198
                  ],
                  "cross_delta": -312,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -60,
                        -41
                      ],
                      "net": 132,
                      "pp": 1.0185185185185186,
                      "right_to_wrong": 935,
                      "wrong_to_right": 1067
                    },
                    {
                      "directional_count_delta": [
                        -222,
                        11
                      ],
                      "net": 195,
                      "pp": 1.5046296296296295,
                      "right_to_wrong": 990,
                      "wrong_to_right": 1185
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -282,
                    -30
                  ],
                  "directional_pp": [
                    -2.175925925925926,
                    -0.23148148148148148
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 184,
                  "leave_one_min_pp": 0.7986111111111112,
                  "mean_pp": 1.2615740740740742,
                  "net_correct": 327,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 1925,
                  "wrong_to_right": 2252
                },
                "S_E-F_E": {
                  "by_class_net": [
                    215,
                    -131,
                    152,
                    -23
                  ],
                  "by_person_directions": [
                    [
                      -40,
                      1
                    ],
                    [
                      63,
                      -39
                    ],
                    [
                      -120,
                      0
                    ],
                    [
                      54,
                      -123
                    ],
                    [
                      0,
                      -4
                    ],
                    [
                      -24,
                      5
                    ],
                    [
                      -4,
                      11
                    ],
                    [
                      -45,
                      -18
                    ],
                    [
                      11,
                      -43
                    ]
                  ],
                  "by_person_net": [
                    3,
                    -65,
                    130,
                    26,
                    26,
                    21,
                    -21,
                    55,
                    38
                  ],
                  "by_person_pp": [
                    0.10416666666666667,
                    -2.2569444444444446,
                    4.513888888888889,
                    0.9027777777777778,
                    0.9027777777777778,
                    0.7291666666666666,
                    -0.7291666666666666,
                    1.9097222222222223,
                    1.3194444444444444
                  ],
                  "by_seed_directions": [
                    [
                      -34,
                      -15
                    ],
                    [
                      22,
                      -29
                    ],
                    [
                      -109,
                      -18
                    ],
                    [
                      57,
                      -102
                    ],
                    [
                      -41,
                      -46
                    ]
                  ],
                  "by_seed_net": [
                    10,
                    39,
                    95,
                    0,
                    69
                  ],
                  "by_seed_pp": [
                    0.19290123456790123,
                    0.7523148148148148,
                    1.8325617283950617,
                    0.0,
                    1.3310185185185186
                  ],
                  "ci95_person_pp": [
                    -0.29706790123456794,
                    2.01784336419753
                  ],
                  "cross_delta": -315,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        10,
                        -100
                      ],
                      "net": 61,
                      "pp": 0.47067901234567905,
                      "right_to_wrong": 916,
                      "wrong_to_right": 977
                    },
                    {
                      "directional_count_delta": [
                        -115,
                        -110
                      ],
                      "net": 152,
                      "pp": 1.1728395061728396,
                      "right_to_wrong": 966,
                      "wrong_to_right": 1118
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -105,
                    -210
                  ],
                  "directional_pp": [
                    -0.8101851851851852,
                    -1.6203703703703705
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 83,
                  "leave_one_min_pp": 0.3602430555555556,
                  "mean_pp": 0.8217592592592593,
                  "net_correct": 213,
                  "positive_people": 7,
                  "positive_seeds": 4,
                  "right_to_wrong": 1882,
                  "wrong_to_right": 2095
                },
                "S_E-Fa_E": {
                  "by_class_net": [
                    210,
                    102,
                    20,
                    -94
                  ],
                  "by_person_directions": [
                    [
                      -46,
                      4
                    ],
                    [
                      31,
                      -3
                    ],
                    [
                      -61,
                      12
                    ],
                    [
                      -86,
                      68
                    ],
                    [
                      -2,
                      5
                    ],
                    [
                      -54,
                      18
                    ],
                    [
                      -14,
                      35
                    ],
                    [
                      2,
                      -23
                    ],
                    [
                      -17,
                      2
                    ]
                  ],
                  "by_person_net": [
                    49,
                    -4,
                    76,
                    10,
                    20,
                    58,
                    -34,
                    39,
                    24
                  ],
                  "by_person_pp": [
                    1.7013888888888888,
                    -0.1388888888888889,
                    2.638888888888889,
                    0.3472222222222222,
                    0.6944444444444444,
                    2.013888888888889,
                    -1.1805555555555556,
                    1.3541666666666667,
                    0.8333333333333334
                  ],
                  "by_seed_directions": [
                    [
                      -55,
                      -17
                    ],
                    [
                      -124,
                      42
                    ],
                    [
                      -45,
                      32
                    ],
                    [
                      -16,
                      33
                    ],
                    [
                      -7,
                      28
                    ]
                  ],
                  "by_seed_net": [
                    91,
                    111,
                    38,
                    -15,
                    13
                  ],
                  "by_seed_pp": [
                    1.7554012345679013,
                    2.1412037037037037,
                    0.7330246913580247,
                    -0.28935185185185186,
                    0.2507716049382716
                  ],
                  "ci95_person_pp": [
                    0.18904320987654322,
                    1.6165123456790123
                  ],
                  "cross_delta": -129,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -92,
                        44
                      ],
                      "net": 111,
                      "pp": 0.8564814814814815,
                      "right_to_wrong": 926,
                      "wrong_to_right": 1037
                    },
                    {
                      "directional_count_delta": [
                        -155,
                        74
                      ],
                      "net": 127,
                      "pp": 0.9799382716049384,
                      "right_to_wrong": 988,
                      "wrong_to_right": 1115
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -247,
                    118
                  ],
                  "directional_pp": [
                    -1.9058641975308641,
                    0.9104938271604939
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 162,
                  "leave_one_min_pp": 0.703125,
                  "mean_pp": 0.9182098765432098,
                  "net_correct": 238,
                  "positive_people": 7,
                  "positive_seeds": 4,
                  "right_to_wrong": 1914,
                  "wrong_to_right": 2152
                },
                "S_E-M4": {
                  "by_class_net": [
                    107,
                    341,
                    98,
                    182
                  ],
                  "by_person_directions": [
                    [
                      -6,
                      -26
                    ],
                    [
                      60,
                      -108
                    ],
                    [
                      32,
                      7
                    ],
                    [
                      -100,
                      55
                    ],
                    [
                      2,
                      -87
                    ],
                    [
                      -153,
                      22
                    ],
                    [
                      -14,
                      -17
                    ],
                    [
                      -11,
                      53
                    ],
                    [
                      -76,
                      20
                    ]
                  ],
                  "by_person_net": [
                    96,
                    127,
                    10,
                    66,
                    116,
                    184,
                    73,
                    -14,
                    70
                  ],
                  "by_person_pp": [
                    3.3333333333333335,
                    4.409722222222222,
                    0.3472222222222222,
                    2.2916666666666665,
                    4.027777777777778,
                    6.388888888888889,
                    2.5347222222222223,
                    -0.4861111111111111,
                    2.4305555555555554
                  ],
                  "by_seed_directions": [
                    [
                      -76,
                      -5
                    ],
                    [
                      -68,
                      37
                    ],
                    [
                      -44,
                      -52
                    ],
                    [
                      -27,
                      -41
                    ],
                    [
                      -51,
                      -20
                    ]
                  ],
                  "by_seed_net": [
                    146,
                    113,
                    161,
                    116,
                    192
                  ],
                  "by_seed_pp": [
                    2.816358024691358,
                    2.179783950617284,
                    3.10570987654321,
                    2.2376543209876543,
                    3.7037037037037037
                  ],
                  "ci95_person_pp": [
                    1.539351851851852,
                    4.070216049382717
                  ],
                  "cross_delta": -347,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -79,
                        -71
                      ],
                      "net": 299,
                      "pp": 2.307098765432099,
                      "right_to_wrong": 997,
                      "wrong_to_right": 1296
                    },
                    {
                      "directional_count_delta": [
                        -187,
                        -10
                      ],
                      "net": 429,
                      "pp": 3.3101851851851856,
                      "right_to_wrong": 996,
                      "wrong_to_right": 1425
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -266,
                    -81
                  ],
                  "directional_pp": [
                    -2.052469135802469,
                    -0.625
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 544,
                  "leave_one_min_pp": 2.361111111111111,
                  "mean_pp": 2.808641975308642,
                  "net_correct": 728,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 1993,
                  "wrong_to_right": 2721
                },
                "S_E-S": {
                  "by_class_net": [
                    90,
                    140,
                    -47,
                    -11
                  ],
                  "by_person_directions": [
                    [
                      -17,
                      -9
                    ],
                    [
                      -36,
                      58
                    ],
                    [
                      -31,
                      8
                    ],
                    [
                      16,
                      -10
                    ],
                    [
                      -7,
                      74
                    ],
                    [
                      -51,
                      21
                    ],
                    [
                      -27,
                      23
                    ],
                    [
                      -70,
                      27
                    ],
                    [
                      -47,
                      15
                    ]
                  ],
                  "by_person_net": [
                    25,
                    -47,
                    8,
                    15,
                    -59,
                    50,
                    29,
                    86,
                    65
                  ],
                  "by_person_pp": [
                    0.8680555555555556,
                    -1.6319444444444444,
                    0.2777777777777778,
                    0.5208333333333334,
                    -2.048611111111111,
                    1.7361111111111112,
                    1.0069444444444444,
                    2.986111111111111,
                    2.2569444444444446
                  ],
                  "by_seed_directions": [
                    [
                      -2,
                      22
                    ],
                    [
                      -110,
                      112
                    ],
                    [
                      -75,
                      30
                    ],
                    [
                      -40,
                      55
                    ],
                    [
                      -43,
                      -12
                    ]
                  ],
                  "by_seed_net": [
                    -4,
                    37,
                    40,
                    -1,
                    100
                  ],
                  "by_seed_pp": [
                    -0.07716049382716049,
                    0.7137345679012346,
                    0.7716049382716049,
                    -0.019290123456790122,
                    1.9290123456790123
                  ],
                  "ci95_person_pp": [
                    -0.3472222222222222,
                    1.6473765432098766
                  ],
                  "cross_delta": -63,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -127,
                        88
                      ],
                      "net": 135,
                      "pp": 1.0416666666666665,
                      "right_to_wrong": 657,
                      "wrong_to_right": 792
                    },
                    {
                      "directional_count_delta": [
                        -143,
                        119
                      ],
                      "net": 37,
                      "pp": 0.2854938271604938,
                      "right_to_wrong": 784,
                      "wrong_to_right": 821
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    -270,
                    207
                  ],
                  "directional_pp": [
                    -2.0833333333333335,
                    1.5972222222222223
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 86,
                  "leave_one_min_pp": 0.3732638888888889,
                  "mean_pp": 0.6635802469135802,
                  "net_correct": 172,
                  "positive_people": 7,
                  "positive_seeds": 3,
                  "right_to_wrong": 1441,
                  "wrong_to_right": 1613
                },
                "S_E-S4": {
                  "by_class_net": [
                    30,
                    104,
                    -91,
                    -3
                  ],
                  "by_person_directions": [
                    [
                      -8,
                      -1
                    ],
                    [
                      -24,
                      40
                    ],
                    [
                      -30,
                      11
                    ],
                    [
                      31,
                      -41
                    ],
                    [
                      -3,
                      54
                    ],
                    [
                      -43,
                      20
                    ],
                    [
                      -23,
                      37
                    ],
                    [
                      -49,
                      34
                    ],
                    [
                      -36,
                      23
                    ]
                  ],
                  "by_person_net": [
                    3,
                    -31,
                    6,
                    7,
                    -51,
                    42,
                    -14,
                    41,
                    37
                  ],
                  "by_person_pp": [
                    0.10416666666666667,
                    -1.0763888888888888,
                    0.20833333333333334,
                    0.24305555555555555,
                    -1.7708333333333333,
                    1.4583333333333333,
                    -0.4861111111111111,
                    1.4236111111111112,
                    1.2847222222222223
                  ],
                  "by_seed_directions": [
                    [
                      5,
                      11
                    ],
                    [
                      -86,
                      111
                    ],
                    [
                      -77,
                      32
                    ],
                    [
                      -13,
                      53
                    ],
                    [
                      -14,
                      -30
                    ]
                  ],
                  "by_seed_net": [
                    -23,
                    -11,
                    31,
                    -35,
                    78
                  ],
                  "by_seed_pp": [
                    -0.44367283950617287,
                    -0.21219135802469136,
                    0.5979938271604939,
                    -0.6751543209876543,
                    1.5046296296296295
                  ],
                  "ci95_person_pp": [
                    -0.5439814814814814,
                    0.8333333333333334
                  ],
                  "cross_delta": -8,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -91,
                        88
                      ],
                      "net": 53,
                      "pp": 0.40895061728395066,
                      "right_to_wrong": 598,
                      "wrong_to_right": 651
                    },
                    {
                      "directional_count_delta": [
                        -94,
                        89
                      ],
                      "net": -13,
                      "pp": -0.10030864197530864,
                      "right_to_wrong": 725,
                      "wrong_to_right": 712
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    -185,
                    177
                  ],
                  "directional_pp": [
                    -1.4274691358024691,
                    1.3657407407407407
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -2,
                  "leave_one_min_pp": -0.008680555555555556,
                  "mean_pp": 0.15432098765432098,
                  "net_correct": 40,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "right_to_wrong": 1323,
                  "wrong_to_right": 1363
                }
              },
              "dataset": "BNCI2014001",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "F": {
                    "selected": {
                      "gradient_l2": 27.74197646247016,
                      "train_acc": 0.8103502415458935,
                      "train_loss": 2.0068530394656445,
                      "val_acc": 0.7805076628352489,
                      "val_ce_original": 0.6175867082896055
                    },
                    "selected_epoch_median": 88.0,
                    "spikes": {
                      "fit-F-BNCI2014001-seed0-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          94
                        ]
                      },
                      "fit-F-BNCI2014001-seed0-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          78
                        ]
                      },
                      "fit-F-BNCI2014001-seed0-outer4": {
                        "train_loss": [],
                        "val_ce_original": [
                          55,
                          62
                        ]
                      },
                      "fit-F-BNCI2014001-seed1-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          30
                        ]
                      },
                      "fit-F-BNCI2014001-seed2-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          93
                        ]
                      },
                      "fit-F-BNCI2014001-seed3-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          88
                        ]
                      },
                      "fit-F-BNCI2014001-seed3-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          28,
                          65
                        ]
                      },
                      "fit-F-BNCI2014001-seed3-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          92
                        ]
                      },
                      "fit-F-BNCI2014001-seed4-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          60,
                          63
                        ]
                      },
                      "fit-F-BNCI2014001-seed4-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          61,
                          68,
                          76
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.620291091071245,
                        "train_acc": 0.583661231884058,
                        "train_loss": 3.9734124351141555,
                        "val_acc": 0.6015972222222222,
                        "val_ce_original": 0.9825090351634558
                      },
                      "11-20": {
                        "gradient_l2": 32.13572547488742,
                        "train_acc": 0.7049728260869565,
                        "train_loss": 3.005310081650015,
                        "val_acc": 0.6952849616858238,
                        "val_ce_original": 0.7892822234586434
                      },
                      "21-30": {
                        "gradient_l2": 31.244200837877063,
                        "train_acc": 0.7429704106280192,
                        "train_loss": 2.6551948006947836,
                        "val_acc": 0.7114511494252874,
                        "val_ce_original": 0.7578923305824952
                      },
                      "81-90": {
                        "gradient_l2": 27.62231102201674,
                        "train_acc": 0.8108659420289857,
                        "train_loss": 2.0042551976031264,
                        "val_acc": 0.7352083333333334,
                        "val_ce_original": 0.7335357976644128
                      },
                      "91-100": {
                        "gradient_l2": 27.177137338850237,
                        "train_acc": 0.8153701690821257,
                        "train_loss": 1.9560569660896545,
                        "val_acc": 0.7402897509578543,
                        "val_ce_original": 0.7201274432716547
                      }
                    }
                  },
                  "F_E": {
                    "selected": {
                      "gradient_l2": 26.57864066229926,
                      "train_acc": 0.8064613526570048,
                      "train_loss": 2.054435557971969,
                      "val_acc": 0.7962883141762451,
                      "val_ce_original": 0.5780264962933681
                    },
                    "selected_epoch_median": 94.0,
                    "spikes": {
                      "fit-F_E-BNCI2014001-seed0-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          55
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed1-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          89,
                          95
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed2-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          64
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed2-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          56
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed2-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          44,
                          57,
                          69,
                          83
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed3-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          69
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed3-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          27
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed3-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          96
                        ]
                      },
                      "fit-F_E-BNCI2014001-seed4-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          24,
                          69
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.167290666368274,
                        "train_acc": 0.5881521739130435,
                        "train_loss": 3.95218645687761,
                        "val_acc": 0.6149497126436781,
                        "val_ce_original": 0.9603640136100628
                      },
                      "11-20": {
                        "gradient_l2": 30.421173379686145,
                        "train_acc": 0.7041358695652173,
                        "train_loss": 3.030821944804028,
                        "val_acc": 0.708551245210728,
                        "val_ce_original": 0.7598729139213208
                      },
                      "21-30": {
                        "gradient_l2": 29.203918431599927,
                        "train_acc": 0.7396606280193236,
                        "train_loss": 2.701811647031499,
                        "val_acc": 0.7205244252873565,
                        "val_ce_original": 0.735862581189032
                      },
                      "81-90": {
                        "gradient_l2": 26.015814571380613,
                        "train_acc": 0.8046696859903383,
                        "train_loss": 2.0808967018675526,
                        "val_acc": 0.7530268199233715,
                        "val_ce_original": 0.6805622267204302
                      },
                      "91-100": {
                        "gradient_l2": 25.65186762068007,
                        "train_acc": 0.8088514492753623,
                        "train_loss": 2.0348061774083024,
                        "val_acc": 0.761139846743295,
                        "val_ce_original": 0.6500744107939579
                      }
                    }
                  },
                  "Fa_E": {
                    "selected": {
                      "gradient_l2": 21.339998224046496,
                      "train_acc": 0.7966545893719807,
                      "train_loss": 2.4177939164227453,
                      "val_acc": 0.7996886973180076,
                      "val_ce_original": 0.5724563670599903
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {
                      "fit-Fa_E-BNCI2014001-seed0-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          58,
                          78
                        ]
                      },
                      "fit-Fa_E-BNCI2014001-seed3-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          40
                        ]
                      },
                      "fit-Fa_E-BNCI2014001-seed3-outer4": {
                        "train_loss": [],
                        "val_ce_original": [
                          82
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 21.06814915339152,
                        "train_acc": 0.5898109903381642,
                        "train_loss": 4.135158626074078,
                        "val_acc": 0.6217935823754789,
                        "val_ce_original": 0.9467342237410722
                      },
                      "11-20": {
                        "gradient_l2": 23.356508668263753,
                        "train_acc": 0.7001902173913044,
                        "train_loss": 3.3196696308015405,
                        "val_acc": 0.7118965517241379,
                        "val_ce_original": 0.75587893000797
                      },
                      "21-30": {
                        "gradient_l2": 22.22286396662394,
                        "train_acc": 0.7318182367149758,
                        "train_loss": 3.04541655044446,
                        "val_acc": 0.7365996168582376,
                        "val_ce_original": 0.6967466295957566
                      },
                      "81-90": {
                        "gradient_l2": 21.375137632158065,
                        "train_acc": 0.7956950483091788,
                        "train_loss": 2.433804591058314,
                        "val_acc": 0.7763409961685825,
                        "val_ce_original": 0.6078339341128314
                      },
                      "91-100": {
                        "gradient_l2": 20.962198062472876,
                        "train_acc": 0.8004082125603864,
                        "train_loss": 2.381027138077893,
                        "val_acc": 0.7770090996168583,
                        "val_ce_original": 0.6091966896421379
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 23.14633649190267,
                      "train_acc": 0.75987922705314,
                      "train_loss": 2.551925668131803,
                      "val_acc": 0.7797653256704982,
                      "val_ce_original": 0.6346486545492103
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 17.957318636576336,
                        "train_acc": 0.5487095410628019,
                        "train_loss": 4.260313439149965,
                        "val_acc": 0.5932495210727969,
                        "val_ce_original": 1.010930342996562
                      },
                      "11-20": {
                        "gradient_l2": 20.86677038192749,
                        "train_acc": 0.6576038647342994,
                        "train_loss": 3.463584148765068,
                        "val_acc": 0.6877322796934867,
                        "val_ce_original": 0.8195606204447924
                      },
                      "21-30": {
                        "gradient_l2": 20.371620544857453,
                        "train_acc": 0.6875042270531401,
                        "train_loss": 3.196174379943431,
                        "val_acc": 0.7136925287356322,
                        "val_ce_original": 0.7601444968338366
                      },
                      "81-90": {
                        "gradient_l2": 20.303944928910994,
                        "train_acc": 0.7583230676328502,
                        "train_loss": 2.5768462700268318,
                        "val_acc": 0.7573874521072798,
                        "val_ce_original": 0.6573733783275993
                      },
                      "91-100": {
                        "gradient_l2": 20.220648846096463,
                        "train_acc": 0.7631268115942029,
                        "train_loss": 2.5227817670093184,
                        "val_acc": 0.7618534482758622,
                        "val_ce_original": 0.6471535718374781
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 25.966647720336915,
                      "train_acc": 0.8022222222222224,
                      "train_loss": 2.0930299131806325,
                      "val_acc": 0.7869492337164752,
                      "val_ce_original": 0.5902602988040005
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.611990267435704,
                        "train_acc": 0.5797506038647344,
                        "train_loss": 4.010963400031415,
                        "val_acc": 0.6024904214559387,
                        "val_ce_original": 0.9803745325141482
                      },
                      "11-20": {
                        "gradient_l2": 31.982071673075357,
                        "train_acc": 0.6988605072463767,
                        "train_loss": 3.0678465575048293,
                        "val_acc": 0.6992313218390804,
                        "val_ce_original": 0.7743035312891006
                      },
                      "21-30": {
                        "gradient_l2": 30.138527637057834,
                        "train_acc": 0.7329154589371981,
                        "train_loss": 2.7495418218771617,
                        "val_acc": 0.7264535440613026,
                        "val_ce_original": 0.7073971485959158
                      },
                      "81-90": {
                        "gradient_l2": 26.426413658989805,
                        "train_acc": 0.7983073671497584,
                        "train_loss": 2.1288076383355024,
                        "val_acc": 0.7709889846743294,
                        "val_ce_original": 0.609547726723883
                      },
                      "91-100": {
                        "gradient_l2": 25.421289507548014,
                        "train_acc": 0.8027512077294686,
                        "train_loss": 2.0793830387208656,
                        "val_acc": 0.7737308429118774,
                        "val_ce_original": 0.6016997208396594
                      }
                    }
                  },
                  "S_E": {
                    "selected": {
                      "gradient_l2": 24.169544707404242,
                      "train_acc": 0.7977294685990338,
                      "train_loss": 2.148679133530321,
                      "val_acc": 0.7975095785440612,
                      "val_ce_original": 0.5715358697043524
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.225856857299803,
                        "train_acc": 0.5874788647342996,
                        "train_loss": 3.9614890638987226,
                        "val_acc": 0.6152035440613026,
                        "val_ce_original": 0.9592862154554437
                      },
                      "11-20": {
                        "gradient_l2": 29.749647873772513,
                        "train_acc": 0.6999679951690821,
                        "train_loss": 3.064874914217726,
                        "val_acc": 0.7090636973180077,
                        "val_ce_original": 0.7566883722146353
                      },
                      "21-30": {
                        "gradient_l2": 28.157594850328234,
                        "train_acc": 0.7329824879227054,
                        "train_loss": 2.767151061963304,
                        "val_acc": 0.7373587164750959,
                        "val_ce_original": 0.6897129402889145
                      },
                      "81-90": {
                        "gradient_l2": 25.00277649561564,
                        "train_acc": 0.7955712560386473,
                        "train_loss": 2.1720359545055477,
                        "val_acc": 0.7808357279693486,
                        "val_ce_original": 0.5853327257953309
                      },
                      "91-100": {
                        "gradient_l2": 23.96231040318807,
                        "train_acc": 0.7998520531400966,
                        "train_loss": 2.122646898172824,
                        "val_acc": 0.7843702107279692,
                        "val_ce_original": 0.5765223116819506
                      }
                    }
                  }
                }
              },
              "interactions": {
                "deleted_scores": {
                  "by_person_net": [
                    -21,
                    -34,
                    6,
                    -12,
                    -18,
                    22,
                    43,
                    -10,
                    -14
                  ],
                  "by_person_pp": [
                    -0.7291666666666666,
                    -1.1805555555555556,
                    0.20833333333333334,
                    -0.4166666666666667,
                    -0.625,
                    0.7638888888888888,
                    1.4930555555555556,
                    -0.3472222222222222,
                    -0.4861111111111111
                  ],
                  "by_seed_net": [
                    -46,
                    4,
                    -4,
                    -5,
                    13
                  ],
                  "by_seed_pp": [
                    -0.8873456790123457,
                    0.07716049382716049,
                    -0.07716049382716049,
                    -0.09645061728395062,
                    0.2507716049382716
                  ],
                  "ci95_person_pp": [
                    -0.617283950617284,
                    0.3973765432098765
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -81,
                  "leave_one_min_pp": -0.3515625,
                  "mean_pp": -0.14660493827160495,
                  "net_correct": -38,
                  "positive_people": 3,
                  "positive_seeds": 2
                },
                "relearning_after_deletion": {
                  "by_person_net": [
                    -6,
                    -21,
                    -7,
                    -60,
                    -58,
                    23,
                    2,
                    -3,
                    56
                  ],
                  "by_person_pp": [
                    -0.20833333333333334,
                    -0.7291666666666666,
                    -0.24305555555555555,
                    -2.0833333333333335,
                    -2.013888888888889,
                    0.7986111111111112,
                    0.06944444444444445,
                    -0.10416666666666667,
                    1.9444444444444444
                  ],
                  "by_seed_net": [
                    -70,
                    10,
                    23,
                    -77,
                    40
                  ],
                  "by_seed_pp": [
                    -1.3503086419753085,
                    0.19290123456790123,
                    0.44367283950617287,
                    -1.4853395061728396,
                    0.7716049382716049
                  ],
                  "ci95_person_pp": [
                    -1.057098765432099,
                    0.49778163580246776
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -130,
                  "leave_one_min_pp": -0.5642361111111112,
                  "mean_pp": -0.2854938271604938,
                  "net_correct": -74,
                  "positive_people": 3,
                  "positive_seeds": 3
                },
                "trained_support": {
                  "by_person_net": [
                    -27,
                    -55,
                    -1,
                    -72,
                    -76,
                    45,
                    45,
                    -13,
                    42
                  ],
                  "by_person_pp": [
                    -0.9375,
                    -1.9097222222222223,
                    -0.034722222222222224,
                    -2.5,
                    -2.638888888888889,
                    1.5625,
                    1.5625,
                    -0.4513888888888889,
                    1.4583333333333333
                  ],
                  "by_seed_net": [
                    -116,
                    14,
                    19,
                    -82,
                    53
                  ],
                  "by_seed_pp": [
                    -2.2376543209876543,
                    0.2700617283950617,
                    0.36651234567901236,
                    -1.5817901234567902,
                    1.0223765432098766
                  ],
                  "ci95_person_pp": [
                    -1.4814814814814816,
                    0.628858024691358
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -157,
                  "leave_one_min_pp": -0.6814236111111112,
                  "mean_pp": -0.43209876543209874,
                  "net_correct": -112,
                  "positive_people": 3,
                  "positive_seeds": 3
                }
              },
              "marker": "S4 and F4 use fixed S and F checkpoints; no refit or window selection",
              "n_people": 9,
              "paired_judgments": 25920,
              "parameters": {
                "F": 9796,
                "F_E": 8772,
                "Fa_E": 8772,
                "M4": 7748,
                "S": 9796,
                "S_E": 8772
              },
              "profiles": {
                "F": {
                  "accuracy_by_person_pct": [
                    65.90277777777777,
                    53.22916666666667,
                    73.19444444444446,
                    51.944444444444436,
                    48.923611111111114,
                    50.69444444444444,
                    71.04166666666667,
                    68.12499999999999,
                    63.61111111111111
                  ],
                  "accuracy_by_seed_pct": [
                    60.59027777777778,
                    61.78626543209877,
                    60.20447530864197,
                    60.37808641975309,
                    60.7445987654321
                  ],
                  "accuracy_pct": 60.74074074074074,
                  "brier": 0.555327456055562,
                  "correct": 15744,
                  "correct_by_person_seed": [
                    [
                      367,
                      380,
                      387,
                      387,
                      377
                    ],
                    [
                      298,
                      302,
                      305,
                      304,
                      324
                    ],
                    [
                      417,
                      454,
                      418,
                      394,
                      425
                    ],
                    [
                      303,
                      292,
                      292,
                      311,
                      298
                    ],
                    [
                      260,
                      292,
                      283,
                      284,
                      290
                    ],
                    [
                      313,
                      300,
                      269,
                      280,
                      298
                    ],
                    [
                      413,
                      429,
                      412,
                      404,
                      388
                    ],
                    [
                      401,
                      400,
                      390,
                      391,
                      380
                    ],
                    [
                      369,
                      354,
                      365,
                      375,
                      369
                    ]
                  ],
                  "days_T_E_pct": [
                    61.8287037037037,
                    59.65277777777778
                  ],
                  "log_loss": 1.1869868924923823,
                  "pair_auc_pct": {
                    "0-1": 91.90897205075446,
                    "0-2": 90.54494598765433,
                    "0-3": 93.39731224279836,
                    "1-2": 89.48141718106996,
                    "1-3": 89.28412208504801,
                    "2-3": 91.43261316872427
                  },
                  "pooled_confusion": [
                    [
                      3904,
                      737,
                      1022,
                      817
                    ],
                    [
                      614,
                      3953,
                      1090,
                      823
                    ],
                    [
                      835,
                      910,
                      4034,
                      701
                    ],
                    [
                      692,
                      1075,
                      860,
                      3853
                    ]
                  ],
                  "pooled_kappa": 0.4765432098765432,
                  "pooled_macro_f1_pct": 60.76619699018442,
                  "recall_pct": [
                    60.24691358024692,
                    61.00308641975308,
                    62.25308641975309,
                    59.45987654320988
                  ]
                },
                "F4": {
                  "accuracy_by_person_pct": [
                    67.39583333333333,
                    53.85416666666667,
                    73.05555555555556,
                    52.63888888888889,
                    49.270833333333336,
                    50.208333333333336,
                    71.04166666666667,
                    70.03472222222223,
                    65.06944444444444
                  ],
                  "accuracy_by_seed_pct": [
                    61.84413580246913,
                    62.635030864197525,
                    60.455246913580254,
                    61.1304012345679,
                    60.918209876543216
                  ],
                  "accuracy_pct": 61.3966049382716,
                  "brier": 0.5428026265006987,
                  "correct": 15914,
                  "correct_by_person_seed": [
                    [
                      373,
                      391,
                      388,
                      399,
                      390
                    ],
                    [
                      309,
                      310,
                      300,
                      315,
                      317
                    ],
                    [
                      416,
                      453,
                      414,
                      400,
                      421
                    ],
                    [
                      319,
                      296,
                      297,
                      313,
                      291
                    ],
                    [
                      270,
                      285,
                      283,
                      286,
                      295
                    ],
                    [
                      305,
                      309,
                      261,
                      281,
                      290
                    ],
                    [
                      414,
                      425,
                      415,
                      399,
                      393
                    ],
                    [
                      421,
                      411,
                      400,
                      397,
                      388
                    ],
                    [
                      379,
                      367,
                      376,
                      379,
                      373
                    ]
                  ],
                  "days_T_E_pct": [
                    62.39969135802469,
                    60.39351851851852
                  ],
                  "log_loss": 1.1535493232548424,
                  "pair_auc_pct": {
                    "0-1": 92.33742712620028,
                    "0-2": 91.05291923868313,
                    "0-3": 93.80508401920439,
                    "1-2": 90.32214506172839,
                    "1-3": 89.78041409465021,
                    "2-3": 92.08086848422496
                  },
                  "pooled_confusion": [
                    [
                      3925,
                      716,
                      1041,
                      798
                    ],
                    [
                      581,
                      3975,
                      1113,
                      811
                    ],
                    [
                      818,
                      899,
                      4098,
                      665
                    ],
                    [
                      687,
                      1070,
                      807,
                      3916
                    ]
                  ],
                  "pooled_kappa": 0.4852880658436214,
                  "pooled_macro_f1_pct": 61.42476802919652,
                  "recall_pct": [
                    60.57098765432099,
                    61.342592592592595,
                    63.24074074074074,
                    60.432098765432094
                  ]
                },
                "F_E": {
                  "accuracy_by_person_pct": [
                    67.70833333333334,
                    53.506944444444436,
                    73.50694444444444,
                    54.96527777777778,
                    49.513888888888886,
                    50.86805555555556,
                    70.48611111111111,
                    71.5625,
                    64.40972222222221
                  ],
                  "accuracy_by_seed_pct": [
                    62.75077160493827,
                    62.229938271604944,
                    60.60956790123456,
                    61.94058641975309,
                    61.65123456790123
                  ],
                  "accuracy_pct": 61.836419753086425,
                  "brier": 0.5368756369964678,
                  "correct": 16028,
                  "correct_by_person_seed": [
                    [
                      384,
                      395,
                      391,
                      393,
                      387
                    ],
                    [
                      304,
                      296,
                      306,
                      316,
                      319
                    ],
                    [
                      428,
                      460,
                      428,
                      402,
                      399
                    ],
                    [
                      322,
                      319,
                      295,
                      332,
                      315
                    ],
                    [
                      294,
                      270,
                      278,
                      291,
                      293
                    ],
                    [
                      312,
                      299,
                      276,
                      301,
                      277
                    ],
                    [
                      416,
                      408,
                      406,
                      393,
                      407
                    ],
                    [
                      426,
                      409,
                      397,
                      418,
                      411
                    ],
                    [
                      367,
                      370,
                      365,
                      365,
                      388
                    ]
                  ],
                  "days_T_E_pct": [
                    62.94753086419753,
                    60.7253086419753
                  ],
                  "log_loss": 1.1282352800992341,
                  "pair_auc_pct": {
                    "0-1": 92.60973936899863,
                    "0-2": 91.01755401234568,
                    "0-3": 93.76189557613168,
                    "1-2": 90.43413494513032,
                    "1-3": 89.8167438271605,
                    "2-3": 91.87135631001372
                  },
                  "pooled_confusion": [
                    [
                      3965,
                      719,
                      1031,
                      765
                    ],
                    [
                      472,
                      4218,
                      1032,
                      758
                    ],
                    [
                      900,
                      918,
                      3997,
                      665
                    ],
                    [
                      750,
                      1086,
                      796,
                      3848
                    ]
                  ],
                  "pooled_kappa": 0.49115226337448564,
                  "pooled_macro_f1_pct": 61.84769916892115,
                  "recall_pct": [
                    61.18827160493827,
                    65.0925925925926,
                    61.6820987654321,
                    59.38271604938271
                  ]
                },
                "Fa_E": {
                  "accuracy_by_person_pct": [
                    66.11111111111111,
                    51.388888888888886,
                    75.38194444444444,
                    55.52083333333333,
                    49.722222222222214,
                    49.583333333333336,
                    70.93750000000001,
                    72.11805555555554,
                    64.89583333333333
                  ],
                  "accuracy_by_seed_pct": [
                    61.18827160493827,
                    60.84104938271605,
                    61.70910493827161,
                    62.229938271604944,
                    62.731481481481474
                  ],
                  "accuracy_pct": 61.73996913580246,
                  "brier": 0.533556646628088,
                  "correct": 16003,
                  "correct_by_person_seed": [
                    [
                      377,
                      363,
                      388,
                      390,
                      386
                    ],
                    [
                      280,
                      305,
                      290,
                      303,
                      302
                    ],
                    [
                      429,
                      398,
                      451,
                      446,
                      447
                    ],
                    [
                      311,
                      309,
                      329,
                      336,
                      314
                    ],
                    [
                      301,
                      292,
                      285,
                      267,
                      287
                    ],
                    [
                      264,
                      297,
                      276,
                      282,
                      309
                    ],
                    [
                      407,
                      409,
                      405,
                      413,
                      409
                    ],
                    [
                      412,
                      410,
                      402,
                      432,
                      421
                    ],
                    [
                      391,
                      371,
                      373,
                      357,
                      377
                    ]
                  ],
                  "days_T_E_pct": [
                    62.561728395061735,
                    60.91820987654321
                  ],
                  "log_loss": 1.1042772580838274,
                  "pair_auc_pct": {
                    "0-1": 91.95033864883402,
                    "0-2": 91.05334790809327,
                    "0-3": 93.55731310013718,
                    "1-2": 90.37508573388203,
                    "1-3": 89.76423182441701,
                    "2-3": 91.5542481138546
                  },
                  "pooled_confusion": [
                    [
                      3970,
                      728,
                      1061,
                      721
                    ],
                    [
                      549,
                      3985,
                      1131,
                      815
                    ],
                    [
                      874,
                      776,
                      4129,
                      701
                    ],
                    [
                      698,
                      978,
                      885,
                      3919
                    ]
                  ],
                  "pooled_kappa": 0.48986625514403287,
                  "pooled_macro_f1_pct": 61.77201552498989,
                  "recall_pct": [
                    61.26543209876543,
                    61.49691358024691,
                    63.71913580246914,
                    60.4783950617284
                  ]
                },
                "M4": {
                  "accuracy_by_person_pct": [
                    64.47916666666667,
                    46.84027777777778,
                    77.67361111111111,
                    53.57638888888889,
                    46.388888888888886,
                    45.20833333333333,
                    67.22222222222221,
                    73.95833333333334,
                    63.298611111111114
                  ],
                  "accuracy_by_seed_pct": [
                    60.12731481481482,
                    60.802469135802475,
                    59.336419753086425,
                    59.70293209876544,
                    59.27854938271605
                  ],
                  "accuracy_pct": 59.84953703703704,
                  "brier": 0.5522514931635314,
                  "correct": 15513,
                  "correct_by_person_seed": [
                    [
                      361,
                      384,
                      362,
                      377,
                      373
                    ],
                    [
                      265,
                      283,
                      271,
                      255,
                      275
                    ],
                    [
                      454,
                      461,
                      471,
                      431,
                      420
                    ],
                    [
                      317,
                      313,
                      281,
                      307,
                      325
                    ],
                    [
                      271,
                      274,
                      256,
                      273,
                      262
                    ],
                    [
                      262,
                      268,
                      262,
                      254,
                      256
                    ],
                    [
                      389,
                      385,
                      371,
                      393,
                      398
                    ],
                    [
                      435,
                      411,
                      430,
                      441,
                      413
                    ],
                    [
                      363,
                      373,
                      372,
                      364,
                      351
                    ]
                  ],
                  "days_T_E_pct": [
                    61.111111111111114,
                    58.58796296296296
                  ],
                  "log_loss": 1.1291488393998714,
                  "pair_auc_pct": {
                    "0-1": 90.47057184499315,
                    "0-2": 90.6895147462277,
                    "0-3": 92.64992712620027,
                    "1-2": 89.32227366255144,
                    "1-3": 89.08189729080934,
                    "2-3": 89.46598508230453
                  },
                  "pooled_confusion": [
                    [
                      4073,
                      705,
                      1004,
                      698
                    ],
                    [
                      689,
                      3746,
                      1209,
                      836
                    ],
                    [
                      934,
                      798,
                      4051,
                      697
                    ],
                    [
                      828,
                      965,
                      1044,
                      3643
                    ]
                  ],
                  "pooled_kappa": 0.4646604938271605,
                  "pooled_macro_f1_pct": 59.85009115871514,
                  "recall_pct": [
                    62.854938271604944,
                    57.80864197530864,
                    62.51543209876543,
                    56.21913580246913
                  ]
                },
                "S": {
                  "accuracy_by_person_pct": [
                    66.94444444444446,
                    52.88194444444445,
                    77.74305555555556,
                    55.34722222222223,
                    52.46527777777777,
                    49.861111111111114,
                    68.75,
                    70.48611111111111,
                    63.47222222222223
                  ],
                  "accuracy_by_seed_pct": [
                    63.020833333333336,
                    62.268518518518526,
                    61.67052469135803,
                    61.95987654320988,
                    61.05324074074075
                  ],
                  "accuracy_pct": 61.994598765432094,
                  "brier": 0.539304737656143,
                  "correct": 16069,
                  "correct_by_person_seed": [
                    [
                      381,
                      383,
                      392,
                      396,
                      376
                    ],
                    [
                      290,
                      308,
                      309,
                      302,
                      314
                    ],
                    [
                      447,
                      455,
                      432,
                      461,
                      444
                    ],
                    [
                      342,
                      316,
                      316,
                      315,
                      305
                    ],
                    [
                      310,
                      290,
                      309,
                      292,
                      310
                    ],
                    [
                      316,
                      296,
                      271,
                      286,
                      267
                    ],
                    [
                      415,
                      410,
                      381,
                      386,
                      388
                    ],
                    [
                      411,
                      407,
                      410,
                      407,
                      395
                    ],
                    [
                      355,
                      363,
                      377,
                      367,
                      366
                    ]
                  ],
                  "days_T_E_pct": [
                    62.376543209876544,
                    61.61265432098766
                  ],
                  "log_loss": 1.132956338718424,
                  "pair_auc_pct": {
                    "0-1": 92.79042352537724,
                    "0-2": 91.32190929355282,
                    "0-3": 93.44853823731138,
                    "1-2": 90.10663151577504,
                    "1-3": 89.23386059670781,
                    "2-3": 90.87984396433471
                  },
                  "pooled_confusion": [
                    [
                      4090,
                      606,
                      933,
                      851
                    ],
                    [
                      566,
                      3947,
                      1134,
                      833
                    ],
                    [
                      713,
                      840,
                      4196,
                      731
                    ],
                    [
                      712,
                      972,
                      960,
                      3836
                    ]
                  ],
                  "pooled_kappa": 0.49326131687242797,
                  "pooled_macro_f1_pct": 62.02060963817062,
                  "recall_pct": [
                    63.117283950617285,
                    60.910493827160494,
                    64.75308641975307,
                    59.19753086419753
                  ]
                },
                "S4": {
                  "accuracy_by_person_pct": [
                    67.70833333333334,
                    52.326388888888886,
                    77.8125,
                    55.62499999999999,
                    52.18750000000001,
                    50.138888888888886,
                    70.24305555555556,
                    72.04861111111111,
                    64.44444444444444
                  ],
                  "accuracy_by_seed_pct": [
                    63.38734567901234,
                    63.19444444444444,
                    61.84413580246913,
                    62.61574074074075,
                    61.47762345679012
                  ],
                  "accuracy_pct": 62.50385802469136,
                  "brier": 0.5299139613320936,
                  "correct": 16201,
                  "correct_by_person_seed": [
                    [
                      389,
                      398,
                      380,
                      402,
                      381
                    ],
                    [
                      293,
                      303,
                      302,
                      301,
                      308
                    ],
                    [
                      448,
                      463,
                      434,
                      455,
                      441
                    ],
                    [
                      339,
                      309,
                      322,
                      319,
                      313
                    ],
                    [
                      305,
                      293,
                      309,
                      288,
                      308
                    ],
                    [
                      314,
                      298,
                      274,
                      289,
                      269
                    ],
                    [
                      417,
                      421,
                      393,
                      399,
                      393
                    ],
                    [
                      417,
                      422,
                      411,
                      417,
                      408
                    ],
                    [
                      364,
                      369,
                      381,
                      376,
                      366
                    ]
                  ],
                  "days_T_E_pct": [
                    63.00925925925925,
                    61.998456790123456
                  ],
                  "log_loss": 1.1092985833619795,
                  "pair_auc_pct": {
                    "0-1": 93.15682870370371,
                    "0-2": 91.53002829218107,
                    "0-3": 93.75750171467764,
                    "1-2": 90.9127443415638,
                    "1-3": 89.54314557613169,
                    "2-3": 91.41964591906722
                  },
                  "pooled_confusion": [
                    [
                      4150,
                      595,
                      932,
                      803
                    ],
                    [
                      566,
                      3983,
                      1128,
                      803
                    ],
                    [
                      736,
                      805,
                      4240,
                      699
                    ],
                    [
                      726,
                      1000,
                      926,
                      3828
                    ]
                  ],
                  "pooled_kappa": 0.5000514403292181,
                  "pooled_macro_f1_pct": 62.517684444927255,
                  "recall_pct": [
                    64.0432098765432,
                    61.46604938271605,
                    65.4320987654321,
                    59.074074074074076
                  ]
                },
                "S_E": {
                  "accuracy_by_person_pct": [
                    67.81250000000001,
                    51.24999999999999,
                    78.02083333333333,
                    55.868055555555564,
                    50.416666666666664,
                    51.597222222222214,
                    69.75694444444444,
                    73.47222222222221,
                    65.72916666666667
                  ],
                  "accuracy_by_seed_pct": [
                    62.94367283950617,
                    62.982253086419746,
                    62.442129629629626,
                    61.94058641975309,
                    62.982253086419746
                  ],
                  "accuracy_pct": 62.658179012345684,
                  "brier": 0.5210112198136716,
                  "correct": 16241,
                  "correct_by_person_seed": [
                    [
                      389,
                      391,
                      391,
                      386,
                      396
                    ],
                    [
                      304,
                      297,
                      269,
                      305,
                      301
                    ],
                    [
                      441,
                      458,
                      453,
                      440,
                      455
                    ],
                    [
                      320,
                      297,
                      330,
                      330,
                      332
                    ],
                    [
                      293,
                      285,
                      298,
                      284,
                      292
                    ],
                    [
                      297,
                      305,
                      306,
                      291,
                      287
                    ],
                    [
                      411,
                      406,
                      409,
                      390,
                      393
                    ],
                    [
                      428,
                      444,
                      409,
                      410,
                      425
                    ],
                    [
                      380,
                      382,
                      372,
                      375,
                      384
                    ]
                  ],
                  "days_T_E_pct": [
                    63.41820987654321,
                    61.898148148148145
                  ],
                  "log_loss": 1.077322436556204,
                  "pair_auc_pct": {
                    "0-1": 93.00036436899863,
                    "0-2": 91.58864883401921,
                    "0-3": 93.79286694101509,
                    "1-2": 91.18602109053498,
                    "1-3": 89.57068758573388,
                    "2-3": 91.71553497942386
                  },
                  "pooled_confusion": [
                    [
                      4180,
                      650,
                      882,
                      768
                    ],
                    [
                      562,
                      4087,
                      1060,
                      771
                    ],
                    [
                      777,
                      871,
                      4149,
                      683
                    ],
                    [
                      723,
                      1073,
                      859,
                      3825
                    ]
                  ],
                  "pooled_kappa": 0.5021090534979424,
                  "pooled_macro_f1_pct": 62.668954410201316,
                  "recall_pct": [
                    64.50617283950618,
                    63.07098765432099,
                    64.02777777777777,
                    59.02777777777778
                  ]
                }
              },
              "reconstruction_argmax_disagreements": {
                "F": 0,
                "F_E": 0,
                "Fa_E": 0,
                "M4": 0,
                "S": 0,
                "S_E": 0
              },
              "risk_pass": true,
              "secondary_coarse_tests": {
                "F": {
                  "conditions": {
                    "gain": false,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true,
                    "two_directions": true
                  },
                  "failed": [
                    "gain"
                  ],
                  "minimum_net": 260,
                  "passed": false,
                  "risk_failures": []
                },
                "F_E": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true,
                    "two_directions": true
                  },
                  "failed": [],
                  "minimum_net": 260,
                  "passed": true,
                  "risk_failures": []
                },
                "Fa_E": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true,
                    "two_directions": true
                  },
                  "failed": [],
                  "minimum_net": 260,
                  "passed": true,
                  "risk_failures": []
                },
                "S": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true,
                    "two_directions": true
                  },
                  "failed": [],
                  "minimum_net": 260,
                  "passed": true,
                  "risk_failures": []
                }
              },
              "seeds": [
                0,
                1,
                2,
                3,
                4
              ],
              "specificity": true,
              "support": false,
              "tests": {
                "F_E": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true
                  },
                  "failed": [],
                  "minimum_net": 156,
                  "passed": true,
                  "risk_failures": []
                },
                "Fa_E": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true
                  },
                  "failed": [],
                  "minimum_net": 156,
                  "passed": true,
                  "risk_failures": []
                },
                "M4": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": true,
                    "two_directions": true
                  },
                  "failed": [],
                  "minimum_net": 260,
                  "passed": true,
                  "risk_failures": []
                },
                "S": {
                  "conditions": {
                    "gain": true,
                    "harm_10": true,
                    "harm_5": true,
                    "leave_one": true,
                    "people": true,
                    "seeds": false
                  },
                  "failed": [
                    "seeds"
                  ],
                  "minimum_net": 156,
                  "passed": false,
                  "risk_failures": []
                }
              },
              "unique_trials": 5184,
              "utility_and_replacement": false
            }
          },
          "disposition": "UTILITY_OR_REPLACEMENT_MISSED",
          "equal_dataset_delta_pp": 2.808641975308642,
          "fit_count": 270,
          "fit_seal_sha256": "525def731e0f94878bd84060aeaece51cfdaaf1272488d9bb892bc521d21ee4b",
          "hosts_sha256": "fb58d2328aab36b0189667997467dad2e27f2896eab7e99ea5a044aa7281c0ed",
          "intake_proof": {
            "analysis_receipt_sha256": "e06010ee7c3eb247dd468f81941106f93c9dab08655689f9c6b8e350ee663115",
            "artifact_manifest_sha256": "33024565b3b64210209840ca2e8b73c8691789afad0bf1c9e93d29723a336b06",
            "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
            "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
            "transfer_bytes": 94196295,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-cuecell-v1",
          "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "S",
              "outer": 4,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 93,
              "seed": 4,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-S-BNCI2014001-seed4-outer4"
            },
            {
              "arm": "S",
              "outer": 7,
              "primary_acc_ties": 4,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 81,
              "seed": 4,
              "source_only_shadow_epoch": 88,
              "task_id": "fit-S-BNCI2014001-seed4-outer7"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "UTILITY_OR_REPLACEMENT_MISSED",
        "round_id": "mvcnet-md5-cuecell-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuecell-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuecell-v1",
      "round_id": "mvcnet-md5-cuecell-v1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_cuecell_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 546,
        "recorded_at": "2026-12-27T16:30:02.937540+00:00",
        "round_id": "mvcnet-md5-cuecell-v1",
        "run_prefix": "2026-12-27_mvcnet_cuecell_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T16:32:51.589503+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T16:33:58.527783+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T16:35:08.506195+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
                "execution_seconds": 66.60696458816528,
                "queue_seconds": 0.8241868019104004,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 67.43115139007568
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T17:04:46.365044+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
                "execution_seconds": 1843.614298582077,
                "queue_seconds": 1.7034142017364502,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1845.3177127838135
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T17:26:40.465263+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
                "execution_seconds": 3156.7990086078644,
                "queue_seconds": 2.6674318313598633,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3159.4664404392242
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T17:35:48.537813+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
                "execution_seconds": 3704.6632039546967,
                "queue_seconds": 2.6674318313598633,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3707.3306357860565
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T17:40:03.348143+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
                "execution_seconds": 3836.212089538574,
                "queue_seconds": 2.6674318313598633,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3838.879521369934
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T17:51:02.553499+00:00",
            "result": {
              "analysis_receipt_sha256": "e06010ee7c3eb247dd468f81941106f93c9dab08655689f9c6b8e350ee663115",
              "artifact_manifest_sha256": "33024565b3b64210209840ca2e8b73c8691789afad0bf1c9e93d29723a336b06",
              "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_cuecell_lab10-full-w1",
              "transaction_id": "2026-12-27_mvcnet_cuecell_lab10-tx",
              "transfer_bytes": 94196295,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -0.5208333333333333,
                  -2.170138888888889,
                  -2.2569444444444446,
                  0.9548611111111112,
                  0.6076388888888888,
                  0.0,
                  2.2569444444444446,
                  -6.944444444444445,
                  -1.1284722222222223
                ],
                "by_seed_pp": [
                  -0.8487654320987654,
                  -1.1959876543209877
                ],
                "fixed_trial_seed": 758,
                "harmed": 1,
                "left": "ByStat",
                "lost_trial_seed": 864,
                "mean_pp": -1.0223765432098766,
                "person_seed_pp": [
                  [
                    -1.2152777777777777,
                    0.1736111111111111
                  ],
                  [
                    -1.3888888888888888,
                    -2.951388888888889
                  ],
                  [
                    -4.166666666666667,
                    -0.3472222222222222
                  ],
                  [
                    0.5208333333333334,
                    1.3888888888888888
                  ],
                  [
                    1.7361111111111112,
                    -0.5208333333333334
                  ],
                  [
                    -2.6041666666666665,
                    2.6041666666666665
                  ],
                  [
                    5.902777777777778,
                    -1.3888888888888888
                  ],
                  [
                    -7.8125,
                    -6.076388888888889
                  ],
                  [
                    1.3888888888888888,
                    -3.6458333333333335
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "ByTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.3020833333333333,
                      -2.0833333333333335,
                      1.9097222222222223,
                      -0.6944444444444445,
                      -2.7777777777777777,
                      -1.128472222222222,
                      4.774305555555555,
                      -3.90625,
                      0.78125
                    ],
                    "by_seed_pp": [
                      -0.5401234567901236,
                      0.13503086419753083
                    ],
                    "fixed_trial_seed": 812,
                    "harmed": 0,
                    "left": "ByStat",
                    "lost_trial_seed": 833,
                    "mean_pp": -0.20254629629629634,
                    "person_seed_pp": [
                      [
                        -0.3472222222222222,
                        2.951388888888889
                      ],
                      [
                        0.1736111111111111,
                        -4.340277777777778
                      ],
                      [
                        -3.8194444444444446,
                        7.638888888888889
                      ],
                      [
                        0.6944444444444444,
                        -2.0833333333333335
                      ],
                      [
                        -3.298611111111111,
                        -2.2569444444444446
                      ],
                      [
                        -2.4305555555555554,
                        0.1736111111111111
                      ],
                      [
                        6.770833333333333,
                        2.7777777777777777
                      ],
                      [
                        -3.4722222222222223,
                        -4.340277777777778
                      ],
                      [
                        0.8680555555555556,
                        0.6944444444444444
                      ]
                    ],
                    "right": "ByTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.8229166666666665,
                      -0.08680555555555558,
                      -4.166666666666666,
                      1.6493055555555556,
                      3.385416666666667,
                      1.128472222222222,
                      -2.517361111111111,
                      -3.0381944444444446,
                      -1.909722222222222
                    ],
                    "by_seed_pp": [
                      -0.3086419753086419,
                      -1.3310185185185186
                    ],
                    "fixed_trial_seed": 791,
                    "harmed": 0,
                    "left": "ByTime",
                    "lost_trial_seed": 876,
                    "mean_pp": -0.8198302469135802,
                    "person_seed_pp": [
                      [
                        -0.8680555555555556,
                        -2.7777777777777777
                      ],
                      [
                        -1.5625,
                        1.3888888888888888
                      ],
                      [
                        -0.3472222222222222,
                        -7.986111111111111
                      ],
                      [
                        -0.1736111111111111,
                        3.4722222222222223
                      ],
                      [
                        5.034722222222222,
                        1.7361111111111112
                      ],
                      [
                        -0.1736111111111111,
                        2.4305555555555554
                      ],
                      [
                        -0.8680555555555556,
                        -4.166666666666667
                      ],
                      [
                        -4.340277777777778,
                        -1.7361111111111112
                      ],
                      [
                        0.5208333333333334,
                        -4.340277777777778
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "ByStat": {
                    "selected": {
                      "gradient_l2": 35.19345008002387,
                      "train_acc": 0.835643115942029,
                      "train_loss": 1.7150080453504546,
                      "val_acc": 0.781669061302682,
                      "val_ce_original": 0.624310997625192
                    },
                    "selected_epoch_median": 79.0,
                    "spikes": {
                      "fit-ByStat-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          84
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.437275875939264,
                        "train_acc": 0.6240851449275362,
                        "train_loss": 3.6628401157842285,
                        "val_acc": 0.6314715038314176,
                        "val_ce_original": 0.9203117182298942
                      },
                      "11-20": {
                        "gradient_l2": 46.72701635360717,
                        "train_acc": 0.7500588768115942,
                        "train_loss": 2.5832816853833838,
                        "val_acc": 0.72397030651341,
                        "val_ce_original": 0.7106612015212025
                      },
                      "21-30": {
                        "gradient_l2": 46.10701663759019,
                        "train_acc": 0.7840202294685992,
                        "train_loss": 2.245230875880782,
                        "val_acc": 0.7363146551724138,
                        "val_ce_original": 0.6921186021522241
                      },
                      "81-90": {
                        "gradient_l2": 34.59676109949747,
                        "train_acc": 0.8454151570048308,
                        "train_loss": 1.626290575646121,
                        "val_acc": 0.7433908045977011,
                        "val_ce_original": 0.7441860522826513
                      },
                      "91-100": {
                        "gradient_l2": 39.423754405975345,
                        "train_acc": 0.84806461352657,
                        "train_loss": 1.6020515209299395,
                        "val_acc": 0.7380866858237547,
                        "val_ce_original": 0.762154714067777
                      }
                    }
                  },
                  "ByTime": {
                    "selected": {
                      "gradient_l2": 36.05711502499051,
                      "train_acc": 0.8319746376811593,
                      "train_loss": 1.7512549410263698,
                      "val_acc": 0.7755627394636015,
                      "val_ce_original": 0.6328723475888922
                    },
                    "selected_epoch_median": 68.5,
                    "spikes": {
                      "fit-ByTime-BNCI2014001-seed0-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          92,
                          95
                        ]
                      },
                      "fit-ByTime-BNCI2014001-seed1-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          89
                        ]
                      },
                      "fit-ByTime-BNCI2014001-seed1-outer5": {
                        "train_loss": [],
                        "val_ce_original": [
                          86,
                          94
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.9906913863288,
                        "train_acc": 0.6195999396135267,
                        "train_loss": 3.708275715236006,
                        "val_acc": 0.6226652298850575,
                        "val_ce_original": 0.9337963405913777
                      },
                      "11-20": {
                        "gradient_l2": 46.345798587799074,
                        "train_acc": 0.7443236714975845,
                        "train_loss": 2.642055387389614,
                        "val_acc": 0.7137092911877394,
                        "val_ce_original": 0.7369850725487427
                      },
                      "21-30": {
                        "gradient_l2": 44.72685487535264,
                        "train_acc": 0.7785809178743962,
                        "train_loss": 2.3013247359758133,
                        "val_acc": 0.7330938697318009,
                        "val_ce_original": 0.693521825356616
                      },
                      "81-90": {
                        "gradient_l2": 34.944737116495766,
                        "train_acc": 0.8410778985507247,
                        "train_loss": 1.6755964220312363,
                        "val_acc": 0.7292265325670496,
                        "val_ce_original": 0.8293627792707198
                      },
                      "91-100": {
                        "gradient_l2": 37.727184253268774,
                        "train_acc": 0.8437741545893719,
                        "train_loss": 1.6507809040075976,
                        "val_acc": 0.7181932471264367,
                        "val_ce_original": 0.8756397363267562
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -35.12326916582236,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "ByStat": {
                  "accuracy_pp": 61.3233024691358,
                  "kappa": 0.4843106995884774,
                  "macro_f1": 0.6019282271672812,
                  "nll": 1.281739144429209,
                  "parameters": 16004,
                  "recall": [
                    0.60570987654321,
                    0.6273148148148149,
                    0.5868055555555556,
                    0.6331018518518517
                  ]
                },
                "ByTime": {
                  "accuracy_pp": 61.5258487654321,
                  "kappa": 0.487011316872428,
                  "macro_f1": 0.6073401158181526,
                  "nll": 1.2329899879806225,
                  "parameters": 16004,
                  "recall": [
                    0.5798611111111112,
                    0.6168981481481481,
                    0.628858024691358,
                    0.6354166666666666
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -1.25,
                  -4.6875,
                  -3.4375,
                  -2.1875,
                  -4.6875,
                  0.9375,
                  -2.8125,
                  -2.5,
                  1.25,
                  -2.1875,
                  -1.875,
                  4.6875,
                  0.625,
                  -0.3125
                ],
                "by_seed_pp": [
                  -1.0267857142857142,
                  -1.6071428571428572
                ],
                "fixed_trial_seed": 255,
                "harmed": 0,
                "left": "ByStat",
                "lost_trial_seed": 314,
                "mean_pp": -1.3169642857142858,
                "person_seed_pp": [
                  [
                    1.875,
                    -4.375
                  ],
                  [
                    -6.875,
                    -2.5
                  ],
                  [
                    3.75,
                    -10.625
                  ],
                  [
                    -0.625,
                    -3.75
                  ],
                  [
                    -5.0,
                    -4.375
                  ],
                  [
                    1.25,
                    0.625
                  ],
                  [
                    -4.375,
                    -1.25
                  ],
                  [
                    -5.0,
                    0.0
                  ],
                  [
                    5.625,
                    -3.125
                  ],
                  [
                    -2.5,
                    -1.875
                  ],
                  [
                    -5.625,
                    1.875
                  ],
                  [
                    1.25,
                    8.125
                  ],
                  [
                    0.0,
                    1.25
                  ],
                  [
                    1.875,
                    -2.5
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "ByTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.625,
                      -5.9375,
                      -10.3125,
                      -2.8125,
                      -2.8125,
                      2.8125,
                      0.9375,
                      0.0,
                      5.3125,
                      -0.9375,
                      0.0,
                      4.0625,
                      5.0,
                      0.625
                    ],
                    "by_seed_pp": [
                      0.7142857142857143,
                      -1.2053571428571428
                    ],
                    "fixed_trial_seed": 283,
                    "harmed": 2,
                    "left": "ByStat",
                    "lost_trial_seed": 294,
                    "mean_pp": -0.24553571428571427,
                    "person_seed_pp": [
                      [
                        3.75,
                        -2.5
                      ],
                      [
                        -6.875,
                        -5.0
                      ],
                      [
                        -7.5,
                        -13.125
                      ],
                      [
                        -5.0,
                        -0.625
                      ],
                      [
                        -4.375,
                        -1.25
                      ],
                      [
                        3.125,
                        2.5
                      ],
                      [
                        0.0,
                        1.875
                      ],
                      [
                        0.0,
                        0.0
                      ],
                      [
                        8.75,
                        1.875
                      ],
                      [
                        3.125,
                        -5.0
                      ],
                      [
                        1.25,
                        -1.25
                      ],
                      [
                        1.875,
                        6.25
                      ],
                      [
                        8.125,
                        1.875
                      ],
                      [
                        3.75,
                        -2.5
                      ]
                    ],
                    "right": "ByTime",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.875,
                      1.25,
                      6.875,
                      0.625,
                      -1.875,
                      -1.875,
                      -3.75,
                      -2.5,
                      -4.0625,
                      -1.25,
                      -1.875,
                      0.625,
                      -4.375,
                      -0.9375
                    ],
                    "by_seed_pp": [
                      -1.7410714285714286,
                      -0.4017857142857143
                    ],
                    "fixed_trial_seed": 260,
                    "harmed": 0,
                    "left": "ByTime",
                    "lost_trial_seed": 308,
                    "mean_pp": -1.0714285714285714,
                    "person_seed_pp": [
                      [
                        -1.875,
                        -1.875
                      ],
                      [
                        0.0,
                        2.5
                      ],
                      [
                        11.25,
                        2.5
                      ],
                      [
                        4.375,
                        -3.125
                      ],
                      [
                        -0.625,
                        -3.125
                      ],
                      [
                        -1.875,
                        -1.875
                      ],
                      [
                        -4.375,
                        -3.125
                      ],
                      [
                        -5.0,
                        0.0
                      ],
                      [
                        -3.125,
                        -5.0
                      ],
                      [
                        -5.625,
                        3.125
                      ],
                      [
                        -6.875,
                        3.125
                      ],
                      [
                        -0.625,
                        1.875
                      ],
                      [
                        -8.125,
                        -0.625
                      ],
                      [
                        -1.875,
                        0.0
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "ByStat": {
                    "selected": {
                      "gradient_l2": 21.995451280048915,
                      "train_acc": 0.8701923076923077,
                      "train_loss": 1.1998081019373383,
                      "val_acc": 0.803743131868132,
                      "val_ce_original": 0.5186688511119205
                    },
                    "selected_epoch_median": 42.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.251669747488844,
                        "train_acc": 0.7556984031593406,
                        "train_loss": 1.9916155206633142,
                        "val_acc": 0.6760817307692307,
                        "val_ce_original": 1.3938388257458505
                      },
                      "11-20": {
                        "gradient_l2": 27.359390459741864,
                        "train_acc": 0.8238324175824175,
                        "train_loss": 1.550018757237838,
                        "val_acc": 0.749424793956044,
                        "val_ce_original": 0.5670787113509617
                      },
                      "21-30": {
                        "gradient_l2": 26.184516188076568,
                        "train_acc": 0.8461989182692307,
                        "train_loss": 1.3874381971473877,
                        "val_acc": 0.7631267170329672,
                        "val_ce_original": 0.5553533048958195
                      },
                      "81-90": {
                        "gradient_l2": 22.28272521836417,
                        "train_acc": 0.9007726648351647,
                        "train_loss": 0.9506949191646916,
                        "val_acc": 0.7676253434065934,
                        "val_ce_original": 0.6344956534591558
                      },
                      "91-100": {
                        "gradient_l2": 20.43647770881653,
                        "train_acc": 0.9073489010989013,
                        "train_loss": 0.8909710184681218,
                        "val_acc": 0.7675652472527471,
                        "val_ce_original": 0.6500400874953792
                      }
                    }
                  },
                  "ByTime": {
                    "selected": {
                      "gradient_l2": 23.653320619038173,
                      "train_acc": 0.8916552197802198,
                      "train_loss": 1.052212503298626,
                      "val_acc": 0.8014251373626374,
                      "val_ce_original": 0.5514039102637646
                    },
                    "selected_epoch_median": 59.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.271942152295797,
                        "train_acc": 0.7530284168956044,
                        "train_loss": 2.0100316887700953,
                        "val_acc": 0.6698059752747252,
                        "val_ce_original": 1.4164778528544972
                      },
                      "11-20": {
                        "gradient_l2": 28.331367911611288,
                        "train_acc": 0.822840831043956,
                        "train_loss": 1.5527817294165331,
                        "val_acc": 0.7407537774725274,
                        "val_ce_original": 0.5832375119079133
                      },
                      "21-30": {
                        "gradient_l2": 27.38855603422437,
                        "train_acc": 0.846638907967033,
                        "train_loss": 1.3738343282797179,
                        "val_acc": 0.754584478021978,
                        "val_ce_original": 0.5696469168805954
                      },
                      "81-90": {
                        "gradient_l2": 22.129958152770996,
                        "train_acc": 0.9025175995879122,
                        "train_loss": 0.9349598341304193,
                        "val_acc": 0.7672304258241757,
                        "val_ce_original": 0.6422021604390168
                      },
                      "91-100": {
                        "gradient_l2": 20.235085947172983,
                        "train_acc": 0.9090723729395603,
                        "train_loss": 0.8776727289043286,
                        "val_acc": 0.76850103021978,
                        "val_ce_original": 0.6518024621721433
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -49.98798365777457,
              "reversal": false,
              "risk_pass": false,
              "summary": {
                "ByStat": {
                  "accuracy_pp": 70.58035714285714,
                  "kappa": 0.4116071428571429,
                  "macro_f1": 0.6846455793534775,
                  "nll": 0.7987070941275175,
                  "parameters": 12482,
                  "recall": [
                    0.7339285714285716,
                    0.6776785714285714
                  ]
                },
                "ByTime": {
                  "accuracy_pp": 70.82589285714286,
                  "kappa": 0.4165178571428572,
                  "macro_f1": 0.689118588199223,
                  "nll": 0.8063723032798011,
                  "parameters": 12482,
                  "recall": [
                    0.7433035714285713,
                    0.6732142857142857
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  1.4583333333333335,
                  -1.25,
                  1.25,
                  0.06756756756756754,
                  -0.5405405405405406,
                  1.9444444444444444,
                  0.9027777777777778,
                  -0.19736842105263158,
                  -0.1388888888888889
                ],
                "by_seed_pp": [
                  0.15505960036403796,
                  0.6219015713339758
                ],
                "fixed_trial_seed": 719,
                "harmed": 0,
                "left": "ByStat",
                "lost_trial_seed": 668,
                "mean_pp": 0.3884805858490069,
                "person_seed_pp": [
                  [
                    2.0833333333333335,
                    0.8333333333333334
                  ],
                  [
                    -0.14705882352941177,
                    -2.3529411764705883
                  ],
                  [
                    -1.25,
                    3.75
                  ],
                  [
                    0.9459459459459459,
                    -0.8108108108108109
                  ],
                  [
                    -1.2162162162162162,
                    0.13513513513513514
                  ],
                  [
                    2.638888888888889,
                    1.25
                  ],
                  [
                    -0.6944444444444444,
                    2.5
                  ],
                  [
                    -0.13157894736842105,
                    -0.2631578947368421
                  ],
                  [
                    -0.8333333333333334,
                    0.5555555555555556
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "ByTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.7638888888888888,
                      0.9558823529411765,
                      2.7777777777777777,
                      1.9594594594594594,
                      -1.2162162162162162,
                      1.8055555555555554,
                      1.5972222222222223,
                      1.381578947368421,
                      0.9722222222222222
                    ],
                    "by_seed_pp": [
                      1.4208468013937567,
                      0.6835072947044051
                    ],
                    "fixed_trial_seed": 839,
                    "harmed": 0,
                    "left": "ByStat",
                    "lost_trial_seed": 702,
                    "mean_pp": 1.0521770480490809,
                    "person_seed_pp": [
                      [
                        0.0,
                        -1.5277777777777777
                      ],
                      [
                        1.1764705882352942,
                        0.7352941176470589
                      ],
                      [
                        1.1111111111111112,
                        4.444444444444445
                      ],
                      [
                        2.972972972972973,
                        0.9459459459459459
                      ],
                      [
                        -2.027027027027027,
                        -0.40540540540540543
                      ],
                      [
                        4.305555555555555,
                        -0.6944444444444444
                      ],
                      [
                        0.9722222222222222,
                        2.2222222222222223
                      ],
                      [
                        3.026315789473684,
                        -0.2631578947368421
                      ],
                      [
                        1.25,
                        0.6944444444444444
                      ]
                    ],
                    "right": "ByTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.2222222222222223,
                      -2.2058823529411766,
                      -1.5277777777777777,
                      -1.891891891891892,
                      0.6756756756756757,
                      0.13888888888888884,
                      -0.6944444444444444,
                      -1.5789473684210527,
                      -1.1111111111111112
                    ],
                    "by_seed_pp": [
                      -1.265787201029719,
                      -0.061605723370429244
                    ],
                    "fixed_trial_seed": 740,
                    "harmed": 0,
                    "left": "ByTime",
                    "lost_trial_seed": 826,
                    "mean_pp": -0.6636964622000742,
                    "person_seed_pp": [
                      [
                        2.0833333333333335,
                        2.361111111111111
                      ],
                      [
                        -1.3235294117647058,
                        -3.088235294117647
                      ],
                      [
                        -2.361111111111111,
                        -0.6944444444444444
                      ],
                      [
                        -2.027027027027027,
                        -1.7567567567567568
                      ],
                      [
                        0.8108108108108109,
                        0.5405405405405406
                      ],
                      [
                        -1.6666666666666667,
                        1.9444444444444444
                      ],
                      [
                        -1.6666666666666667,
                        0.2777777777777778
                      ],
                      [
                        -3.1578947368421053,
                        0.0
                      ],
                      [
                        -2.0833333333333335,
                        -0.1388888888888889
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "ByStat": {
                    "selected": {
                      "gradient_l2": 17.993094815148247,
                      "train_acc": 0.7712360925579254,
                      "train_loss": 1.904284889936578,
                      "val_acc": 0.7649869597122118,
                      "val_ce_original": 0.5107043602729556
                    },
                    "selected_epoch_median": 74.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 26.7500108189053,
                        "train_acc": 0.7263748749056714,
                        "train_loss": 2.193841637932829,
                        "val_acc": 0.7268418940227728,
                        "val_ce_original": 0.5508736584885039
                      },
                      "11-20": {
                        "gradient_l2": 22.259502193662854,
                        "train_acc": 0.751170745119925,
                        "train_loss": 2.0549158532873655,
                        "val_acc": 0.739640126465582,
                        "val_ce_original": 0.532676506211922
                      },
                      "21-30": {
                        "gradient_l2": 21.44005760616726,
                        "train_acc": 0.7571112205783439,
                        "train_loss": 2.016581479157215,
                        "val_acc": 0.7421094838979686,
                        "val_ce_original": 0.5339640268447184
                      },
                      "81-90": {
                        "gradient_l2": 16.890517441431683,
                        "train_acc": 0.7777697343885296,
                        "train_loss": 1.8670852022587938,
                        "val_acc": 0.7301239078314254,
                        "val_ce_original": 0.5639296799384982
                      },
                      "91-100": {
                        "gradient_l2": 17.15018133587307,
                        "train_acc": 0.7787155624874708,
                        "train_loss": 1.8587240099297067,
                        "val_acc": 0.7253376034024497,
                        "val_ce_original": 0.5757649606349138
                      }
                    }
                  },
                  "ByTime": {
                    "selected": {
                      "gradient_l2": 19.27422089046902,
                      "train_acc": 0.7677055352370993,
                      "train_loss": 1.9453501246419735,
                      "val_acc": 0.7597682252095639,
                      "val_ce_original": 0.5209992927891857
                    },
                    "selected_epoch_median": 72.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.614190853966605,
                        "train_acc": 0.7232867027709411,
                        "train_loss": 2.2106336194577705,
                        "val_acc": 0.721223717243443,
                        "val_ce_original": 0.5577195407330139
                      },
                      "11-20": {
                        "gradient_l2": 23.062291150622897,
                        "train_acc": 0.7487173103990279,
                        "train_loss": 2.0696435148679835,
                        "val_acc": 0.7348049396685484,
                        "val_ce_original": 0.537984403336567
                      },
                      "21-30": {
                        "gradient_l2": 22.350268279181584,
                        "train_acc": 0.755188038900146,
                        "train_loss": 2.02921123220753,
                        "val_acc": 0.7378095367020935,
                        "val_ce_original": 0.538998392106187
                      },
                      "81-90": {
                        "gradient_l2": 17.954250892003373,
                        "train_acc": 0.7731861166111389,
                        "train_loss": 1.910508396809534,
                        "val_acc": 0.738741886922405,
                        "val_ce_original": 0.5435756885403642
                      },
                      "91-100": {
                        "gradient_l2": 19.011628595987958,
                        "train_acc": 0.7738513997514759,
                        "train_loss": 1.9016337133162813,
                        "val_acc": 0.7392328152532455,
                        "val_ce_original": 0.5445179999913097
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -55.070161503839024,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "ByStat": {
                  "accuracy_pp": 72.48027632896054,
                  "kappa": 0.44960552657921077,
                  "macro_f1": 0.7233496948617595,
                  "nll": 0.5533657899956501,
                  "parameters": 11714,
                  "recall": [
                    0.70409363181551,
                    0.7455118947637007
                  ]
                },
                "ByTime": {
                  "accuracy_pp": 71.42809928091145,
                  "kappa": 0.42856198561822917,
                  "macro_f1": 0.7120620840462958,
                  "nll": 0.5786823336771799,
                  "parameters": 11714,
                  "recall": [
                    0.6947186350437125,
                    0.7338433505745168
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -3.361344537815126,
                  0.5,
                  -1.5,
                  0.0
                ],
                "by_seed_pp": [
                  -1.1181139122315593,
                  -1.062558356676004
                ],
                "fixed_trial_seed": 25,
                "harmed": 0,
                "left": "ByStat",
                "lost_trial_seed": 35,
                "mean_pp": -1.0903361344537816,
                "person_seed_pp": [
                  [
                    -3.361344537815126,
                    -3.361344537815126
                  ],
                  [
                    3.0,
                    -2.0
                  ],
                  [
                    -3.0,
                    0.0
                  ],
                  [
                    -1.1111111111111112,
                    1.1111111111111112
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 1
              },
              "controls": {
                "ByTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.0,
                      5.0,
                      0.5,
                      1.6666666666666667
                    ],
                    "by_seed_pp": [
                      3.201447245564893,
                      0.3818860877684407
                    ],
                    "fixed_trial_seed": 48,
                    "harmed": 0,
                    "left": "ByStat",
                    "lost_trial_seed": 34,
                    "mean_pp": 1.7916666666666667,
                    "person_seed_pp": [
                      [
                        3.361344537815126,
                        -3.361344537815126
                      ],
                      [
                        8.0,
                        2.0
                      ],
                      [
                        -3.0,
                        4.0
                      ],
                      [
                        4.444444444444445,
                        -1.1111111111111112
                      ]
                    ],
                    "right": "ByTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -3.361344537815126,
                      -4.5,
                      -2.0,
                      -1.6666666666666665
                    ],
                    "by_seed_pp": [
                      -4.319561157796452,
                      -1.4444444444444444
                    ],
                    "fixed_trial_seed": 20,
                    "harmed": 0,
                    "left": "ByTime",
                    "lost_trial_seed": 44,
                    "mean_pp": -2.882002801120448,
                    "person_seed_pp": [
                      [
                        -6.722689075630252,
                        0.0
                      ],
                      [
                        -5.0,
                        -4.0
                      ],
                      [
                        0.0,
                        -4.0
                      ],
                      [
                        -5.555555555555555,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 0
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "ByStat": {
                    "selected": {
                      "gradient_l2": 6.189768925309181,
                      "train_acc": 0.993403242561858,
                      "train_loss": 0.11838606320088729,
                      "val_acc": 0.8835989641268076,
                      "val_ce_original": 0.33914128318428993
                    },
                    "selected_epoch_median": 34.0,
                    "spikes": {
                      "fit-ByStat-Zhou2016-seed1-outer1": {
                        "train_loss": [
                          91
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.19755984544754,
                        "train_acc": 0.866770637439675,
                        "train_loss": 1.260839346703142,
                        "val_acc": 0.5062752016129032,
                        "val_ce_original": 5.079269306361676
                      },
                      "11-20": {
                        "gradient_l2": 10.266439551115036,
                        "train_acc": 0.9896929174433979,
                        "train_loss": 0.26977475853636856,
                        "val_acc": 0.6455501772803114,
                        "val_ce_original": 1.7878518737852573
                      },
                      "21-30": {
                        "gradient_l2": 7.035773536562919,
                        "train_acc": 0.9961344484045188,
                        "train_loss": 0.12612710188841447,
                        "val_acc": 0.8201780189794216,
                        "val_ce_original": 0.40794744510203595
                      },
                      "81-90": {
                        "gradient_l2": 3.9233929626643658,
                        "train_acc": 0.9992325656354961,
                        "train_loss": 0.02927189613983501,
                        "val_acc": 0.8302680061179087,
                        "val_ce_original": 0.4148489322513342
                      },
                      "91-100": {
                        "gradient_l2": 4.236445719748735,
                        "train_acc": 0.9991134032665139,
                        "train_loss": 0.030636911839246748,
                        "val_acc": 0.8385380457452725,
                        "val_ce_original": 0.4213593633845448
                      }
                    }
                  },
                  "ByTime": {
                    "selected": {
                      "gradient_l2": 4.8287056386470795,
                      "train_acc": 0.9989710108181203,
                      "train_loss": 0.05527692780015059,
                      "val_acc": 0.8774115336484983,
                      "val_ce_original": 0.3362139090895653
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {
                      "fit-ByTime-Zhou2016-seed1-outer1": {
                        "train_loss": [
                          91
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.411993813514712,
                        "train_acc": 0.8747528634691347,
                        "train_loss": 1.2055320466868578,
                        "val_acc": 0.5046875,
                        "val_ce_original": 5.152469208836555
                      },
                      "11-20": {
                        "gradient_l2": 9.602465295791625,
                        "train_acc": 0.9923741926443899,
                        "train_loss": 0.23515874112490565,
                        "val_acc": 0.6377300733453838,
                        "val_ce_original": 1.7535932078957557
                      },
                      "21-30": {
                        "gradient_l2": 6.603411495685577,
                        "train_acc": 0.9973038557004541,
                        "train_loss": 0.10890515758655966,
                        "val_acc": 0.825819486929922,
                        "val_ce_original": 0.3971590371802449
                      },
                      "81-90": {
                        "gradient_l2": 3.0124561205506324,
                        "train_acc": 0.999794298827307,
                        "train_loss": 0.023482385759416503,
                        "val_acc": 0.828631204810901,
                        "val_ce_original": 0.4165298851206899
                      },
                      "91-100": {
                        "gradient_l2": 3.934985422715545,
                        "train_acc": 0.9997404195169621,
                        "train_loss": 0.02595075350109255,
                        "val_acc": 0.8322767484705228,
                        "val_ce_original": 0.41126644499599935
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -50.37539355776217,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "ByStat": {
                  "accuracy_pp": 79.52217553688142,
                  "kappa": 0.5903886799495277,
                  "macro_f1": 0.7928244661013126,
                  "nll": 0.5601626127962742,
                  "parameters": 12418,
                  "recall": [
                    0.7859722222222222,
                    0.804322033898305
                  ]
                },
                "ByTime": {
                  "accuracy_pp": 77.73050887021475,
                  "kappa": 0.5545813534022885,
                  "macro_f1": 0.7758380297045412,
                  "nll": 0.6296869497122204,
                  "parameters": 12418,
                  "recall": [
                    0.7380555555555556,
                    0.8165112994350282
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.7602990943822342,
          "fit_count": 216,
          "fit_seal_sha256": "12ab6f62b99fd0d169c96ffc3924289a3039fd1ee301153e70a81ce03c092c81",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "7d09ebceac5f3ef26dd2da9e7dc5abc0e78fc0ca4e9475cc0c201d375b823af5",
            "artifact_manifest_sha256": "dfa8180a88602800f5e5ede17a2b8ff15a81e20c72cb6f17cfc19162273a66fe",
            "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
            "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
            "transfer_bytes": 79669059,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-bank-v1",
          "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "ByTime",
              "outer": 5,
              "primary_acc_ties": 4,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 93,
              "seed": 0,
              "source_only_shadow_epoch": 69,
              "task_id": "fit-ByTime-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-bank-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-bank-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-bank-v1",
      "round_id": "mvcnet-md5-bank-v1",
      "run": {
        "bundle_id": "2026-12-28_mvcnet_bank_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.35,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-27T18:38:39.618907+00:00",
        "round_id": "mvcnet-md5-bank-v1",
        "run_prefix": "2026-12-28_mvcnet_bank_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T18:41:10.889177+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T18:42:00.055699+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T18:43:01.292929+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
                "execution_seconds": 57.54579973220825,
                "queue_seconds": 0.9719445705413818,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 58.517744302749634
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T19:05:39.357013+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
                "execution_seconds": 1414.665592432022,
                "queue_seconds": 1.9296350479125977,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1416.5952274799347
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T19:18:08.918944+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
                "execution_seconds": 2163.2074778079987,
                "queue_seconds": 2.9828271865844727,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2166.190304994583
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T19:21:03.671704+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
                "execution_seconds": 2337.9711887836456,
                "queue_seconds": 2.9828271865844727,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2340.95401597023
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T19:26:06.934837+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
                "execution_seconds": 2404.1978130340576,
                "queue_seconds": 2.9828271865844727,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2407.180640220642
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T19:38:23.575956+00:00",
            "result": {
              "analysis_receipt_sha256": "7d09ebceac5f3ef26dd2da9e7dc5abc0e78fc0ca4e9475cc0c201d375b823af5",
              "artifact_manifest_sha256": "dfa8180a88602800f5e5ede17a2b8ff15a81e20c72cb6f17cfc19162273a66fe",
              "contract_sha256": "01f706ffce96fdb2fa180ca17eb24e5337793232953bc84ab859e81f67a95ad5",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-28_mvcnet_bank_lab10-full-w1",
              "transaction_id": "2026-12-28_mvcnet_bank_lab10-tx",
              "transfer_bytes": 79669059,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "3b2b34e7d775f300f8325d3eea3885436db3214aff520efb7d5d5006ab94dfea",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -3.4722222222222223,
                  -2.6041666666666665,
                  -5.989583333333334,
                  3.90625,
                  5.121527777777778,
                  0.4340277777777777,
                  -2.604166666666667,
                  -3.125,
                  -2.604166666666667
                ],
                "by_seed_pp": [
                  -1.3503086419753085,
                  -1.080246913580247
                ],
                "fixed_trial_seed": 769,
                "harmed": 1,
                "left": "Assign",
                "lost_trial_seed": 895,
                "mean_pp": -1.2152777777777781,
                "person_seed_pp": [
                  [
                    -2.7777777777777777,
                    -4.166666666666667
                  ],
                  [
                    -5.034722222222222,
                    -0.1736111111111111
                  ],
                  [
                    -8.506944444444445,
                    -3.4722222222222223
                  ],
                  [
                    1.0416666666666667,
                    6.770833333333333
                  ],
                  [
                    2.2569444444444446,
                    7.986111111111111
                  ],
                  [
                    6.25,
                    -5.381944444444445
                  ],
                  [
                    0.1736111111111111,
                    -5.381944444444445
                  ],
                  [
                    -3.9930555555555554,
                    -2.2569444444444446
                  ],
                  [
                    -1.5625,
                    -3.6458333333333335
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "Rotate": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.517361111111111,
                      0.43402777777777773,
                      -7.899305555555555,
                      1.5625,
                      4.427083333333333,
                      -1.3888888888888888,
                      -1.3020833333333335,
                      -0.3472222222222223,
                      -0.6944444444444444
                    ],
                    "by_seed_pp": [
                      -1.5046296296296298,
                      -0.21219135802469152
                    ],
                    "fixed_trial_seed": 790,
                    "harmed": 1,
                    "left": "Assign",
                    "lost_trial_seed": 879,
                    "mean_pp": -0.8584104938271606,
                    "person_seed_pp": [
                      [
                        -1.3888888888888888,
                        -3.6458333333333335
                      ],
                      [
                        -0.3472222222222222,
                        1.2152777777777777
                      ],
                      [
                        -9.20138888888889,
                        -6.597222222222222
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        2.951388888888889,
                        5.902777777777778
                      ],
                      [
                        -3.6458333333333335,
                        0.8680555555555556
                      ],
                      [
                        1.5625,
                        -4.166666666666667
                      ],
                      [
                        -2.2569444444444446,
                        1.5625
                      ],
                      [
                        -2.7777777777777777,
                        1.3888888888888888
                      ]
                    ],
                    "right": "Rotate",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.9548611111111112,
                      -3.0381944444444446,
                      1.9097222222222223,
                      2.34375,
                      0.6944444444444445,
                      1.822916666666667,
                      -1.3020833333333333,
                      -2.7777777777777777,
                      -1.9097222222222223
                    ],
                    "by_seed_pp": [
                      0.15432098765432103,
                      -0.8680555555555556
                    ],
                    "fixed_trial_seed": 740,
                    "harmed": 0,
                    "left": "Rotate",
                    "lost_trial_seed": 777,
                    "mean_pp": -0.35686728395061723,
                    "person_seed_pp": [
                      [
                        -1.3888888888888888,
                        -0.5208333333333334
                      ],
                      [
                        -4.6875,
                        -1.3888888888888888
                      ],
                      [
                        0.6944444444444444,
                        3.125
                      ],
                      [
                        -0.5208333333333334,
                        5.208333333333333
                      ],
                      [
                        -0.6944444444444444,
                        2.0833333333333335
                      ],
                      [
                        9.895833333333334,
                        -6.25
                      ],
                      [
                        -1.3888888888888888,
                        -1.2152777777777777
                      ],
                      [
                        -1.7361111111111112,
                        -3.8194444444444446
                      ],
                      [
                        1.2152777777777777,
                        -5.034722222222222
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Assign": {
                    "selected": {
                      "gradient_l2": 33.205460442437065,
                      "train_acc": 0.8088919082125604,
                      "train_loss": 2.029224973414593,
                      "val_acc": 0.7738864942528736,
                      "val_ce_original": 0.6140087794374537
                    },
                    "selected_epoch_median": 77.0,
                    "spikes": {
                      "fit-Assign-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          86,
                          99
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 44.7800563176473,
                        "train_acc": 0.5895591787439615,
                        "train_loss": 3.9369638710643144,
                        "val_acc": 0.6088302203065135,
                        "val_ce_original": 0.9600438953660154
                      },
                      "11-20": {
                        "gradient_l2": 43.407865757412374,
                        "train_acc": 0.7173490338164252,
                        "train_loss": 2.9078969924956906,
                        "val_acc": 0.7051364942528736,
                        "val_ce_original": 0.75483439532695
                      },
                      "21-30": {
                        "gradient_l2": 40.69769748051962,
                        "train_acc": 0.7548203502415459,
                        "train_loss": 2.5653373844664666,
                        "val_acc": 0.7245090996168582,
                        "val_ce_original": 0.7041922525675208
                      },
                      "81-90": {
                        "gradient_l2": 31.316975180308027,
                        "train_acc": 0.8189538043478262,
                        "train_loss": 1.931998507992518,
                        "val_acc": 0.6847042624521072,
                        "val_ce_original": 0.9392302962585732
                      },
                      "91-100": {
                        "gradient_l2": 33.58371301227146,
                        "train_acc": 0.8215896739130435,
                        "train_loss": 1.9048369665369675,
                        "val_acc": 0.6848599137931034,
                        "val_ce_original": 0.8592235667396475
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Rotate": {
                    "selected": {
                      "gradient_l2": 38.984826511806915,
                      "train_acc": 0.8134208937198069,
                      "train_loss": 1.9815055355715114,
                      "val_acc": 0.773168103448276,
                      "val_ce_original": 0.6271917291261532
                    },
                    "selected_epoch_median": 67.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 48.072356372409395,
                        "train_acc": 0.5993734903381642,
                        "train_loss": 3.863289194922338,
                        "val_acc": 0.6116977969348659,
                        "val_ce_original": 0.9518279447489315
                      },
                      "11-20": {
                        "gradient_l2": 47.52947158813477,
                        "train_acc": 0.7265096618357486,
                        "train_loss": 2.807547520095361,
                        "val_acc": 0.7073275862068965,
                        "val_ce_original": 0.7459172090998403
                      },
                      "21-30": {
                        "gradient_l2": 45.77295786539714,
                        "train_acc": 0.7608605072463768,
                        "train_loss": 2.4796826947694535,
                        "val_acc": 0.7290828544061303,
                        "val_ce_original": 0.6993217375322623
                      },
                      "81-90": {
                        "gradient_l2": 36.42013381322225,
                        "train_acc": 0.8234375,
                        "train_loss": 1.8605136331299255,
                        "val_acc": 0.7275562739463601,
                        "val_ce_original": 0.7750395954262328
                      },
                      "91-100": {
                        "gradient_l2": 39.46451366212633,
                        "train_acc": 0.8262937801932366,
                        "train_loss": 1.832533604386209,
                        "val_acc": 0.718654214559387,
                        "val_ce_original": 0.8145859164441074
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Assign": {
                  "accuracy_pp": 61.1304012345679,
                  "kappa": 0.48173868312757206,
                  "macro_f1": 0.5981906094310387,
                  "nll": 1.0235626642704725,
                  "parameters": 11844,
                  "recall": [
                    0.5771604938271605,
                    0.636574074074074,
                    0.5902777777777778,
                    0.6412037037037037
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Rotate": {
                  "accuracy_pp": 61.98881172839506,
                  "kappa": 0.4931841563786008,
                  "macro_f1": 0.6092702069007228,
                  "nll": 1.1663733439977222,
                  "parameters": 11844,
                  "recall": [
                    0.5945216049382717,
                    0.6570216049382717,
                    0.5964506172839505,
                    0.6315586419753088
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -0.625,
                  -4.375,
                  5.0,
                  -5.3125,
                  0.9375,
                  4.375,
                  -0.625,
                  -4.0625,
                  1.25,
                  -1.25,
                  2.1875,
                  6.875,
                  1.875,
                  -3.4375
                ],
                "by_seed_pp": [
                  -1.4285714285714286,
                  1.8303571428571428
                ],
                "fixed_trial_seed": 327,
                "harmed": 1,
                "left": "Assign",
                "lost_trial_seed": 318,
                "mean_pp": 0.20089285714285715,
                "person_seed_pp": [
                  [
                    -0.625,
                    -0.625
                  ],
                  [
                    -3.125,
                    -5.625
                  ],
                  [
                    4.375,
                    5.625
                  ],
                  [
                    -10.0,
                    -0.625
                  ],
                  [
                    -3.75,
                    5.625
                  ],
                  [
                    1.25,
                    7.5
                  ],
                  [
                    -0.625,
                    -0.625
                  ],
                  [
                    -7.5,
                    -0.625
                  ],
                  [
                    3.125,
                    -0.625
                  ],
                  [
                    -3.125,
                    0.625
                  ],
                  [
                    0.0,
                    4.375
                  ],
                  [
                    6.25,
                    7.5
                  ],
                  [
                    -2.5,
                    6.25
                  ],
                  [
                    -3.75,
                    -3.125
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 7
              },
              "controls": {
                "Rotate": {
                  "candidate_control": {
                    "by_person_pp": [
                      -4.0625,
                      -3.125,
                      1.25,
                      -4.0625,
                      2.8125,
                      4.375,
                      0.0,
                      -1.25,
                      0.625,
                      -2.5,
                      5.625,
                      8.4375,
                      1.25,
                      -1.5625
                    ],
                    "by_seed_pp": [
                      -1.0267857142857142,
                      2.142857142857143
                    ],
                    "fixed_trial_seed": 313,
                    "harmed": 0,
                    "left": "Assign",
                    "lost_trial_seed": 288,
                    "mean_pp": 0.5580357142857143,
                    "person_seed_pp": [
                      [
                        -8.125,
                        0.0
                      ],
                      [
                        0.0,
                        -6.25
                      ],
                      [
                        -3.125,
                        5.625
                      ],
                      [
                        -11.25,
                        3.125
                      ],
                      [
                        -0.625,
                        6.25
                      ],
                      [
                        -1.875,
                        10.625
                      ],
                      [
                        -2.5,
                        2.5
                      ],
                      [
                        -2.5,
                        0.0
                      ],
                      [
                        1.25,
                        0.0
                      ],
                      [
                        -1.875,
                        -3.125
                      ],
                      [
                        10.625,
                        0.625
                      ],
                      [
                        8.75,
                        8.125
                      ],
                      [
                        -1.25,
                        3.75
                      ],
                      [
                        -1.875,
                        -1.25
                      ]
                    ],
                    "right": "Rotate",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      3.4375,
                      -1.25,
                      3.75,
                      -1.25,
                      -1.875,
                      0.0,
                      -0.625,
                      -2.8125,
                      0.625,
                      1.25,
                      -3.4375,
                      -1.5625,
                      0.625,
                      -1.875
                    ],
                    "by_seed_pp": [
                      -0.4017857142857143,
                      -0.3125
                    ],
                    "fixed_trial_seed": 262,
                    "harmed": 0,
                    "left": "Rotate",
                    "lost_trial_seed": 278,
                    "mean_pp": -0.35714285714285715,
                    "person_seed_pp": [
                      [
                        7.5,
                        -0.625
                      ],
                      [
                        -3.125,
                        0.625
                      ],
                      [
                        7.5,
                        0.0
                      ],
                      [
                        1.25,
                        -3.75
                      ],
                      [
                        -3.125,
                        -0.625
                      ],
                      [
                        3.125,
                        -3.125
                      ],
                      [
                        1.875,
                        -3.125
                      ],
                      [
                        -5.0,
                        -0.625
                      ],
                      [
                        1.875,
                        -0.625
                      ],
                      [
                        -1.25,
                        3.75
                      ],
                      [
                        -10.625,
                        3.75
                      ],
                      [
                        -2.5,
                        -0.625
                      ],
                      [
                        -1.25,
                        2.5
                      ],
                      [
                        -1.875,
                        -1.875
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Assign": {
                    "selected": {
                      "gradient_l2": 21.147572381155832,
                      "train_acc": 0.8620364010989011,
                      "train_loss": 1.2667815216950007,
                      "val_acc": 0.8113839285714286,
                      "val_ce_original": 0.460929984036757
                    },
                    "selected_epoch_median": 58.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.269572544097894,
                        "train_acc": 0.7405992445054944,
                        "train_loss": 2.067005038130415,
                        "val_acc": 0.6685353708791208,
                        "val_ce_original": 1.1506203510171296
                      },
                      "11-20": {
                        "gradient_l2": 26.14372824941363,
                        "train_acc": 0.8083748282967035,
                        "train_loss": 1.6637691837909458,
                        "val_acc": 0.743123282967033,
                        "val_ce_original": 0.5305315694942766
                      },
                      "21-30": {
                        "gradient_l2": 24.693732265063698,
                        "train_acc": 0.8272772149725275,
                        "train_loss": 1.530098155648499,
                        "val_acc": 0.7547132554945054,
                        "val_ce_original": 0.5172257081206355
                      },
                      "81-90": {
                        "gradient_l2": 21.06639403275081,
                        "train_acc": 0.8792303399725274,
                        "train_loss": 1.1347684784659318,
                        "val_acc": 0.7634787087912088,
                        "val_ce_original": 0.5457502466075275
                      },
                      "91-100": {
                        "gradient_l2": 19.963966502462114,
                        "train_acc": 0.8854824862637364,
                        "train_loss": 1.087495217889875,
                        "val_acc": 0.7648008241758241,
                        "val_ce_original": 0.5411074222236568
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Rotate": {
                    "selected": {
                      "gradient_l2": 23.446377277374268,
                      "train_acc": 0.8685396634615383,
                      "train_loss": 1.2041353614448191,
                      "val_acc": 0.8027129120879122,
                      "val_ce_original": 0.515042356918661
                    },
                    "selected_epoch_median": 62.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.415025554384503,
                        "train_acc": 0.7419900412087913,
                        "train_loss": 2.0659499115177566,
                        "val_acc": 0.6661744505494506,
                        "val_ce_original": 1.3188701750140408
                      },
                      "11-20": {
                        "gradient_l2": 30.11627123015268,
                        "train_acc": 0.8084950206043956,
                        "train_loss": 1.6585279360086052,
                        "val_acc": 0.7385044642857143,
                        "val_ce_original": 0.5792054896071858
                      },
                      "21-30": {
                        "gradient_l2": 27.85311829021999,
                        "train_acc": 0.8294642857142857,
                        "train_loss": 1.5087280341229594,
                        "val_acc": 0.756292925824176,
                        "val_ce_original": 0.5461730383260518
                      },
                      "81-90": {
                        "gradient_l2": 23.83403749806541,
                        "train_acc": 0.8801510989010989,
                        "train_loss": 1.1157297937752126,
                        "val_acc": 0.7703125000000001,
                        "val_ce_original": 0.5900706538816495
                      },
                      "91-100": {
                        "gradient_l2": 22.886969477789744,
                        "train_acc": 0.8870235233516484,
                        "train_loss": 1.0653942975491941,
                        "val_acc": 0.7683293269230769,
                        "val_ce_original": 0.6037610630067636
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Assign": {
                  "accuracy_pp": 72.09821428571429,
                  "kappa": 0.4419642857142857,
                  "macro_f1": 0.6968385742157431,
                  "nll": 0.6350358637140244,
                  "parameters": 8322,
                  "recall": [
                    0.7517857142857144,
                    0.6901785714285714
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Rotate": {
                  "accuracy_pp": 71.54017857142857,
                  "kappa": 0.4308035714285715,
                  "macro_f1": 0.6973558537487928,
                  "nll": 0.740834837808763,
                  "parameters": 8322,
                  "recall": [
                    0.75625,
                    0.6745535714285714
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.847222222222222,
                  0.1470588235294118,
                  0.625,
                  -2.5675675675675675,
                  0.06756756756756754,
                  -2.986111111111111,
                  0.4166666666666667,
                  0.0,
                  -0.9722222222222222
                ],
                "by_seed_pp": [
                  -0.6250522968789223,
                  -1.1786877176454058
                ],
                "fixed_trial_seed": 781,
                "harmed": 0,
                "left": "Assign",
                "lost_trial_seed": 899,
                "mean_pp": -0.901870007262164,
                "person_seed_pp": [
                  [
                    0.4166666666666667,
                    -6.111111111111111
                  ],
                  [
                    -1.6176470588235294,
                    1.911764705882353
                  ],
                  [
                    -0.1388888888888889,
                    1.3888888888888888
                  ],
                  [
                    -1.4864864864864864,
                    -3.6486486486486487
                  ],
                  [
                    -0.8108108108108109,
                    0.9459459459459459
                  ],
                  [
                    -1.5277777777777777,
                    -4.444444444444445
                  ],
                  [
                    -0.2777777777777778,
                    1.1111111111111112
                  ],
                  [
                    0.7894736842105263,
                    -0.7894736842105263
                  ],
                  [
                    -0.9722222222222222,
                    -0.9722222222222222
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Rotate": {
                  "candidate_control": {
                    "by_person_pp": [
                      -5.416666666666667,
                      0.8088235294117647,
                      0.763888888888889,
                      -1.5540540540540542,
                      -0.6756756756756757,
                      -5.069444444444445,
                      1.3888888888888888,
                      -0.7236842105263158,
                      -0.8333333333333334
                    ],
                    "by_seed_pp": [
                      -0.5410338098676593,
                      -1.9725788740236625
                    ],
                    "fixed_trial_seed": 827,
                    "harmed": 2,
                    "left": "Assign",
                    "lost_trial_seed": 992,
                    "mean_pp": -1.256806341945661,
                    "person_seed_pp": [
                      [
                        -0.8333333333333334,
                        -10.0
                      ],
                      [
                        -1.0294117647058822,
                        2.6470588235294117
                      ],
                      [
                        2.2222222222222223,
                        -0.6944444444444444
                      ],
                      [
                        0.2702702702702703,
                        -3.3783783783783785
                      ],
                      [
                        -2.2972972972972974,
                        0.9459459459459459
                      ],
                      [
                        -3.611111111111111,
                        -6.527777777777778
                      ],
                      [
                        1.1111111111111112,
                        1.6666666666666667
                      ],
                      [
                        0.13157894736842105,
                        -1.5789473684210527
                      ],
                      [
                        -0.8333333333333334,
                        -0.8333333333333334
                      ]
                    ],
                    "right": "Rotate",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.5694444444444446,
                      -0.661764705882353,
                      -0.13888888888888884,
                      -1.0135135135135136,
                      0.7432432432432432,
                      2.0833333333333335,
                      -0.9722222222222222,
                      0.7236842105263158,
                      -0.1388888888888889
                    ],
                    "by_seed_pp": [
                      -0.08401848701126309,
                      0.7938911563782566
                    ],
                    "fixed_trial_seed": 785,
                    "harmed": 0,
                    "left": "Rotate",
                    "lost_trial_seed": 738,
                    "mean_pp": 0.3549363346834967,
                    "person_seed_pp": [
                      [
                        1.25,
                        3.888888888888889
                      ],
                      [
                        -0.5882352941176471,
                        -0.7352941176470589
                      ],
                      [
                        -2.361111111111111,
                        2.0833333333333335
                      ],
                      [
                        -1.7567567567567568,
                        -0.2702702702702703
                      ],
                      [
                        1.4864864864864864,
                        0.0
                      ],
                      [
                        2.0833333333333335,
                        2.0833333333333335
                      ],
                      [
                        -1.3888888888888888,
                        -0.5555555555555556
                      ],
                      [
                        0.6578947368421053,
                        0.7894736842105263
                      ],
                      [
                        -0.1388888888888889,
                        -0.1388888888888889
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Assign": {
                    "selected": {
                      "gradient_l2": 20.44609393013848,
                      "train_acc": 0.7485637761624261,
                      "train_loss": 2.025501694363294,
                      "val_acc": 0.752861624326584,
                      "val_ce_original": 0.5208234126020592
                    },
                    "selected_epoch_median": 55.5,
                    "spikes": {
                      "fit-Assign-BNCI2014004-seed0-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          86
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed0-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          70,
                          86,
                          96,
                          98
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed0-outer4": {
                        "train_loss": [],
                        "val_ce_original": [
                          68,
                          95
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed0-outer5": {
                        "train_loss": [],
                        "val_ce_original": [
                          88,
                          93,
                          99
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed0-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          95
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed0-outer7": {
                        "train_loss": [],
                        "val_ce_original": [
                          74
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed0-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          88
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed1-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          77
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed1-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          85
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed1-outer4": {
                        "train_loss": [],
                        "val_ce_original": [
                          81
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed1-outer5": {
                        "train_loss": [],
                        "val_ce_original": [
                          89,
                          94
                        ]
                      },
                      "fit-Assign-BNCI2014004-seed1-outer7": {
                        "train_loss": [],
                        "val_ce_original": [
                          53
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.94621854358249,
                        "train_acc": 0.7087949811346285,
                        "train_loss": 2.236766733194761,
                        "val_acc": 0.7124369966898171,
                        "val_ce_original": 0.5610565043400061
                      },
                      "11-20": {
                        "gradient_l2": 23.78581823243035,
                        "train_acc": 0.732320547494697,
                        "train_loss": 2.1173532445281724,
                        "val_acc": 0.7274044449939018,
                        "val_ce_original": 0.5390916041274633
                      },
                      "21-30": {
                        "gradient_l2": 22.960751236809624,
                        "train_acc": 0.7387661583381155,
                        "train_loss": 2.0818923285710125,
                        "val_acc": 0.727355007072319,
                        "val_ce_original": 0.5429883966344645
                      },
                      "81-90": {
                        "gradient_l2": 19.18319125175476,
                        "train_acc": 0.7553726795730231,
                        "train_loss": 1.989944986336131,
                        "val_acc": 0.6661523952222107,
                        "val_ce_original": 0.8239792908680437
                      },
                      "91-100": {
                        "gradient_l2": 20.683518775304155,
                        "train_acc": 0.7562547046994219,
                        "train_loss": 1.9850128399355296,
                        "val_acc": 0.6615189142316376,
                        "val_ce_original": 0.9269516183090014
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Rotate": {
                    "selected": {
                      "gradient_l2": 22.782524055904812,
                      "train_acc": 0.7611177138495356,
                      "train_loss": 1.9943974719179798,
                      "val_acc": 0.7613941180092691,
                      "val_ce_original": 0.5175564133884691
                    },
                    "selected_epoch_median": 80.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 30.445783403184677,
                        "train_acc": 0.716228348982156,
                        "train_loss": 2.251202772297538,
                        "val_acc": 0.7190980576326649,
                        "val_ce_original": 0.5614372975291604
                      },
                      "11-20": {
                        "gradient_l2": 25.414786858028833,
                        "train_acc": 0.7423947519246544,
                        "train_loss": 2.114465490615844,
                        "val_acc": 0.7345291870710722,
                        "val_ce_original": 0.5398335798485585
                      },
                      "21-30": {
                        "gradient_l2": 24.715056546529134,
                        "train_acc": 0.7478085125804428,
                        "train_loss": 2.0810381595232443,
                        "val_acc": 0.7385293256325719,
                        "val_ce_original": 0.5377486404048458
                      },
                      "81-90": {
                        "gradient_l2": 19.272388463550143,
                        "train_acc": 0.76504559555796,
                        "train_loss": 1.9593080093745507,
                        "val_acc": 0.7360609844777044,
                        "val_ce_original": 0.5462237598194152
                      },
                      "91-100": {
                        "gradient_l2": 20.84116118219164,
                        "train_acc": 0.765778226143097,
                        "train_loss": 1.9522098564945882,
                        "val_acc": 0.7378993964029178,
                        "val_ce_original": 0.5449025856007841
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": false,
              "summary": {
                "Assign": {
                  "accuracy_pp": 71.18992573584937,
                  "kappa": 0.4237985147169874,
                  "macro_f1": 0.7085909654316778,
                  "nll": 0.5569360813865928,
                  "parameters": 7554,
                  "recall": [
                    0.7047117680115617,
                    0.7190867467054258
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Rotate": {
                  "accuracy_pp": 72.44673207779503,
                  "kappa": 0.44893464155590057,
                  "macro_f1": 0.7228701338903794,
                  "nll": 0.5538116056033755,
                  "parameters": 7554,
                  "recall": [
                    0.7086434086305088,
                    0.7402912329253918
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.5210084033613445,
                  1.0,
                  -1.5,
                  2.2222222222222223
                ],
                "by_seed_pp": [
                  -2.5105042016806722,
                  2.111111111111111
                ],
                "fixed_trial_seed": 40,
                "harmed": 0,
                "left": "Assign",
                "lost_trial_seed": 43,
                "mean_pp": -0.19969654528478054,
                "person_seed_pp": [
                  [
                    -5.042016806722689,
                    0.0
                  ],
                  [
                    -1.0,
                    3.0
                  ],
                  [
                    -4.0,
                    1.0
                  ],
                  [
                    0.0,
                    4.444444444444445
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {
                "Rotate": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.42016806722689076,
                      1.5,
                      1.0,
                      0.5555555555555556
                    ],
                    "by_seed_pp": [
                      0.7100840336134454,
                      0.6076097105508871
                    ],
                    "fixed_trial_seed": 28,
                    "harmed": 0,
                    "left": "Assign",
                    "lost_trial_seed": 23,
                    "mean_pp": 0.6588468720821661,
                    "person_seed_pp": [
                      [
                        0.8403361344537815,
                        -1.680672268907563
                      ],
                      [
                        1.0,
                        2.0
                      ],
                      [
                        1.0,
                        1.0
                      ],
                      [
                        0.0,
                        1.1111111111111112
                      ]
                    ],
                    "right": "Rotate",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.100840336134454,
                      -0.5,
                      -2.5,
                      1.6666666666666667
                    ],
                    "by_seed_pp": [
                      -3.2205882352941178,
                      1.503501400560224
                    ],
                    "fixed_trial_seed": 32,
                    "harmed": 0,
                    "left": "Rotate",
                    "lost_trial_seed": 40,
                    "mean_pp": -0.8585434173669466,
                    "person_seed_pp": [
                      [
                        -5.882352941176471,
                        1.680672268907563
                      ],
                      [
                        -2.0,
                        1.0
                      ],
                      [
                        -5.0,
                        0.0
                      ],
                      [
                        0.0,
                        3.3333333333333335
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 1
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Assign": {
                    "selected": {
                      "gradient_l2": 8.101422935724258,
                      "train_acc": 0.9958522896803563,
                      "train_loss": 0.11042596981860697,
                      "val_acc": 0.8878332696051168,
                      "val_ce_original": 0.3362493831664324
                    },
                    "selected_epoch_median": 40.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.641784691810606,
                        "train_acc": 0.8518761479881636,
                        "train_loss": 1.4045065570622683,
                        "val_acc": 0.517578125,
                        "val_ce_original": 3.8747909396886824
                      },
                      "11-20": {
                        "gradient_l2": 13.051722067594529,
                        "train_acc": 0.986193829845913,
                        "train_loss": 0.35723235295154154,
                        "val_acc": 0.674564837666852,
                        "val_ce_original": 1.1420459140092136
                      },
                      "21-30": {
                        "gradient_l2": 9.22340692281723,
                        "train_acc": 0.9954457111093775,
                        "train_loss": 0.16973452568054198,
                        "val_acc": 0.8291671735956617,
                        "val_ce_original": 0.37629038877785204
                      },
                      "81-90": {
                        "gradient_l2": 4.366128513216973,
                        "train_acc": 0.9992341533151023,
                        "train_loss": 0.03663331332791131,
                        "val_acc": 0.8322246072024472,
                        "val_ce_original": 0.4126080734655261
                      },
                      "91-100": {
                        "gradient_l2": 5.145712350308894,
                        "train_acc": 0.9991199473123048,
                        "train_loss": 0.03785504803527147,
                        "val_acc": 0.8427947285177975,
                        "val_ce_original": 0.40695289727300404
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Rotate": {
                    "selected": {
                      "gradient_l2": 8.369836121797562,
                      "train_acc": 0.9958364128842937,
                      "train_loss": 0.10518136422615498,
                      "val_acc": 0.8875682181590656,
                      "val_ce_original": 0.3669756483286619
                    },
                    "selected_epoch_median": 50.5,
                    "spikes": {
                      "fit-Rotate-Zhou2016-seed1-outer0": {
                        "train_loss": [
                          98
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 26.938092243671417,
                        "train_acc": 0.854439981091557,
                        "train_loss": 1.3674948554486035,
                        "val_acc": 0.5103515625,
                        "val_ce_original": 4.7059189565479755
                      },
                      "11-20": {
                        "gradient_l2": 13.344366645812988,
                        "train_acc": 0.9846949892968497,
                        "train_loss": 0.341739808768034,
                        "val_acc": 0.6413601918798665,
                        "val_ce_original": 1.5625296410173177
                      },
                      "21-30": {
                        "gradient_l2": 9.635463863611221,
                        "train_acc": 0.9944856636637623,
                        "train_loss": 0.17066385382786392,
                        "val_acc": 0.8245867804505005,
                        "val_ce_original": 0.39046566225588325
                      },
                      "81-90": {
                        "gradient_l2": 4.322179809212685,
                        "train_acc": 0.9991248070148064,
                        "train_loss": 0.037627407821128146,
                        "val_acc": 0.8331407727335929,
                        "val_ce_original": 0.424314471706748
                      },
                      "91-100": {
                        "gradient_l2": 5.84248598664999,
                        "train_acc": 0.9981925593600557,
                        "train_loss": 0.04326131123525556,
                        "val_acc": 0.8353546040739711,
                        "val_ce_original": 0.4474831216037274
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Assign": {
                  "accuracy_pp": 80.41281512605042,
                  "kappa": 0.60808978589333,
                  "macro_f1": 0.8021901884231984,
                  "nll": 0.4799085988013867,
                  "parameters": 8258,
                  "recall": [
                    0.7819444444444444,
                    0.825951035781544
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Rotate": {
                  "accuracy_pp": 79.75396825396825,
                  "kappa": 0.594969584904829,
                  "macro_f1": 0.7954317108485414,
                  "nll": 0.5211274169546138,
                  "parameters": 8258,
                  "recall": [
                    0.7922222222222222,
                    0.8026553672316384
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.5289878682954663,
          "fit_count": 216,
          "fit_seal_sha256": "c730466e3f51f39b4123f40daac8aee3f69b9dd6f00042db6e2b9fc57446f0fd",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "640880476eac17d4a17b80609d7816bf660d4a4e2f2702a3267d3d4d69033148",
            "artifact_manifest_sha256": "a885c830e95efcfc485df4c3a7f49c5b9b08e37fc47a5fc96ca415f0f02b2c33",
            "contract_sha256": "3b2b34e7d775f300f8325d3eea3885436db3214aff520efb7d5d5006ab94dfea",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
            "transaction_id": "2026-12-28_mvcnet_credit_lab10-tx",
            "transfer_bytes": 87062431,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-credit-v1",
          "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Assign",
              "outer": 1,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 78,
              "seed": 0,
              "source_only_shadow_epoch": 74,
              "task_id": "fit-Assign-BNCI2014001-seed0-outer1"
            },
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Rotate",
              "outer": 0,
              "primary_acc_ties": 1,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 19,
              "seed": 0,
              "source_only_shadow_epoch": 78,
              "task_id": "fit-Rotate-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Rotate",
              "outer": 8,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 68,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-Rotate-BNCI2014004-seed0-outer8"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-28_mvcnet_credit_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-credit-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-credit-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-credit-v1",
      "round_id": "mvcnet-md5-credit-v1",
      "run": {
        "bundle_id": "2026-12-28_mvcnet_credit_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.2,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-27T20:46:16.750815+00:00",
        "round_id": "mvcnet-md5-credit-v1",
        "run_prefix": "2026-12-28_mvcnet_credit_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T20:50:20.236244+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T20:51:08.023294+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T20:52:06.416290+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3b2b34e7d775f300f8325d3eea3885436db3214aff520efb7d5d5006ab94dfea",
                "execution_seconds": 54.58586621284485,
                "queue_seconds": 0.997981071472168,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_credit_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 55.58384728431702
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T21:05:50.434456+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3b2b34e7d775f300f8325d3eea3885436db3214aff520efb7d5d5006ab94dfea",
                "execution_seconds": 877.5758943557739,
                "queue_seconds": 2.0358383655548096,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_credit_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 879.6117327213287
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T21:22:00.270274+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3b2b34e7d775f300f8325d3eea3885436db3214aff520efb7d5d5006ab94dfea",
                "execution_seconds": 1845.5246422290802,
                "queue_seconds": 3.085649251937866,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_credit_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1848.610291481018
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T21:36:02.803410+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3b2b34e7d775f300f8325d3eea3885436db3214aff520efb7d5d5006ab94dfea",
                "execution_seconds": 2408.899268388748,
                "queue_seconds": 3.085649251937866,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-28_mvcnet_credit_lab10-full-w1",
                "transaction_id": "2026-12-28_mvcnet_credit_lab10-tx",
                "waiting_for_resources"
```
