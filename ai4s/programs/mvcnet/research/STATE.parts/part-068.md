# State 阅读分段 68

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`b33e7c73ae8f99cedf1826b019198b5cbb302b9510022e3b30aa4e40fac38f82`。UTF-8 字节范围：[33500000, 34000000) / 34406103。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
10076,
                  "parameters": 15216506,
                  "recall": [
                    0.7813988095238096,
                    0.7476190476190475
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 77.38095238095238,
                  "kappa": 0.5476190476190477,
                  "macro_f1": 0.7730199697058259,
                  "nll": 0.4823257920516561,
                  "parameters": 5506,
                  "recall": [
                    0.7941468253968254,
                    0.7534722222222223
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 2.5553902116402116,
          "fit_count": 144,
          "fit_seal_sha256": "f4b701214a2811ae4199e23b01666d68e24a801070bfd80c68c715f7435ce9cf",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "b602b5fb40a850b3befeafc3320a8324c0c53dfb38790ba788e563baa46a54d7",
            "artifact_manifest_sha256": "d001de7e51fc5fe021893708dd7ee6f5c95a206c25cb85366c1b7bacab3908a0",
            "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx",
            "transfer_bytes": 51481640,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cojoint-v1",
          "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "RawJoint",
              "outer": 3,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 83,
              "seed": 2,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-RawJoint-BNCI2014004-seed2-outer3"
            },
            {
              "arm": "S0",
              "outer": 7,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 77,
              "seed": 2,
              "source_only_shadow_epoch": 58,
              "task_id": "fit-S0-BNCI2014004-seed2-outer7"
            },
            {
              "arm": "RawJoint",
              "outer": 1,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 67,
              "seed": 3,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-RawJoint-BNCI2014004-seed3-outer1"
            },
            {
              "arm": "S0",
              "outer": 7,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 74,
              "seed": 3,
              "source_only_shadow_epoch": 85,
              "task_id": "fit-S0-BNCI2014004-seed3-outer7"
            },
            {
              "arm": "S0",
              "outer": 8,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 87,
              "seed": 3,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-S0-BNCI2014004-seed3-outer8"
            },
            {
              "arm": "Uniform",
              "outer": 8,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 77,
              "seed": 3,
              "source_only_shadow_epoch": 81,
              "task_id": "fit-Uniform-BNCI2014004-seed3-outer8"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cojoint-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cojoint-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cojoint-v1",
      "round_id": "mvcnet-md5-cojoint-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cojoint_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 14.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-29T17:04:46.989608+00:00",
        "round_id": "mvcnet-md5-cojoint-v1",
        "run_prefix": "2026-12-30_mvcnet_cojoint_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-29T17:07:52.651703+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-29T17:08:51.622857+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T17:10:04.102787+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
                "execution_seconds": 37.236533641815186,
                "queue_seconds": 33.06147336959839,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 70.29800701141357
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T17:40:15.626460+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
                "execution_seconds": 1636.5850286483765,
                "queue_seconds": 38.6642689704895,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1675.249297618866
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-29T17:48:38.495677+00:00",
            "result": {
              "analysis_receipt_sha256": "b602b5fb40a850b3befeafc3320a8324c0c53dfb38790ba788e563baa46a54d7",
              "artifact_manifest_sha256": "d001de7e51fc5fe021893708dd7ee6f5c95a206c25cb85366c1b7bacab3908a0",
              "contract_sha256": "3ee60e44704a725214c8401e2d03643d68488b173a5c6c65df424027d8b4f63c",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cojoint_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cojoint_lab10-tx",
              "transfer_bytes": 51481640,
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
          "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Dense": 76.65895061728394,
                    "Fixed": 69.46373456790124,
                    "PostPair": 74.2091049382716,
                    "WholePair": 67.26466049382717
                  },
                  "by_person_pp": {
                    "Dense": [
                      82.63888888888889,
                      59.02777777777778,
                      93.40277777777779,
                      71.52777777777777,
                      74.47916666666667,
                      67.01388888888889,
                      78.47222222222221,
                      80.38194444444444,
                      82.98611111111111
                    ],
                    "Fixed": [
                      76.5625,
                      52.60416666666667,
                      88.19444444444444,
                      57.291666666666664,
                      70.48611111111111,
                      56.423611111111114,
                      65.45138888888889,
                      77.43055555555556,
                      80.72916666666667
                    ],
                    "PostPair": [
                      79.6875,
                      52.08333333333333,
                      91.14583333333333,
                      67.53472222222223,
                      71.00694444444444,
                      61.80555555555556,
                      78.81944444444444,
                      82.63888888888889,
                      83.15972222222221
                    ],
                    "WholePair": [
                      70.48611111111111,
                      51.5625,
                      85.76388888888889,
                      53.64583333333333,
                      64.93055555555556,
                      52.43055555555556,
                      76.38888888888889,
                      74.30555555555556,
                      75.86805555555556
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  3.125,
                  -0.5208333333333334,
                  2.9513888888888893,
                  10.243055555555555,
                  0.5208333333333334,
                  5.381944444444445,
                  13.368055555555555,
                  5.208333333333333,
                  2.4305555555555554
                ],
                "by_seed_pp": [
                  5.054012345679013,
                  4.436728395061728
                ],
                "fixed_trial_seed": 570,
                "harmed": 0,
                "left": "PostPair",
                "lost_trial_seed": 324,
                "mean_pp": 4.74537037037037,
                "person_seed_pp": [
                  [
                    3.8194444444444446,
                    2.4305555555555554
                  ],
                  [
                    0.6944444444444444,
                    -1.7361111111111112
                  ],
                  [
                    4.513888888888889,
                    1.3888888888888888
                  ],
                  [
                    13.194444444444445,
                    7.291666666666667
                  ],
                  [
                    0.0,
                    1.0416666666666667
                  ],
                  [
                    6.25,
                    4.513888888888889
                  ],
                  [
                    9.375,
                    17.36111111111111
                  ],
                  [
                    5.555555555555555,
                    4.861111111111111
                  ],
                  [
                    2.0833333333333335,
                    2.7777777777777777
                  ]
                ],
                "right": "Fixed",
                "risk_pass": true,
                "severe": 0,
                "wins": 8
              },
              "controls": {
                "Dense": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.9513888888888893,
                      -6.944444444444445,
                      -2.2569444444444446,
                      -3.9930555555555554,
                      -3.4722222222222223,
                      -5.208333333333334,
                      0.3472222222222223,
                      2.2569444444444446,
                      0.1736111111111111
                    ],
                    "by_seed_pp": [
                      -2.5077160493827164,
                      -2.3919753086419755
                    ],
                    "fixed_trial_seed": 304,
                    "harmed": 2,
                    "left": "PostPair",
                    "lost_trial_seed": 431,
                    "mean_pp": -2.449845679012346,
                    "person_seed_pp": [
                      [
                        -3.8194444444444446,
                        -2.0833333333333335
                      ],
                      [
                        -6.25,
                        -7.638888888888889
                      ],
                      [
                        -2.7777777777777777,
                        -1.7361111111111112
                      ],
                      [
                        -5.555555555555555,
                        -2.4305555555555554
                      ],
                      [
                        -3.4722222222222223,
                        -3.4722222222222223
                      ],
                      [
                        -6.25,
                        -4.166666666666667
                      ],
                      [
                        3.125,
                        -2.4305555555555554
                      ],
                      [
                        2.0833333333333335,
                        2.4305555555555554
                      ],
                      [
                        0.3472222222222222,
                        0.0
                      ]
                    ],
                    "right": "Dense",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      6.076388888888889,
                      6.423611111111111,
                      5.208333333333334,
                      14.23611111111111,
                      3.993055555555556,
                      10.590277777777779,
                      13.020833333333334,
                      2.951388888888889,
                      2.2569444444444446
                    ],
                    "by_seed_pp": [
                      7.561728395061729,
                      6.828703703703704
                    ],
                    "fixed_trial_seed": 676,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 303,
                    "mean_pp": 7.195216049382716,
                    "person_seed_pp": [
                      [
                        7.638888888888889,
                        4.513888888888889
                      ],
                      [
                        6.944444444444445,
                        5.902777777777778
                      ],
                      [
                        7.291666666666667,
                        3.125
                      ],
                      [
                        18.75,
                        9.722222222222221
                      ],
                      [
                        3.4722222222222223,
                        4.513888888888889
                      ],
                      [
                        12.5,
                        8.680555555555555
                      ],
                      [
                        6.25,
                        19.791666666666668
                      ],
                      [
                        3.4722222222222223,
                        2.4305555555555554
                      ],
                      [
                        1.7361111111111112,
                        2.7777777777777777
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  }
                },
                "WholePair": {
                  "candidate_control": {
                    "by_person_pp": [
                      9.20138888888889,
                      0.5208333333333333,
                      5.381944444444445,
                      13.88888888888889,
                      6.076388888888889,
                      9.375,
                      2.4305555555555554,
                      8.333333333333332,
                      7.291666666666666
                    ],
                    "by_seed_pp": [
                      7.214506172839506,
                      6.674382716049383
                    ],
                    "fixed_trial_seed": 736,
                    "harmed": 0,
                    "left": "PostPair",
                    "lost_trial_seed": 376,
                    "mean_pp": 6.944444444444445,
                    "person_seed_pp": [
                      [
                        10.416666666666666,
                        7.986111111111111
                      ],
                      [
                        3.125,
                        -2.0833333333333335
                      ],
                      [
                        7.291666666666667,
                        3.4722222222222223
                      ],
                      [
                        13.194444444444445,
                        14.583333333333334
                      ],
                      [
                        5.902777777777778,
                        6.25
                      ],
                      [
                        5.208333333333333,
                        13.541666666666666
                      ],
                      [
                        0.0,
                        4.861111111111111
                      ],
                      [
                        11.11111111111111,
                        5.555555555555555
                      ],
                      [
                        8.680555555555555,
                        5.902777777777778
                      ]
                    ],
                    "right": "WholePair",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -6.076388888888889,
                      -1.0416666666666665,
                      -2.4305555555555554,
                      -3.6458333333333335,
                      -5.555555555555555,
                      -3.993055555555556,
                      10.9375,
                      -3.125,
                      -4.861111111111111
                    ],
                    "by_seed_pp": [
                      -2.160493827160494,
                      -2.237654320987654
                    ],
                    "fixed_trial_seed": 491,
                    "harmed": 2,
                    "left": "WholePair",
                    "lost_trial_seed": 605,
                    "mean_pp": -2.199074074074074,
                    "person_seed_pp": [
                      [
                        -6.597222222222222,
                        -5.555555555555555
                      ],
                      [
                        -2.4305555555555554,
                        0.3472222222222222
                      ],
                      [
                        -2.7777777777777777,
                        -2.0833333333333335
                      ],
                      [
                        0.0,
                        -7.291666666666667
                      ],
                      [
                        -5.902777777777778,
                        -5.208333333333333
                      ],
                      [
                        1.0416666666666667,
                        -9.027777777777779
                      ],
                      [
                        9.375,
                        12.5
                      ],
                      [
                        -5.555555555555555,
                        -0.6944444444444444
                      ],
                      [
                        -6.597222222222222,
                        -3.125
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": false,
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
                  "Dense": {
                    "selected": {
                      "gradient_l2": 33.08813921610514,
                      "train_acc": 0.9507246376811594,
                      "train_loss": 1.7644480715195339,
                      "val_acc": 0.8764367816091954,
                      "val_ce_original": 0.4756094573272599
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.850345402293737,
                        "train_acc": 0.5406280193236715,
                        "train_loss": 4.856392047802608,
                        "val_acc": 0.3992337164750958,
                        "val_ce_original": 1.3588067498472
                      },
                      "11-20": {
                        "gradient_l2": 24.432852835125388,
                        "train_acc": 0.7643961352657004,
                        "train_loss": 3.772029265430238,
                        "val_acc": 0.6719348659003831,
                        "val_ce_original": 1.0839805904361937
                      },
                      "21-30": {
                        "gradient_l2": 28.701210403442385,
                        "train_acc": 0.8355797101449275,
                        "train_loss": 3.1233189544743967,
                        "val_acc": 0.7670498084291187,
                        "val_ce_original": 0.8046194338136249
                      },
                      "81-90": {
                        "gradient_l2": 33.81255081494649,
                        "train_acc": 0.9466666666666667,
                        "train_loss": 1.7808817978534437,
                        "val_acc": 0.8363984674329502,
                        "val_ce_original": 0.5008099216553901
                      },
                      "91-100": {
                        "gradient_l2": 32.61167725986904,
                        "train_acc": 0.9554106280193236,
                        "train_loss": 1.6877027357618013,
                        "val_acc": 0.8360153256704981,
                        "val_ce_original": 0.4827438169883357
                      }
                    }
                  },
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 30.117541842990452,
                      "train_acc": 0.909903381642512,
                      "train_loss": 2.3523604108227625,
                      "val_acc": 0.7998084291187739,
                      "val_ce_original": 0.6710251619418462
                    },
                    "selected_epoch_median": 94.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.963435970412359,
                        "train_acc": 0.4592753623188406,
                        "train_loss": 5.1676419377326965,
                        "val_acc": 0.34022988505747126,
                        "val_ce_original": 1.3724301212363774
                      },
                      "11-20": {
                        "gradient_l2": 16.63616601096259,
                        "train_acc": 0.6660386473429951,
                        "train_loss": 4.363462633887926,
                        "val_acc": 0.553544061302682,
                        "val_ce_original": 1.2131043536795512
                      },
                      "21-30": {
                        "gradient_l2": 21.751950682534112,
                        "train_acc": 0.7555555555555555,
                        "train_loss": 3.7738296359777457,
                        "val_acc": 0.6590038314176244,
                        "val_ce_original": 1.0134850045045216
                      },
                      "81-90": {
                        "gradient_l2": 30.13293977313571,
                        "train_acc": 0.9070531400966184,
                        "train_loss": 2.355043782956071,
                        "val_acc": 0.7541187739463602,
                        "val_ce_original": 0.6940883872409661
                      },
                      "91-100": {
                        "gradient_l2": 30.796410804324676,
                        "train_acc": 0.9145652173913044,
                        "train_loss": 2.2568445505367385,
                        "val_acc": 0.7597701149425288,
                        "val_ce_original": 0.6748765796422959
                      }
                    }
                  },
                  "PostPair": {
                    "selected": {
                      "gradient_l2": 35.31293551127116,
                      "train_acc": 0.9190821256038648,
                      "train_loss": 1.9625537577602599,
                      "val_acc": 0.8639846743295019,
                      "val_ce_original": 0.5144804699553384
                    },
                    "selected_epoch_median": 94.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.954518752627902,
                        "train_acc": 0.5160386473429952,
                        "train_loss": 4.938454143206278,
                        "val_acc": 0.3843869731800767,
                        "val_ce_original": 1.3621478120485941
                      },
                      "11-20": {
                        "gradient_l2": 23.709702973895602,
                        "train_acc": 0.721159420289855,
                        "train_loss": 3.914238604572084,
                        "val_acc": 0.6677203065134099,
                        "val_ce_original": 1.0987931559483208
                      },
                      "21-30": {
                        "gradient_l2": 27.353837092717484,
                        "train_acc": 0.7930193236714975,
                        "train_loss": 3.287096899747849,
                        "val_acc": 0.7550766283524903,
                        "val_ce_original": 0.8212372437119484
                      },
                      "81-90": {
                        "gradient_l2": 36.671150520112775,
                        "train_acc": 0.9159420289855073,
                        "train_loss": 1.9875812989970048,
                        "val_acc": 0.821360153256705,
                        "val_ce_original": 0.5351527918544081
                      },
                      "91-100": {
                        "gradient_l2": 36.66908496220906,
                        "train_acc": 0.9244444444444445,
                        "train_loss": 1.8935401680568853,
                        "val_acc": 0.8241379310344827,
                        "val_ce_original": 0.5166124670455853
                      }
                    }
                  },
                  "WholePair": {
                    "selected": {
                      "gradient_l2": 28.972842322455513,
                      "train_acc": 0.8451690821256039,
                      "train_loss": 2.6927147987816067,
                      "val_acc": 0.7816091954022988,
                      "val_ce_original": 0.7167117148637772
                    },
                    "selected_epoch_median": 96.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.872865801387363,
                        "train_acc": 0.4297342995169082,
                        "train_loss": 5.25457236038314,
                        "val_acc": 0.3203065134099617,
                        "val_ce_original": 1.3751997126473323
                      },
                      "11-20": {
                        "gradient_l2": 13.259306825531853,
                        "train_acc": 0.6115458937198067,
                        "train_loss": 4.572660603457027,
                        "val_acc": 0.5334291187739463,
                        "val_ce_original": 1.2356932885117002
                      },
                      "21-30": {
                        "gradient_l2": 17.55996782514784,
                        "train_acc": 0.7028502415458937,
                        "train_loss": 4.0327329920397865,
                        "val_acc": 0.6468390804597701,
                        "val_ce_original": 1.0450373315148882
                      },
                      "81-90": {
                        "gradient_l2": 29.84521709018283,
                        "train_acc": 0.846376811594203,
                        "train_loss": 2.71414819293552,
                        "val_acc": 0.7239463601532568,
                        "val_ce_original": 0.7444881344834964
                      },
                      "91-100": {
                        "gradient_l2": 30.07976065741645,
                        "train_acc": 0.8557004830917874,
                        "train_loss": 2.6246613936291805,
                        "val_acc": 0.7308429118773946,
                        "val_ce_original": 0.7229210118452707
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Dense": {
                  "accuracy_pp": 76.65895061728395,
                  "kappa": 0.6887860082304527,
                  "macro_f1": 0.7658578385947457,
                  "nll": 0.6403228036765158,
                  "parameters": 7748,
                  "recall": [
                    0.7716049382716048,
                    0.7708333333333335,
                    0.7484567901234569,
                    0.7754629629629631
                  ]
                },
                "Fixed": {
                  "accuracy_pp": 69.46373456790124,
                  "kappa": 0.592849794238683,
                  "macro_f1": 0.6933963782838037,
                  "nll": 0.7856632192384648,
                  "parameters": 7748,
                  "recall": [
                    0.7345679012345678,
                    0.6944444444444445,
                    0.6612654320987654,
                    0.6882716049382716
                  ]
                },
                "PostPair": {
                  "accuracy_pp": 74.20910493827162,
                  "kappa": 0.6561213991769548,
                  "macro_f1": 0.7407671454434495,
                  "nll": 0.671815879405215,
                  "parameters": 7748,
                  "recall": [
                    0.7515432098765431,
                    0.7515432098765432,
                    0.736111111111111,
                    0.7291666666666665
                  ]
                },
                "WholePair": {
                  "accuracy_pp": 67.26466049382717,
                  "kappa": 0.5635288065843622,
                  "macro_f1": 0.6706123381716934,
                  "nll": 0.8376602283308112,
                  "parameters": 7748,
                  "recall": [
                    0.691358024691358,
                    0.6473765432098765,
                    0.6481481481481481,
                    0.7037037037037037
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Dense": 82.46527777777777,
                    "Fixed": 78.76157407407408,
                    "PostPair": 83.13657407407408,
                    "WholePair": 73.0787037037037
                  },
                  "by_person_pp": {
                    "Dense": [
                      77.8125,
                      76.25,
                      80.0,
                      90.3125,
                      97.1875,
                      81.875,
                      91.5625,
                      85.3125,
                      61.875
                    ],
                    "Fixed": [
                      66.56249999999999,
                      67.91666666666667,
                      75.3125,
                      90.3125,
                      97.5,
                      79.375,
                      91.5625,
                      81.5625,
                      58.75
                    ],
                    "PostPair": [
                      78.125,
                      74.16666666666667,
                      81.5625,
                      90.625,
                      99.06250000000001,
                      79.6875,
                      90.9375,
                      85.625,
                      68.4375
                    ],
                    "WholePair": [
                      63.74999999999999,
                      57.08333333333333,
                      76.5625,
                      83.75,
                      98.75,
                      69.6875,
                      85.625,
                      65.0,
                      57.49999999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Dense": 80.0,
                    "Fixed": 76.07638888888889,
                    "PostPair": 79.79166666666667,
                    "WholePair": 70.55555555555556
                  },
                  "by_person_pp": {
                    "Dense": [
                      66.5625,
                      67.1875,
                      88.12500000000001,
                      82.8125,
                      94.6875,
                      80.0,
                      86.25,
                      91.56249999999999,
                      62.81250000000001
                    ],
                    "Fixed": [
                      59.06249999999999,
                      64.6875,
                      85.31249999999999,
                      78.4375,
                      94.0625,
                      76.25,
                      85.9375,
                      86.25,
                      54.6875
                    ],
                    "PostPair": [
                      69.0625,
                      67.8125,
                      85.625,
                      81.25,
                      97.1875,
                      77.8125,
                      86.87499999999999,
                      90.9375,
                      61.5625
                    ],
                    "WholePair": [
                      58.4375,
                      57.49999999999999,
                      85.625,
                      71.25,
                      95.93750000000001,
                      69.375,
                      78.75000000000001,
                      71.875,
                      46.25
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  10.78125,
                  4.464285714285714,
                  3.28125,
                  1.5625,
                  2.34375,
                  0.9375,
                  0.15625,
                  4.375,
                  8.28125
                ],
                "by_seed_pp": [
                  4.246031746031746,
                  3.794642857142857
                ],
                "fixed_trial_seed": 577,
                "harmed": 0,
                "left": "PostPair",
                "lost_trial_seed": 349,
                "mean_pp": 4.020337301587301,
                "person_seed_pp": [
                  [
                    12.8125,
                    8.75
                  ],
                  [
                    5.714285714285714,
                    3.2142857142857144
                  ],
                  [
                    3.75,
                    2.8125
                  ],
                  [
                    0.3125,
                    2.8125
                  ],
                  [
                    1.5625,
                    3.125
                  ],
                  [
                    0.625,
                    1.25
                  ],
                  [
                    0.9375,
                    -0.625
                  ],
                  [
                    5.3125,
                    3.4375
                  ],
                  [
                    7.1875,
                    9.375
                  ]
                ],
                "right": "Fixed",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "Dense": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.40625,
                      -0.5357142857142857,
                      -0.46875,
                      -0.625,
                      2.1875,
                      -2.1875,
                      0.0,
                      -0.15625,
                      2.65625
                    ],
                    "by_seed_pp": [
                      0.7440476190476191,
                      -0.23809523809523803
                    ],
                    "fixed_trial_seed": 265,
                    "harmed": 0,
                    "left": "PostPair",
                    "lost_trial_seed": 250,
                    "mean_pp": 0.25297619047619047,
                    "person_seed_pp": [
                      [
                        5.625,
                        -2.8125
                      ],
                      [
                        1.0714285714285714,
                        -2.142857142857143
                      ],
                      [
                        -1.25,
                        0.3125
                      ],
                      [
                        -1.875,
                        0.625
                      ],
                      [
                        1.25,
                        3.125
                      ],
                      [
                        -2.5,
                        -1.875
                      ],
                      [
                        -0.625,
                        0.625
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        5.625,
                        -0.3125
                      ]
                    ],
                    "right": "Dense",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      9.375,
                      5.0,
                      3.75,
                      2.1875,
                      0.15625,
                      3.125,
                      0.15625,
                      4.53125,
                      5.625
                    ],
                    "by_seed_pp": [
                      3.501984126984127,
                      4.032738095238096
                    ],
                    "fixed_trial_seed": 592,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 379,
                    "mean_pp": 3.767361111111111,
                    "person_seed_pp": [
                      [
                        7.1875,
                        11.5625
                      ],
                      [
                        4.642857142857143,
                        5.357142857142857
                      ],
                      [
                        5.0,
                        2.5
                      ],
                      [
                        2.1875,
                        2.1875
                      ],
                      [
                        0.3125,
                        0.0
                      ],
                      [
                        3.125,
                        3.125
                      ],
                      [
                        1.5625,
                        -1.25
                      ],
                      [
                        5.9375,
                        3.125
                      ],
                      [
                        1.5625,
                        9.6875
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  }
                },
                "WholePair": {
                  "candidate_control": {
                    "by_person_pp": [
                      12.5,
                      13.214285714285715,
                      2.5,
                      8.4375,
                      0.78125,
                      9.21875,
                      6.71875,
                      19.84375,
                      13.125
                    ],
                    "by_seed_pp": [
                      10.446428571428571,
                      8.740079365079364
                    ],
                    "fixed_trial_seed": 961,
                    "harmed": 0,
                    "left": "PostPair",
                    "lost_trial_seed": 419,
                    "mean_pp": 9.593253968253968,
                    "person_seed_pp": [
                      [
                        13.75,
                        11.25
                      ],
                      [
                        14.642857142857142,
                        11.785714285714286
                      ],
                      [
                        1.5625,
                        3.4375
                      ],
                      [
                        7.8125,
                        9.0625
                      ],
                      [
                        0.3125,
                        1.25
                      ],
                      [
                        12.1875,
                        6.25
                      ],
                      [
                        8.75,
                        4.6875
                      ],
                      [
                        22.1875,
                        17.5
                      ],
                      [
                        12.8125,
                        13.4375
                      ]
                    ],
                    "right": "WholePair",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.71875,
                      -8.75,
                      0.78125,
                      -6.875,
                      1.5625,
                      -8.28125,
                      -6.5625,
                      -15.46875,
                      -4.84375
                    ],
                    "by_seed_pp": [
                      -6.200396825396826,
                      -4.945436507936508
                    ],
                    "fixed_trial_seed": 389,
                    "harmed": 5,
                    "left": "WholePair",
                    "lost_trial_seed": 703,
                    "mean_pp": -5.572916666666667,
                    "person_seed_pp": [
                      [
                        -0.9375,
                        -2.5
                      ],
                      [
                        -8.928571428571429,
                        -8.571428571428571
                      ],
                      [
                        2.1875,
                        -0.625
                      ],
                      [
                        -7.5,
                        -6.25
                      ],
                      [
                        1.25,
                        1.875
                      ],
                      [
                        -11.5625,
                        -5.0
                      ],
                      [
                        -7.8125,
                        -5.3125
                      ],
                      [
                        -16.875,
                        -14.0625
                      ],
                      [
                        -5.625,
                        -4.0625
                      ]
                    ],
                    "right": "Fixed",
                    "risk_pass": false,
                    "severe": 1,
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
                  "Dense": {
                    "selected": {
                      "gradient_l2": 11.809159994125366,
                      "train_acc": 0.8597545394420395,
                      "train_loss": 1.6626176367203396,
                      "val_acc": 0.8014941077441078,
                      "val_ce_original": 0.5067713202701675
                    },
                    "selected_epoch_median": 70.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.29755379623837,
                        "train_acc": 0.729373572029822,
                        "train_loss": 2.348970514248919,
                        "val_acc": 0.6040863997113998,
                        "val_ce_original": 0.6803939110702938
                      },
                      "11-20": {
                        "gradient_l2": 13.198406412866381,
                        "train_acc": 0.810455672799423,
                        "train_loss": 1.9831053407545447,
                        "val_acc": 0.7334860509860509,
                        "val_ce_original": 0.5667436973088318
                      },
                      "21-30": {
                        "gradient_l2": 12.78425788084666,
                        "train_acc": 0.8349045514670516,
                        "train_loss": 1.8506682478940044,
                        "val_acc": 0.7497715247715248,
                        "val_ce_original": 0.5265721146017314
                      },
                      "81-90": {
                        "gradient_l2": 10.820525288581848,
                        "train_acc": 0.8852540283790283,
                        "train_loss": 1.5650262993463762,
                        "val_acc": 0.7573184223184223,
                        "val_ce_original": 0.5278903043932385
                      },
                      "91-100": {
                        "gradient_l2": 11.069440571467082,
                        "train_acc": 0.8898250360750359,
                        "train_loss": 1.5344880925836388,
                        "val_acc": 0.7580110630110629,
                        "val_ce_original": 0.5272318988210625
                      }
                    }
                  },
                  "Fixed": {
                    "selected": {
                      "gradient_l2": 8.4847621122996,
                      "train_acc": 0.8140910594035593,
                      "train_loss": 2.0607443809509274,
                      "val_acc": 0.73628848003848,
                      "val_ce_original": 0.5716461630331146
                    },
                    "selected_epoch_median": 65.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.882075060738458,
                        "train_acc": 0.6460405393217893,
                        "train_loss": 2.622179409971944,
                        "val_acc": 0.5445289201539202,
                        "val_ce_original": 0.6895690311988194
                      },
                      "11-20": {
                        "gradient_l2": 9.775531699922348,
                        "train_acc": 0.7478710467772969,
                        "train_loss": 2.345795377537056,
                        "val_acc": 0.6431204906204907,
                        "val_ce_original": 0.6411445077094766
                      },
                      "21-30": {
                        "gradient_l2": 9.554959609773425,
                        "train_acc": 0.7763945256132757,
                        "train_loss": 2.2210859292304073,
                        "val_acc": 0.6655297017797017,
                        "val_ce_original": 0.6084501174588999
                      },
                      "81-90": {
                        "gradient_l2": 9.085677981376648,
                        "train_acc": 0.819313897907648,
                        "train_loss": 1.9896660655957679,
                        "val_acc": 0.6968178811928811,
                        "val_ce_original": 0.5752446501619285
                      },
                      "91-100": {
                        "gradient_l2": 8.599861431121825,
                        "train_acc": 0.8244784151034152,
                        "train_loss": 1.967840886380937,
                        "val_acc": 0.697960557960558,
                        "val_ce_original": 0.5776171656946341
                      }
                    }
                  },
                  "PostPair": {
                    "selected": {
                      "gradient_l2": 11.161697917514378,
                      "train_acc": 0.8417418229918229,
                      "train_loss": 1.7515477913397328,
                      "val_acc": 0.7937229437229437,
                      "val_ce_original": 0.5173773827652136
                    },
                    "selected_epoch_median": 73.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.356604123115538,
                        "train_acc": 0.7184574164261663,
                        "train_loss": 2.392295169984853,
                        "val_acc": 0.5921747234247234,
                        "val_ce_original": 0.6811203037699064
                      },
                      "11-20": {
                        "gradient_l2": 11.482577827241684,
                        "train_acc": 0.7930337602212602,
                        "train_loss": 2.064543756941954,
                        "val_acc": 0.7252726671476672,
                        "val_ce_original": 0.5716568532917234
                      },
                      "21-30": {
                        "gradient_l2": 11.071596397293938,
                        "train_acc": 0.8148667478354978,
                        "train_loss": 1.946343949845544,
                        "val_acc": 0.741906265031265,
                        "val_ce_original": 0.5316425409995849
                      },
                      "81-90": {
                        "gradient_l2": 9.836822083261277,
                        "train_acc": 0.8535284391534391,
                        "train_loss": 1.7150386203108008,
                        "val_acc": 0.7554891173641173,
                        "val_ce_original": 0.5267528182930418
                      },
                      "91-100": {
                        "gradient_l2": 9.600863146781924,
                        "train_acc": 0.8553306878306879,
                        "train_loss": 1.697681945120847,
                        "val_acc": 0.7577678571428572,
                        "val_ce_original": 0.5276982553303242
                      }
                    }
                  },
                  "WholePair": {
                    "selected": {
                      "gradient_l2": 7.973658508724636,
                      "train_acc": 0.7253449675324677,
                      "train_loss": 2.3298251227096274,
                      "val_acc": 0.6874729437229437,
                      "val_ce_original": 0.6297315806150436
                    },
                    "selected_epoch_median": 45.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 7.386072742938994,
                        "train_acc": 0.6174584385521886,
                        "train_loss": 2.6751541722703864,
                        "val_acc": 0.5255528499278499,
                        "val_ce_original": 0.6909324596325557
                      },
                      "11-20": {
                        "gradient_l2": 7.311394206682841,
                        "train_acc": 0.6958170995670997,
                        "train_loss": 2.4844273934540926,
                        "val_acc": 0.6076205507455507,
                        "val_ce_original": 0.6633591658539242
                      },
                      "21-30": {
                        "gradient_l2": 7.615210409959157,
                        "train_acc": 0.7184199134199134,
                        "train_loss": 2.4051921455506924,
                        "val_acc": 0.6293515512265512,
                        "val_ce_original": 0.6436319871909089
                      },
                      "81-90": {
                        "gradient_l2": 7.058254351880816,
                        "train_acc": 0.7490754268879268,
                        "train_loss": 2.2725204705088227,
                        "val_acc": 0.6476103294853295,
                        "val_ce_original": 0.6309370229641597
                      },
                      "91-100": {
                        "gradient_l2": 6.778727009561327,
                        "train_acc": 0.7522550655363155,
                        "train_loss": 2.2646844648652604,
                        "val_acc": 0.648054353054353,
                        "val_ce_original": 0.6316322567562263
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
                "Dense": {
                  "accuracy_pp": 81.16071428571428,
                  "kappa": 0.6232142857142857,
                  "macro_f1": 0.8078768368210766,
                  "nll": 0.40779006053128874,
                  "parameters": 5506,
                  "recall": [
                    0.8006944444444444,
                    0.8225198412698413
                  ]
                },
                "Fixed": {
                  "accuracy_pp": 77.39335317460318,
                  "kappa": 0.5478670634920635,
                  "macro_f1": 0.772017733274321,
                  "nll": 0.4743064862743434,
                  "parameters": 5506,
                  "recall": [
                    0.7700892857142857,
                    0.777777777777778
                  ]
                },
                "PostPair": {
                  "accuracy_pp": 81.41369047619047,
                  "kappa": 0.6282738095238095,
                  "macro_f1": 0.812561117103122,
                  "nll": 0.41672743278350777,
                  "parameters": 5506,
                  "recall": [
                    0.8091269841269841,
                    0.8191468253968255
                  ]
                },
                "WholePair": {
                  "accuracy_pp": 71.8204365079365,
                  "kappa": 0.43640873015873016,
                  "macro_f1": 0.717813993055571,
                  "nll": 0.5523582613216913,
                  "parameters": 5506,
                  "recall": [
                    0.7290178571428573,
                    0.7073908730158729
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": 4.382853835978835,
          "fit_count": 144,
          "fit_seal_sha256": "f7ba6b63b1097ed13eb78573d812d65c7c50942890d607017909f63997a3f927",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "9b6be7a1c8ce688941d36ab702e6d9629b2aa52a8478b6ba5adb1f8d93f71545",
            "artifact_manifest_sha256": "5a9bf4a5c77f519c3ed66aaf9e3d63e6bc0ed64e7c2955036868d812621ea0b1",
            "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx",
            "transfer_bytes": 69595103,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coevent-v1",
          "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "PostPair",
              "outer": 0,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 99,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-PostPair-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Dense",
              "outer": 2,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 55,
              "seed": 0,
              "source_only_shadow_epoch": 95,
              "task_id": "fit-Dense-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PostPair",
              "outer": 3,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 76,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-PostPair-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "WholePair",
              "outer": 0,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 81,
              "seed": 1,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-WholePair-BNCI2014004-seed1-outer0"
            },
            {
              "arm": "Fixed",
              "outer": 1,
              "primary_acc_ties": 18,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 63,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Fixed-BNCI2014004-seed1-outer1"
            },
            {
              "arm": "Dense",
              "outer": 5,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 67,
              "seed": 1,
              "source_only_shadow_epoch": 84,
              "task_id": "fit-Dense-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "WholePair",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 85,
              "seed": 1,
              "source_only_shadow_epoch": 68,
              "task_id": "fit-WholePair-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "WholePair",
              "outer": 8,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 41,
              "seed": 1,
              "source_only_shadow_epoch": 38,
              "task_id": "fit-WholePair-BNCI2014004-seed1-outer8"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-coevent-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-coevent-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-coevent-v1",
      "round_id": "mvcnet-md5-coevent-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_coevent_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-29T18:44:39.028627+00:00",
        "round_id": "mvcnet-md5-coevent-v1",
        "run_prefix": "2026-12-30_mvcnet_coevent_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-29T18:47:39.852380+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-29T18:48:32.732674+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T18:49:37.419728+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
                "execution_seconds": 6.151983976364136,
                "queue_seconds": 56.1390278339386,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 62.291011810302734
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T19:40:04.853801+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
                "execution_seconds": 2591.4877228736877,
                "queue_seconds": 155.12710547447205,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2746.61482834816
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-29T19:51:23.276506+00:00",
            "result": {
              "analysis_receipt_sha256": "9b6be7a1c8ce688941d36ab702e6d9629b2aa52a8478b6ba5adb1f8d93f71545",
              "artifact_manifest_sha256": "5a9bf4a5c77f519c3ed66aaf9e3d63e6bc0ed64e7c2955036868d812621ea0b1",
              "contract_sha256": "871028c95640d12972c620093976cc30f5f949fc9d9c5d3363bdf84d3bfc9cd9",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_coevent_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_coevent_lab10-tx",
              "transfer_bytes": 69595103,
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
          "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Crop": 75.05787037037038,
                    "Dense": 75.5979938271605,
                    "RawCrop": 69.94598765432099,
                    "RawFull": 69.54089506172839
                  },
                  "by_person_pp": {
                    "Crop": [
                      81.77083333333333,
                      57.46527777777777,
                      92.01388888888889,
                      67.1875,
                      74.82638888888889,
                      63.888888888888886,
                      76.5625,
                      80.03472222222221,
                      81.77083333333333
                    ],
                    "Dense": [
                      81.59722222222221,
                      58.85416666666667,
                      92.1875,
                      69.96527777777779,
                      74.30555555555556,
                      65.97222222222221,
                      75.69444444444444,
                      80.90277777777777,
                      80.90277777777779
                    ],
                    "RawCrop": [
                      75.17361111111111,
                      55.38194444444444,
                      86.11111111111111,
                      64.58333333333333,
                      72.22222222222221,
                      58.68055555555556,
                      70.83333333333333,
                      70.83333333333333,
                      75.69444444444444
                    ],
                    "RawFull": [
                      77.43055555555556,
                      53.298611111111114,
                      85.59027777777777,
                      64.0625,
                      70.48611111111111,
                      59.89583333333333,
                      70.65972222222221,
                      71.70138888888889,
                      72.74305555555556
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -0.17361111111111116,
                  1.3888888888888886,
                  0.17361111111111116,
                  2.7777777777777777,
                  -0.5208333333333333,
                  2.0833333333333335,
                  -0.8680555555555556,
                  0.8680555555555556,
                  -0.8680555555555556
                ],
                "by_seed_pp": [
                  0.34722222222222215,
                  0.7330246913580246
                ],
                "fixed_trial_seed": 243,
                "harmed": 0,
                "left": "Dense",
                "lost_trial_seed": 215,
                "mean_pp": 0.5401234567901234,
                "person_seed_pp": [
                  [
                    -1.0416666666666667,
                    0.6944444444444444
                  ],
                  [
                    -2.0833333333333335,
                    4.861111111111111
                  ],
                  [
                    1.7361111111111112,
                    -1.3888888888888888
                  ],
                  [
                    4.861111111111111,
                    0.6944444444444444
                  ],
                  [
                    -0.3472222222222222,
                    -0.6944444444444444
                  ],
                  [
                    0.6944444444444444,
                    3.4722222222222223
                  ],
                  [
                    -1.3888888888888888,
                    -0.3472222222222222
                  ],
                  [
                    2.0833333333333335,
                    -0.3472222222222222
                  ],
                  [
                    -1.3888888888888888,
                    -0.3472222222222222
                  ]
                ],
                "right": "Crop",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "RawCrop": {
                  "candidate_control": {
                    "by_person_pp": [
                      6.423611111111111,
                      3.4722222222222223,
                      6.076388888888889,
                      5.381944444444445,
                      2.0833333333333335,
                      7.291666666666666,
                      4.861111111111111,
                      10.069444444444443,
                      5.208333333333333
                    ],
                    "by_seed_pp": [
                      5.285493827160494,
                      6.018518518518518
                    ],
                    "fixed_trial_seed": 551,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 258,
                    "mean_pp": 5.6520061728395055,
                    "person_seed_pp": [
                      [
                        6.25,
                        6.597222222222222
                      ],
                      [
                        2.4305555555555554,
                        4.513888888888889
                      ],
                      [
                        6.944444444444445,
                        5.208333333333333
                      ],
                      [
                        5.555555555555555,
                        5.208333333333333
                      ],
                      [
                        2.0833333333333335,
                        2.0833333333333335
                      ],
                      [
                        5.208333333333333,
                        9.375
                      ],
                      [
                        4.513888888888889,
                        5.208333333333333
                      ],
                      [
                        9.722222222222221,
                        10.416666666666666
                      ],
                      [
                        4.861111111111111,
                        5.555555555555555
                      ]
                    ],
                    "right": "RawCrop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -6.597222222222222,
                      -2.0833333333333335,
                      -5.902777777777778,
                      -2.604166666666667,
                      -2.6041666666666665,
                      -5.208333333333334,
                      -5.729166666666666,
                      -9.20138888888889,
                      -6.076388888888889
                    ],
                    "by_seed_pp": [
                      -4.938271604938271,
                      -5.2854938271604945
                    ],
                    "fixed_trial_seed": 243,
                    "harmed": 6,
                    "left": "RawCrop",
                    "lost_trial_seed": 508,
                    "mean_pp": -5.111882716049383,
                    "person_seed_pp": [
                      [
                        -7.291666666666667,
                        -5.902777777777778
                      ],
                      [
                        -4.513888888888889,
                        0.3472222222222222
                      ],
                      [
                        -5.208333333333333,
                        -6.597222222222222
                      ],
                      [
                        -0.6944444444444444,
                        -4.513888888888889
                      ],
                      [
                        -2.4305555555555554,
                        -2.7777777777777777
                      ],
                      [
                        -4.513888888888889,
                        -5.902777777777778
                      ],
                      [
                        -5.902777777777778,
                        -5.555555555555555
                      ],
                      [
                        -7.638888888888889,
                        -10.76388888888889
                      ],
                      [
                        -6.25,
                        -5.902777777777778
                      ]
                    ],
                    "right": "Crop",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 0
                  }
                },
                "RawFull": {
                  "candidate_control": {
                    "by_person_pp": [
                      4.166666666666666,
                      5.555555555555555,
                      6.597222222222222,
                      5.902777777777778,
                      3.8194444444444446,
                      6.076388888888888,
                      5.034722222222222,
                      9.20138888888889,
                      8.159722222222221
                    ],
                    "by_seed_pp": [
                      5.131172839506172,
                      6.9830246913580245
                    ],
                    "fixed_trial_seed": 536,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 222,
                    "mean_pp": 6.057098765432098,
                    "person_seed_pp": [
                      [
                        3.125,
                        5.208333333333333
                      ],
                      [
                        2.7777777777777777,
                        8.333333333333334
                      ],
                      [
                        6.944444444444445,
                        6.25
                      ],
                      [
                        6.25,
                        5.555555555555555
                      ],
                      [
                        4.513888888888889,
                        3.125
                      ],
                      [
                        2.4305555555555554,
                        9.722222222222221
                      ],
                      [
                        4.166666666666667,
                        5.902777777777778
                      ],
                      [
                        6.25,
                        12.152777777777779
                      ],
                      [
                        9.722222222222221,
                        6.597222222222222
                      ]
                    ],
                    "right": "RawFull",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.340277777777779,
                      -4.166666666666666,
                      -6.423611111111111,
                      -3.125,
                      -4.340277777777778,
                      -3.9930555555555554,
                      -5.902777777777778,
                      -8.333333333333334,
                      -9.027777777777779
                    ],
                    "by_seed_pp": [
                      -4.783950617283951,
                      -6.25
                    ],
                    "fixed_trial_seed": 232,
                    "harmed": 4,
                    "left": "RawFull",
                    "lost_trial_seed": 518,
                    "mean_pp": -5.5169753086419755,
                    "person_seed_pp": [
                      [
                        -4.166666666666667,
                        -4.513888888888889
                      ],
                      [
                        -4.861111111111111,
                        -3.4722222222222223
                      ],
                      [
                        -5.208333333333333,
                        -7.638888888888889
                      ],
                      [
                        -1.3888888888888888,
                        -4.861111111111111
                      ],
                      [
                        -4.861111111111111,
                        -3.8194444444444446
                      ],
                      [
                        -1.7361111111111112,
                        -6.25
                      ],
                      [
                        -5.555555555555555,
                        -6.25
                      ],
                      [
                        -4.166666666666667,
                        -12.5
                      ],
                      [
                        -11.11111111111111,
                        -6.944444444444445
                      ]
                    ],
                    "right": "Crop",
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
                  "Crop": {
                    "selected": {
                      "gradient_l2": 30.63224771287706,
                      "train_acc": 0.9514492753623188,
                      "train_loss": 1.7456458244058821,
                      "val_acc": 0.8448275862068966,
                      "val_ce_original": 0.5212157683240043
                    },
                    "selected_epoch_median": 94.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.262491512298585,
                        "train_acc": 0.548792270531401,
                        "train_loss": 4.82320340540674,
                        "val_acc": 0.3888888888888889,
                        "val_ce_original": 1.3568926672140755
                      },
                      "11-20": {
                        "gradient_l2": 24.09241548644172,
                        "train_acc": 0.7715942028985507,
                        "train_loss": 3.7142675886551535,
                        "val_acc": 0.6533524904214559,
                        "val_ce_original": 1.071798315975401
                      },
                      "21-30": {
                        "gradient_l2": 28.19911369747586,
                        "train_acc": 0.8513526570048309,
                        "train_loss": 3.0249843655361066,
                        "val_acc": 0.735632183908046,
                        "val_ce_original": 0.7986294100681941
                      },
                      "81-90": {
                        "gradient_l2": 34.13633029725816,
                        "train_acc": 0.953695652173913,
                        "train_loss": 1.7567827312482729,
                        "val_acc": 0.8000000000000002,
                        "val_ce_original": 0.5418795678350662
                      },
                      "91-100": {
                        "gradient_l2": 33.424951182471375,
                        "train_acc": 0.9577294685990336,
                        "train_loss": 1.6712373471922346,
                        "val_acc": 0.8047892720306513,
                        "val_ce_original": 0.5285079691972998
                      }
                    }
                  },
                  "Dense": {
                    "selected": {
                      "gradient_l2": 35.09677415423923,
                      "train_acc": 0.9509661835748793,
                      "train_loss": 1.757339372403092,
                      "val_acc": 0.8457854406130267,
                      "val_ce_original": 0.5279922121100955
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.680942699644302,
                        "train_acc": 0.528792270531401,
                        "train_loss": 4.85956820746263,
                        "val_acc": 0.3861111111111111,
                        "val_ce_original": 1.3603409661187067
                      },
                      "11-20": {
                        "gradient_l2": 22.93847158220079,
                        "train_acc": 0.7585507246376813,
                        "train_loss": 3.775291174319056,
                        "val_acc": 0.6522030651340995,
                        "val_ce_original": 1.0930758082204397
                      },
                      "21-30": {
                        "gradient_l2": 27.835685555140177,
                        "train_acc": 0.8403623188405798,
                        "train_loss": 3.083351754811075,
                        "val_acc": 0.7479885057471264,
                        "val_ce_original": 0.8183234002855088
                      },
                      "81-90": {
                        "gradient_l2": 32.77474126815795,
                        "train_acc": 0.9498309178743961,
                        "train_loss": 1.7801311299204825,
                        "val_acc": 0.8045977011494253,
                        "val_ce_original": 0.5488197817570633
                      },
                      "91-100": {
                        "gradient_l2": 32.95989332728916,
                        "train_acc": 0.9525603864734299,
                        "train_loss": 1.6957276444468234,
                        "val_acc": 0.8076628352490421,
                        "val_ce_original": 0.5344718246824212
                      }
                    }
                  },
                  "RawCrop": {
                    "selected": {
                      "gradient_l2": 35.97631284925673,
                      "train_acc": 0.961352657004831,
                      "train_loss": 0.6643427778035402,
                      "val_acc": 0.8266283524904215,
                      "val_ce_original": 0.5839518076843686
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.326775630315144,
                        "train_acc": 0.5741787439613526,
                        "train_loss": 4.327715387278133,
                        "val_acc": 0.4075670498084291,
                        "val_ce_original": 1.344972618420919
                      },
                      "11-20": {
                        "gradient_l2": 33.725040658315024,
                        "train_acc": 0.7842270531400967,
                        "train_loss": 2.8467453002929686,
                        "val_acc": 0.635344827586207,
                        "val_ce_original": 1.0223075022300083
                      },
                      "21-30": {
                        "gradient_l2": 39.614692295922175,
                        "train_acc": 0.862367149758454,
                        "train_loss": 1.994139305088255,
                        "val_acc": 0.7202107279693486,
                        "val_ce_original": 0.7624183499150806
                      },
                      "81-90": {
                        "gradient_l2": 35.704997809727985,
                        "train_acc": 0.9657004830917875,
                        "train_loss": 0.6080980857213337,
                        "val_acc": 0.7758620689655172,
                        "val_ce_original": 0.6254459649324418
                      },
                      "91-100": {
                        "gradient_l2": 33.53244762950473,
                        "train_acc": 0.9707971014492754,
                        "train_loss": 0.5386488202545379,
                        "val_acc": 0.7773946360153255,
                        "val_ce_original": 0.625617061720954
                      }
                    }
                  },
                  "RawFull": {
                    "selected": {
                      "gradient_l2": 37.10197819603814,
                      "train_acc": 0.9543478260869566,
                      "train_loss": 0.7776342272344563,
                      "val_acc": 0.8275862068965517,
                      "val_ce_original": 0.5656444877386093
                    },
                    "selected_epoch_median": 82.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 21.71410697301229,
                        "train_acc": 0.5692512077294686,
                        "train_loss": 4.368435357014338,
                        "val_acc": 0.40708812260536403,
                        "val_ce_original": 1.3448742647965748
                      },
                      "11-20": {
                        "gradient_l2": 33.410942734612355,
                        "train_acc": 0.7794927536231885,
                        "train_loss": 2.892800631291337,
                        "val_acc": 0.6355363984674329,
                        "val_ce_original": 1.0227762093146644
                      },
                      "21-30": {
                        "gradient_l2": 38.050226582421196,
                        "train_acc": 0.859951690821256,
                        "train_loss": 2.024409897377094,
                        "val_acc": 0.7275862068965516,
                        "val_ce_original": 0.7612584806150859
                      },
                      "81-90": {
                        "gradient_l2": 35.24796307351854,
                        "train_acc": 0.9660628019323673,
                        "train_loss": 0.6142980773001909,
                        "val_acc": 0.778256704980843,
                        "val_ce_original": 0.621128687593672
                      },
                      "91-100": {
                        "gradient_l2": 32.206396799617345,
                        "train_acc": 0.9710628019323673,
                        "train_loss": 0.5364910174161195,
                        "val_acc": 0.7825670498084292,
                        "val_ce_original": 0.6156966043843164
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
                "Crop": {
                  "accuracy_pp": 75.05787037037038,
                  "kappa": 0.6674382716049383,
                  "macro_f1": 0.7486456656884446,
                  "nll": 0.6539901469554312,
                  "parameters": 7748,
                  "recall": [
                    0.761574074074074,
                    0.7600308641975309,
                    0.7137345679012346,
                    0.7669753086419753
                  ]
                },
                "Dense": {
                  "accuracy_pp": 75.59799382716048,
                  "kappa": 0.6746399176954733,
                  "macro_f1": 0.7544389713124734,
                  "nll": 0.6474384735181545,
                  "parameters": 7748,
                  "recall": [
                    0.7770061728395061,
                    0.7638888888888888,
                    0.6952160493827161,
                    0.7878086419753086
                  ]
                },
                "RawCrop": {
                  "accuracy_pp": 69.94598765432097,
                  "kappa": 0.5992798353909464,
                  "macro_f1": 0.6999095595477153,
                  "nll": 0.8089660590356146,
                  "parameters": 7748,
                  "recall": [
                    0.6774691358024693,
                    0.7152777777777778,
                    0.6782407407407407,
                    0.7268518518518517
                  ]
                },
                "RawFull": {
                  "accuracy_pp": 69.54089506172839,
                  "kappa": 0.5938786008230452,
                  "macro_f1": 0.695631560484333,
                  "nll": 0.8005672001885062,
                  "parameters": 7748,
                  "recall": [
                    0.701388888888889,
                    0.7021604938271607,
                    0.6651234567901233,
                    0.7129629629629631
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Crop": 83.24074074074073,
                    "Dense": 82.61574074074075,
                    "RawCrop": 82.10648148148147,
                    "RawFull": 82.11805555555556
                  },
                  "by_person_pp": {
                    "Crop": [
                      74.375,
                      72.91666666666666,
                      78.125,
                      90.0,
                      97.81249999999999,
                      83.75,
                      92.5,
                      87.5,
                      72.1875
                    ],
                    "Dense": [
                      72.5,
                      71.66666666666667,
                      80.0,
                      89.0625,
                      97.1875,
                      81.875,
                      91.875,
                      86.5625,
                      72.8125
                    ],
                    "RawCrop": [
                      73.125,
                      74.58333333333333,
                      77.18750000000001,
                      88.43749999999999,
                      96.25,
                      82.18749999999999,
                      91.875,
                      87.1875,
                      68.12499999999999
                    ],
                    "RawFull": [
                      72.1875,
                      73.75,
                      77.1875,
                      88.125,
                      96.5625,
                      80.0,
                      90.9375,
                      89.68750000000001,
                      70.625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Crop": 79.75694444444444,
                    "Dense": 80.13888888888889,
                    "RawCrop": 76.90972222222223,
                    "RawFull": 77.63888888888889
                  },
                  "by_person_pp": {
                    "Crop": [
                      67.8125,
                      68.4375,
                      87.5,
                      80.9375,
                      94.37500000000001,
                      81.5625,
                      87.1875,
                      86.875,
                      63.12500000000001
                    ],
                    "Dense": [
                      66.875,
                      67.8125,
                      85.0,
                      82.18749999999999,
                      93.4375,
                      81.875,
                      87.5,
                      90.0,
                      66.56249999999999
                    ],
                    "RawCrop": [
                      63.12500000000001,
                      65.9375,
                      84.6875,
                      78.125,
                      92.81250000000001,
                      78.125,
                      86.56250000000001,
                      83.125,
                      59.68750000000001
                    ],
                    "RawFull": [
                      63.74999999999999,
                      65.9375,
                      85.9375,
                      79.375,
                      91.875,
                      79.0625,
                      85.3125,
                      83.125,
                      64.375
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -1.40625,
                  -0.8928571428571429,
                  -0.3125,
                  0.15625,
                  -0.78125,
                  -0.78125,
                  -0.15625,
                  1.09375,
                  2.03125
                ],
                "by_seed_pp": [
                  -0.24801587301587308,
                  0.014880952380952352
                ],
                "fixed_trial_seed": 172,
                "harmed": 0,
                "left": "Dense",
                "lost_trial_seed": 178,
                "mean_pp": -0.1165674603174603,
                "person_seed_pp": [
                  [
                    -0.9375,
                    -1.875
                  ],
                  [
                    -0.35714285714285715,
                    -1.4285714285714286
                  ],
                  [
                    -2.8125,
                    2.1875
                  ],
                  [
                    0.0,
                    0.3125
                  ],
                  [
                    -1.875,
                    0.3125
                  ],
                  [
                    0.0,
                    -1.5625
                  ],
                  [
                    -0.3125,
                    0.0
                  ],
                  [
                    3.125,
                    -0.9375
                  ],
                  [
                    0.9375,
                    3.125
                  ]
                ],
                "right": "Crop",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "RawCrop": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.5625,
                      -0.1785714285714286,
                      1.5625,
                      2.34375,
                      0.78125,
                      1.71875,
                      0.46875,
                      3.125,
                      5.78125
                    ],
                    "by_seed_pp": [
                      1.7857142857142856,
                      2.028769841269841
                    ],
                    "fixed_trial_seed": 323,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 213,
                    "mean_pp": 1.9072420634920633,
                    "person_seed_pp": [
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        -1.4285714285714286,
                        1.0714285714285714
                      ],
                      [
                        0.0,
                        3.125
                      ],
                      [
                        3.4375,
                        1.25
                      ],
                      [
                        0.0,
                        1.5625
                      ],
                      [
                        1.5625,
                        1.875
                      ],
                      [
                        1.5625,
                        -0.625
                      ],
                      [
                        4.375,
                        1.875
                      ],
                      [
                        5.0,
                        6.5625
                      ]
                    ],
                    "right": "RawCrop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.96875,
                      -0.7142857142857143,
                      -1.875,
                      -2.1875,
                      -1.5625,
                      -2.5,
                      -0.625,
                      -2.03125,
                      -3.75
                    ],
                    "by_seed_pp": [
                      -2.033730158730159,
                      -2.013888888888889
                    ],
                    "fixed_trial_seed": 170,
                    "harmed": 0,
                    "left": "RawCrop",
                    "lost_trial_seed": 286,
                    "mean_pp": -2.0238095238095237,
                    "person_seed_pp": [
                      [
                        -2.5,
                        -3.4375
                      ],
                      [
                        1.0714285714285714,
                        -2.5
                      ],
                      [
                        -2.8125,
                        -0.9375
                      ],
                      [
                        -3.4375,
                        -0.9375
                      ],
                      [
                        -1.875,
                        -1.25
                      ],
                      [
                        -1.5625,
                        -3.4375
                      ],
                      [
                        -1.875,
                        0.625
                      ],
                      [
                        -1.25,
                        -2.8125
                      ],
                      [
                        -4.0625,
                        -3.4375
                      ]
                    ],
                    "right": "Crop",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 0
                  }
                },
                "RawFull": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.71875,
                      0.1785714285714286,
                      0.9375,
                      1.875,
                      1.09375,
                      2.34375,
                      1.5625,
                      1.875,
                      2.1875
                    ],
                    "by_seed_pp": [
                      0.5059523809523809,
                      2.554563492063492
                    ],
                    "fixed_trial_seed": 300,
                    "harmed": 0,
                    "left": "Dense",
                    "lost_trial_seed": 212,
                    "mean_pp": 1.5302579365079365,
                    "person_seed_pp": [
                      [
                        1.25,
                        2.1875
                      ],
                      [
                        -1.0714285714285714,
                        1.4285714285714286
                      ],
                      [
                        -0.625,
                        2.5
                      ],
                      [
                        0.625,
                        3.125
                      ],
                      [
                        -1.25,
                        3.4375
                      ],
                      [
                        0.9375,
                        3.75
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        2.8125,
                        0.9375
                      ],
                      [
                        0.3125,
                        4.0625
                      ]
                    ],
                    "right": "RawFull",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -3.125,
                      -1.0714285714285714,
                      -1.25,
                      -1.71875,
                      -1.875,
                      -3.125,
                      -1.71875,
                      -0.78125,
                      -0.15625
                    ],
                    "by_seed_pp": [
                      -0.753968253968254,
                      -2.5396825396825395
                    ],
                    "fixed_trial_seed": 187,
                    "harmed": 0,
                    "left": "RawFull",
                    "lost_trial_seed": 281,
                    "mean_pp": -1.6468253968253967,
                    "person_seed_pp": [
                      [
                        -2.1875,
                        -4.0625
                      ],
                      [
                        0.7142857142857143,
                        -2.857142857142857
                      ],
                      [
                        -2.1875,
                        -0.3125
                      ],
                      [
                        -0.625,
                        -2.8125
                      ],
                      [
                        -0.625,
                        -3.125
                      ],
                      [
                        -0.9375,
                        -5.3125
                      ],
                      [
                        -1.875,
                        -1.5625
                      ],
                      [
                        0.3125,
                        -1.875
                      ],
                      [
                        0.625,
                        -0.9375
                      ]
                    ],
                    "right": "Crop",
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
                  "Crop": {
                    "selected": {
                      "gradient_l2": 12.120115492078993,
                      "train_acc": 0.8684373496873498,
                      "train_loss": 1.6656980722038837,
                      "val_acc": 0.8080387205387205,
                      "val_ce_original": 0.49371199558178586
                    },
                    "selected_epoch_median": 50.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.073095393180848,
                        "train_acc": 0.7431852002164503,
                        "train_loss": 2.3165635157072986,
                        "val_acc": 0.6372237253487252,
                        "val_ce_original": 0.6786315573586359
                      },
                      "11-20": {
                        "gradient_l2": 13.62208633687761,
                        "train_acc": 0.8196805104617604,
                        "train_loss": 1.955911363010053,
                        "val_acc": 0.7503156565656567,
                        "val_ce_original": 0.5513456902570194
                      },
                      "21-30": {
                        "gradient_l2": 13.275773088137308,
                        "train_acc": 0.8400597492784994,
                        "train_loss": 1.8255255923227027,
                        "val_acc": 0.7580254930254929,
                        "val_ce_original": 0.511219240559472
                      },
                      "81-90": {
                        "gradient_l2": 12.057896741231282,
                        "train_acc": 0.8872442430254931,
                        "train_loss": 1.5702126199779685,
                        "val_acc": 0.7673905723905724,
                        "val_ce_original": 0.5120704761809773
                      },
                      "91-100": {
                        "gradient_l2": 11.30112762980991,
                        "train_acc": 0.8927123166185665,
                        "train_loss": 1.5403715415685264,
                        "val_acc": 0.7683306277056277,
                        "val_ce_original": 0.5124567717313766
                      }
                    }
                  },
                  "Dense": {
                    "selected": {
                      "gradient_l2": 11.343635188208687,
                      "train_acc": 0.8701501623376623,
                      "train_loss": 1.6623460245353203,
                      "val_acc": 0.8042207792207793,
                      "val_ce_original": 0.4924111490448316
                    },
                    "selected_epoch_median": 63.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.632877349853516,
                        "train_acc": 0.7335835287397786,
                        "train_loss": 2.3434763981677866,
                        "val_acc": 0.6307650913900914,
                        "val_ce_original": 0.6803311089674633
                      },
                      "11-20": {
                        "gradient_l2": 13.78958151075575,
                        "train_acc": 0.8133122144059645,
                        "train_loss": 1.9851005815576623,
                        "val_acc": 0.7501647426647426,
                        "val_ce_original": 0.5571980869604481
                      },
                      "21-30": {
                        "gradient_l2": 13.48034807311164,
                        "train_acc": 0.8359222432659933,
                        "train_loss": 1.850744128977811,
                        "val_acc": 0.7578700697450698,
                        "val_ce_original": 0.5137635685503482
                      },
                      "81-90": {
                        "gradient_l2": 12.047448428471883,
                        "train_acc": 0.88283655002405,
                        "train_loss": 1.5721523556002863,
                        "val_acc": 0.7692619648869647,
                        "val_ce_original": 0.5111393042736583
                      },
                      "91-100": {
                        "gradient_l2": 11.259486060672335,
                        "train_acc": 0.8878702952140451,
                        "train_loss": 1.5471028515475769,
                        "val_acc": 0.7683832371332371,
                        "val_ce_original": 0.5124606216947237
                      }
                    }
                  },
                  "RawCrop": {
                    "selected": {
                      "gradient_l2": 17.024859031041462,
                      "train_acc": 0.8636025432900432,
                      "train_loss": 1.2637145959116793,
                      "val_acc": 0.791765873015873,
                      "val_ce_original": 0.5454350151121616
                    },
                    "selected_epoch_median": 50.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 18.695100773705377,
                        "train_acc": 0.741739342833093,
                        "train_loss": 2.0819474472160686,
                        "val_acc": 0.6476963083213083,
                        "val_ce_original": 0.6747993484139443
                      },
                      "11-20": {
                        "gradient_l2": 17.50142227013906,
                        "train_acc": 0.8230208333333332,
                        "train_loss": 1.6351658718453512,
                        "val_acc": 0.7373902717652717,
                        "val_ce_original": 0.5541005486415492
                      },
                      "21-30": {
                        "gradient_l2": 16.87204264005025,
                        "train_acc": 0.8480715638528138,
                        "train_loss": 1.4501657929023108,
                        "val_acc": 0.7448731361231362,
                        "val_ce_original": 0.5354350015521051
                      },
                      "81-90": {
                        "gradient_l2": 16.091646989186604,
                        "train_acc": 0.9019716510341511,
                        "train_loss": 1.0086323297851616,
                        "val_acc": 0.7522823472823473,
                        "val_ce_original": 0.5871587391942739
                      },
                      "91-100": {
                        "gradient_l2": 14.441190221574573,
                        "train_acc": 0.9077205838143337,
                        "train_loss": 0.9573706925522399,
                        "val_acc": 0.7540812890812891,
                        "val_ce_original": 0.5942660986549325
                      }
                    }
                  },
                  "RawFull": {
                    "selected": {
                      "gradient_l2": 13.788580285178291,
                      "train_acc": 0.8791411135161136,
                      "train_loss": 1.1863416515014789,
                      "val_acc": 0.8027086339586341,
                      "val_ce_original": 0.5603490521510442
                    },
                    "selected_epoch_median": 69.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 18.11140647464328,
                        "train_acc": 0.7431113967051466,
                        "train_loss": 2.091798346550376,
                        "val_acc": 0.646184163059163,
                        "val_ce_original": 0.6739057905144161
                      },
                      "11-20": {
                        "gradient_l2": 17.50831156571706,
                        "train_acc": 0.824561537999038,
                        "train_loss": 1.6392169314622878,
                        "val_acc": 0.7427735690235691,
                        "val_ce_original": 0.548096512671974
                      },
                      "21-30": {
                        "gradient_l2": 17.44766815768348,
                        "train_acc": 0.8486022426647426,
                        "train_loss": 1.4473593651034213,
                        "val_acc": 0.7496353415103415,
                        "val_ce_original": 0.5284641238550345
                      },
                      "81-90": {
                        "gradient_l2": 15.842287098036874,
                        "train_acc": 0.9047631824194325,
                        "train_loss": 0.9888255610620534,
                        "val_acc": 0.7628811928811928,
                        "val_ce_original": 0.5826778408139944
                      },
                      "91-100": {
                        "gradient_l2": 14.19350418249766,
                        "train_acc": 0.910298596079846,
                        "train_loss": 0.9349642058958609,
                        "val_acc": 0.7615656565656567,
                        "val_ce_original": 0.5878521139009131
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
                "Crop": {
                  "accuracy_pp": 81.46329365079366,
                  "kappa": 0.629265873015873,
                  "macro_f1": 0.814017331971539,
                  "nll": 0.40704857791668425,
                  "parameters": 5506,
                  "recall": [
                    0.8207837301587302,
                    0.8084821428571429
                  ]
                },
                "Dense": {
                  "accuracy_pp": 81.3467261904762,
                  "kappa": 0.6269345238095237,
                  "macro_f1": 0.8126323493297893,
                  "nll": 0.40569832407362527,
                  "parameters": 5506,
                  "recall": [
                    0.8132440476190476,
                    0.8136904761904762
                  ]
                },
                "RawCrop": {
                  "accuracy_pp": 79.43948412698413,
                  "kappa": 0.5887896825396824,
                  "macro_f1": 0.7935694342271699,
                  "nll": 0.4578614393459007,
                  "parameters": 5506,
                  "recall": [
                    0.7901289682539683,
                    0.7986607142857144
                  ]
                },
                "RawFull": {
                  "accuracy_pp": 79.81646825396825,
                  "kappa": 0.5963293650793652,
                  "macro_f1": 0.7974822442147308,
                  "nll": 0.4547700038203929,
                  "parameters": 5506,
                  "recall": [
                    0.794593253968254,
                    0.8017361111111112
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 0.21177799823633156,
          "fit_count": 144,
          "fit_seal_sha256": "0c7361f7606bc86fc2a35c9945bba7e502b435dd20bb8f4fd61fe41a342da449",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "e9d9ec819fd8ad0c20bd8e73897800c208e0b8cad68878563415a6233896c1c6",
            "artifact_manifest_sha256": "68169e3a2dc9bf868d4234eef2037486d0a5057d177465c72c833b225c079ba5",
            "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx",
            "transfer_bytes": 69585901,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cocrop-v1",
          "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Dense",
              "outer": 7,
              "primary_acc_ties": 4,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 14,
              "seed": 2,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-Dense-BNCI2014004-seed2-outer7"
            },
            {
              "arm": "Crop",
              "outer": 0,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 80,
              "seed": 3,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Crop-BNCI2014004-seed3-outer0"
            },
            {
              "arm": "RawFull",
              "outer": 4,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 58,
              "seed": 3,
              "source_only_shadow_epoch": 76,
              "task_id": "fit-RawFull-BNCI2014004-seed3-outer4"
            },
            {
              "arm": "Dense",
              "outer": 7,
              "primary_acc_ties": 17,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 83,
              "seed": 3,
              "source_only_shadow_epoch": 88,
              "task_id": "fit-Dense-BNCI2014004-seed3-outer7"
            },
            {
              "arm": "RawCrop",
              "outer": 8,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 72,
              "seed": 3,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-RawCrop-BNCI2014004-seed3-outer8"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-cocrop-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cocrop-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cocrop-v1",
      "round_id": "mvcnet-md5-cocrop-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cocrop_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-29T20:34:18.090522+00:00",
        "round_id": "mvcnet-md5-cocrop-v1",
        "run_prefix": "2026-12-30_mvcnet_cocrop_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-29T20:37:55.765733+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-29T20:38:45.704197+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T20:39:44.466718+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
                "execution_seconds": 53.328115701675415,
                "queue_seconds": 1.6736030578613281,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 55.00171875953674
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T21:11:23.125385+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
                "execution_seconds": 1672.0336475372314,
                "queue_seconds": 4.428834438323975,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1676.4624819755554
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-29T21:21:22.931382+00:00",
            "result": {
              "analysis_receipt_sha256": "e9d9ec819fd8ad0c20bd8e73897800c208e0b8cad68878563415a6233896c1c6",
              "artifact_manifest_sha256": "68169e3a2dc9bf868d4234eef2037486d0a5057d177465c72c833b225c079ba5",
              "contract_sha256": "61f00cee9f4f05d15d6508be9b428b9f4b27a4d1e1bb3b1009bda497c92361bb",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cocrop_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cocrop_lab10-tx",
              "transfer_bytes": 69585901,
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
          "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Aug": 75.25077160493828,
                    "Mixed": 75.61728395061728,
                    "Switch": 74.0162037037037,
                    "TwinAug": 74.65277777777777
                  },
                  "by_person_pp": {
                    "Aug": [
                      79.6875,
                      52.43055555555556,
                      93.22916666666667,
                      72.39583333333333,
                      69.44444444444444,
                      63.71527777777777,
                      80.55555555555556,
                      82.46527777777779,
                      83.33333333333333
                    ],
                    "Mixed": [
                      81.25,
                      58.50694444444444,
                      92.70833333333333,
                      71.18055555555556,
                      73.95833333333333,
                      66.31944444444444,
                      73.4375,
                      81.77083333333333,
                      81.42361111111111
                    ],
                    "Switch": [
                      81.42361111111111,
                      55.38194444444444,
                      90.10416666666667,
                      69.79166666666666,
                      70.48611111111111,
                      63.36805555555556,
                      70.65972222222221,
                      83.33333333333333,
                      81.59722222222221
                    ],
                    "TwinAug": [
                      78.99305555555556,
                      52.08333333333333,
                      90.625,
                      69.27083333333334,
                      70.65972222222221,
                      64.23611111111111,
                      79.6875,
                      82.63888888888889,
                      83.68055555555556
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  1.5625,
                  6.076388888888889,
                  -0.5208333333333333,
                  -1.2152777777777777,
                  4.513888888888889,
                  2.604166666666667,
                  -7.118055555555555,
                  -0.6944444444444444,
                  -1.909722222222222
                ],
                "by_seed_pp": [
                  0.15432098765432092,
                  0.5787037037037037
                ],
                "fixed_trial_seed": 426,
                "harmed": 1,
                "left": "Mixed",
                "lost_trial_seed": 407,
                "mean_pp": 0.3665123456790125,
                "person_seed_pp": [
                  [
                    1.7361111111111112,
                    1.3888888888888888
                  ],
                  [
                    4.513888888888889,
                    7.638888888888889
                  ],
                  [
                    0.3472222222222222,
                    -1.3888888888888888
                  ],
                  [
                    -1.0416666666666667,
                    -1.3888888888888888
                  ],
                  [
                    4.166666666666667,
                    4.861111111111111
                  ],
                  [
                    2.0833333333333335,
                    3.125
                  ],
                  [
                    -7.638888888888889,
                    -6.597222222222222
                  ],
                  [
                    -1.3888888888888888,
                    0.0
                  ],
                  [
                    -1.3888888888888888,
                    -2.4305555555555554
                  ]
                ],
                "right": "Aug",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Switch": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.1736111111111111,
                      3.125,
                      2.6041666666666665,
                      1.3888888888888888,
                      3.4722222222222223,
                      2.9513888888888893,
                      2.7777777777777777,
                      -1.5625,
                      -0.1736111111111111
                    ],
                    "by_seed_pp": [
                      2.0833333333333335,
                      1.1188271604938271
                    ],
                    "fixed_trial_seed": 349,
                    "harmed": 0,
                    "left": "Mixed",
                    "lost_trial_seed": 266,
                    "mean_pp": 1.6010802469135803,
                    "person_seed_pp": [
                      [
                        -0.6944444444444444,
                        0.3472222222222222
                      ],
                      [
                        2.4305555555555554,
                        3.8194444444444446
                      ],
                      [
                        2.7777777777777777,
                        2.4305555555555554
                      ],
                      [
                        1.3888888888888888,
                        1.3888888888888888
                      ],
                      [
                        2.7777777777777777,
                        4.166666666666667
                      ],
                      [
                        4.166666666666667,
                        1.7361111111111112
                      ],
                      [
                        7.638888888888889,
                        -2.0833333333333335
                      ],
                      [
                        -1.7361111111111112,
                        -1.3888888888888888
                      ],
                      [
                        0.0,
                        -0.3472222222222222
                      ]
                    ],
                    "right": "Switch",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.7361111111111112,
                      2.9513888888888893,
                      -3.125,
                      -2.6041666666666665,
                      1.0416666666666665,
                      -0.3472222222222223,
                      -9.895833333333334,
                      0.8680555555555556,
                      -1.7361111111111112
                    ],
                    "by_seed_pp": [
                      -1.9290123456790123,
                      -0.5401234567901235
                    ],
                    "fixed_trial_seed": 326,
                    "harmed": 1,
                    "left": "Switch",
                    "lost_trial_seed": 390,
                    "mean_pp": -1.2345679012345678,
                    "person_seed_pp": [
                      [
                        2.4305555555555554,
                        1.0416666666666667
                      ],
                      [
                        2.0833333333333335,
                        3.8194444444444446
                      ],
                      [
                        -2.4305555555555554,
                        -3.8194444444444446
                      ],
                      [
                        -2.4305555555555554,
                        -2.7777777777777777
                      ],
                      [
                        1.3888888888888888,
                        0.6944444444444444
                      ],
                      [
                        -2.0833333333333335,
                        1.3888888888888888
                      ],
                      [
                        -15.277777777777779,
                        -4.513888888888889
                      ],
                      [
                        0.3472222222222222,
                        1.3888888888888888
                      ],
                      [
                        -1.3888888888888888,
                        -2.0833333333333335
                      ]
                    ],
                    "right": "Aug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "TwinAug": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.2569444444444446,
                      6.423611111111112,
                      2.083333333333333,
                      1.9097222222222223,
                      3.298611111111111,
                      2.0833333333333335,
                      -6.25,
                      -0.8680555555555556,
                      -2.2569444444444446
                    ],
                    "by_seed_pp": [
                      1.0416666666666665,
                      0.8873456790123458
                    ],
                    "fixed_trial_seed": 444,
                    "harmed": 1,
                    "left": "Mixed",
                    "lost_trial_seed": 394,
                    "mean_pp": 0.9645061728395063,
                    "person_seed_pp": [
                      [
                        0.3472222222222222,
                        4.166666666666667
                      ],
                      [
                        3.8194444444444446,
                        9.027777777777779
                      ],
                      [
                        5.208333333333333,
                        -1.0416666666666667
                      ],
                      [
                        6.25,
                        -2.4305555555555554
                      ],
                      [
                        3.125,
                        3.4722222222222223
                      ],
                      [
                        2.0833333333333335,
                        2.0833333333333335
                      ],
                      [
                        -7.291666666666667,
                        -5.208333333333333
                      ],
                      [
                        -0.3472222222222222,
                        -1.3888888888888888
                      ],
                      [
                        -3.8194444444444446,
                        -0.6944444444444444
                      ]
                    ],
                    "right": "TwinAug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.6944444444444444,
                      -0.3472222222222222,
                      -2.6041666666666665,
                      -3.125,
                      1.2152777777777777,
                      0.5208333333333334,
                      -0.8680555555555556,
                      0.17361111111111105,
                      0.3472222222222221
                    ],
                    "by_seed_pp": [
                      -0.8873456790123456,
                      -0.30864197530864185
                    ],
                    "fixed_trial_seed": 236,
                    "harmed": 0,
                    "left": "TwinAug",
                    "lost_trial_seed": 267,
                    "mean_pp": -0.5979938271604938,
                    "person_seed_pp": [
                      [
                        1.3888888888888888,
                        -2.7777777777777777
                      ],
                      [
                        0.6944444444444444,
                        -1.3888888888888888
                      ],
                      [
                        -4.861111111111111,
                        -0.3472222222222222
                      ],
                      [
                        -7.291666666666667,
                        1.0416666666666667
                      ],
                      [
                        1.0416666666666667,
                        1.3888888888888888
                      ],
                      [
                        0.0,
                        1.0416666666666667
                      ],
                      [
                        -0.3472222222222222,
                        -1.3888888888888888
                      ],
                      [
                        -1.0416666666666667,
                        1.3888888888888888
                      ],
                      [
                        2.4305555555555554,
                        -1.7361111111111112
                      ]
                    ],
                    "right": "Aug",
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
                  "Aug": {
                    "selected": {
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
                      "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "Mixed": {
                    "selected": {
                      "gradient_l2": 32.298187467787,
                      "train_acc": 0.9514492753623186,
                      "train_loss": 1.8153877266579204,
                      "val_acc": 0.8668582375478926,
                      "val_ce_original": 0.5011418470078044
                    },
                    "selected_epoch_median": 85.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 17.718505377239648,
                        "train_acc": 0.5596859903381644,
                        "train_loss": 4.825376910964648,
                        "val_acc": 0.4003831417624521,
                        "val_ce_original": 1.3552788231107924
                      },
                      "11-20": {
                        "gradient_l2": 25.082039255566066,
                        "train_acc": 0.7763043478260869,
                        "train_loss": 3.710114843977822,
                        "val_acc": 0.6765325670498084,
                        "val_ce_original": 1.0623347077104779
                      },
                      "21-30": {
                        "gradient_l2": 28.84266375435723,
                        "train_acc": 0.8447826086956524,
                        "train_loss": 3.049418527881304,
                        "val_acc": 0.7653256704980843,
                        "val_ce_original": 0.7821302829517259
                      },
                      "81-90": {
                        "gradient_l2": 33.777677085664536,
                        "train_acc": 0.9518599033816424,
                        "train_loss": 1.7678864796128537,
                        "val_acc": 0.824329501915709,
                        "val_ce_original": 0.5118524923920631
                      },
                      "91-100": {
                        "gradient_l2": 32.138851176367865,
                        "train_acc": 0.9593236714975847,
                        "train_loss": 1.679743817779753,
                        "val_acc": 0.8263409961685825,
                        "val_ce_original": 0.49275291471017724
                      }
                    }
                  },
                  "Switch": {
                    "selected": {
                      "gradient_l2": 24.256171438429092,
                      "train_acc": 0.9285024154589373,
                      "train_loss": 2.2928956001996994,
                      "val_acc": 0.8630268199233716,
                      "val_ce_original": 0.5344523820612166
                    },
                    "selected_epoch_median": 95.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.35754928588867,
                        "train_acc": 0.5513285024154588,
                        "train_loss": 5.001046300265524,
                        "val_acc": 0.3988505747126437,
                        "val_ce_original": 1.3558923151757982
                      },
                      "11-20": {
                        "gradient_l2": 18.361950980292427,
                        "train_acc": 0.7528743961352657,
                        "train_loss": 4.0825161659055285,
                        "val_acc": 0.6668582375478928,
                        "val_ce_original": 1.0790554331408604
                      },
                      "21-30": {
                        "gradient_l2": 20.87062595685323,
                        "train_acc": 0.8197342995169081,
                        "train_loss": 3.524542195267147,
                        "val_acc": 0.7456896551724138,
                        "val_ce_original": 0.8296420415242514
                      },
                      "81-90": {
                        "gradient_l2": 25.253741815355088,
                        "train_acc": 0.9314492753623189,
                        "train_loss": 2.3085587289598255,
                        "val_acc": 0.8171455938697317,
                        "val_ce_original": 0.546565176298221
                      },
                      "91-100": {
                        "gradient_l2": 24.33882631725735,
                        "train_acc": 0.9407246376811594,
                        "train_loss": 2.2176228801409406,
                        "val_acc": 0.8229885057471265,
                        "val_ce_original": 0.5300844185054303
                      }
                    }
                  },
                  "TwinAug": {
                    "selected": {
                      "gradient_l2": 22.32433531019423,
                      "train_acc": 0.8900966183574879,
                      "train_loss": 2.5522507992055683,
                      "val_acc": 0.8572796934865899,
                      "val_ce_original": 0.5739941406581137
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.470950086911522,
                        "train_acc": 0.5084299516908213,
                        "train_loss": 5.126435508330663,
                        "val_acc": 0.36772030651341,
                        "val_ce_original": 1.3655756453673042
                      },
                      "11-20": {
                        "gradient_l2": 13.968589933713277,
                        "train_acc": 0.7063285024154589,
                        "train_loss": 4.292494142717786,
                        "val_acc": 0.642816091954023,
                        "val_ce_original": 1.1231164962053297
                      },
                      "21-30": {
                        "gradient_l2": 17.048819080988565,
                        "train_acc": 0.7723913043478262,
                        "train_loss": 3.7510846167802807,
                        "val_acc": 0.7363026819923372,
                        "val_ce_original": 0.8666324572430716
                      },
                      "81-90": {
                        "gradient_l2": 24.000507322947186,
                        "train_acc": 0.8897101449275362,
                        "train_loss": 2.5459311076336437,
                        "val_acc": 0.8129310344827586,
                        "val_ce_original": 0.5782520710594123
                      },
                      "91-100": {
                        "gradient_l2": 25.00825857586331,
                        "train_acc": 0.8998067632850242,
                        "train_loss": 2.448840992649396,
                        "val_acc": 0.8210727969348659,
                        "val_ce_original": 0.5582385491165849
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
                "Aug": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "Mixed": {
                  "accuracy_pp": 75.61728395061726,
                  "kappa": 0.6748971193415638,
                  "macro_f1": 0.7555703910389653,
                  "nll": 0.6590275355423763,
                  "parameters": 7748,
                  "recall": [
                    0.7569444444444444,
                    0.7839506172839507,
                    0.7268518518518519,
                    0.7569444444444443
                  ]
                },
                "Switch": {
                  "accuracy_pp": 74.01620370370371,
                  "kappa": 0.6535493827160495,
                  "macro_f1": 0.7389123252754964,
                  "nll": 0.6803192908620875,
                  "parameters": 7748,
                  "recall": [
                    0.7754629629629629,
                    0.7677469135802469,
                    0.7029320987654322,
                    0.714506172839506
                  ]
                },
                "TwinAug": {
                  "accuracy_pp": 74.65277777777777,
                  "kappa": 0.662037037037037,
                  "macro_f1": 0.7426200533154882,
                  "nll": 0.7031138880077716,
                  "parameters": 7748,
                  "recall": [
                    0.816358024691358,
                    0.7430555555555555,
                    0.7006172839506173,
                    0.7260802469135802
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Aug": 80.76388888888889,
                    "Mixed": 81.07638888888889,
                    "Switch": 82.10648148148148,
                    "TwinAug": 81.92129629629629
                  },
                  "by_person_pp": {
                    "Aug": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "Mixed": [
                      75.3125,
                      72.5,
                      77.8125,
                      89.99999999999999,
                      97.81249999999999,
                      80.0,
                      91.25000000000001,
                      85.9375,
                      59.06249999999999
                    ],
                    "Switch": [
                      77.18750000000001,
                      72.08333333333333,
                      79.375,
                      89.6875,
                      96.875,
                      77.1875,
                      89.0625,
                      87.1875,
                      70.3125
                    ],
                    "TwinAug": [
                      75.0,
                      70.41666666666666,
                      81.5625,
                      88.75,
                      97.1875,
                      76.25,
                      88.75,
                      87.1875,
                      72.1875
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Aug": 79.82638888888889,
                    "Mixed": 78.02083333333333,
                    "Switch": 80.10416666666667,
                    "TwinAug": 81.25
                  },
                  "by_person_pp": {
                    "Aug": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "Mixed": [
                      66.25,
                      66.875,
                      84.375,
                      81.25,
                      92.8125,
                      79.375,
                      86.875,
                      89.375,
                      55.00000000000001
                    ],
                    "Switch": [
                      67.5,
                      67.1875,
                      85.9375,
                      81.875,
                      93.4375,
                      78.75000000000001,
                      87.8125,
                      92.5,
                      65.9375
                    ],
                    "TwinAug": [
                      70.3125,
                      70.0,
                      81.875,
                      82.8125,
                      96.24999999999999,
                      79.6875,
                      87.5,
                      95.0,
                      67.8125
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -3.4375,
                  1.7857142857142856,
                  2.8125,
                  0.9375,
                  -0.15625,
                  2.03125,
                  2.1875,
                  -3.59375,
                  -9.53125
                ],
                "by_seed_pp": [
                  -1.8402777777777777,
                  0.2926587301587301
                ],
                "fixed_trial_seed": 316,
                "harmed": 1,
                "left": "Mixed",
                "lost_trial_seed": 362,
                "mean_pp": -0.7738095238095238,
                "person_seed_pp": [
                  [
                    -4.0625,
                    -2.8125
                  ],
                  [
                    2.5,
                    1.0714285714285714
                  ],
                  [
                    0.9375,
                    4.6875
                  ],
                  [
                    0.0,
                    1.875
                  ],
                  [
                    -0.625,
                    0.3125
                  ],
                  [
                    0.9375,
                    3.125
                  ],
                  [
                    1.875,
                    2.5
                  ],
                  [
                    -3.4375,
                    -3.75
                  ],
                  [
                    -14.6875,
                    -4.375
                  ]
                ],
                "right": "Aug",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Switch": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.5625,
                      0.0,
                      -1.5625,
                      -0.15625,
                      0.15625,
                      1.71875,
                      0.625,
                      -2.1875,
                      -11.09375
                    ],
                    "by_seed_pp": [
                      -2.0684523809523814,
                      -1.056547619047619
                    ],
                    "fixed_trial_seed": 200,
                    "harmed": 1,
                    "left": "Mixed",
                    "lost_trial_seed": 290,
                    "mean_pp": -1.5625,
                    "person_seed_pp": [
                      [
                        -1.25,
                        -1.875
                      ],
                      [
                        1.0714285714285714,
                        -1.0714285714285714
                      ],
                      [
                        -2.5,
                        -0.625
                      ],
                      [
                        -0.3125,
                        0.0
                      ],
                      [
                        -0.625,
                        0.9375
                      ],
                      [
                        0.3125,
                        3.125
                      ],
                      [
                        0.625,
                        0.625
                      ],
                      [
                        -1.875,
                        -2.5
                      ],
                      [
                        -14.0625,
                        -8.125
                      ]
                    ],
                    "right": "Switch",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.875,
                      1.7857142857142856,
                      4.375,
                      1.09375,
                      -0.3125,
                      0.3125,
                      1.5625,
                      -1.40625,
                      1.5625
                    ],
                    "by_seed_pp": [
                      0.2281746031746032,
                      1.349206349206349
                    ],
                    "fixed_trial_seed": 266,
                    "harmed": 0,
                    "left": "Switch",
                    "lost_trial_seed": 222,
                    "mean_pp": 0.7886904761904762,
                    "person_seed_pp": [
                      [
                        -2.8125,
                        -0.9375
                      ],
                      [
                        1.4285714285714286,
                        2.142857142857143
                      ],
                      [
                        3.4375,
                        5.3125
                      ],
                      [
                        0.3125,
                        1.875
                      ],
                      [
                        0.0,
                        -0.625
                      ],
                      [
                        0.625,
                        0.0
                      ],
                      [
                        1.25,
                        1.875
                      ],
                      [
                        -1.5625,
                        -1.25
                      ],
                      [
                        -0.625,
                        3.75
                      ]
                    ],
                    "right": "Aug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  }
                },
                "TwinAug": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.875,
                      -0.8928571428571428,
                      -0.625,
                      -0.15625,
                      -1.40625,
                      1.71875,
                      0.9375,
                      -3.4375,
                      -12.96875
                    ],
                    "by_seed_pp": [
                      -2.986111111111111,
                      -1.1706349206349205
                    ],
                    "fixed_trial_seed": 280,
                    "harmed": 1,
                    "left": "Mixed",
                    "lost_trial_seed": 399,
                    "mean_pp": -2.078373015873016,
                    "person_seed_pp": [
                      [
                        -2.1875,
                        -1.5625
                      ],
                      [
                        -2.5,
                        0.7142857142857143
                      ],
                      [
                        -2.8125,
                        1.5625
                      ],
                      [
                        -1.25,
                        0.9375
                      ],
                      [
                        -0.9375,
                        -1.875
                      ],
                      [
                        1.875,
                        1.5625
                      ],
                      [
                        1.25,
                        0.625
                      ],
                      [
                        -3.125,
                        -3.75
                      ],
                      [
                        -17.1875,
                        -8.75
                      ]
                    ],
                    "right": "TwinAug",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 2
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.5625,
                      2.6785714285714284,
                      3.4375,
                      1.09375,
                      1.25,
                      0.3125,
                      1.25,
                      -0.15625,
                      3.4375
                    ],
                    "by_seed_pp": [
                      1.1458333333333333,
                      1.463293650793651
                    ],
                    "fixed_trial_seed": 227,
                    "harmed": 0,
                    "left": "TwinAug",
                    "lost_trial_seed": 154,
                    "mean_pp": 1.304563492063492,
                    "person_seed_pp": [
                      [
                        -1.875,
                        -1.25
                      ],
                      [
                        5.0,
                        0.35714285714285715
                      ],
                      [
                        3.75,
                        3.125
                      ],
                      [
                        1.25,
                        0.9375
                      ],
                      [
                        0.3125,
                        2.1875
                      ],
                      [
                        -0.9375,
                        1.5625
                      ],
                      [
                        0.625,
                        1.875
                      ],
                      [
                        -0.3125,
                        0.0
                      ],
                      [
                        2.5,
                        4.375
                      ]
                    ],
                    "right": "Aug",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Aug": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "Mixed": {
                    "selected": {
                      "gradient_l2": 11.348865058686998,
                      "train_acc": 0.8611697330447331,
                      "train_loss": 1.716689798787788,
                      "val_acc": 0.7990590428090427,
                      "val_ce_original": 0.49823398432797855
                    },
                    "selected_epoch_median": 53.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.676021430227491,
                        "train_acc": 0.7421360930735932,
                        "train_loss": 2.320932418880639,
                        "val_acc": 0.6121088864838864,
                        "val_ce_original": 0.6789761220415431
                      },
                      "11-20": {
                        "gradient_l2": 13.017738631036545,
                        "train_acc": 0.8181776845839346,
                        "train_loss": 1.9528656866594594,
                        "val_acc": 0.7368359187109186,
                        "val_ce_original": 0.5630980369117524
                      },
                      "21-30": {
                        "gradient_l2": 12.76285342640347,
                        "train_acc": 0.8411223845598846,
                        "train_loss": 1.828451818117389,
                        "val_acc": 0.749281204906205,
                        "val_ce_original": 0.5285053947319587
                      },
                      "81-90": {
                        "gradient_l2": 10.658941512637668,
                        "train_acc": 0.8880606661856661,
                        "train_loss": 1.5567506226124586,
                        "val_acc": 0.7562040043290043,
                        "val_ce_original": 0.5363057070308261
                      },
                      "91-100": {
                        "gradient_l2": 11.106396049923369,
                        "train_acc": 0.8922591991341992,
                        "train_loss": 1.5359069492971456,
                        "val_acc": 0.7577546296296297,
                        "val_ce_original": 0.5362087331298324
                      }
                    }
                  },
                  "Switch": {
                    "selected": {
                      "gradient_l2": 9.984393623140123,
                      "train_acc": 0.8619333213083213,
                      "train_loss": 1.8270933160075435,
                      "val_acc": 0.7922138047138048,
                      "val_ce_original": 0.5133445118036535
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.11090449227227,
                        "train_acc": 0.73889662999038,
                        "train_loss": 2.4352372026884996,
                        "val_acc": 0.6117721861471862,
                        "val_ce_original": 0.6796433698799874
                      },
                      "11-20": {
                        "gradient_l2": 11.589628783861796,
                        "train_acc": 0.8130948623136124,
                        "train_loss": 2.107631150947677,
                        "val_acc": 0.7309030784030784,
                        "val_ce_original": 0.56940045249131
                      },
                      "21-30": {
                        "gradient_l2": 11.441276741027831,
                        "train_acc": 0.8311576328763829,
                        "train_loss": 1.9935491889935955,
                        "val_acc": 0.7401779701779702,
                        "val_ce_original": 0.5319838924540414
                      },
                      "81-90": {
                        "gradient_l2": 9.550961067941452,
                        "train_acc": 0.8747040343915344,
                        "train_loss": 1.7677650639856302,
                        "val_acc": 0.749233706108706,
                        "val_ce_original": 0.5336855021615823
                      },
                      "91-100": {
                        "gradient_l2": 9.521937526596918,
                        "train_acc": 0.8757871873496874,
                        "train_loss": 1.7483020210818008,
                        "val_acc": 0.7499074074074074,
                        "val_ce_original": 0.5330011492388116
                      }
                    }
                  },
                  "TwinAug": {
                    "selected": {
                      "gradient_l2": 7.800155454211765,
                      "train_acc": 0.8347417628667629,
                      "train_loss": 1.9623977658925231,
                      "val_acc": 0.804479316979317,
                      "val_ce_original": 0.5089746121731069
                    },
                    "selected_epoch_median": 55.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.96129639148712,
                        "train_acc": 0.7231275553150553,
                        "train_loss": 2.493772820852421,
                        "val_acc": 0.5902576358826358,
                        "val_ce_original": 0.6829891448219616
                      },
                      "11-20": {
                        "gradient_l2": 9.054181332058375,
                        "train_acc": 0.7943892797017797,
                        "train_loss": 2.175267118877835,
                        "val_acc": 0.7311026936026936,
                        "val_ce_original": 0.5728712826967239
                      },
                      "21-30": {
                        "gradient_l2": 9.166467189788818,
                        "train_acc": 0.8104861111111111,
                        "train_loss": 2.075977999214773,
                        "val_acc": 0.7484650072150072,
                        "val_ce_original": 0.5322488508290716
                      },
                      "81-90": {
                        "gradient_l2": 7.83646502494812,
                        "train_acc": 0.8476215277777778,
                        "train_loss": 1.904124397867256,
                        "val_acc": 0.759798581048581,
                        "val_ce_original": 0.5218061349044244
                      },
                      "91-100": {
                        "gradient_l2": 7.768304684427051,
                        "train_acc": 0.8500799663299664,
                        "train_loss": 1.8909553396922572,
                        "val_acc": 0.7597730278980279,
                        "val_ce_original": 0.5214015342709091
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Aug": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "Mixed": {
                  "accuracy_pp": 79.50396825396825,
                  "kappa": 0.5900793650793651,
                  "macro_f1": 0.7889949524570694,
                  "nll": 0.4192903807323485,
                  "parameters": 5506,
                  "recall": [
                    0.7951884920634922,
                    0.794890873015873
                  ]
                },
                "Switch": {
                  "accuracy_pp": 81.06646825396825,
                  "kappa": 0.6213293650793652,
                  "macro_f1": 0.8097482152398254,
                  "nll": 0.4078370438640765,
                  "parameters": 5506,
                  "recall": [
                    0.81875,
                    0.802579365079365
                  ]
                },
                "TwinAug": {
                  "accuracy_pp": 81.58234126984127,
                  "kappa": 0.6316468253968255,
                  "macro_f1": 0.8150545795602062,
                  "nll": 0.4124711937244547,
                  "parameters": 5506,
                  "recall": [
                    0.8256944444444445,
                    0.805952380952381
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.20364858906525568,
          "fit_count": 144,
          "fit_seal_sha256": "3459f852b32527c2597091d401d90b080f141ae4950fd37549afce96a6a7b252",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "5f1c56e35cfa7771d492365556098559fdb43fee4cf1352c3ec2a637e2978f9a",
            "artifact_manifest_sha256": "8e045e2bb68097d983e32e9563573eafa614b1beb363411e78271652175b59ed",
            "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx",
            "transfer_bytes": 72553041,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cotwin-v1",
          "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Aug",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Aug-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Mixed",
              "outer": 2,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 29,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Mixed-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "TwinAug",
              "outer": 3,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 51,
              "seed": 0,
              "source_only_shadow_epoch": 53,
              "task_id": "fit-TwinAug-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "TwinAug",
              "outer": 4,
              "primary_acc_ties": 16,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 82,
              "seed": 0,
              "source_only_shadow_epoch": 93,
              "task_id": "fit-TwinAug-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Mixed",
              "outer": 5,
              "primary_acc_ties": 17,
              "primary_ce_tiebreaks": 11,
              "primary_epoch": 83,
              "seed": 0,
              "source_only_shadow_epoch": 56,
              "task_id": "fit-Mixed-BNCI2014004-seed0-outer5"
            },
            {
              "arm": "Switch",
              "outer": 6,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 90,
              "task_id": "fit-Switch-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "Mixed",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 80,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-Mixed-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "Switch",
              "outer": 3,
              "primary_acc_ties": 32,
              "primary_ce_tiebreaks": 15,
              "primary_epoch": 74,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-Switch-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Aug",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Aug-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Mixed",
              "outer": 6,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 91,
              "seed": 1,
              "source_only_shadow_epoch": 66,
              "task_id": "fit-Mixed-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "Aug",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Aug-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cotwin-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cotwin-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cotwin-v1",
      "round_id": "mvcnet-md5-cotwin-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cotwin_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-29T22:03:25.330747+00:00",
        "round_id": "mvcnet-md5-cotwin-v1",
        "run_prefix": "2026-12-30_mvcnet_cotwin_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-29T22:06:37.216649+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-29T22:07:27.232303+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T22:09:11.430984+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
                "execution_seconds": 98.84244227409363,
                "queue_seconds": 3.3056230545043945,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 102.14806532859802
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T22:39:17.134232+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
                "execution_seconds": 1537.393337726593,
                "queue_seconds": 4.420538663864136,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1541.8138763904572
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-29T22:48:54.155574+00:00",
            "result": {
              "analysis_receipt_sha256": "5f1c56e35cfa7771d492365556098559fdb43fee4cf1352c3ec2a637e2978f9a",
              "artifact_manifest_sha256": "8e045e2bb68097d983e32e9563573eafa614b1beb363411e78271652175b59ed",
              "contract_sha256": "1752b0ae34b3c1f2c76346714fc7c63f490ee7df2ca0e535c81f8c3111ca3ca9",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cotwin_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cotwin_lab10-tx",
              "transfer_bytes": 72553041,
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
          "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Echo": 73.2445987654321,
                    "Quad": 73.70756172839506,
                    "Seg": 74.51774691358024,
                    "Shift": 73.72685185185185
                  },
                  "by_person_pp": {
                    "Echo": [
                      80.55555555555556,
                      55.03472222222223,
                      91.66666666666666,
                      66.14583333333333,
                      66.84027777777779,
                      62.326388888888886,
                      71.52777777777777,
                      82.29166666666666,
                      82.8125
                    ],
                    "Quad": [
                      79.16666666666667,
                      55.90277777777778,
                      91.84027777777777,
                      65.45138888888889,
                      70.83333333333333,
                      64.93055555555556,
                      72.22222222222221,
                      82.11805555555556,
                      80.90277777777779
                    ],
                    "Seg": [
                      80.72916666666667,
                      59.548611111111114,
                      91.66666666666666,
                      67.01388888888889,
                      70.48611111111111,
                      65.45138888888889,
                      70.65972222222223,
                      82.63888888888889,
                      82.46527777777779
                    ],
                    "Shift": [
                      81.25,
                      52.43055555555556,
                      93.22916666666667,
                      63.020833333333336,
                      70.48611111111111,
                      64.23611111111111,
                      76.04166666666667,
                      80.90277777777779,
                      81.94444444444444
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -2.0833333333333335,
                  3.4722222222222223,
                  -1.3888888888888888,
                  2.430555555555556,
                  0.3472222222222222,
                  0.6944444444444444,
                  -3.8194444444444446,
                  1.2152777777777777,
                  -1.0416666666666665
                ],
                "by_seed_pp": [
                  -0.5787037037037037,
                  0.5401234567901235
                ],
                "fixed_trial_seed": 270,
                "harmed": 0,
                "left": "Quad",
                "lost_trial_seed": 271,
                "mean_pp": -0.01929012345679013,
                "person_seed_pp": [
                  [
                    -3.4722222222222223,
                    -0.6944444444444444
                  ],
                  [
                    -0.6944444444444444,
                    7.638888888888889
                  ],
                  [
                    -0.3472222222222222,
                    -2.4305555555555554
                  ],
                  [
                    7.638888888888889,
                    -2.7777777777777777
                  ],
                  [
                    0.3472222222222222,
                    0.3472222222222222
                  ],
                  [
                    0.3472222222222222,
                    1.0416666666666667
                  ],
                  [
                    -6.597222222222222,
                    -1.0416666666666667
                  ],
                  [
                    0.6944444444444444,
                    1.7361111111111112
                  ],
                  [
                    -3.125,
                    1.0416666666666667
                  ]
                ],
                "right": "Shift",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Echo": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.3888888888888888,
                      0.8680555555555558,
                      0.1736111111111111,
                      -0.6944444444444442,
                      3.993055555555556,
                      2.6041666666666665,
                      0.6944444444444444,
                      -0.1736111111111111,
                      -1.9097222222222223
                    ],
                    "by_seed_pp": [
                      0.6558641975308641,
                      0.2700617283950618
                    ],
                    "fixed_trial_seed": 276,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 252,
                    "mean_pp": 0.462962962962963,
                    "person_seed_pp": [
                      [
                        -1.3888888888888888,
                        -1.3888888888888888
                      ],
                      [
                        -2.4305555555555554,
                        4.166666666666667
                      ],
                      [
                        0.0,
                        0.3472222222222222
                      ],
                      [
                        3.4722222222222223,
                        -4.861111111111111
                      ],
                      [
                        3.8194444444444446,
                        4.166666666666667
                      ],
                      [
                        5.555555555555555,
                        -0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        1.0416666666666667
                      ],
                      [
                        0.3472222222222222,
                        -0.6944444444444444
                      ],
                      [
                        -3.8194444444444446,
                        0.0
                      ]
                    ],
                    "right": "Echo",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.6944444444444445,
                      2.604166666666667,
                      -1.5625,
                      3.125,
                      -3.6458333333333335,
                      -1.909722222222222,
                      -4.513888888888889,
                      1.3888888888888888,
                      0.8680555555555556
                    ],
                    "by_seed_pp": [
                      -1.234567901234568,
                      0.2700617283950617
                    ],
                    "fixed_trial_seed": 286,
                    "harmed": 0,
                    "left": "Echo",
                    "lost_trial_seed": 311,
                    "mean_pp": -0.48225308641975306,
                    "person_seed_pp": [
                      [
                        -2.0833333333333335,
                        0.6944444444444444
                      ],
                      [
                        1.7361111111111112,
                        3.4722222222222223
                      ],
                      [
                        -0.3472222222222222,
                        -2.7777777777777777
                      ],
                      [
                        4.166666666666667,
                        2.0833333333333335
                      ],
                      [
                        -3.4722222222222223,
                        -3.8194444444444446
                      ],
                      [
                        -5.208333333333333,
                        1.3888888888888888
                      ],
                      [
                        -6.944444444444445,
                        -2.0833333333333335
                      ],
                      [
                        0.3472222222222222,
                        2.4305555555555554
                      ],
                      [
                        0.6944444444444444,
                        1.0416666666666667
                      ]
                    ],
                    "right": "Shift",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "Seg": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.5624999999999998,
                      -3.645833333333333,
                      0.1736111111111111,
                      -1.5625,
                      0.3472222222222223,
                      -0.5208333333333333,
                      1.5625,
                      -0.5208333333333333,
                      -1.5625
                    ],
                    "by_seed_pp": [
                      -0.23148148148148126,
                      -1.388888888888889
                    ],
                    "fixed_trial_seed": 219,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 261,
                    "mean_pp": -0.8101851851851851,
                    "person_seed_pp": [
                      [
                        -5.208333333333333,
                        2.0833333333333335
                      ],
                      [
                        -4.861111111111111,
                        -2.4305555555555554
                      ],
                      [
                        0.6944444444444444,
                        -0.3472222222222222
                      ],
                      [
                        4.513888888888889,
                        -7.638888888888889
                      ],
                      [
                        3.125,
                        -2.4305555555555554
                      ],
                      [
                        -0.3472222222222222,
                        -0.6944444444444444
                      ],
                      [
                        2.7777777777777777,
                        0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        -1.3888888888888888
                      ],
                      [
                        -3.125,
                        0.0
                      ]
                    ],
                    "right": "Seg",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.5208333333333333,
                      7.118055555555555,
                      -1.5625,
                      3.9930555555555554,
                      0.0,
                      1.2152777777777777,
                      -5.381944444444445,
                      1.7361111111111112,
                      0.5208333333333334
                    ],
                    "by_seed_pp": [
                      -0.3472222222222221,
                      1.9290123456790123
                    ],
                    "fixed_trial_seed": 302,
                    "harmed": 1,
                    "left": "Seg",
                    "lost_trial_seed": 261,
                    "mean_pp": 0.7908950617283952,
                    "person_seed_pp": [
                      [
                        1.7361111111111112,
                        -2.7777777777777777
                      ],
                      [
                        4.166666666666667,
                        10.069444444444445
                      ],
                      [
                        -1.0416666666666667,
                        -2.0833333333333335
                      ],
                      [
                        3.125,
                        4.861111111111111
                      ],
                      [
                        -2.7777777777777777,
                        2.7777777777777777
                      ],
                      [
                        0.6944444444444444,
                        1.7361111111111112
                      ],
                      [
                        -9.375,
                        -1.3888888888888888
                      ],
                      [
                        0.3472222222222222,
                        3.125
                      ],
                      [
                        0.0,
                        1.0416666666666667
                      ]
                    ],
                    "right": "Shift",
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
                  "Echo": {
                    "selected": {
                      "gradient_l2": 24.084208700391983,
                      "train_acc": 0.8927536231884058,
                      "train_loss": 2.607841635743777,
                      "val_acc": 0.8266283524904214,
                      "val_ce_original": 0.615784727036953
                    },
                    "selected_epoch_median": 87.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.702077584796482,
                        "train_acc": 0.518816425120773,
                        "train_loss": 5.079407839973768,
                        "val_acc": 0.37164750957854403,
                        "val_ce_original": 1.3640754004319509
                      },
                      "11-20": {
                        "gradient_l2": 14.281256516774496,
                        "train_acc": 0.7211352657004831,
                        "train_loss": 4.224465127454864,
                        "val_acc": 0.6340038314176245,
                        "val_ce_original": 1.1143483254644608
                      },
                      "21-30": {
                        "gradient_l2": 17.449547709359063,
                        "train_acc": 0.7951932367149759,
                        "train_loss": 3.667509894238578,
                        "val_acc": 0.7246168582375478,
                        "val_ce_original": 0.8608768756190935
                      },
                      "81-90": {
                        "gradient_l2": 24.145996565288968,
                        "train_acc": 0.9032608695652173,
                        "train_loss": 2.500600806044208,
                        "val_acc": 0.7804597701149425,
                        "val_ce_original": 0.60289574323429
                      },
                      "91-100": {
                        "gradient_l2": 25.567934205796984,
                        "train_acc": 0.907536231884058,
                        "train_loss": 2.4261230010125368,
                        "val_acc": 0.7834291187739465,
                        "val_ce_original": 0.5912466802530818
                      }
                    }
                  },
                  "Quad": {
                    "selected": {
                      "gradient_l2": 24.44615692562527,
                      "train_acc": 0.9012077294685992,
                      "train_loss": 2.468438466389974,
                      "val_acc": 0.8247126436781609,
                      "val_ce_original": 0.5855833200944794
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.439804151323107,
                        "train_acc": 0.5171497584541063,
                        "train_loss": 5.0826369954480075,
                        "val_acc": 0.3724137931034483,
                        "val_ce_original": 1.3644768449995253
                      },
                      "11-20": {
                        "gradient_l2": 14.01255038049486,
                        "train_acc": 0.717391304347826,
                        "train_loss": 4.218747834033436,
                        "val_acc": 0.6317049808429119,
                        "val_ce_original": 1.1144780106014673
                      },
                      "21-30": {
                        "gradient_l2": 17.1679179403517,
                        "train_acc": 0.791111111111111,
                        "train_loss": 3.6537063621812402,
                        "val_acc": 0.7175287356321839,
                        "val_ce_original": 0.8605175549785297
                      },
                      "81-90": {
                        "gradient_l2": 23.876184633043078,
                        "train_acc": 0.8959661835748791,
                        "train_loss": 2.4974838160806234,
                        "val_acc": 0.7837164750957855,
                        "val_ce_original": 0.6058625020914606
                      },
                      "91-100": {
                        "gradient_l2": 25.71203671561347,
                        "train_acc": 0.9008212560386474,
                        "train_loss": 2.426452446977298,
                        "val_acc": 0.7876436781609196,
                        "val_ce_original": 0.592335709515545
                      }
                    }
                  },
                  "Seg": {
                    "selected": {
                      "gradient_l2": 24.480424722035725,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.523337801297506,
                      "val_acc": 0.8323754789272031,
                      "val_ce_original": 0.5865485527449184
                    },
                    "selected_epoch_median": 90.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.291774198744031,
                        "train_acc": 0.5177536231884058,
                        "train_loss": 5.085658742321862,
                        "val_acc": 0.36657088122605364,
                        "val_ce_original": 1.3637535095214843
                      },
                      "11-20": {
                        "gradient_l2": 14.087185520595975,
                        "train_acc": 0.7167149758454107,
                        "train_loss": 4.233325442671776,
                        "val_acc": 0.6298850574712643,
                        "val_ce_original": 1.1127302073770098
                      },
                      "21-30": {
                        "gradient_l2": 17.082460668351917,
                        "train_acc": 0.7869323671497584,
                        "train_loss": 3.676585981580947,
                        "val_acc": 0.7240421455938698,
                        "val_ce_original": 0.8601869357956781
                      },
                      "81-90": {
                        "gradient_l2": 23.93480839729309,
                        "train_acc": 0.8908695652173915,
                        "train_loss": 2.5329242353638013,
                        "val_acc": 0.7900383141762453,
                        "val_ce_original": 0.5977848922212918
                      },
                      "91-100": {
                        "gradient_l2": 25.304780377282032,
                        "train_acc": 0.8970772946859904,
                        "train_loss": 2.460738665858904,
                        "val_acc": 0.793103448275862,
                        "val_ce_original": 0.5849644320706529
                      }
                    }
                  },
                  "Shift": {
                    "selected": {
                      "gradient_l2": 23.24847231970893,
                      "train_acc": 0.8908212560386475,
                      "train_loss": 2.5329842699898615,
                      "val_acc": 0.8304597701149425,
                      "val_ce_original": 0.591975160770946
                    },
                    "selected_epoch_median": 89.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.289257677396138,
                        "train_acc": 0.5019806763285024,
                        "train_loss": 5.099915222989188,
                        "val_acc": 0.3636973180076628,
                        "val_ce_original": 1.3655940764480166
                      },
                      "11-20": {
                        "gradient_l2": 13.903036530812582,
                        "train_acc": 0.7018599033816425,
                        "train_loss": 4.250980822576417,
                        "val_acc": 0.6239463601532567,
                        "val_ce_original": 1.1251821060975393
                      },
                      "21-30": {
                        "gradient_l2": 16.928643729951645,
                        "train_acc": 0.7756521739130434,
                        "train_loss": 3.6938312404685547,
                        "val_acc": 0.7174329501915708,
                        "val_ce_original": 0.8752666801214217
                      },
                      "81-90": {
                        "gradient_l2": 24.07381033367581,
                        "train_acc": 0.8907004830917873,
                        "train_loss": 2.524012213614252,
                        "val_acc": 0.7819923371647509,
                        "val_ce_original": 0.6102061318026648
                      },
                      "91-100": {
                        "gradient_l2": 25.581909640630087,
                        "train_acc": 0.8968599033816425,
                        "train_loss": 2.4432573980755277,
                        "val_acc": 0.7900383141762453,
                        "val_ce_original": 0.5942572481930255
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": true,
              "summary": {
                "Echo": {
                  "accuracy_pp": 73.2445987654321,
                  "kappa": 0.643261316872428,
                  "macro_f1": 0.7300280003011578,
                  "nll": 0.7206687971718422,
                  "parameters": 7748,
                  "recall": [
                    0.7569444444444444,
                    0.7669753086419753,
                    0.6936728395061729,
                    0.7121913580246914
                  ]
                },
                "Quad": {
                  "accuracy_pp": 73.70756172839508,
                  "kappa": 0.6494341563786007,
                  "macro_f1": 0.734935388045389,
                  "nll": 0.7048897818250003,
                  "parameters": 7748,
                  "recall": [
                    0.7824074074074073,
                    0.7530864197530864,
                    0.6875,
                    0.7253086419753085
                  ]
                },
                "Seg": {
                  "accuracy_pp": 74.51774691358024,
                  "kappa": 0.6602366255144032,
                  "macro_f1": 0.7432352127792714,
                  "nll": 0.694219649378062,
                  "parameters": 7748,
                  "recall": [
                    0.7669753086419753,
                    0.7916666666666666,
                    0.7013888888888888,
                    0.7206790123456791
                  ]
                },
                "Shift": {
                  "accuracy_pp": 73.72685185185185,
                  "kappa": 0.6496913580246912,
                  "macro_f1": 0.7351733824842338,
                  "nll": 0.7018068111332583,
                  "parameters": 7748,
                  "recall": [
                    0.7677469135802469,
                    0.7561728395061729,
                    0.6944444444444443,
                    0.7307098765432098
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Echo": 80.72916666666667,
                    "Quad": 81.71296296296298,
                    "Seg": 81.62037037037037,
                    "Shift": 82.16435185185185
                  },
                  "by_person_pp": {
                    "Echo": [
                      76.25,
                      68.75,
                      77.1875,
                      88.75,
                      96.875,
                      78.4375,
                      88.125,
                      86.56250000000001,
                      65.625
                    ],
                    "Quad": [
                      73.125,
                      69.16666666666667,
                      79.6875,
                      89.375,
                      97.81249999999999,
                      79.375,
                      88.75,
                      87.1875,
                      70.9375
                    ],
                    "Seg": [
                      76.875,
                      69.58333333333333,
                      80.0,
                      89.375,
                      96.5625,
                      79.0625,
                      88.12500000000001,
                      86.25,
                      68.75
                    ],
                    "Shift": [
                      76.25,
                      70.41666666666666,
                      79.375,
                      89.375,
                      98.125,
                      76.875,
                      89.375,
                      86.87499999999999,
                      72.8125
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Echo": 78.99305555555556,
                    "Quad": 80.65972222222223,
                    "Seg": 81.14583333333333,
                    "Shift": 80.83333333333333
                  },
                  "by_person_pp": {
                    "Echo": [
                      69.68749999999999,
                      65.9375,
                      81.875,
                      80.62499999999999,
                      95.0,
                      78.4375,
                      89.375,
                      92.1875,
                      57.8125
                    ],
                    "Quad": [
                      70.625,
                      68.75,
                      85.9375,
                      82.8125,
                      95.0,
                      80.31250000000001,
                      89.0625,
                      92.1875,
                      61.25000000000001
                    ],
                    "Seg": [
                      72.81249999999999,
                      67.5,
                      85.0,
                      81.5625,
                      96.5625,
                      77.18750000000001,
                      89.68750000000001,
                      94.0625,
                      65.9375
                    ],
                    "Shift": [
                      71.25,
                      69.37500000000001,
                      81.875,
                      81.875,
                      96.875,
                      79.375,
                      89.0625,
                      92.8125,
                      65.0
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -1.875,
                  -0.8928571428571429,
                  2.1875,
                  0.46875,
                  -1.09375,
                  1.71875,
                  -0.3125,
                  -0.15625,
                  -2.8125
                ],
                "by_seed_pp": [
                  -0.1140873015873016,
                  -0.5009920634920635
                ],
                "fixed_trial_seed": 162,
                "harmed": 0,
                "left": "Quad",
                "lost_trial_seed": 179,
                "mean_pp": -0.30753968253968256,
                "person_seed_pp": [
                  [
                    -0.9375,
                    -2.8125
                  ],
                  [
                    1.7857142857142858,
                    -3.5714285714285716
                  ],
                  [
                    2.5,
                    1.875
                  ],
                  [
                    1.875,
                    -0.9375
                  ],
                  [
                    -1.25,
                    -0.9375
                  ],
                  [
                    -0.3125,
                    3.75
                  ],
                  [
                    -0.625,
                    0.0
                  ],
                  [
                    -0.625,
                    0.3125
                  ],
                  [
                    -3.4375,
                    -2.1875
                  ]
                ],
                "right": "Shift",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "Echo": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.09375,
                      1.7857142857142858,
                      3.28125,
                      1.40625,
                      0.46875,
                      1.40625,
                      0.15625,
                      0.3125,
                      4.375
                    ],
                    "by_seed_pp": [
                      1.865079365079365,
                      0.8234126984126984
                    ],
                    "fixed_trial_seed": 228,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 152,
                    "mean_pp": 1.3442460317460316,
                    "person_seed_pp": [
                      [
                        1.25,
                        -3.4375
                      ],
                      [
                        1.7857142857142858,
                        1.7857142857142858
                      ],
                      [
                        4.6875,
                        1.875
                      ],
                      [
                        1.25,
                        1.5625
                      ],
                      [
                        -0.3125,
                        1.25
                      ],
                      [
                        -0.3125,
                        3.125
                      ],
                      [
                        -0.3125,
                        0.625
                      ],
                      [
                        0.9375,
                        -0.3125
                      ],
                      [
                        7.8125,
                        0.9375
                      ]
                    ],
                    "right": "Echo",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.78125,
                      -2.6785714285714284,
                      -1.09375,
                      -0.9375,
                      -1.5625,
                      0.3125,
                      -0.46875,
                      -0.46875,
                      -7.1875
                    ],
                    "by_seed_pp": [
                      -1.9791666666666667,
                      -1.3244047619047619
                    ],
                    "fixed_trial_seed": 135,
                    "harmed": 1,
                    "left": "Echo",
                    "lost_trial_seed": 228,
                    "mean_pp": -1.6517857142857144,
                    "person_seed_pp": [
                      [
                        -2.1875,
                        0.625
                      ],
                      [
                        0.0,
                        -5.357142857142857
                      ],
                      [
                        -2.1875,
                        0.0
                      ],
                      [
                        0.625,
                        -2.5
                      ],
                      [
                        -0.9375,
                        -2.1875
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        -0.3125,
                        -0.625
                      ],
                      [
                        -1.5625,
                        0.625
                      ],
                      [
                        -11.25,
                        -3.125
                      ]
                    ],
                    "right": "Shift",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 1
                  }
                },
                "Seg": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.96875,
                      0.5357142857142857,
                      0.3125,
                      0.625,
                      -0.15625,
                      1.71875,
                      0.0,
                      -0.46875,
                      -1.25
                    ],
                    "by_seed_pp": [
                      -0.3621031746031746,
                      -0.004960317460317516
                    ],
                    "fixed_trial_seed": 143,
                    "harmed": 0,
                    "left": "Quad",
                    "lost_trial_seed": 154,
                    "mean_pp": -0.18353174603174605,
                    "person_seed_pp": [
                      [
                        -2.5,
                        -3.4375
                      ],
                      [
                        1.4285714285714286,
                        -0.35714285714285715
                      ],
                      [
                        0.9375,
                        -0.3125
                      ],
                      [
                        1.25,
                        0.0
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        0.9375,
                        2.5
                      ],
                      [
                        -1.5625,
                        1.5625
                      ],
                      [
                        -0.3125,
                        -0.625
                      ],
                      [
                        -2.8125,
                        0.3125
                      ]
                    ],
                    "right": "Seg",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.09375,
                      -1.4285714285714286,
                      1.875,
                      -0.15625,
                      -0.9375,
                      0.0,
                      -0.3125,
                      0.3125,
                      -1.5625
                    ],
                    "by_seed_pp": [
                      0.24801587301587308,
                      -0.49603174603174605
                    ],
                    "fixed_trial_seed": 177,
                    "harmed": 0,
                    "left": "Seg",
                    "lost_trial_seed": 183,
                    "mean_pp": -0.12400793650793651,
                    "person_seed_pp": [
                      [
                        1.5625,
                        0.625
                      ],
                      [
                        0.35714285714285715,
                        -3.2142857142857144
                      ],
                      [
                        1.5625,
                        2.1875
                      ],
                      [
                        0.625,
                        -0.9375
                      ],
                      [
                        -0.625,
                        -1.25
                      ],
                      [
                        -1.25,
                        1.25
                      ],
                      [
                        0.9375,
                        -1.5625
                      ],
                      [
                        -0.3125,
                        0.9375
                      ],
                      [
                        -0.625,
                        -2.5
                      ]
                    ],
                    "right": "Shift",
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
                  "Echo": {
                    "selected": {
                      "gradient_l2": 8.606297810872396,
                      "train_acc": 0.8333025192400192,
                      "train_loss": 1.9819420700823818,
                      "val_acc": 0.8052940115440115,
                      "val_ce_original": 0.5056795022553868
                    },
                    "selected_epoch_median": 59.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.664631507131787,
                        "train_acc": 0.7289538991101492,
                        "train_loss": 2.486903224388758,
                        "val_acc": 0.6177032227032228,
                        "val_ce_original": 0.6821659415960312
                      },
                      "11-20": {
                        "gradient_l2": 8.986370015144347,
                        "train_acc": 0.7937574404761905,
                        "train_loss": 2.1778293876294734,
                        "val_acc": 0.7427627465127465,
                        "val_ce_original": 0.5683323490122953
                      },
                      "21-30": {
                        "gradient_l2": 9.230420425203112,
                        "train_acc": 0.8105305284992785,
                        "train_loss": 2.0724531684539933,
                        "val_acc": 0.7558468614718614,
                        "val_ce_original": 0.527185135251946
                      },
                      "81-90": {
                        "gradient_l2": 8.354726852311028,
                        "train_acc": 0.8471203854016354,
                        "train_loss": 1.9137922755766799,
                        "val_acc": 0.7630236892736892,
                        "val_ce_original": 0.5168449355496301
                      },
                      "91-100": {
                        "gradient_l2": 7.675384134716459,
                        "train_acc": 0.8508058261183261,
                        "train_loss": 1.8928468015679607,
                        "val_acc": 0.7702167508417509,
                        "val_ce_original": 0.5167085032496188
                      }
                    }
                  },
                  "Quad": {
                    "selected": {
                      "gradient_l2": 9.188966221279568,
                      "train_acc": 0.8291486291486291,
                      "train_loss": 1.9954138899291007,
                      "val_acc": 0.8101851851851851,
                      "val_ce_original": 0.5138322305348184
                    },
                    "selected_epoch_median": 62.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.621493509080675,
                        "train_acc": 0.7251382124819625,
                        "train_loss": 2.4873508432617895,
                        "val_acc": 0.6168016474266473,
                        "val_ce_original": 0.6822924254669083
                      },
                      "11-20": {
                        "gradient_l2": 8.832886735598246,
                        "train_acc": 0.7921407527657528,
                        "train_loss": 2.176983531647258,
                        "val_acc": 0.7503367003367004,
                        "val_ce_original": 0.566802104976442
                      },
                      "21-30": {
                        "gradient_l2": 8.849438632859126,
                        "train_acc": 0.8076361081048581,
                        "train_loss": 2.07303969502449,
                        "val_acc": 0.7566768879268878,
                        "val_ce_original": 0.5241961498227384
                      },
                      "81-90": {
                        "gradient_l2": 7.9584203667110875,
                        "train_acc": 0.8422331950456949,
                        "train_loss": 1.9134190421965387,
                        "val_acc": 0.7632650913900914,
                        "val_ce_original": 0.5173060236705673
                      },
                      "91-100": {
                        "gradient_l2": 7.369946580462986,
                        "train_acc": 0.8457146614959115,
                        "train_loss": 1.8952077084558983,
                        "val_acc": 0.7664285714285713,
                        "val_ce_original": 0.5135306997431649
                      }
                    }
                  },
                  "Seg": {
                    "selected": {
                      "gradient_l2": 8.738274309370253,
                      "train_acc": 0.8219411375661376,
                      "train_loss": 2.003572463326984,
                      "val_acc": 0.8019209956709956,
                      "val_ce_original": 0.5065248525804944
                    },
                    "selected_epoch_median": 54.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.66360998948415,
                        "train_acc": 0.7248656204906205,
                        "train_loss": 2.4866345177977167,
                        "val_acc": 0.619672619047619,
                        "val_ce_original": 0.6819390532043246
                      },
                      "11-20": {
                        "gradient_l2": 8.891849409209359,
                        "train_acc": 0.7871000931938432,
                        "train_loss": 2.1831266682236286,
                        "val_acc": 0.7426313732563732,
                        "val_ce_original": 0.5695361907283466
                      },
                      "21-30": {
                        "gradient_l2": 8.841617525948417,
                        "train_acc": 0.8017549001924001,
                        "train_loss": 2.0896565681695938,
                        "val_acc": 0.7544763107263108,
                        "val_ce_original": 0.5287992289496792
                      },
                      "81-90": {
                        "gradient_l2": 7.798842834101783,
                        "train_acc": 0.8353911135161135,
                        "train_loss": 1.9473822001836918,
                        "val_acc": 0.761661556036556,
                        "val_ce_original": 0.5141496311459276
                      },
                      "91-100": {
                        "gradient_l2": 7.293436067634158,
                        "train_acc": 0.8384697420634921,
                        "train_loss": 1.9292711342264104,
                        "val_acc": 0.7657332251082251,
                        "val_ce_original": 0.5125191619826688
                      }
                    }
                  },
                  "Shift": {
                    "selected": {
                      "gradient_l2": 7.553513288497925,
                      "train_acc": 0.8307832792207792,
                      "train_loss": 1.9533788908410956,
                      "val_acc": 0.8061477873977875,
                      "val_ce_original": 0.5080847384201156
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.546455465422735,
                        "train_acc": 0.7253713474025973,
                        "train_loss": 2.487540454555441,
                        "val_acc": 0.6166116522366523,
                        "val_ce_original": 0.6825770099957785
                      },
                      "11-20": {
                        "gradient_l2": 8.96316292285919,
                        "train_acc": 0.789230248917749,
                        "train_loss": 2.178764367059425,
                        "val_acc": 0.7412593193843194,
                        "val_ce_original": 0.5704669173392984
                      },
                      "21-30": {
                        "gradient_l2": 9.167533614900377,
                        "train_acc": 0.80857450998076,
                        "train_loss": 2.074121046419497,
                        "val_acc": 0.7547661135161134,
                        "val_ce_original": 0.5288924708134598
                      },
                      "81-90": {
                        "gradient_l2": 8.375119066238403,
                        "train_acc": 0.846281265031265,
                        "train_loss": 1.9112697768100988,
                        "val_acc": 0.7660257335257337,
                        "val_ce_original": 0.5163462390502294
                      },
                      "91-100": {
                        "gradient_l2": 7.674488229221769,
                        "train_acc": 0.8496629990379989,
                        "train_loss": 1.891063223205231,
                        "val_acc": 0.7698596079846081,
                        "val_ce_original": 0.5133971501555707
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
                "Echo": {
                  "accuracy_pp": 79.83878968253968,
                  "kappa": 0.5967757936507936,
                  "macro_f1": 0.797443635992548,
                  "nll": 0.42391230930407464,
                  "parameters": 5506,
                  "recall": [
                    0.8117559523809523,
                    0.7850198412698413
                  ]
                },
                "Quad": {
                  "accuracy_pp": 81.18303571428572,
                  "kappa": 0.6236607142857143,
                  "macro_f1": 0.8106580999705956,
                  "nll": 0.43024627945283445,
                  "parameters": 5506,
                  "recall": [
                    0.819097222222222,
                    0.804563492063492
                  ]
                },
                "Seg": {
                  "accuracy_pp": 81.36656746031746,
                  "kappa": 0.6273313492063491,
                  "macro_f1": 0.8130066317050094,
                  "nll": 0.42218401518702864,
                  "parameters": 5506,
                  "recall": [
                    0.8314484126984126,
                    0.7958829365079366
                  ]
                },
                "Shift": {
                  "accuracy_pp": 81.49057539682539,
                  "kappa": 0.6298115079365079,
                  "macro_f1": 0.8141684228165093,
                  "nll": 0.4106255190144315,
                  "parameters": 5506,
                  "recall": [
                    0.8133432539682539,
                    0.8164682539682541
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "REVERSAL_KEEP_LOCAL_EVIDENCE",
          "equal_dataset_delta_pp": -0.16341490299823636,
          "fit_count": 144,
          "fit_seal_sha256": "10b45d8d6960f4950cdea61409c7e0aaa6d66b554ef3ec020dba673b7adaf7de",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "3e7452fa17170e781b5ec1242cb3b65323c5654c13eb173a39115e60e50094a9",
            "artifact_manifest_sha256": "c9a33442a45d362b2ed970e5dee4e370bb1929089b714c688b5f3319c6af907f",
            "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx",
            "transfer_bytes": 72725588,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coquad-v1",
          "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Echo",
              "outer": 0,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 32,
              "seed": 2,
              "source_only_shadow_epoch": 47,
              "task_id": "fit-Echo-BNCI2014004-seed2-outer0"
            },
            {
              "arm": "Seg",
              "outer": 1,
              "primary_acc_ties": 20,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 92,
              "seed": 2,
              "source_only_shadow_epoch": 77,
              "task_id": "fit-Seg-BNCI2014004-seed2-outer1"
            },
            {
              "arm": "Seg",
              "outer": 4,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 100,
              "seed": 2,
              "source_only_shadow_epoch": 94,
              "task_id": "fit-Seg-BNCI2014004-seed2-outer4"
            },
            {
              "arm": "Quad",
              "outer": 8,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 21,
              "seed": 2,
              "source_only_shadow_epoch": 20,
              "task_id": "fit-Quad-BNCI2014004-seed2-outer8"
            },
            {
              "arm": "Seg",
              "outer": 1,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 44,
              "seed": 3,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Seg-BNCI2014004-seed3-outer1"
            },
            {
              "arm": "Quad",
              "outer": 5,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 99,
              "seed": 3,
              "source_only_shadow_epoch": 78,
              "task_id": "fit-Quad-BNCI2014004-seed3-outer5"
            },
            {
              "arm": "Echo",
              "outer": 6,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 95,
              "seed": 3,
              "source_only_shadow_epoch": 75,
              "task_id": "fit-Echo-BNCI2014004-seed3-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "REVERSAL_KEEP_LOCAL_EVIDENCE",
        "round_id": "mvcnet-md5-coquad-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-coquad-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-coquad-v1",
      "round_id": "mvcnet-md5-coquad-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_coquad_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-29T23:32:26.970886+00:00",
        "round_id": "mvcnet-md5-coquad-v1",
        "run_prefix": "2026-12-30_mvcnet_coquad_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-29T23:35:38.393095+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-29T23:36:28.649220+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T23:37:37.974356+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
                "execution_seconds": 65.34089469909668,
                "queue_seconds": 2.005176305770874,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 67.34607100486755
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-29T23:54:42.710509+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
                "execution_seconds": 873.936196565628,
                "queue_seconds": 3.1095542907714844,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 877.0457508563995
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T00:04:23.678294+00:00",
            "result": {
              "analysis_receipt_sha256": "3e7452fa17170e781b5ec1242cb3b65323c5654c13eb173a39115e60e50094a9",
              "artifact_manifest_sha256": "c9a33442a45d362b2ed970e5dee4e370bb1929089b714c688b5f3319c6af907f",
              "contract_sha256": "1bc79283b63043bbd956871cd9b39b5aa99b94c9155987b3cbe1af7cdebfc956",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_coquad_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_coquad_lab10-tx",
              "transfer_bytes": 72725588,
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
          "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Direct": 75.25077160493828,
                    "DirectSR": 71.41203703703702,
                    "SimSR": 66.28086419753086,
                    "SimView": 64.0432098765432
                  },
                  "by_person_pp": {
                    "Direct": [
                      79.6875,
                      52.43055555555556,
                      93.22916666666667,
                      72.39583333333333,
                      69.44444444444444,
                      63.71527777777777,
                      80.55555555555556,
                      82.46527777777779,
                      83.33333333333333
                    ],
                    "DirectSR": [
                      78.47222222222221,
                      58.68055555555556,
                      86.11111111111111,
                      66.66666666666666,
                      74.65277777777777,
                      59.375,
                      68.75,
                      73.78472222222221,
                      76.21527777777777
                    ],
                    "SimSR": [
                      71.70138888888889,
                      53.81944444444444,
                      82.11805555555556,
                      62.5,
                      73.95833333333333,
                      51.5625,
                      65.625,
                      68.92361111111111,
                      66.31944444444444
                    ],
                    "SimView": [
                      70.13888888888889,
                      42.708333333333336,
                      80.03472222222221,
                      57.11805555555556,
                      65.10416666666667,
                      44.09722222222222,
                      70.13888888888889,
                      74.82638888888889,
                      72.22222222222221
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  9.54861111111111,
                  9.722222222222221,
                  13.194444444444445,
                  15.277777777777779,
                  4.340277777777778,
                  19.618055555555557,
                  10.416666666666668,
                  7.638888888888889,
                  11.11111111111111
                ],
                "by_seed_pp": [
                  9.799382716049383,
                  12.61574074074074
                ],
                "fixed_trial_seed": 931,
                "harmed": 0,
                "left": "Direct",
                "lost_trial_seed": 350,
                "mean_pp": 11.207561728395063,
                "person_seed_pp": [
                  [
                    6.597222222222222,
                    12.5
                  ],
                  [
                    6.597222222222222,
                    12.847222222222221
                  ],
                  [
                    11.805555555555555,
                    14.583333333333334
                  ],
                  [
                    15.625,
                    14.930555555555555
                  ],
                  [
                    0.3472222222222222,
                    8.333333333333334
                  ],
                  [
                    22.22222222222222,
                    17.01388888888889
                  ],
                  [
                    5.555555555555555,
                    15.277777777777779
                  ],
                  [
                    9.027777777777779,
                    6.25
                  ],
                  [
                    10.416666666666666,
                    11.805555555555555
                  ]
                ],
                "right": "SimView",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "DirectSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.2152777777777777,
                      -6.25,
                      7.118055555555555,
                      5.729166666666666,
                      -5.208333333333334,
                      4.340277777777778,
                      11.805555555555555,
                      8.680555555555557,
                      7.118055555555555
                    ],
                    "by_seed_pp": [
                      3.8194444444444446,
                      3.8580246913580254
                    ],
                    "fixed_trial_seed": 682,
                    "harmed": 2,
                    "left": "Direct",
                    "lost_trial_seed": 483,
                    "mean_pp": 3.838734567901235,
                    "person_seed_pp": [
                      [
                        -1.0416666666666667,
                        3.4722222222222223
                      ],
                      [
                        -4.861111111111111,
                        -7.638888888888889
                      ],
                      [
                        6.25,
                        7.986111111111111
                      ],
                      [
                        5.208333333333333,
                        6.25
                      ],
                      [
                        -7.638888888888889,
                        -2.7777777777777777
                      ],
                      [
                        5.208333333333333,
                        3.4722222222222223
                      ],
                      [
                        15.972222222222221,
                        7.638888888888889
                      ],
                      [
                        9.027777777777779,
                        8.333333333333334
                      ],
                      [
                        6.25,
                        7.986111111111111
                      ]
                    ],
                    "right": "DirectSR",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      8.333333333333334,
                      15.972222222222221,
                      6.076388888888889,
                      9.54861111111111,
                      9.54861111111111,
                      15.277777777777779,
                      -1.3888888888888884,
                      -1.0416666666666667,
                      3.993055555555556
                    ],
                    "by_seed_pp": [
                      5.979938271604938,
                      8.757716049382717
                    ],
                    "fixed_trial_seed": 1003,
                    "harmed": 0,
                    "left": "DirectSR",
                    "lost_trial_seed": 621,
                    "mean_pp": 7.368827160493827,
                    "person_seed_pp": [
                      [
                        7.638888888888889,
                        9.027777777777779
                      ],
                      [
                        11.458333333333334,
                        20.48611111111111
                      ],
                      [
                        5.555555555555555,
                        6.597222222222222
                      ],
                      [
                        10.416666666666666,
                        8.680555555555555
                      ],
                      [
                        7.986111111111111,
                        11.11111111111111
                      ],
                      [
                        17.01388888888889,
                        13.541666666666666
                      ],
                      [
                        -10.416666666666666,
                        7.638888888888889
                      ],
                      [
                        0.0,
                        -2.0833333333333335
                      ],
                      [
                        4.166666666666667,
                        3.8194444444444446
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                },
                "SimSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      7.986111111111112,
                      -1.3888888888888888,
                      11.11111111111111,
                      9.895833333333332,
                      -4.513888888888889,
                      12.152777777777779,
                      14.930555555555555,
                      13.541666666666666,
                      17.01388888888889
                    ],
                    "by_seed_pp": [
                      8.719135802469136,
                      9.220679012345679
                    ],
                    "fixed_trial_seed": 949,
                    "harmed": 0,
                    "left": "Direct",
                    "lost_trial_seed": 484,
                    "mean_pp": 8.969907407407408,
                    "person_seed_pp": [
                      [
                        4.513888888888889,
                        11.458333333333334
                      ],
                      [
                        -0.3472222222222222,
                        -2.4305555555555554
                      ],
                      [
                        13.88888888888889,
                        8.333333333333334
                      ],
                      [
                        7.986111111111111,
                        11.805555555555555
                      ],
                      [
                        -6.597222222222222,
                        -2.4305555555555554
                      ],
                      [
                        13.541666666666666,
                        10.76388888888889
                      ],
                      [
                        22.22222222222222,
                        7.638888888888889
                      ],
                      [
                        6.597222222222222,
                        20.48611111111111
                      ],
                      [
                        16.666666666666668,
                        17.36111111111111
                      ]
                    ],
                    "right": "SimSR",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.5625,
                      11.11111111111111,
                      2.083333333333333,
                      5.381944444444445,
                      8.854166666666668,
                      7.465277777777778,
                      -4.513888888888889,
                      -5.902777777777778,
                      -5.902777777777778
                    ],
                    "by_seed_pp": [
                      1.080246913580247,
                      3.3950617283950617
                    ],
                    "fixed_trial_seed": 845,
                    "harmed": 2,
                    "left": "SimSR",
                    "lost_trial_seed": 729,
                    "mean_pp": 2.2376543209876543,
                    "person_seed_pp": [
                      [
                        2.0833333333333335,
                        1.0416666666666667
                      ],
                      [
                        6.944444444444445,
                        15.277777777777779
                      ],
                      [
                        -2.0833333333333335,
                        6.25
                      ],
                      [
                        7.638888888888889,
                        3.125
                      ],
                      [
                        6.944444444444445,
                        10.76388888888889
                      ],
                      [
                        8.680555555555555,
                        6.25
                      ],
                      [
                        -16.666666666666668,
                        7.638888888888889
                      ],
                      [
                        2.4305555555555554,
                        -14.23611111111111
                      ],
                      [
                        -6.25,
                        -5.555555555555555
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 6
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Direct": {
                    "selected": {
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
                      "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "DirectSR": {
                    "selected": {
                      "gradient_l2": 39.70701493157281,
                      "train_acc": 0.9355072463768115,
                      "train_loss": 0.952092035777039,
                      "val_acc": 0.8467432950191571,
                      "val_ce_original": 0.5384548943903711
                    },
                    "selected_epoch_median": 88.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.98422893418206,
                        "train_acc": 0.5753623188405798,
                        "train_loss": 4.364295066727532,
                        "val_acc": 0.40699233716475086,
                        "val_ce_original": 1.3418261051177978
                      },
                      "11-20": {
                        "gradient_l2": 32.54886015786065,
                        "train_acc": 0.7708212560386474,
                        "train_loss": 2.914666179319223,
                        "val_acc": 0.6479885057471264,
                        "val_ce_original": 1.0147621320353617
                      },
                      "21-30": {
                        "gradient_l2": 36.08671453264025,
                        "train_acc": 0.8389371980676328,
                        "train_loss": 2.145449440346823,
                        "val_acc": 0.7263409961685824,
                        "val_ce_original": 0.761252966688739
                      },
                      "81-90": {
                        "gradient_l2": 36.70408079889086,
                        "train_acc": 0.9460144927536233,
                        "train_loss": 0.8901933726751141,
                        "val_acc": 0.7943486590038314,
                        "val_ce_original": 0.5762721324960391
                      },
                      "91-100": {
                        "gradient_l2": 34.19355833265516,
                        "train_acc": 0.9540096618357486,
                        "train_loss": 0.7939652107656001,
                        "val_acc": 0.8005747126436781,
                        "val_ce_original": 0.5631060841182868
                      }
                    }
                  },
                  "SimSR": {
                    "selected": {
                      "gradient_l2": 13.514493279986912,
                      "train_acc": 0.8055555555555556,
                      "train_loss": 2.0760189592838287,
                      "val_acc": 0.7701149425287357,
                      "val_ce_original": 0.701584569282002
                    },
                    "selected_epoch_median": 95.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 4.887498093975916,
                        "train_acc": 0.351256038647343,
                        "train_loss": 5.344305674235026,
                        "val_acc": 0.3587164750957854,
                        "val_ce_original": 1.3326798193984564
                      },
                      "11-20": {
                        "gradient_l2": 7.711292841699388,
                        "train_acc": 0.5045169082125603,
                        "train_loss": 4.547434300846524,
                        "val_acc": 0.5093869731800766,
                        "val_ce_original": 1.1621296243535146
                      },
                      "21-30": {
                        "gradient_l2": 10.007594815889995,
                        "train_acc": 0.6089130434782609,
                        "train_loss": 3.76030714114507,
                        "val_acc": 0.5918582375478926,
                        "val_ce_original": 1.0035762372944093
                      },
                      "81-90": {
                        "gradient_l2": 15.95713098049164,
                        "train_acc": 0.8029227053140097,
                        "train_loss": 2.0728991613619856,
                        "val_acc": 0.7287356321839079,
                        "val_ce_original": 0.7379283785820008
                      },
                      "91-100": {
                        "gradient_l2": 15.574915946854487,
                        "train_acc": 0.814975845410628,
                        "train_loss": 1.9696362228029305,
                        "val_acc": 0.7399425287356322,
                        "val_ce_original": 0.7280551080902418
                      }
                    }
                  },
                  "SimView": {
                    "selected": {
                      "gradient_l2": 6.5437684588962135,
                      "train_acc": 0.6956521739130435,
                      "train_loss": 3.530476142962774,
                      "val_acc": 0.7480842911877396,
                      "val_ce_original": 0.7492427660359277
                    },
                    "selected_epoch_median": 89.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 3.453001570701599,
                        "train_acc": 0.31268115942028984,
                        "train_loss": 5.555253714323044,
                        "val_acc": 0.33065134099616855,
                        "val_ce_original": 1.3582073741488987
                      },
                      "11-20": {
                        "gradient_l2": 3.548662735356225,
                        "train_acc": 0.41584541062801933,
                        "train_loss": 5.185202590624492,
                        "val_acc": 0.4568965517241378,
                        "val_ce_original": 1.2499144719706643
                      },
                      "21-30": {
                        "gradient_l2": 4.073304614755842,
                        "train_acc": 0.49954106280193245,
                        "train_loss": 4.756825475229157,
                        "val_acc": 0.5432950191570882,
                        "val_ce_original": 1.1166533718506493
                      },
                      "81-90": {
                        "gradient_l2": 7.365974463356865,
                        "train_acc": 0.7104589371980676,
                        "train_loss": 3.4838320500320865,
                        "val_acc": 0.6995210727969349,
                        "val_ce_original": 0.7539311018255022
                      },
                      "91-100": {
                        "gradient_l2": 7.48158976369434,
                        "train_acc": 0.7214251207729468,
                        "train_loss": 3.3739165854122906,
                        "val_acc": 0.7045977011494253,
                        "val_ce_original": 0.7324370738532808
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -320.17353579175705,
              "reversal": false,
              "risk_pass": false,
              "summary": {
                "Direct": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "DirectSR": {
                  "accuracy_pp": 71.41203703703704,
                  "kappa": 0.6188271604938271,
                  "macro_f1": 0.714041046596731,
                  "nll": 0.7848759792736215,
                  "parameters": 7748,
                  "recall": [
                    0.7168209876543209,
                    0.7415123456790123,
                    0.6921296296296295,
                    0.7060185185185186
                  ]
                },
                "SimSR": {
                  "accuracy_pp": 66.28086419753086,
                  "kappa": 0.5504115226337448,
                  "macro_f1": 0.6600783288079204,
                  "nll": 0.8849725298943286,
                  "parameters": 1844,
                  "recall": [
                    0.6689814814814814,
                    0.6419753086419753,
                    0.6628086419753086,
                    0.6774691358024691
                  ]
                },
                "SimView": {
                  "accuracy_pp": 64.0432098765432,
                  "kappa": 0.5205761316872428,
                  "macro_f1": 0.6322714681109649,
                  "nll": 0.8930304022260205,
                  "parameters": 1844,
                  "recall": [
                    0.6820987654320987,
                    0.6682098765432098,
                    0.5516975308641975,
                    0.6597222222222221
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Direct": 80.76388888888889,
                    "DirectSR": 82.24537037037038,
                    "SimSR": 81.94444444444444,
                    "SimView": 81.29629629629629
                  },
                  "by_person_pp": {
                    "Direct": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "DirectSR": [
                      77.18750000000001,
                      73.33333333333334,
                      79.0625,
                      87.8125,
                      96.25,
                      81.87500000000001,
                      90.625,
                      87.8125,
                      66.25
                    ],
                    "SimSR": [
                      67.5,
                      76.25,
                      80.0,
                      91.25,
                      96.875,
                      77.8125,
                      93.4375,
                      86.5625,
                      67.81250000000001
                    ],
                    "SimView": [
                      70.3125,
                      70.41666666666666,
                      80.9375,
                      90.0,
                      95.625,
                      74.6875,
                      91.25,
                      86.87499999999999,
                      71.5625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Direct": 79.82638888888889,
                    "DirectSR": 77.88194444444444,
                    "SimSR": 77.95138888888889,
                    "SimView": 80.625
                  },
                  "by_person_pp": {
                    "Direct": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "DirectSR": [
                      63.4375,
                      65.625,
                      86.25,
                      78.4375,
                      90.3125,
                      78.4375,
                      87.1875,
                      89.375,
                      61.87499999999999
                    ],
                    "SimSR": [
                      69.0625,
                      63.125,
                      86.875,
                      78.4375,
                      90.3125,
                      80.31250000000001,
                      86.5625,
                      89.68750000000001,
                      57.18749999999999
                    ],
                    "SimView": [
                      70.9375,
                      66.5625,
                      84.375,
                      83.125,
                      96.875,
                      77.1875,
                      87.8125,
                      93.75,
                      64.99999999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  3.59375,
                  -0.7142857142857143,
                  -4.375,
                  -1.875,
                  -0.78125,
                  1.71875,
                  -2.65625,
                  0.9375,
                  -1.71875
                ],
                "by_seed_pp": [
                  -0.8432539682539683,
                  -0.46130952380952395
                ],
                "fixed_trial_seed": 318,
                "harmed": 0,
                "left": "Direct",
                "lost_trial_seed": 355,
                "mean_pp": -0.652281746031746,
                "person_seed_pp": [
                  [
                    5.3125,
                    1.875
                  ],
                  [
                    -0.7142857142857143,
                    -0.7142857142857143
                  ],
                  [
                    -4.375,
                    -4.375
                  ],
                  [
                    -1.5625,
                    -2.1875
                  ],
                  [
                    -0.625,
                    -0.9375
                  ],
                  [
                    4.375,
                    -0.9375
                  ],
                  [
                    -2.8125,
                    -2.5
                  ],
                  [
                    0.0,
                    1.875
                  ],
                  [
                    -7.1875,
                    3.75
                  ]
                ],
                "right": "SimView",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "DirectSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      3.90625,
                      -1.4285714285714286,
                      -4.375,
                      1.5625,
                      2.1875,
                      -2.5,
                      -2.03125,
                      2.65625,
                      2.5
                    ],
                    "by_seed_pp": [
                      0.8333333333333334,
                      -0.2827380952380953
                    ],
                    "fixed_trial_seed": 438,
                    "harmed": 0,
                    "left": "Direct",
                    "lost_trial_seed": 421,
                    "mean_pp": 0.275297619047619,
                    "person_seed_pp": [
                      [
                        5.9375,
                        1.875
                      ],
                      [
                        -2.5,
                        -0.35714285714285715
                      ],
                      [
                        -4.375,
                        -4.375
                      ],
                      [
                        2.1875,
                        0.9375
                      ],
                      [
                        1.5625,
                        2.8125
                      ],
                      [
                        -0.9375,
                        -4.0625
                      ],
                      [
                        -1.25,
                        -2.8125
                      ],
                      [
                        1.875,
                        3.4375
                      ],
                      [
                        5.0,
                        0.0
                      ]
                    ],
                    "right": "DirectSR",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.3125,
                      0.7142857142857143,
                      0.0,
                      -3.4375,
                      -2.96875,
                      4.21875,
                      -0.625,
                      -1.71875,
                      -4.21875
                    ],
                    "by_seed_pp": [
                      -1.6765873015873016,
                      -0.17857142857142863
                    ],
                    "fixed_trial_seed": 418,
                    "harmed": 0,
                    "left": "DirectSR",
                    "lost_trial_seed": 472,
                    "mean_pp": -0.927579365079365,
                    "person_seed_pp": [
                      [
                        -0.625,
                        0.0
                      ],
                      [
                        1.7857142857142858,
                        -0.35714285714285715
                      ],
                      [
                        0.0,
                        0.0
                      ],
                      [
                        -3.75,
                        -3.125
                      ],
                      [
                        -2.1875,
                        -3.75
                      ],
                      [
                        5.3125,
                        3.125
                      ],
                      [
                        -1.5625,
                        0.3125
                      ],
                      [
                        -1.875,
                        -1.5625
                      ],
                      [
                        -12.1875,
                        3.75
                      ]
                    ],
                    "right": "SimView",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  }
                },
                "SimSR": {
                  "candidate_control": {
                    "by_person_pp": [
                      5.9375,
                      -1.25,
                      -5.15625,
                      -0.15625,
                      1.875,
                      -1.40625,
                      -3.125,
                      3.125,
                      4.0625
                    ],
                    "by_seed_pp": [
                      0.6001984126984127,
                      0.26785714285714285
                    ],
                    "fixed_trial_seed": 504,
                    "harmed": 1,
                    "left": "Direct",
                    "lost_trial_seed": 478,
                    "mean_pp": 0.4340277777777778,
                    "person_seed_pp": [
                      [
                        7.1875,
                        4.6875
                      ],
                      [
                        -1.7857142857142858,
                        -0.7142857142857143
                      ],
                      [
                        -5.625,
                        -4.6875
                      ],
                      [
                        -0.3125,
                        0.0
                      ],
                      [
                        1.5625,
                        2.1875
                      ],
                      [
                        -0.3125,
                        -2.5
                      ],
                      [
                        -2.1875,
                        -4.0625
                      ],
                      [
                        2.5,
                        3.75
                      ],
                      [
                        4.375,
                        3.75
                      ]
                    ],
                    "right": "SimSR",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.34375,
                      0.5357142857142857,
                      0.78125,
                      -1.71875,
                      -2.65625,
                      3.125,
                      0.46875,
                      -2.1875,
                      -5.78125
                    ],
                    "by_seed_pp": [
                      -1.443452380952381,
                      -0.7291666666666666
                    ],
                    "fixed_trial_seed": 395,
                    "harmed": 1,
                    "left": "SimSR",
                    "lost_trial_seed": 458,
                    "mean_pp": -1.086309523809524,
                    "person_seed_pp": [
                      [
                        -1.875,
                        -2.8125
                      ],
                      [
                        1.0714285714285714,
                        0.0
                      ],
                      [
                        1.25,
                        0.3125
                      ],
                      [
                        -1.25,
                        -2.1875
                      ],
                      [
                        -2.1875,
                        -3.125
                      ],
                      [
                        4.6875,
                        1.5625
                      ],
                      [
                        -0.625,
                        1.5625
                      ],
                      [
                        -2.5,
                        -1.875
                      ],
                      [
                        -11.5625,
                        0.0
                      ]
                    ],
                    "right": "SimView",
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
                  "Direct": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "DirectSR": {
                    "selected": {
                      "gradient_l2": 13.04634870423211,
                      "train_acc": 0.8681179353054352,
                      "train_loss": 1.3194884889655643,
                      "val_acc": 0.7779791967291967,
                      "val_ce_original": 0.5512704129020373
                    },
                    "selected_epoch_median": 56.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.010473828845555,
                        "train_acc": 0.7401695526695528,
                        "train_loss": 2.0672079130234544,
                        "val_acc": 0.6191708754208753,
                        "val_ce_original": 0.6739531548486816
                      },
                      "11-20": {
                        "gradient_l2": 16.557098621792264,
                        "train_acc": 0.8137457912457912,
                        "train_loss": 1.6465764167352959,
                        "val_acc": 0.7228709716209716,
                        "val_ce_original": 0.5710940422283279
                      },
                      "21-30": {
                        "gradient_l2": 16.20033744441138,
                        "train_acc": 0.838332205988456,
                        "train_loss": 1.4982727693186866,
                        "val_acc": 0.7342977392977392,
                        "val_ce_original": 0.5599240409831207
                      },
                      "81-90": {
                        "gradient_l2": 13.237153177791171,
                        "train_acc": 0.8881108706108706,
                        "train_loss": 1.1521907242028804,
                        "val_acc": 0.7364634439634439,
                        "val_ce_original": 0.5964279995610317
                      },
                      "91-100": {
                        "gradient_l2": 12.93689158492618,
                        "train_acc": 0.8912663840788841,
                        "train_loss": 1.1226147516623692,
                        "val_acc": 0.7363576238576238,
                        "val_ce_original": 0.6052286318606801
                      }
                    }
                  },
                  "SimSR": {
                    "selected": {
                      "gradient_l2": 4.818121512730916,
                      "train_acc": 0.784589947089947,
                      "train_loss": 1.8427999770199814,
                      "val_acc": 0.766432178932179,
                      "val_ce_original": 0.5353380996319983
                    },
                    "selected_epoch_median": 65.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 4.286467797226376,
                        "train_acc": 0.5973943302068302,
                        "train_loss": 2.6586425658067068,
                        "val_acc": 0.6063191438191438,
                        "val_ce_original": 0.6514777257210678
                      },
                      "11-20": {
                        "gradient_l2": 4.143717355198331,
                        "train_acc": 0.6977941618566619,
                        "train_loss": 2.2697301513618893,
                        "val_acc": 0.6863128306878308,
                        "val_ce_original": 0.5975112109548515
                      },
                      "21-30": {
                        "gradient_l2": 4.5458233621385356,
                        "train_acc": 0.7360663930976431,
                        "train_loss": 2.0842180592483945,
                        "val_acc": 0.7095842352092352,
                        "val_ce_original": 0.5693595288528337
                      },
                      "81-90": {
                        "gradient_l2": 4.52587051457829,
                        "train_acc": 0.7942945075757576,
                        "train_loss": 1.7672114457355608,
                        "val_acc": 0.7364348845598846,
                        "val_ce_original": 0.5450450785044167
                      },
                      "91-100": {
                        "gradient_l2": 4.287960855828391,
                        "train_acc": 0.7990389760702261,
                        "train_loss": 1.739369457860788,
                        "val_acc": 0.7347129028379028,
                        "val_ce_original": 0.5480622373521329
                      }
                    }
                  },
                  "SimView": {
                    "selected": {
                      "gradient_l2": 3.6959276464250355,
                      "train_acc": 0.7484592953342954,
                      "train_loss": 2.2512783059367427,
                      "val_acc": 0.7701599326599328,
                      "val_ce_original": 0.541218216634459
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 2.687751941548454,
                        "train_acc": 0.5608856421356422,
                        "train_loss": 2.827089185626418,
                        "val_acc": 0.580349025974026,
                        "val_ce_original": 0.6691812843084335
                      },
                      "11-20": {
                        "gradient_l2": 2.39955521358384,
                        "train_acc": 0.6487008477633477,
                        "train_loss": 2.6269300526601302,
                        "val_acc": 0.6621025733525734,
                        "val_ce_original": 0.6221196258233653
                      },
                      "21-30": {
                        "gradient_l2": 2.6303127388159435,
                        "train_acc": 0.6930235389610391,
                        "train_loss": 2.50279041380794,
                        "val_acc": 0.6896320346320346,
                        "val_ce_original": 0.5887125555839804
                      },
                      "81-90": {
                        "gradient_l2": 3.353389896286858,
                        "train_acc": 0.7614433772246273,
                        "train_loss": 2.1955722442600463,
                        "val_acc": 0.7342727873977875,
                        "val_ce_original": 0.5421785390625397
                      },
                      "91-100": {
                        "gradient_l2": 3.4365913457340667,
                        "train_acc": 0.7671333874458875,
                        "train_loss": 2.16619755361919,
                        "val_acc": 0.7386171236171236,
                        "val_ce_original": 0.5388968578229348
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -319.0258751902588,
              "reversal": true,
              "risk_pass": true,
              "summary": {
                "Direct": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "DirectSR": {
                  "accuracy_pp": 80.00248015873017,
                  "kappa": 0.6000496031746031,
                  "macro_f1": 0.7988447153693631,
                  "nll": 0.4308912549806284,
                  "parameters": 5506,
                  "recall": [
                    0.7876488095238096,
                    0.8124007936507938
                  ]
                },
                "SimSR": {
                  "accuracy_pp": 79.84375,
                  "kappa": 0.5968749999999999,
                  "macro_f1": 0.7968932812488482,
                  "nll": 0.4242812673382491,
                  "parameters": 1314,
                  "recall": [
                    0.8012400793650793,
                    0.7956349206349206
                  ]
                },
                "SimView": {
                  "accuracy_pp": 80.93005952380953,
                  "kappa": 0.6186011904761906,
                  "macro_f1": 0.8077931809799073,
                  "nll": 0.4287162741474186,
                  "parameters": 1314,
                  "recall": [
                    0.8204861111111112,
                    0.7981150793650794
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": 5.277639991181658,
          "fit_count": 144,
          "fit_seal_sha256": "9b3ebc06b60382e46f04e30a6591de2e5649f7431daed047f30a454b084faec9",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "97e18c69182ee594c3347f0ba6f7093cd52fc7d52e0f35245458f0aedd73f9cf",
            "artifact_manifest_sha256": "95615029cb0819004dc9b6c01ac63e158f11141e113991655f4fe22d45dd8770",
            "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx",
            "transfer_bytes": 78695674,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-cocompare-v1",
          "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Direct",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Direct-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "DirectSR",
              "outer": 0,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 12,
              "primary_epoch": 79,
              "seed": 0,
              "source_only_shadow_epoch": 62,
              "task_id": "fit-DirectSR-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "SimSR",
              "outer": 2,
              "primary_acc_ties": 29,
              "primary_ce_tiebreaks": 12,
              "primary_epoch": 98,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-SimSR-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "SimSR",
              "outer": 4,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 84,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-SimSR-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "SimSR",
              "outer": 6,
              "primary_acc_ties": 14,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 18,
              "seed": 0,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-SimSR-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "DirectSR",
              "outer": 6,
              "primary_acc_ties": 26,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 91,
              "task_id": "fit-DirectSR-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "SimView",
              "outer": 8,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 89,
              "task_id": "fit-SimView-BNCI2014004-seed0-outer8"
            },
            {
              "arm": "SimSR",
              "outer": 0,
              "primary_acc_ties": 47,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 58,
              "seed": 1,
              "source_only_shadow_epoch": 91,
              "task_id": "fit-SimSR-BNCI2014004-seed1-outer0"
            },
            {
              "arm": "SimSR",
              "outer": 3,
              "primary_acc_ties": 9,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 95,
              "task_id": "fit-SimSR-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Direct",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Direct-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "SimView",
              "outer": 5,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 79,
              "seed": 1,
              "source_only_shadow_epoch": 100,
              "task_id": "fit-SimView-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "DirectSR",
              "outer": 5,
              "primary_acc_ties": 23,
              "primary_ce_tiebreaks": 13,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 85,
              "task_id": "fit-DirectSR-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "Direct",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Direct-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-cocompare-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cocompare-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cocompare-v1",
      "round_id": "mvcnet-md5-cocompare-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cocompare_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-30T00:51:06.960425+00:00",
        "round_id": "mvcnet-md5-cocompare-v1",
        "run_prefix": "2026-12-30_mvcnet_cocompare_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T00:54:20.516818+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T00:55:14.467743+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T00:56:14.257807+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
                "execution_seconds": 55.708762884140015,
                "queue_seconds": 1.9759788513183594,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 57.684741735458374
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T01:16:14.290564+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
                "execution_seconds": 1010.2911036014557,
                "queue_seconds": 3.0006234645843506,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1013.29172706604
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T01:27:35.108727+00:00",
            "result": {
              "analysis_receipt_sha256": "97e18c69182ee594c3347f0ba6f7093cd52fc7d52e0f35245458f0aedd73f9cf",
              "artifact_manifest_sha256": "95615029cb0819004dc9b6c01ac63e158f11141e113991655f4fe22d45dd8770",
              "contract_sha256": "b8ce5a8a10b7f019921d1182912e4dd7e84c7dcdff593610bccd63c67c020408",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cocompare_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cocompare_lab10-tx",
              "transfer_bytes": 78695674,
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
          "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Copy": 73.93904320987653,
                    "Even": 74.26697530864197,
                    "Flip": 75.25077160493828,
                    "PairCE": 75.81018518518519
                  },
                  "by_person_pp": {
                    "Copy": [
                      81.07638888888889,
                      57.29166666666667,
                      91.31944444444444,
                      70.48611111111111,
                      75.34722222222221,
                      62.326388888888886,
                      74.30555555555556,
                      75.86805555555556,
                      77.43055555555556
                    ],
                    "Even": [
                      81.25,
                      58.68055555555556,
                      92.01388888888889,
                      68.92361111111111,
                      72.39583333333333,
                      66.14583333333334,
                      69.96527777777779,
                      78.81944444444444,
                      80.20833333333333
                    ],
                    "Flip": [
                      79.6875,
                      52.43055555555556,
                      93.22916666666667,
                      72.39583333333333,
                      69.44444444444444,
                      63.71527777777777,
                      80.55555555555556,
                      82.46527777777779,
                      83.33333333333333
                    ],
                    "PairCE": [
                      80.38194444444444,
                      57.638888888888886,
                      92.88194444444444,
                      71.18055555555556,
                      71.00694444444444,
                      69.44444444444444,
                      75.69444444444444,
                      81.25,
                      82.8125
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  1.5625,
                  6.25,
                  -1.2152777777777777,
                  -3.4722222222222223,
                  2.9513888888888893,
                  2.430555555555556,
                  -10.590277777777779,
                  -3.645833333333333,
                  -3.125
                ],
                "by_seed_pp": [
                  -0.7330246913580247,
                  -1.2345679012345678
                ],
                "fixed_trial_seed": 370,
                "harmed": 1,
                "left": "Even",
                "lost_trial_seed": 421,
                "mean_pp": -0.9837962962962963,
                "person_seed_pp": [
                  [
                    1.7361111111111112,
                    1.3888888888888888
                  ],
                  [
                    6.944444444444445,
                    5.555555555555555
                  ],
                  [
                    -2.4305555555555554,
                    0.0
                  ],
                  [
                    -0.6944444444444444,
                    -6.25
                  ],
                  [
                    4.166666666666667,
                    1.7361111111111112
                  ],
                  [
                    3.8194444444444446,
                    1.0416666666666667
                  ],
                  [
                    -15.625,
                    -5.555555555555555
                  ],
                  [
                    -4.861111111111111,
                    -2.4305555555555554
                  ],
                  [
                    0.3472222222222222,
                    -6.597222222222222
                  ]
                ],
                "right": "Flip",
                "risk_pass": false,
                "severe": 1,
                "wins": 4
              },
              "controls": {
                "Copy": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.17361111111111116,
                      1.3888888888888888,
                      0.6944444444444444,
                      -1.5625,
                      -2.951388888888889,
                      3.819444444444444,
                      -4.340277777777778,
                      2.951388888888889,
                      2.777777777777778
                    ],
                    "by_seed_pp": [
                      0.23148148148148145,
                      0.4243827160493828
                    ],
                    "fixed_trial_seed": 281,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 264,
                    "mean_pp": 0.32793209876543217,
                    "person_seed_pp": [
                      [
                        -0.6944444444444444,
                        1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        3.4722222222222223
                      ],
                      [
                        0.6944444444444444,
                        0.6944444444444444
                      ],
                      [
                        -0.3472222222222222,
                        -2.7777777777777777
                      ],
                      [
                        -3.4722222222222223,
                        -2.4305555555555554
                      ],
                      [
                        4.861111111111111,
                        2.7777777777777777
                      ],
                      [
                        -3.125,
                        -5.555555555555555
                      ],
                      [
                        0.3472222222222222,
                        5.555555555555555
                      ],
                      [
                        4.513888888888889,
                        1.0416666666666667
                      ]
                    ],
                    "right": "Copy",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.3888888888888888,
                      4.861111111111112,
                      -1.9097222222222223,
                      -1.9097222222222223,
                      5.902777777777779,
                      -1.3888888888888888,
                      -6.25,
                      -6.597222222222221,
                      -5.902777777777779
                    ],
                    "by_seed_pp": [
                      -0.9645061728395061,
                      -1.6589506172839505
                    ],
                    "fixed_trial_seed": 449,
                    "harmed": 3,
                    "left": "Copy",
                    "lost_trial_seed": 517,
                    "mean_pp": -1.3117283950617284,
                    "person_seed_pp": [
                      [
                        2.4305555555555554,
                        0.3472222222222222
                      ],
                      [
                        7.638888888888889,
                        2.0833333333333335
                      ],
                      [
                        -3.125,
                        -0.6944444444444444
                      ],
                      [
                        -0.3472222222222222,
                        -3.4722222222222223
                      ],
                      [
                        7.638888888888889,
                        4.166666666666667
                      ],
                      [
                        -1.0416666666666667,
                        -1.7361111111111112
                      ],
                      [
                        -12.5,
                        0.0
                      ],
                      [
                        -5.208333333333333,
                        -7.986111111111111
                      ],
                      [
                        -4.166666666666667,
                        -7.638888888888889
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 3
                  }
                },
                "PairCE": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.8680555555555556,
                      1.0416666666666665,
                      -0.8680555555555556,
                      -2.2569444444444446,
                      1.3888888888888888,
                      -3.2986111111111107,
                      -5.729166666666666,
                      -2.430555555555556,
                      -2.6041666666666665
                    ],
                    "by_seed_pp": [
                      -1.3503086419753088,
                      -1.7361111111111107
                    ],
                    "fixed_trial_seed": 197,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 277,
                    "mean_pp": -1.5432098765432096,
                    "person_seed_pp": [
                      [
                        0.0,
                        1.7361111111111112
                      ],
                      [
                        3.125,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -3.8194444444444446
                      ],
                      [
                        1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        -4.861111111111111,
                        -1.7361111111111112
                      ],
                      [
                        -6.25,
                        -5.208333333333333
                      ],
                      [
                        -4.513888888888889,
                        -0.3472222222222222
                      ],
                      [
                        0.0,
                        -5.208333333333333
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.6944444444444444,
                      5.208333333333334,
                      -0.3472222222222222,
                      -1.2152777777777777,
                      1.5625,
                      5.729166666666666,
                      -4.861111111111111,
                      -1.215277777777778,
                      -0.5208333333333333
                    ],
                    "by_seed_pp": [
                      0.6172839506172839,
                      0.5015432098765432
                    ],
                    "fixed_trial_seed": 314,
                    "harmed": 0,
                    "left": "PairCE",
                    "lost_trial_seed": 285,
                    "mean_pp": 0.5594135802469137,
                    "person_seed_pp": [
                      [
                        1.7361111111111112,
                        -0.3472222222222222
                      ],
                      [
                        3.8194444444444446,
                        6.597222222222222
                      ],
                      [
                        -1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        0.0,
                        -2.4305555555555554
                      ],
                      [
                        2.4305555555555554,
                        0.6944444444444444
                      ],
                      [
                        8.680555555555555,
                        2.7777777777777777
                      ],
                      [
                        -9.375,
                        -0.3472222222222222
                      ],
                      [
                        -0.3472222222222222,
                        -2.0833333333333335
                      ],
                      [
                        0.3472222222222222,
                        -1.3888888888888888
                      ]
                    ],
                    "right": "Flip",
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
                  "Copy": {
                    "selected": {
                      "gradient_l2": 36.9271633360121,
                      "train_acc": 0.9376811594202898,
                      "train_loss": 1.308030975361665,
                      "val_acc": 0.8639846743295019,
                      "val_ce_original": 0.4904353651735518
                    },
                    "selected_epoch_median": 89.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.368228080537584,
                        "train_acc": 0.5675603864734299,
                        "train_loss": 4.541727518704203,
                        "val_acc": 0.41886973180076637,
                        "val_ce_original": 1.3434407472610472
                      },
                      "11-20": {
                        "gradient_l2": 28.54054724375407,
                        "train_acc": 0.7684541062801933,
                        "train_loss": 3.2672376486990187,
                        "val_acc": 0.6801724137931036,
                        "val_ce_original": 1.0052449017763139
                      },
                      "21-30": {
                        "gradient_l2": 32.64628370073107,
                        "train_acc": 0.8378019323671498,
                        "train_loss": 2.5609272579352056,
                        "val_acc": 0.7598659003831417,
                        "val_ce_original": 0.7275752963291275
                      },
                      "81-90": {
                        "gradient_l2": 37.585202545589866,
                        "train_acc": 0.9376570048309179,
                        "train_loss": 1.2747469277017647,
                        "val_acc": 0.821360153256705,
                        "val_ce_original": 0.531442802482181
                      },
                      "91-100": {
                        "gradient_l2": 35.33253898620606,
                        "train_acc": 0.9446376811594202,
                        "train_loss": 1.17613975678881,
                        "val_acc": 0.8296934865900383,
                        "val_ce_original": 0.5201088915682502
                      }
                    }
                  },
                  "Even": {
                    "selected": {
                      "gradient_l2": 31.329747517903645,
                      "train_acc": 0.9227053140096619,
                      "train_loss": 1.6024328503343794,
                      "val_acc": 0.8668582375478926,
                      "val_ce_original": 0.47783365845680237
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.09963183403015,
                        "train_acc": 0.5487439613526571,
                        "train_loss": 4.756181494394937,
                        "val_acc": 0.4138888888888889,
                        "val_ce_original": 1.34979031946924
                      },
                      "11-20": {
                        "gradient_l2": 22.50930118560791,
                        "train_acc": 0.7474637681159421,
                        "train_loss": 3.6513719932900535,
                        "val_acc": 0.6802681992337166,
                        "val_ce_original": 1.0298343926668165
                      },
                      "21-30": {
                        "gradient_l2": 26.14063146909078,
                        "train_acc": 0.8154347826086956,
                        "train_loss": 2.970789651075999,
                        "val_acc": 0.756992337164751,
                        "val_ce_original": 0.7393208063311046
                      },
                      "81-90": {
                        "gradient_l2": 33.218553596072724,
                        "train_acc": 0.9219082125603865,
                        "train_loss": 1.6181877923508485,
                        "val_acc": 0.8219348659003831,
                        "val_ce_original": 0.5052952581809627
                      },
                      "91-100": {
                        "gradient_l2": 31.01325712733799,
                        "train_acc": 0.9311111111111112,
                        "train_loss": 1.5000325964556802,
                        "val_acc": 0.8247126436781609,
                        "val_ce_original": 0.49359711627993325
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
                      "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 28.799808343251545,
                      "train_acc": 0.911111111111111,
                      "train_loss": 1.8100595581862662,
                      "val_acc": 0.8745210727969348,
                      "val_ce_original": 0.45952577806181377
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.703693050808377,
                        "train_acc": 0.5506280193236717,
                        "train_loss": 4.820969931615724,
                        "val_acc": 0.4102490421455938,
                        "val_ce_original": 1.3534169885847305
                      },
                      "11-20": {
                        "gradient_l2": 20.15998233689202,
                        "train_acc": 0.7511352657004831,
                        "train_loss": 3.804405289557245,
                        "val_acc": 0.6921455938697316,
                        "val_ce_original": 1.0485090729263091
                      },
                      "21-30": {
                        "gradient_l2": 23.58747945361667,
                        "train_acc": 0.8164734299516909,
                        "train_loss": 3.179394904441304,
                        "val_acc": 0.7729885057471264,
                        "val_ce_original": 0.7594601588116752
                      },
                      "81-90": {
                        "gradient_l2": 30.111927435133193,
                        "train_acc": 0.9152898550724637,
                        "train_loss": 1.8776680600312021,
                        "val_acc": 0.8338122605363983,
                        "val_ce_original": 0.49079518044988313
                      },
                      "91-100": {
                        "gradient_l2": 28.729450792736472,
                        "train_acc": 0.9257004830917874,
                        "train_loss": 1.7608014490041466,
                        "val_acc": 0.8386973180076629,
                        "val_ce_original": 0.47631433995233646
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Copy": {
                  "accuracy_pp": 73.93904320987653,
                  "kappa": 0.6525205761316872,
                  "macro_f1": 0.7394949193322067,
                  "nll": 0.687036951151184,
                  "parameters": 7748,
                  "recall": [
                    0.7484567901234568,
                    0.7445987654320987,
                    0.7299382716049383,
                    0.7345679012345677
                  ]
                },
                "Even": {
                  "accuracy_pp": 74.26697530864197,
                  "kappa": 0.6568930041152263,
                  "macro_f1": 0.7417625724210146,
                  "nll": 0.6724662401515968,
                  "parameters": 7748,
                  "recall": [
                    0.76929012345679,
                    0.7584876543209876,
                    0.7307098765432098,
                    0.7121913580246912
                  ]
                },
                "Flip": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 75.81018518518518,
                  "kappa": 0.6774691358024693,
                  "macro_f1": 0.7557598013656935,
                  "nll": 0.6348187408550622,
                  "parameters": 7748,
                  "recall": [
                    0.8070987654320989,
                    0.7739197530864198,
                    0.73070987654321,
                    0.7206790123456791
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Copy": 82.01388888888889,
                    "Even": 81.89814814814815,
                    "Flip": 80.76388888888889,
                    "PairCE": 81.94444444444444
                  },
                  "by_person_pp": {
                    "Copy": [
                      73.75,
                      72.50000000000001,
                      79.0625,
                      89.375,
                      97.1875,
                      80.9375,
                      90.625,
                      87.5,
                      67.1875
                    ],
                    "Even": [
                      70.93750000000001,
                      73.33333333333334,
                      77.8125,
                      89.0625,
                      97.81249999999999,
                      83.75,
                      91.5625,
                      87.8125,
                      64.99999999999999
                    ],
                    "Flip": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "PairCE": [
                      74.6875,
                      71.24999999999999,
                      79.0625,
                      89.68750000000001,
                      97.1875,
                      79.6875,
                      88.12500000000001,
                      88.125,
                      69.68749999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Copy": 78.64583333333333,
                    "Even": 80.17361111111111,
                    "Flip": 79.82638888888889,
                    "PairCE": 80.24305555555556
                  },
                  "by_person_pp": {
                    "Copy": [
                      66.5625,
                      68.4375,
                      85.3125,
                      81.5625,
                      93.4375,
                      79.375,
                      87.5,
                      87.5,
                      58.12500000000001
                    ],
                    "Even": [
                      68.125,
                      69.37500000000001,
                      85.9375,
                      82.18749999999999,
                      93.75,
                      81.875,
                      87.8125,
                      91.25,
                      61.25000000000001
                    ],
                    "Flip": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "PairCE": [
                      70.3125,
                      67.1875,
                      82.1875,
                      82.5,
                      94.6875,
                      79.06249999999999,
                      88.125,
                      92.5,
                      65.625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -4.6875,
                  3.5714285714285716,
                  3.59375,
                  0.9375,
                  0.3125,
                  5.15625,
                  2.8125,
                  -1.71875,
                  -3.4375
                ],
                "by_seed_pp": [
                  0.4513888888888889,
                  1.001984126984127
                ],
                "fixed_trial_seed": 298,
                "harmed": 0,
                "left": "Even",
                "lost_trial_seed": 259,
                "mean_pp": 0.7266865079365079,
                "person_seed_pp": [
                  [
                    -6.5625,
                    -2.8125
                  ],
                  [
                    2.5,
                    4.642857142857143
                  ],
                  [
                    3.125,
                    4.0625
                  ],
                  [
                    0.625,
                    1.25
                  ],
                  [
                    0.3125,
                    0.3125
                  ],
                  [
                    4.375,
                    5.9375
                  ],
                  [
                    3.125,
                    2.5
                  ],
                  [
                    -0.3125,
                    -3.125
                  ],
                  [
                    -3.125,
                    -3.75
                  ]
                ],
                "right": "Flip",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "Copy": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.625,
                      0.8928571428571428,
                      -0.3125,
                      0.15625,
                      0.46875,
                      2.65625,
                      0.625,
                      2.03125,
                      0.46875
                    ],
                    "by_seed_pp": [
                      1.1904761904761907,
                      0.2232142857142857
                    ],
                    "fixed_trial_seed": 189,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 149,
                    "mean_pp": 0.706845238095238,
                    "person_seed_pp": [
                      [
                        -1.25,
                        0.0
                      ],
                      [
                        0.7142857142857143,
                        1.0714285714285714
                      ],
                      [
                        0.625,
                        -1.25
                      ],
                      [
                        0.0,
                        0.3125
                      ],
                      [
                        0.9375,
                        0.0
                      ],
                      [
                        3.75,
                        1.5625
                      ],
                      [
                        1.25,
                        0.0
                      ],
                      [
                        4.375,
                        -0.3125
                      ],
                      [
                        0.3125,
                        0.625
                      ]
                    ],
                    "right": "Copy",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.0625,
                      2.678571428571429,
                      3.90625,
                      0.78125,
                      -0.15625,
                      2.5,
                      2.1875,
                      -3.75,
                      -3.90625
                    ],
                    "by_seed_pp": [
                      -0.7390873015873016,
                      0.7787698412698413
                    ],
                    "fixed_trial_seed": 338,
                    "harmed": 0,
                    "left": "Copy",
                    "lost_trial_seed": 339,
                    "mean_pp": 0.019841269841269868,
                    "person_seed_pp": [
                      [
                        -5.3125,
                        -2.8125
                      ],
                      [
                        1.7857142857142858,
                        3.5714285714285716
                      ],
                      [
                        2.5,
                        5.3125
                      ],
                      [
                        0.625,
                        0.9375
                      ],
                      [
                        -0.625,
                        0.3125
                      ],
                      [
                        0.625,
                        4.375
                      ],
                      [
                        1.875,
                        2.5
                      ],
                      [
                        -4.6875,
                        -2.8125
                      ],
                      [
                        -3.4375,
                        -4.375
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                },
                "PairCE": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.96875,
                      2.142857142857143,
                      1.25,
                      -0.46875,
                      -0.15625,
                      3.4375,
                      1.5625,
                      -0.78125,
                      -4.53125
                    ],
                    "by_seed_pp": [
                      -0.30257936507936506,
                      0.18849206349206346
                    ],
                    "fixed_trial_seed": 171,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 176,
                    "mean_pp": -0.05704365079365085,
                    "person_seed_pp": [
                      [
                        -5.625,
                        -0.3125
                      ],
                      [
                        0.7142857142857143,
                        3.5714285714285716
                      ],
                      [
                        1.5625,
                        0.9375
                      ],
                      [
                        0.625,
                        -1.5625
                      ],
                      [
                        0.3125,
                        -0.625
                      ],
                      [
                        3.4375,
                        3.4375
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        0.625,
                        -2.1875
                      ],
                      [
                        -5.9375,
                        -3.125
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.71875,
                      1.4285714285714286,
                      2.34375,
                      1.40625,
                      0.46875,
                      1.71875,
                      1.25,
                      -0.9375,
                      1.09375
                    ],
                    "by_seed_pp": [
                      0.753968253968254,
                      0.8134920634920635
                    ],
                    "fixed_trial_seed": 233,
                    "harmed": 0,
                    "left": "PairCE",
                    "lost_trial_seed": 189,
                    "mean_pp": 0.7837301587301587,
                    "person_seed_pp": [
                      [
                        -0.9375,
                        -2.5
                      ],
                      [
                        1.7857142857142858,
                        1.0714285714285714
                      ],
                      [
                        1.5625,
                        3.125
                      ],
                      [
                        0.0,
                        2.8125
                      ],
                      [
                        0.0,
                        0.9375
                      ],
                      [
                        0.9375,
                        2.5
                      ],
                      [
                        1.5625,
                        0.9375
                      ],
                      [
                        -0.9375,
                        -0.9375
                      ],
                      [
                        2.8125,
                        -0.625
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Copy": {
                    "selected": {
                      "gradient_l2": 11.537359264161852,
                      "train_acc": 0.853909632034632,
                      "train_loss": 1.5473925877500463,
                      "val_acc": 0.8004779942279944,
                      "val_ce_original": 0.5042721260752943
                    },
                    "selected_epoch_median": 68.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.949402395884198,
                        "train_acc": 0.7437196368446368,
                        "train_loss": 2.1693735353593473,
                        "val_acc": 0.6262896825396826,
                        "val_ce_original": 0.6749847741590606
                      },
                      "11-20": {
                        "gradient_l2": 12.216791817877027,
                        "train_acc": 0.8132074464886965,
                        "train_loss": 1.8241654232254736,
                        "val_acc": 0.7393969456469456,
                        "val_ce_original": 0.5609652913279004
                      },
                      "21-30": {
                        "gradient_l2": 11.589390799734328,
                        "train_acc": 0.8334550114237614,
                        "train_loss": 1.6959686831964387,
                        "val_acc": 0.7496437590187592,
                        "val_ce_original": 0.5359808132880263
                      },
                      "81-90": {
                        "gradient_l2": 10.095002524058025,
                        "train_acc": 0.8791396855459355,
                        "train_loss": 1.4114203307915618,
                        "val_acc": 0.751853354978355,
                        "val_ce_original": 0.5496897876262665
                      },
                      "91-100": {
                        "gradient_l2": 10.447290529145132,
                        "train_acc": 0.8810377585377585,
                        "train_loss": 1.3859897262906586,
                        "val_acc": 0.7535678210678212,
                        "val_ce_original": 0.5522524093174271
                      }
                    }
                  },
                  "Even": {
                    "selected": {
                      "gradient_l2": 9.894232008192274,
                      "train_acc": 0.8440077861952863,
                      "train_loss": 1.6905255192959752,
                      "val_acc": 0.7998737373737375,
                      "val_ce_original": 0.49566630894939107
                    },
                    "selected_epoch_median": 46.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.577989586194356,
                        "train_acc": 0.7389456319143819,
                        "train_loss": 2.2516302470807674,
                        "val_acc": 0.6207614838864839,
                        "val_ce_original": 0.675852769282129
                      },
                      "11-20": {
                        "gradient_l2": 10.925200443797642,
                        "train_acc": 0.8082275132275133,
                        "train_loss": 1.9119372467199962,
                        "val_acc": 0.7358655002405003,
                        "val_ce_original": 0.5592895040081607
                      },
                      "21-30": {
                        "gradient_l2": 10.737328439288667,
                        "train_acc": 0.8261352362914862,
                        "train_loss": 1.787220386343974,
                        "val_acc": 0.7473484848484847,
                        "val_ce_original": 0.5355339486979777
                      },
                      "81-90": {
                        "gradient_l2": 9.511148232883878,
                        "train_acc": 0.8693962692400192,
                        "train_loss": 1.5233092697571826,
                        "val_acc": 0.7566750841750842,
                        "val_ce_original": 0.5437174924131897
                      },
                      "91-100": {
                        "gradient_l2": 9.559811223877801,
                        "train_acc": 0.8725108225108225,
                        "train_loss": 1.503005147697749,
                        "val_acc": 0.7536447811447812,
                        "val_ce_original": 0.546796334700452
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 9.039547284444174,
                      "train_acc": 0.8459821428571428,
                      "train_loss": 1.7259242712347596,
                      "val_acc": 0.8071939634439634,
                      "val_ce_original": 0.49808500293228364
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.94533687432607,
                        "train_acc": 0.7388603294853295,
                        "train_loss": 2.321811585713316,
                        "val_acc": 0.613558201058201,
                        "val_ce_original": 0.6791618628634346
                      },
                      "11-20": {
                        "gradient_l2": 10.312567228741118,
                        "train_acc": 0.8079806998556999,
                        "train_loss": 1.992185118595759,
                        "val_acc": 0.7359066859066858,
                        "val_ce_original": 0.5636158110366927
                      },
                      "21-30": {
                        "gradient_l2": 10.277118160989549,
                        "train_acc": 0.8268048791486291,
                        "train_loss": 1.8721346902405773,
                        "val_acc": 0.751196188071188,
                        "val_ce_original": 0.5302466721998321
                      },
                      "81-90": {
                        "gradient_l2": 9.134140369627211,
                        "train_acc": 0.8641892887205387,
                        "train_loss": 1.6244902608019336,
                        "val_acc": 0.758606301106301,
                        "val_ce_original": 0.5301488599429527
                      },
                      "91-100": {
                        "gradient_l2": 9.15960332552592,
                        "train_acc": 0.8684849987974989,
                        "train_loss": 1.6020235817741466,
                        "val_acc": 0.7565328884078885,
                        "val_ce_original": 0.5348463067991865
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
                "Copy": {
                  "accuracy_pp": 80.29761904761905,
                  "kappa": 0.6059523809523809,
                  "macro_f1": 0.8020318522123859,
                  "nll": 0.40624696570549773,
                  "parameters": 5506,
                  "recall": [
                    0.803968253968254,
                    0.801984126984127
                  ]
                },
                "Even": {
                  "accuracy_pp": 81.00446428571428,
                  "kappa": 0.6200892857142857,
                  "macro_f1": 0.809276426472326,
                  "nll": 0.39852103475260553,
                  "parameters": 5506,
                  "recall": [
                    0.8148313492063491,
                    0.8052579365079363
                  ]
                },
                "Flip": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 81.06150793650794,
                  "kappa": 0.6212301587301587,
                  "macro_f1": 0.8100195852543935,
                  "nll": 0.40677528745282077,
                  "parameters": 5506,
                  "recall": [
                    0.820734126984127,
                    0.8004960317460317
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.12855489417989419,
          "fit_count": 144,
          "fit_seal_sha256": "3aa3009adb73114c57190b5a559316f191f8ce648591f3135f1da7773e21f6d3",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "e84a7d0640ddbde807133544591c9adfafc8c4eb10be03fe587a4e8633aee1c3",
            "artifact_manifest_sha256": "0836ee47567d572dac66619fe95ab2df742bff78ae136a15fcc664f8407f16bf",
            "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx",
            "transfer_bytes": 66869038,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coeven-v1",
          "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Flip",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Flip-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Even",
              "outer": 2,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 21,
              "seed": 0,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-Even-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PairCE",
              "outer": 4,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PairCE-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Even",
              "outer": 6,
              "primary_acc_ties": 39,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 16,
              "seed": 0,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-Even-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "PairCE",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PairCE-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Flip",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Copy",
              "outer": 4,
              "primary_acc_ties": 13,
              "primary_ce_tiebreaks": 10,
              "primary_epoch": 100,
              "seed": 1,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Copy-BNCI2014004-seed1-outer4"
            },
            {
              "arm": "Copy",
              "outer": 6,
              "primary_acc_ties": 15,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 50,
              "task_id": "fit-Copy-BNCI2014004-seed1-outer6"
            },
            {
              "arm": "Flip",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-coeven-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-coeven-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-coeven-v1",
      "round_id": "mvcnet-md5-coeven-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_coeven_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-30T02:18:54.081002+00:00",
        "round_id": "mvcnet-md5-coeven-v1",
        "run_prefix": "2026-12-30_mvcnet_coeven_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T02:22:10.611192+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T02:23:03.138053+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T02:24:04.018971+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
                "execution_seconds": 56.90539312362671,
                "queue_seconds": 1.998727798461914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 58.90412092208862
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T02:42:20.504781+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
                "execution_seconds": 933.8900921344757,
                "queue_seconds": 3.0094423294067383,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 936.8995344638824
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T02:52:13.735464+00:00",
            "result": {
              "analysis_receipt_sha256": "e84a7d0640ddbde807133544591c9adfafc8c4eb10be03fe587a4e8633aee1c3",
              "artifact_manifest_sha256": "0836ee47567d572dac66619fe95ab2df742bff78ae136a15fcc664f8407f16bf",
              "contract_sha256": "4e4b051a26b6560487e6da638d290ccb891b4898497613583070d7c67fc2a5fe",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_coeven_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_coeven_lab10-tx",
              "transfer_bytes": 66869038,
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
          "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "Even": 74.26697530864197,
                    "Flip": 75.25077160493828,
                    "PairCE": 75.81018518518519,
                    "Shield": 74.78780864197532
                  },
                  "by_person_pp": {
                    "Even": [
                      81.25,
                      58.68055555555556,
                      92.01388888888889,
                      68.92361111111111,
                      72.39583333333333,
                      66.14583333333334,
                      69.96527777777779,
                      78.81944444444444,
                      80.20833333333333
                    ],
                    "Flip": [
                      79.6875,
                      52.43055555555556,
                      93.22916666666667,
                      72.39583333333333,
                      69.44444444444444,
                      63.71527777777777,
                      80.55555555555556,
                      82.46527777777779,
                      83.33333333333333
                    ],
                    "PairCE": [
                      80.38194444444444,
                      57.638888888888886,
                      92.88194444444444,
                      71.18055555555556,
                      71.00694444444444,
                      69.44444444444444,
                      75.69444444444444,
                      81.25,
                      82.8125
                    ],
                    "Shield": [
                      81.42361111111111,
                      57.291666666666664,
                      92.36111111111111,
                      67.36111111111111,
                      73.09027777777779,
                      66.49305555555556,
                      70.48611111111111,
                      81.25,
                      83.33333333333333
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  1.0416666666666667,
                  -0.3472222222222223,
                  -0.5208333333333334,
                  -3.819444444444444,
                  2.0833333333333335,
                  -2.951388888888889,
                  -5.208333333333334,
                  0.0,
                  0.5208333333333333
                ],
                "by_seed_pp": [
                  -1.1188271604938271,
                  -0.9259259259259256
                ],
                "fixed_trial_seed": 195,
                "harmed": 1,
                "left": "Shield",
                "lost_trial_seed": 248,
                "mean_pp": -1.0223765432098764,
                "person_seed_pp": [
                  [
                    0.0,
                    2.0833333333333335
                  ],
                  [
                    2.7777777777777777,
                    -3.4722222222222223
                  ],
                  [
                    0.6944444444444444,
                    -1.7361111111111112
                  ],
                  [
                    -2.4305555555555554,
                    -5.208333333333333
                  ],
                  [
                    1.0416666666666667,
                    3.125
                  ],
                  [
                    -5.555555555555555,
                    -0.3472222222222222
                  ],
                  [
                    -7.291666666666667,
                    -3.125
                  ],
                  [
                    -0.6944444444444444,
                    0.6944444444444444
                  ],
                  [
                    1.3888888888888888,
                    -0.3472222222222222
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.1736111111111111,
                      -1.3888888888888888,
                      0.3472222222222222,
                      -1.5625,
                      0.6944444444444445,
                      0.3472222222222222,
                      0.5208333333333334,
                      2.430555555555556,
                      3.125
                    ],
                    "by_seed_pp": [
                      0.2314814814814815,
                      0.8101851851851852
                    ],
                    "fixed_trial_seed": 235,
                    "harmed": 0,
                    "left": "Shield",
                    "lost_trial_seed": 208,
                    "mean_pp": 0.5208333333333335,
                    "person_seed_pp": [
                      [
                        0.0,
                        0.3472222222222222
                      ],
                      [
                        -0.3472222222222222,
                        -2.4305555555555554
                      ],
                      [
                        1.3888888888888888,
                        -0.6944444444444444
                      ],
                      [
                        -1.7361111111111112,
                        -1.3888888888888888
                      ],
                      [
                        -0.6944444444444444,
                        2.0833333333333335
                      ],
                      [
                        -0.6944444444444444,
                        1.3888888888888888
                      ],
                      [
                        -1.0416666666666667,
                        2.0833333333333335
                      ],
                      [
                        3.8194444444444446,
                        1.0416666666666667
                      ],
                      [
                        1.3888888888888888,
                        4.861111111111111
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.8680555555555556,
                      1.0416666666666665,
                      -0.8680555555555556,
                      -2.2569444444444446,
                      1.3888888888888888,
                      -3.2986111111111107,
                      -5.729166666666666,
                      -2.430555555555556,
                      -2.6041666666666665
                    ],
                    "by_seed_pp": [
                      -1.3503086419753088,
                      -1.7361111111111107
                    ],
                    "fixed_trial_seed": 197,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 277,
                    "mean_pp": -1.5432098765432096,
                    "person_seed_pp": [
                      [
                        0.0,
                        1.7361111111111112
                      ],
                      [
                        3.125,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -1.0416666666666667
                      ],
                      [
                        -0.6944444444444444,
                        -3.8194444444444446
                      ],
                      [
                        1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        -4.861111111111111,
                        -1.7361111111111112
                      ],
                      [
                        -6.25,
                        -5.208333333333333
                      ],
                      [
                        -4.513888888888889,
                        -0.3472222222222222
                      ],
                      [
                        0.0,
                        -5.208333333333333
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  }
                },
                "Flip": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.7361111111111112,
                      4.861111111111111,
                      -0.8680555555555556,
                      -5.034722222222222,
                      3.6458333333333335,
                      2.7777777777777777,
                      -10.069444444444445,
                      -1.2152777777777777,
                      0.0
                    ],
                    "by_seed_pp": [
                      -0.5015432098765432,
                      -0.4243827160493828
                    ],
                    "fixed_trial_seed": 326,
                    "harmed": 2,
                    "left": "Shield",
                    "lost_trial_seed": 350,
                    "mean_pp": -0.462962962962963,
                    "person_seed_pp": [
                      [
                        1.7361111111111112,
                        1.7361111111111112
                      ],
                      [
                        6.597222222222222,
                        3.125
                      ],
                      [
                        -1.0416666666666667,
                        -0.6944444444444444
                      ],
                      [
                        -2.4305555555555554,
                        -7.638888888888889
                      ],
                      [
                        3.4722222222222223,
                        3.8194444444444446
                      ],
                      [
                        3.125,
                        2.4305555555555554
                      ],
                      [
                        -16.666666666666668,
                        -3.4722222222222223
                      ],
                      [
                        -1.0416666666666667,
                        -1.3888888888888888
                      ],
                      [
                        1.7361111111111112,
                        -1.7361111111111112
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": false,
                    "severe": 1,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -0.6944444444444444,
                      -5.208333333333334,
                      0.3472222222222222,
                      1.2152777777777777,
                      -1.5625,
                      -5.729166666666666,
                      4.861111111111111,
                      1.215277777777778,
                      0.5208333333333333
                    ],
                    "by_seed_pp": [
                      -0.6172839506172839,
                      -0.5015432098765432
                    ],
                    "fixed_trial_seed": 285,
                    "harmed": 2,
                    "left": "Flip",
                    "lost_trial_seed": 314,
                    "mean_pp": -0.5594135802469137,
                    "person_seed_pp": [
                      [
                        -1.7361111111111112,
                        0.3472222222222222
                      ],
                      [
                        -3.8194444444444446,
                        -6.597222222222222
                      ],
                      [
                        1.7361111111111112,
                        -1.0416666666666667
                      ],
                      [
                        0.0,
                        2.4305555555555554
                      ],
                      [
                        -2.4305555555555554,
                        -0.6944444444444444
                      ],
                      [
                        -8.680555555555555,
                        -2.7777777777777777
                      ],
                      [
                        9.375,
                        0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        2.0833333333333335
                      ],
                      [
                        -0.3472222222222222,
                        1.3888888888888888
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": false,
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
                  "Even": {
                    "selected": {
                      "gradient_l2": 31.329747517903645,
                      "train_acc": 0.9227053140096619,
                      "train_loss": 1.6024328503343794,
                      "val_acc": 0.8668582375478926,
                      "val_ce_original": 0.47783365845680237
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.09963183403015,
                        "train_acc": 0.5487439613526571,
                        "train_loss": 4.756181494394937,
                        "val_acc": 0.4138888888888889,
                        "val_ce_original": 1.34979031946924
                      },
                      "11-20": {
                        "gradient_l2": 22.50930118560791,
                        "train_acc": 0.7474637681159421,
                        "train_loss": 3.6513719932900535,
                        "val_acc": 0.6802681992337166,
                        "val_ce_original": 1.0298343926668165
                      },
                      "21-30": {
                        "gradient_l2": 26.14063146909078,
                        "train_acc": 0.8154347826086956,
                        "train_loss": 2.970789651075999,
                        "val_acc": 0.756992337164751,
                        "val_ce_original": 0.7393208063311046
                      },
                      "81-90": {
                        "gradient_l2": 33.218553596072724,
                        "train_acc": 0.9219082125603865,
                        "train_loss": 1.6181877923508485,
                        "val_acc": 0.8219348659003831,
                        "val_ce_original": 0.5052952581809627
                      },
                      "91-100": {
                        "gradient_l2": 31.01325712733799,
                        "train_acc": 0.9311111111111112,
                        "train_loss": 1.5000325964556802,
                        "val_acc": 0.8247126436781609,
                        "val_ce_original": 0.49359711627993325
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 26.249648094177246,
                      "train_acc": 0.8893719806763285,
                      "train_loss": 2.0301683561669455,
                      "val_acc": 0.864942528735632,
                      "val_ce_original": 0.5105316730009185
                    },
                    "selected_epoch_median": 91.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.358641362190246,
                        "train_acc": 0.5084782608695653,
                        "train_loss": 4.992518250478639,
                        "val_acc": 0.37528735632183907,
                        "val_ce_original": 1.3622751633326213
                      },
                      "11-20": {
                        "gradient_l2": 15.85183653301663,
                        "train_acc": 0.6990821256038646,
                        "train_loss": 4.0822396881050524,
                        "val_acc": 0.6513409961685824,
                        "val_ce_original": 1.1006470021274355
                      },
                      "21-30": {
                        "gradient_l2": 19.045985582139757,
                        "train_acc": 0.7658937198067632,
                        "train_loss": 3.4695240663157576,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.8296497656239403
                      },
                      "81-90": {
                        "gradient_l2": 26.751701238420274,
                        "train_acc": 0.8813043478260868,
                        "train_loss": 2.0549831856456064,
                        "val_acc": 0.8189655172413793,
                        "val_ce_original": 0.535426842007372
                      },
                      "91-100": {
                        "gradient_l2": 27.10773072772556,
                        "train_acc": 0.8958212560386474,
                        "train_loss": 1.9389524055851832,
                        "val_acc": 0.8231800766283525,
                        "val_ce_original": 0.5186292042334874
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 28.799808343251545,
                      "train_acc": 0.911111111111111,
                      "train_loss": 1.8100595581862662,
                      "val_acc": 0.8745210727969348,
                      "val_ce_original": 0.45952577806181377
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.703693050808377,
                        "train_acc": 0.5506280193236717,
                        "train_loss": 4.820969931615724,
                        "val_acc": 0.4102490421455938,
                        "val_ce_original": 1.3534169885847305
                      },
                      "11-20": {
                        "gradient_l2": 20.15998233689202,
                        "train_acc": 0.7511352657004831,
                        "train_loss": 3.804405289557245,
                        "val_acc": 0.6921455938697316,
                        "val_ce_original": 1.0485090729263091
                      },
                      "21-30": {
                        "gradient_l2": 23.58747945361667,
                        "train_acc": 0.8164734299516909,
                        "train_loss": 3.179394904441304,
                        "val_acc": 0.7729885057471264,
                        "val_ce_original": 0.7594601588116752
                      },
                      "81-90": {
                        "gradient_l2": 30.111927435133193,
                        "train_acc": 0.9152898550724637,
                        "train_loss": 1.8776680600312021,
                        "val_acc": 0.8338122605363983,
                        "val_ce_original": 0.49079518044988313
                      },
                      "91-100": {
                        "gradient_l2": 28.729450792736472,
                        "train_acc": 0.9257004830917874,
                        "train_loss": 1.7608014490041466,
                        "val_acc": 0.8386973180076629,
                        "val_ce_original": 0.47631433995233646
                      }
                    }
                  },
                  "Shield": {
                    "selected": {
                      "gradient_l2": 39.86203829447428,
                      "train_acc": 0.9055555555555556,
                      "train_loss": 2.5163750648498535,
                      "val_acc": 0.8582375478927202,
                      "val_ce_original": 0.4636368006467819
                    },
                    "selected_epoch_median": 88.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 15.607720963160196,
                        "train_acc": 0.5459903381642512,
                        "train_loss": 5.011454174253675,
                        "val_acc": 0.4133141762452108,
                        "val_ce_original": 1.3500195344289143
                      },
                      "11-20": {
                        "gradient_l2": 22.594571171866523,
                        "train_acc": 0.7447101449275362,
                        "train_loss": 4.170227612389458,
                        "val_acc": 0.6791187739463602,
                        "val_ce_original": 1.0290436085727481
                      },
                      "21-30": {
                        "gradient_l2": 27.93729510307312,
                        "train_acc": 0.8059178743961353,
                        "train_loss": 3.6466189487112888,
                        "val_acc": 0.7622605363984675,
                        "val_ce_original": 0.7349112398094602
                      },
                      "81-90": {
                        "gradient_l2": 41.2201776822408,
                        "train_acc": 0.9060386473429952,
                        "train_loss": 2.494044891662068,
                        "val_acc": 0.8193486590038314,
                        "val_ce_original": 0.49684812906715614
                      },
                      "91-100": {
                        "gradient_l2": 39.04353706571791,
                        "train_acc": 0.9164251207729469,
                        "train_loss": 2.3894749980833794,
                        "val_acc": 0.8251915708812261,
                        "val_ce_original": 0.49542415431804127
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 0.0,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Even": {
                  "accuracy_pp": 74.26697530864197,
                  "kappa": 0.6568930041152263,
                  "macro_f1": 0.7417625724210146,
                  "nll": 0.6724662401515968,
                  "parameters": 7748,
                  "recall": [
                    0.76929012345679,
                    0.7584876543209876,
                    0.7307098765432098,
                    0.7121913580246912
                  ]
                },
                "Flip": {
                  "accuracy_pp": 75.25077160493828,
                  "kappa": 0.6700102880658436,
                  "macro_f1": 0.749341227885282,
                  "nll": 0.677537297141538,
                  "parameters": 7748,
                  "recall": [
                    0.8209876543209877,
                    0.7716049382716048,
                    0.7091049382716048,
                    0.7083333333333334
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 75.81018518518518,
                  "kappa": 0.6774691358024693,
                  "macro_f1": 0.7557598013656935,
                  "nll": 0.6348187408550622,
                  "parameters": 7748,
                  "recall": [
                    0.8070987654320989,
                    0.7739197530864198,
                    0.73070987654321,
                    0.7206790123456791
                  ]
                },
                "Shield": {
                  "accuracy_pp": 74.78780864197533,
                  "kappa": 0.6638374485596708,
                  "macro_f1": 0.7473987703080225,
                  "nll": 0.6749800394922086,
                  "parameters": 7748,
                  "recall": [
                    0.7762345679012346,
                    0.7746913580246914,
                    0.7106481481481483,
                    0.7299382716049383
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "Even": 81.89814814814815,
                    "Flip": 80.76388888888889,
                    "PairCE": 81.94444444444444,
                    "Shield": 82.2337962962963
                  },
                  "by_person_pp": {
                    "Even": [
                      70.93750000000001,
                      73.33333333333334,
                      77.8125,
                      89.0625,
                      97.81249999999999,
                      83.75,
                      91.5625,
                      87.8125,
                      64.99999999999999
                    ],
                    "Flip": [
                      77.8125,
                      68.75,
                      76.875,
                      87.5,
                      96.25,
                      76.25,
                      86.875,
                      87.1875,
                      69.37500000000001
                    ],
                    "PairCE": [
                      74.6875,
                      71.24999999999999,
                      79.0625,
                      89.68750000000001,
                      97.1875,
                      79.6875,
                      88.12500000000001,
                      88.125,
                      69.68749999999999
                    ],
                    "Shield": [
                      75.0,
                      75.41666666666667,
                      79.6875,
                      88.43749999999999,
                      97.81249999999999,
                      81.25,
                      87.8125,
                      87.1875,
                      67.5
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "Even": 80.17361111111111,
                    "Flip": 79.82638888888889,
                    "PairCE": 80.24305555555556,
                    "Shield": 80.17361111111111
                  },
                  "by_person_pp": {
                    "Even": [
                      68.125,
                      69.37500000000001,
                      85.9375,
                      82.18749999999999,
                      93.75,
                      81.875,
                      87.8125,
                      91.25,
                      61.25000000000001
                    ],
                    "Flip": [
                      70.625,
                      66.5625,
                      79.6875,
                      81.875,
                      94.68749999999999,
                      79.0625,
                      86.87499999999999,
                      95.3125,
                      63.74999999999999
                    ],
                    "PairCE": [
                      70.3125,
                      67.1875,
                      82.1875,
                      82.5,
                      94.6875,
                      79.06249999999999,
                      88.125,
                      92.5,
                      65.625
                    ],
                    "Shield": [
                      69.68749999999999,
                      69.6875,
                      83.43750000000001,
                      81.875,
                      95.0,
                      81.25,
                      88.125,
                      91.875,
                      60.62499999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  -0.15625,
                  3.2142857142857144,
                  0.9375,
                  -0.9375,
                  0.46875,
                  1.875,
                  -0.15625,
                  -0.78125,
                  -3.59375
                ],
                "by_seed_pp": [
                  0.10912698412698418,
                  0.0843253968253968
                ],
                "fixed_trial_seed": 156,
                "harmed": 0,
                "left": "Shield",
                "lost_trial_seed": 153,
                "mean_pp": 0.0967261904761905,
                "person_seed_pp": [
                  [
                    -1.875,
                    1.5625
                  ],
                  [
                    2.857142857142857,
                    3.5714285714285716
                  ],
                  [
                    1.25,
                    0.625
                  ],
                  [
                    0.625,
                    -2.5
                  ],
                  [
                    0.625,
                    0.3125
                  ],
                  [
                    1.875,
                    1.875
                  ],
                  [
                    -0.625,
                    0.3125
                  ],
                  [
                    0.625,
                    -2.1875
                  ],
                  [
                    -4.375,
                    -2.8125
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.8125,
                      1.0714285714285714,
                      -0.3125,
                      -0.46875,
                      0.625,
                      -1.5625,
                      -1.71875,
                      0.0,
                      0.9375
                    ],
                    "by_seed_pp": [
                      0.41170634920634913,
                      -0.10416666666666667
                    ],
                    "fixed_trial_seed": 127,
                    "harmed": 0,
                    "left": "Shield",
                    "lost_trial_seed": 119,
                    "mean_pp": 0.15376984126984125,
                    "person_seed_pp": [
                      [
                        3.75,
                        1.875
                      ],
                      [
                        2.142857142857143,
                        0.0
                      ],
                      [
                        -0.3125,
                        -0.3125
                      ],
                      [
                        0.0,
                        -0.9375
                      ],
                      [
                        0.3125,
                        0.9375
                      ],
                      [
                        -1.5625,
                        -1.5625
                      ],
                      [
                        -2.1875,
                        -1.25
                      ],
                      [
                        0.0,
                        0.0
                      ],
                      [
                        1.5625,
                        0.3125
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.96875,
                      2.142857142857143,
                      1.25,
                      -0.46875,
                      -0.15625,
                      3.4375,
                      1.5625,
                      -0.78125,
                      -4.53125
                    ],
                    "by_seed_pp": [
                      -0.30257936507936506,
                      0.18849206349206346
                    ],
                    "fixed_trial_seed": 171,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 176,
                    "mean_pp": -0.05704365079365085,
                    "person_seed_pp": [
                      [
                        -5.625,
                        -0.3125
                      ],
                      [
                        0.7142857142857143,
                        3.5714285714285716
                      ],
                      [
                        1.5625,
                        0.9375
                      ],
                      [
                        0.625,
                        -1.5625
                      ],
                      [
                        0.3125,
                        -0.625
                      ],
                      [
                        3.4375,
                        3.4375
                      ],
                      [
                        1.5625,
                        1.5625
                      ],
                      [
                        0.625,
                        -2.1875
                      ],
                      [
                        -5.9375,
                        -3.125
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "Flip": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.875,
                      4.642857142857143,
                      3.28125,
                      0.46875,
                      0.9375,
                      3.59375,
                      1.09375,
                      -1.71875,
                      -2.5
                    ],
                    "by_seed_pp": [
                      0.863095238095238,
                      0.8978174603174602
                    ],
                    "fixed_trial_seed": 270,
                    "harmed": 0,
                    "left": "Shield",
                    "lost_trial_seed": 223,
                    "mean_pp": 0.8804563492063492,
                    "person_seed_pp": [
                      [
                        -2.8125,
                        -0.9375
                      ],
                      [
                        4.642857142857143,
                        4.642857142857143
                      ],
                      [
                        2.8125,
                        3.75
                      ],
                      [
                        0.625,
                        0.3125
                      ],
                      [
                        0.625,
                        1.25
                      ],
                      [
                        2.8125,
                        4.375
                      ],
                      [
                        0.9375,
                        1.25
                      ],
                      [
                        -0.3125,
                        -3.125
                      ],
                      [
                        -1.5625,
                        -3.4375
                      ]
                    ],
                    "right": "Flip",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.71875,
                      -1.4285714285714286,
                      -2.34375,
                      -1.40625,
                      -0.46875,
                      -1.71875,
                      -1.25,
                      0.9375,
                      -1.09375
                    ],
                    "by_seed_pp": [
                      -0.753968253968254,
                      -0.8134920634920635
                    ],
                    "fixed_trial_seed": 189,
                    "harmed": 0,
                    "left": "Flip",
                    "lost_trial_seed": 233,
                    "mean_pp": -0.7837301587301587,
                    "person_seed_pp": [
                      [
                        0.9375,
                        2.5
                      ],
                      [
                        -1.7857142857142858,
                        -1.0714285714285714
                      ],
                      [
                        -1.5625,
                        -3.125
                      ],
                      [
                        0.0,
                        -2.8125
                      ],
                      [
                        0.0,
                        -0.9375
                      ],
                      [
                        -0.9375,
                        -2.5
                      ],
                      [
                        -1.5625,
                        -0.9375
                      ],
                      [
                        0.9375,
                        0.9375
                      ],
                      [
                        -2.8125,
                        0.625
                      ]
                    ],
                    "right": "PairCE",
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
                  "Even": {
                    "selected": {
                      "gradient_l2": 9.894232008192274,
                      "train_acc": 0.8440077861952863,
                      "train_loss": 1.6905255192959752,
                      "val_acc": 0.7998737373737375,
                      "val_ce_original": 0.49566630894939107
                    },
                    "selected_epoch_median": 46.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.577989586194356,
                        "train_acc": 0.7389456319143819,
                        "train_loss": 2.2516302470807674,
                        "val_acc": 0.6207614838864839,
                        "val_ce_original": 0.675852769282129
                      },
                      "11-20": {
                        "gradient_l2": 10.925200443797642,
                        "train_acc": 0.8082275132275133,
                        "train_loss": 1.9119372467199962,
                        "val_acc": 0.7358655002405003,
                        "val_ce_original": 0.5592895040081607
                      },
                      "21-30": {
                        "gradient_l2": 10.737328439288667,
                        "train_acc": 0.8261352362914862,
                        "train_loss": 1.787220386343974,
                        "val_acc": 0.7473484848484847,
                        "val_ce_original": 0.5355339486979777
                      },
                      "81-90": {
                        "gradient_l2": 9.511148232883878,
                        "train_acc": 0.8693962692400192,
                        "train_loss": 1.5233092697571826,
                        "val_acc": 0.7566750841750842,
                        "val_ce_original": 0.5437174924131897
                      },
                      "91-100": {
                        "gradient_l2": 9.559811223877801,
                        "train_acc": 0.8725108225108225,
                        "train_loss": 1.503005147697749,
                        "val_acc": 0.7536447811447812,
                        "val_ce_original": 0.546796334700452
                      }
                    }
                  },
                  "Flip": {
                    "selected": {
                      "gradient_l2": 9.844854593276978,
                      "train_acc": 0.8214075276575277,
                      "train_loss": 1.8514844371212855,
                      "val_acc": 0.7951148388648389,
                      "val_ce_original": 0.5131253397299184
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.366886546876696,
                        "train_acc": 0.7173496873496873,
                        "train_loss": 2.4061302282633608,
                        "val_acc": 0.5933402477152477,
                        "val_ce_original": 0.6822408591707547
                      },
                      "11-20": {
                        "gradient_l2": 10.207572446929083,
                        "train_acc": 0.7874481421356421,
                        "train_loss": 2.0792498525866754,
                        "val_acc": 0.7304467291967293,
                        "val_ce_original": 0.5723045430249638
                      },
                      "21-30": {
                        "gradient_l2": 10.393963487943013,
                        "train_acc": 0.8068381734006734,
                        "train_loss": 1.9604832124268567,
                        "val_acc": 0.7390343915343917,
                        "val_ce_original": 0.5378981355991629
                      },
                      "81-90": {
                        "gradient_l2": 9.564047985606726,
                        "train_acc": 0.8464650222462722,
                        "train_loss": 1.7181106489234503,
                        "val_acc": 0.7454722823472824,
                        "val_ce_original": 0.535925497694148
                      },
                      "91-100": {
                        "gradient_l2": 9.330302172236975,
                        "train_acc": 0.8508915043290044,
                        "train_loss": 1.696538651574541,
                        "val_acc": 0.7442246873496874,
                        "val_ce_original": 0.5411608765522639
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 9.039547284444174,
                      "train_acc": 0.8459821428571428,
                      "train_loss": 1.7259242712347596,
                      "val_acc": 0.8071939634439634,
                      "val_ce_original": 0.49808500293228364
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.94533687432607,
                        "train_acc": 0.7388603294853295,
                        "train_loss": 2.321811585713316,
                        "val_acc": 0.613558201058201,
                        "val_ce_original": 0.6791618628634346
                      },
                      "11-20": {
                        "gradient_l2": 10.312567228741118,
                        "train_acc": 0.8079806998556999,
                        "train_loss": 1.992185118595759,
                        "val_acc": 0.7359066859066858,
                        "val_ce_original": 0.5636158110366927
                      },
                      "21-30": {
                        "gradient_l2": 10.277118160989549,
                        "train_acc": 0.8268048791486291,
                        "train_loss": 1.8721346902405773,
                        "val_acc": 0.751196188071188,
                        "val_ce_original": 0.5302466721998321
                      },
                      "81-90": {
                        "gradient_l2": 9.134140369627211,
                        "train_acc": 0.8641892887205387,
                        "train_loss": 1.6244902608019336,
                        "val_acc": 0.758606301106301,
                        "val_ce_original": 0.5301488599429527
                      },
                      "91-100": {
                        "gradient_l2": 9.15960332552592,
                        "train_acc": 0.8684849987974989,
                        "train_loss": 1.6020235817741466,
                        "val_acc": 0.7565328884078885,
                        "val_ce_original": 0.5348463067991865
                      }
                    }
                  },
                  "Shield": {
                    "selected": {
                      "gradient_l2": 12.002828200658163,
                      "train_acc": 0.8349845177970179,
                      "train_loss": 1.9510754421905239,
                      "val_acc": 0.7991522366522367,
                      "val_ce_original": 0.5191087209516101
                    },
                    "selected_epoch_median": 78.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 12.130837382210625,
                        "train_acc": 0.7358473124098124,
                        "train_loss": 2.4923209576253536,
                        "val_acc": 0.6177344877344878,
                        "val_ce_original": 0.6751288758383857
                      },
                      "11-20": {
                        "gradient_l2": 12.12785669432746,
                        "train_acc": 0.8018212632275133,
                        "train_loss": 2.201153749293751,
                        "val_acc": 0.7298677248677248,
                        "val_ce_original": 0.5618014614615175
                      },
                      "21-30": {
                        "gradient_l2": 12.231103303697374,
                        "train_acc": 0.8174281505531507,
                        "train_loss": 2.084045539586632,
                        "val_acc": 0.7432786195286196,
                        "val_ce_original": 0.5460517522775465
                      },
                      "81-90": {
                        "gradient_l2": 11.110963723394606,
                        "train_acc": 0.8582971831409332,
                        "train_loss": 1.8675663487778769,
                        "val_acc": 0.7557644901394902,
                        "val_ce_original": 0.5616965248352952
                      },
                      "91-100": {
                        "gradient_l2": 11.084927230411104,
                        "train_acc": 0.862276485088985,
                        "train_loss": 1.8443685994876757,
                        "val_acc": 0.7548313492063492,
                        "val_ce_original": 0.5640363471789493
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
                "Even": {
                  "accuracy_pp": 81.00446428571428,
                  "kappa": 0.6200892857142857,
                  "macro_f1": 0.809276426472326,
                  "nll": 0.39852103475260553,
                  "parameters": 5506,
                  "recall": [
                    0.8148313492063491,
                    0.8052579365079363
                  ]
                },
                "Flip": {
                  "accuracy_pp": 80.27777777777777,
                  "kappa": 0.6055555555555556,
                  "macro_f1": 0.8020380566508241,
                  "nll": 0.4167866024868745,
                  "parameters": 5506,
                  "recall": [
                    0.80625,
                    0.7993055555555555
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 81.06150793650794,
                  "kappa": 0.6212301587301587,
                  "macro_f1": 0.8100195852543935,
                  "nll": 0.40677528745282077,
                  "parameters": 5506,
                  "recall": [
                    0.820734126984127,
                    0.8004960317460317
                  ]
                },
                "Shield": {
                  "accuracy_pp": 81.15823412698413,
                  "kappa": 0.6231646825396826,
                  "macro_f1": 0.810483469403044,
                  "nll": 0.4122339506214928,
                  "parameters": 5506,
                  "recall": [
                    0.816517857142857,
                    0.8066468253968255
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.46282517636684295,
          "fit_count": 144,
          "fit_seal_sha256": "a21add2bb2f3a75fbc51c06ea98ad20c3744c08179dd19ba848f111d73e38865",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "7486689a8684065becabfbdcaf890b8f3321e3d26fce2572b2a0e9a2b3cce089",
            "artifact_manifest_sha256": "fff3445bca4926f21fc633c157df8bd00b14e79a85f7229463ff09dd7a54b0da",
            "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx",
            "transfer_bytes": 66999600,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-coshield-v1",
          "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Flip",
              "outer": 0,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 64,
              "task_id": "fit-Flip-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "Even",
              "outer": 2,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 21,
              "seed": 0,
              "source_only_shadow_epoch": 22,
              "task_id": "fit-Even-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "Shield",
              "outer": 2,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 20,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Shield-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "PairCE",
              "outer": 4,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PairCE-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Shield",
              "outer": 4,
              "primary_acc_ties": 7,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 86,
              "seed": 0,
              "source_only_shadow_epoch": 87,
              "task_id": "fit-Shield-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Even",
              "outer": 6,
              "primary_acc_ties": 39,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 16,
              "seed": 0,
              "source_only_shadow_epoch": 30,
              "task_id": "fit-Even-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "Shield",
              "outer": 2,
              "primary_acc_ties": 10,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 48,
              "seed": 1,
              "source_only_shadow_epoch": 17,
              "task_id": "fit-Shield-BNCI2014004-seed1-outer2"
            },
            {
              "arm": "Flip",
              "outer": 3,
              "primary_acc_ties": 24,
              "primary_ce_tiebreaks": 14,
              "primary_epoch": 97,
              "seed": 1,
              "source_only_shadow_epoch": 92,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "PairCE",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PairCE-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "Shield",
              "outer": 5,
              "primary_acc_ties": 18,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 79,
              "seed": 1,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Shield-BNCI2014004-seed1-outer5"
            },
            {
              "arm": "Flip",
              "outer": 6,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 25,
              "seed": 1,
              "source_only_shadow_epoch": 44,
              "task_id": "fit-Flip-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-coshield-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-coshield-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-coshield-v1",
      "round_id": "mvcnet-md5-coshield-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_coshield_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-30T03:49:38.942588+00:00",
        "round_id": "mvcnet-md5-coshield-v1",
        "run_prefix": "2026-12-30_mvcnet_coshield_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T03:52:54.586982+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T03:53:47.057020+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T03:54:48.985223+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
                "execution_seconds": 57.792497634887695,
                "queue_seconds": 1.958312749862671,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.750810384750366
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T04:13:43.615784+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
                "execution_seconds": 949.2163591384888,
                "queue_seconds": 3.0358622074127197,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 952.2522213459015
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T04:23:20.148866+00:00",
            "result": {
              "analysis_receipt_sha256": "7486689a8684065becabfbdcaf890b8f3321e3d26fce2572b2a0e9a2b3cce089",
              "artifact_manifest_sha256": "fff3445bca4926f21fc633c157df8bd00b14e79a85f7229463ff09dd7a54b0da",
              "contract_sha256": "2b7d45c0af3488b269b5de96d20c9d4258dadd4a0935c28dc447e71fb68a89c4",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_coshield_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_coshield_lab10-tx",
              "transfer_bytes": 66999600,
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
          "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "HalfTime": 75.15432098765433,
                    "LagPair": 75.46296296296296,
                    "PairCE": 75.81018518518519,
                    "TwoEven": 74.5949074074074
                  },
                  "by_person_pp": {
                    "HalfTime": [
                      82.29166666666666,
                      55.03472222222223,
                      90.27777777777779,
                      71.875,
                      72.74305555555556,
                      64.40972222222221,
                      76.04166666666667,
                      79.6875,
                      84.02777777777779
                    ],
                    "LagPair": [
                      82.8125,
                      54.34027777777777,
                      92.88194444444444,
                      71.18055555555556,
                      72.91666666666666,
                      67.01388888888889,
                      73.95833333333333,
                      80.55555555555556,
                      83.50694444444444
                    ],
                    "PairCE": [
                      80.38194444444444,
                      57.638888888888886,
                      92.88194444444444,
                      71.18055555555556,
                      71.00694444444444,
                      69.44444444444444,
                      75.69444444444444,
                      81.25,
                      82.8125
                    ],
                    "TwoEven": [
                      84.20138888888889,
                      50.520833333333336,
                      91.66666666666666,
                      67.36111111111111,
                      74.82638888888889,
                      67.53472222222221,
                      73.78472222222221,
                      80.38194444444444,
                      81.07638888888889
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  2.430555555555556,
                  -3.298611111111111,
                  0.0,
                  0.0,
                  1.9097222222222223,
                  -2.4305555555555554,
                  -1.7361111111111112,
                  -0.6944444444444445,
                  0.6944444444444444
                ],
                "by_seed_pp": [
                  -0.7330246913580248,
                  0.038580246913580335
                ],
                "fixed_trial_seed": 260,
                "harmed": 0,
                "left": "LagPair",
                "lost_trial_seed": 278,
                "mean_pp": -0.3472222222222222,
                "person_seed_pp": [
                  [
                    0.6944444444444444,
                    4.166666666666667
                  ],
                  [
                    -5.902777777777778,
                    -0.6944444444444444
                  ],
                  [
                    2.4305555555555554,
                    -2.4305555555555554
                  ],
                  [
                    -1.0416666666666667,
                    1.0416666666666667
                  ],
                  [
                    2.0833333333333335,
                    1.7361111111111112
                  ],
                  [
                    -6.597222222222222,
                    1.7361111111111112
                  ],
                  [
                    2.4305555555555554,
                    -5.902777777777778
                  ],
                  [
                    -2.0833333333333335,
                    0.6944444444444444
                  ],
                  [
                    1.3888888888888888,
                    0.0
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 3
              },
              "controls": {
                "HalfTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.5208333333333333,
                      -0.6944444444444446,
                      2.6041666666666665,
                      -0.6944444444444444,
                      0.17361111111111105,
                      2.604166666666667,
                      -2.0833333333333335,
                      0.8680555555555556,
                      -0.5208333333333334
                    ],
                    "by_seed_pp": [
                      0.1543209876543209,
                      0.4629629629629628
                    ],
                    "fixed_trial_seed": 299,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 283,
                    "mean_pp": 0.3086419753086419,
                    "person_seed_pp": [
                      [
                        -2.0833333333333335,
                        3.125
                      ],
                      [
                        -3.8194444444444446,
                        2.4305555555555554
                      ],
                      [
                        4.861111111111111,
                        0.3472222222222222
                      ],
                      [
                        -3.125,
                        1.7361111111111112
                      ],
                      [
                        1.3888888888888888,
                        -1.0416666666666667
                      ],
                      [
                        2.0833333333333335,
                        3.125
                      ],
                      [
                        0.3472222222222222,
                        -4.513888888888889
                      ],
                      [
                        1.7361111111111112,
                        0.0
                      ],
                      [
                        0.0,
                        -1.0416666666666667
                      ]
                    ],
                    "right": "HalfTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.9097222222222223,
                      -2.604166666666667,
                      -2.6041666666666665,
                      0.6944444444444445,
                      1.7361111111111112,
                      -5.034722222222222,
                      0.3472222222222223,
                      -1.5625,
                      1.2152777777777777
                    ],
                    "by_seed_pp": [
                      -0.8873456790123456,
                      -0.42438271604938266
                    ],
                    "fixed_trial_seed": 281,
                    "harmed": 1,
                    "left": "HalfTime",
                    "lost_trial_seed": 315,
                    "mean_pp": -0.6558641975308642,
                    "person_seed_pp": [
                      [
                        2.7777777777777777,
                        1.0416666666666667
                      ],
                      [
                        -2.0833333333333335,
                        -3.125
                      ],
                      [
                        -2.4305555555555554,
                        -2.7777777777777777
                      ],
                      [
                        2.0833333333333335,
                        -0.6944444444444444
                      ],
                      [
                        0.6944444444444444,
                        2.7777777777777777
                      ],
                      [
                        -8.680555555555555,
                        -1.3888888888888888
                      ],
                      [
                        2.0833333333333335,
                        -1.3888888888888888
                      ],
                      [
                        -3.8194444444444446,
                        0.6944444444444444
                      ],
                      [
                        1.3888888888888888,
                        1.0416666666666667
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  }
                },
                "TwoEven": {
                  "candidate_control": {
                    "by_person_pp": [
                      -1.388888888888889,
                      3.819444444444444,
                      1.2152777777777777,
                      3.8194444444444446,
                      -1.9097222222222219,
                      -0.5208333333333333,
                      0.17361111111111116,
                      0.1736111111111111,
                      2.430555555555556
                    ],
                    "by_seed_pp": [
                      0.27006172839506176,
                      1.4660493827160495
                    ],
                    "fixed_trial_seed": 360,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 315,
                    "mean_pp": 0.8680555555555556,
                    "person_seed_pp": [
                      [
                        -4.513888888888889,
                        1.7361111111111112
                      ],
                      [
                        2.7777777777777777,
                        4.861111111111111
                      ],
                      [
                        2.4305555555555554,
                        0.0
                      ],
                      [
                        3.4722222222222223,
                        4.166666666666667
                      ],
                      [
                        -4.861111111111111,
                        1.0416666666666667
                      ],
                      [
                        -2.4305555555555554,
                        1.3888888888888888
                      ],
                      [
                        2.0833333333333335,
                        -1.7361111111111112
                      ],
                      [
                        -0.3472222222222222,
                        0.6944444444444444
                      ],
                      [
                        3.8194444444444446,
                        1.0416666666666667
                      ]
                    ],
                    "right": "TwoEven",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      3.819444444444444,
                      -7.118055555555555,
                      -1.2152777777777777,
                      -3.8194444444444446,
                      3.8194444444444446,
                      -1.9097222222222223,
                      -1.9097222222222223,
                      -0.8680555555555556,
                      -1.7361111111111112
                    ],
                    "by_seed_pp": [
                      -1.0030864197530864,
                      -1.4274691358024691
                    ],
                    "fixed_trial_seed": 311,
                    "harmed": 1,
                    "left": "TwoEven",
                    "lost_trial_seed": 374,
                    "mean_pp": -1.2152777777777777,
                    "person_seed_pp": [
                      [
                        5.208333333333333,
                        2.4305555555555554
                      ],
                      [
                        -8.680555555555555,
                        -5.555555555555555
                      ],
                      [
                        0.0,
                        -2.4305555555555554
                      ],
                      [
                        -4.513888888888889,
                        -3.125
                      ],
                      [
                        6.944444444444445,
                        0.6944444444444444
                      ],
                      [
                        -4.166666666666667,
                        0.3472222222222222
                      ],
                      [
                        0.3472222222222222,
                        -4.166666666666667
                      ],
                      [
                        -1.7361111111111112,
                        0.0
                      ],
                      [
                        -2.4305555555555554,
                        -1.0416666666666667
                      ]
                    ],
                    "right": "PairCE",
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
                  "HalfTime": {
                    "selected": {
                      "gradient_l2": 22.164138952891033,
                      "train_acc": 0.9297101449275362,
                      "train_loss": 1.837599754333496,
                      "val_acc": 0.8726053639846743,
                      "val_ce_original": 0.46385886147618294
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.523502728674146,
                        "train_acc": 0.5435990338164252,
                        "train_loss": 4.849055521686872,
                        "val_acc": 0.46187739463601535,
                        "val_ce_original": 1.3254293461640676
                      },
                      "11-20": {
                        "gradient_l2": 15.218229039510094,
                        "train_acc": 0.7482608695652173,
                        "train_loss": 3.8736199259758,
                        "val_acc": 0.685919540229885,
                        "val_ce_original": 1.0265099830097622
                      },
                      "21-30": {
                        "gradient_l2": 17.88055115275913,
                        "train_acc": 0.816304347826087,
                        "train_loss": 3.242079126172596,
                        "val_acc": 0.76044061302682,
                        "val_ce_original": 0.7800539003478157
                      },
                      "81-90": {
                        "gradient_l2": 22.402911721335514,
                        "train_acc": 0.9205314009661836,
                        "train_loss": 1.8749595103992354,
                        "val_acc": 0.8296934865900383,
                        "val_ce_original": 0.48800391244391594
                      },
                      "91-100": {
                        "gradient_l2": 22.231905571619667,
                        "train_acc": 0.9293961352657004,
                        "train_loss": 1.7686330700914066,
                        "val_acc": 0.8340996168582374,
                        "val_ce_original": 0.46900866871906655
                      }
                    }
                  },
                  "LagPair": {
                    "selected": {
                      "gradient_l2": 26.805400954352486,
                      "train_acc": 0.9362318840579709,
                      "train_loss": 1.7480593216088083,
                      "val_acc": 0.8706896551724137,
                      "val_ce_original": 0.4676900092098448
                    },
                    "selected_epoch_median": 96.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.249790906906128,
                        "train_acc": 0.5521739130434783,
                        "train_loss": 4.8043746587302945,
                        "val_acc": 0.45756704980842916,
                        "val_ce_original": 1.330603340599272
                      },
                      "11-20": {
                        "gradient_l2": 19.33108341428969,
                        "train_acc": 0.7587681159420289,
                        "train_loss": 3.757103798786799,
                        "val_acc": 0.6950191570881228,
                        "val_ce_original": 1.010472008917067
                      },
                      "21-30": {
                        "gradient_l2": 22.520487223731145,
                        "train_acc": 0.8252173913043479,
                        "train_loss": 3.1233358641465503,
                        "val_acc": 0.7707854406130268,
                        "val_ce_original": 0.7525402377049129
                      },
                      "81-90": {
                        "gradient_l2": 26.8411708884769,
                        "train_acc": 0.9274396135265701,
                        "train_loss": 1.774592929912938,
                        "val_acc": 0.8283524904214559,
                        "val_ce_original": 0.488414960520135
                      },
                      "91-100": {
                        "gradient_l2": 25.792172712749903,
                        "train_acc": 0.9357487922705313,
                        "train_loss": 1.6581850190129546,
                        "val_acc": 0.8344827586206895,
                        "val_ce_original": 0.47014639021621807
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 28.799808343251545,
                      "train_acc": 0.911111111111111,
                      "train_loss": 1.8100595581862662,
                      "val_acc": 0.8745210727969348,
                      "val_ce_original": 0.45952577806181377
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.703693050808377,
                        "train_acc": 0.5506280193236717,
                        "train_loss": 4.820969931615724,
                        "val_acc": 0.4102490421455938,
                        "val_ce_original": 1.3534169885847305
                      },
                      "11-20": {
                        "gradient_l2": 20.15998233689202,
                        "train_acc": 0.7511352657004831,
                        "train_loss": 3.804405289557245,
                        "val_acc": 0.6921455938697316,
                        "val_ce_original": 1.0485090729263091
                      },
                      "21-30": {
                        "gradient_l2": 23.58747945361667,
                        "train_acc": 0.8164734299516909,
                        "train_loss": 3.179394904441304,
                        "val_acc": 0.7729885057471264,
                        "val_ce_original": 0.7594601588116752
                      },
                      "81-90": {
                        "gradient_l2": 30.111927435133193,
                        "train_acc": 0.9152898550724637,
                        "train_loss": 1.8776680600312021,
                        "val_acc": 0.8338122605363983,
                        "val_ce_original": 0.49079518044988313
                      },
                      "91-100": {
                        "gradient_l2": 28.729450792736472,
                        "train_acc": 0.9257004830917874,
                        "train_loss": 1.7608014490041466,
                        "val_acc": 0.8386973180076629,
                        "val_ce_original": 0.47631433995233646
                      }
                    }
                  },
                  "TwoEven": {
                    "selected": {
                      "gradient_l2": 18.38866874906752,
                      "train_acc": 0.9282608695652174,
                      "train_loss": 1.7840338663922415,
                      "val_acc": 0.8716475095785441,
                      "val_ce_original": 0.4896089711950885
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.533008919821846,
                        "train_acc": 0.5521739130434782,
                        "train_loss": 4.794580106271638,
                        "val_acc": 0.4512452107279693,
                        "val_ce_original": 1.3186424831549326
                      },
                      "11-20": {
                        "gradient_l2": 16.84284329414368,
                        "train_acc": 0.760096618357488,
                        "train_loss": 3.7183194604184897,
                        "val_acc": 0.6847701149425288,
                        "val_ce_original": 0.9883416059944365
                      },
                      "21-30": {
                        "gradient_l2": 17.947474744584824,
                        "train_acc": 0.8279951690821256,
                        "train_loss": 3.066768848564889,
                        "val_acc": 0.7675287356321839,
                        "val_ce_original": 0.7418722437487708
                      },
                      "81-90": {
                        "gradient_l2": 18.199178671836854,
                        "train_acc": 0.9317632850241545,
                        "train_loss": 1.7256022948357792,
                        "val_acc": 0.8227011494252873,
                        "val_ce_original": 0.5141133926808834
                      },
                      "91-100": {
                        "gradient_l2": 18.006535138024223,
                        "train_acc": 0.9381642512077294,
                        "train_loss": 1.625870931479666,
                        "val_acc": 0.8290229885057472,
                        "val_ce_original": 0.49685143633849094
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -19.82447083118224,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "HalfTime": {
                  "accuracy_pp": 75.15432098765433,
                  "kappa": 0.6687242798353908,
                  "macro_f1": 0.7494893131890197,
                  "nll": 0.6522089876976342,
                  "parameters": 9284,
                  "recall": [
                    0.7862654320987656,
                    0.7901234567901236,
                    0.7191358024691358,
                    0.7106481481481481
                  ]
                },
                "LagPair": {
                  "accuracy_pp": 75.46296296296296,
                  "kappa": 0.6728395061728396,
                  "macro_f1": 0.7525251225937143,
                  "nll": 0.653046930018833,
                  "parameters": 9284,
                  "recall": [
                    0.8117283950617282,
                    0.7677469135802469,
                    0.7245370370370371,
                    0.7145061728395062
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 75.81018518518518,
                  "kappa": 0.6774691358024693,
                  "macro_f1": 0.7557598013656935,
                  "nll": 0.6348187408550622,
                  "parameters": 7748,
                  "recall": [
                    0.8070987654320989,
                    0.7739197530864198,
                    0.73070987654321,
                    0.7206790123456791
                  ]
                },
                "TwoEven": {
                  "accuracy_pp": 74.5949074074074,
                  "kappa": 0.6612654320987654,
                  "macro_f1": 0.7438482735563748,
                  "nll": 0.6751445242436626,
                  "parameters": 9284,
                  "recall": [
                    0.7816358024691358,
                    0.7592592592592592,
                    0.7299382716049382,
                    0.7129629629629631
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "by_test_session": {
                "3test": {
                  "accuracy_pp": {
                    "HalfTime": 82.91666666666667,
                    "LagPair": 83.10185185185185,
                    "PairCE": 81.94444444444444,
                    "TwoEven": 81.875
                  },
                  "by_person_pp": {
                    "HalfTime": [
                      75.0,
                      75.0,
                      80.3125,
                      88.75,
                      97.1875,
                      78.4375,
                      88.75,
                      88.75,
                      74.0625
                    ],
                    "LagPair": [
                      77.49999999999999,
                      72.91666666666666,
                      79.06249999999999,
                      89.68750000000001,
                      97.81249999999999,
                      79.6875,
                      89.68750000000001,
                      88.125,
                      73.4375
                    ],
                    "PairCE": [
                      74.6875,
                      71.24999999999999,
                      79.0625,
                      89.68750000000001,
                      97.1875,
                      79.6875,
                      88.12500000000001,
                      88.125,
                      69.68749999999999
                    ],
                    "TwoEven": [
                      75.0,
                      72.50000000000001,
                      78.75,
                      89.0625,
                      96.875,
                      77.1875,
                      89.0625,
                      86.875,
                      71.5625
                    ]
                  },
                  "trials_by_person": [
                    160,
                    120,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                },
                "4test": {
                  "accuracy_pp": {
                    "HalfTime": 80.79861111111111,
                    "LagPair": 79.86111111111111,
                    "PairCE": 80.24305555555556,
                    "TwoEven": 78.85416666666667
                  },
                  "by_person_pp": {
                    "HalfTime": [
                      66.5625,
                      70.9375,
                      84.0625,
                      84.0625,
                      94.68749999999999,
                      81.875,
                      88.125,
                      91.875,
                      65.0
                    ],
                    "LagPair": [
                      68.125,
                      67.5,
                      81.87500000000001,
                      81.87500000000001,
                      95.3125,
                      80.0,
                      87.5,
                      92.1875,
                      64.375
                    ],
                    "PairCE": [
                      70.3125,
                      67.1875,
                      82.1875,
                      82.5,
                      94.6875,
                      79.06249999999999,
                      88.125,
                      92.5,
                      65.625
                    ],
                    "TwoEven": [
                      66.25,
                      66.875,
                      80.3125,
                      81.25,
                      94.37500000000001,
                      78.75,
                      87.8125,
                      92.1875,
                      61.87499999999999
                    ]
                  },
                  "trials_by_person": [
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160,
                    160
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  0.3125,
                  0.8928571428571429,
                  -0.15625,
                  -0.3125,
                  0.625,
                  0.46875,
                  0.46875,
                  -0.15625,
                  1.25
                ],
                "by_seed_pp": [
                  -0.20833333333333334,
                  0.9623015873015872
                ],
                "fixed_trial_seed": 230,
                "harmed": 0,
                "left": "LagPair",
                "lost_trial_seed": 209,
                "mean_pp": 0.376984126984127,
                "person_seed_pp": [
                  [
                    -0.9375,
                    1.5625
                  ],
                  [
                    0.0,
                    1.7857142857142858
                  ],
                  [
                    0.3125,
                    -0.625
                  ],
                  [
                    0.3125,
                    -0.9375
                  ],
                  [
                    1.25,
                    0.0
                  ],
                  [
                    -0.9375,
                    1.875
                  ],
                  [
                    0.0,
                    0.9375
                  ],
                  [
                    -0.3125,
                    0.0
                  ],
                  [
                    -1.5625,
                    4.0625
                  ]
                ],
                "right": "PairCE",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "HalfTime": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.03125,
                      -2.857142857142857,
                      -1.71875,
                      -0.625,
                      0.625,
                      -0.3125,
                      0.15625,
                      -0.15625,
                      -0.625
                    ],
                    "by_seed_pp": [
                      -0.4861111111111111,
                      -0.28769841269841273
                    ],
                    "fixed_trial_seed": 209,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 229,
                    "mean_pp": -0.3869047619047619,
                    "person_seed_pp": [
                      [
                        3.125,
                        0.9375
                      ],
                      [
                        -5.0,
                        -0.7142857142857143
                      ],
                      [
                        0.0,
                        -3.4375
                      ],
                      [
                        -2.1875,
                        0.9375
                      ],
                      [
                        0.9375,
                        0.3125
                      ],
                      [
                        -1.25,
                        0.625
                      ],
                      [
                        0.3125,
                        0.0
                      ],
                      [
                        0.0,
                        -0.3125
                      ],
                      [
                        -0.3125,
                        -0.9375
                      ]
                    ],
                    "right": "HalfTime",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.71875,
                      3.75,
                      1.5625,
                      0.3125,
                      0.0,
                      0.78125,
                      0.3125,
                      0.0,
                      1.875
                    ],
                    "by_seed_pp": [
                      0.2777777777777778,
                      1.25
                    ],
                    "fixed_trial_seed": 253,
                    "harmed": 0,
                    "left": "HalfTime",
                    "lost_trial_seed": 212,
                    "mean_pp": 0.7638888888888888,
                    "person_seed_pp": [
                      [
                        -4.0625,
                        0.625
                      ],
                      [
                        5.0,
                        2.5
                      ],
                      [
                        0.3125,
                        2.8125
                      ],
                      [
                        2.5,
                        -1.875
                      ],
                      [
                        0.3125,
                        -0.3125
                      ],
                      [
                        0.3125,
                        1.25
                      ],
                      [
                        -0.3125,
                        0.9375
                      ],
                      [
                        -0.3125,
                        0.3125
                      ],
                      [
                        -1.25,
                        5.0
                      ]
                    ],
                    "right": "PairCE",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  }
                },
                "TwoEven": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.1875,
                      0.5357142857142857,
                      0.9375,
                      0.625,
                      0.9375,
                      1.875,
                      0.15625,
                      0.625,
                      2.1875
                    ],
                    "by_seed_pp": [
                      1.1160714285714286,
                      1.121031746031746
                    ],
                    "fixed_trial_seed": 279,
                    "harmed": 0,
                    "left": "LagPair",
                    "lost_trial_seed": 215,
                    "mean_pp": 1.1185515873015872,
                    "person_seed_pp": [
                      [
                        2.5,
                        1.875
                      ],
                      [
                        0.35714285714285715,
                        0.7142857142857143
                      ],
                      [
                        3.125,
                        -1.25
                      ],
                      [
                        0.625,
                        0.625
                      ],
                      [
                        1.5625,
                        0.3125
                      ],
                      [
                        1.5625,
                        2.1875
                      ],
                      [
                        0.0,
                        0.3125
                      ],
                      [
                        0.625,
                        0.625
                      ],
                      [
                        -0.3125,
                        4.6875
                      ]
                    ],
                    "right": "TwoEven",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.875,
                      0.3571428571428571,
                      -1.09375,
                      -0.9375,
                      -0.3125,
                      -1.40625,
                      0.3125,
                      -0.78125,
                      -0.9375
                    ],
                    "by_seed_pp": [
                      -1.3244047619047619,
                      -0.15873015873015872
                    ],
                    "fixed_trial_seed": 216,
                    "harmed": 0,
                    "left": "TwoEven",
                    "lost_trial_seed": 259,
                    "mean_pp": -0.7415674603174602,
                    "person_seed_pp": [
                      [
                        -3.4375,
                        -0.3125
                      ],
                      [
                        -0.35714285714285715,
                        1.0714285714285714
                      ],
                      [
                        -2.8125,
                        0.625
                      ],
                      [
                        -0.3125,
                        -1.5625
                      ],
                      [
                        -0.3125,
                        -0.3125
                      ],
                      [
                        -2.5,
                        -0.3125
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        -0.9375,
                        -0.625
                      ],
                      [
                        -1.25,
                        -0.625
                      ]
                    ],
                    "right": "PairCE",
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
                  "HalfTime": {
                    "selected": {
                      "gradient_l2": 8.21081100569831,
                      "train_acc": 0.8548806517556518,
                      "train_loss": 1.6934595992167791,
                      "val_acc": 0.8006403318903319,
                      "val_ce_original": 0.5222278535366058
                    },
                    "selected_epoch_median": 71.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.263163619571262,
                        "train_acc": 0.7265776815776817,
                        "train_loss": 2.3762993977687974,
                        "val_acc": 0.6448839586339585,
                        "val_ce_original": 0.6628921601507399
                      },
                      "11-20": {
                        "gradient_l2": 8.224316599633958,
                        "train_acc": 0.7991223244348244,
                        "train_loss": 2.051086787382762,
                        "val_acc": 0.7256463443963443,
                        "val_ce_original": 0.5638295410407914
                      },
                      "21-30": {
                        "gradient_l2": 8.222591196166142,
                        "train_acc": 0.8214687800625301,
                        "train_loss": 1.910329571984432,
                        "val_acc": 0.7441173641173641,
                        "val_ce_original": 0.5310773313459424
                      },
                      "81-90": {
                        "gradient_l2": 7.567549416753981,
                        "train_acc": 0.8721646524771525,
                        "train_loss": 1.5940116516859442,
                        "val_acc": 0.7572847522847523,
                        "val_ce_original": 0.5308183227148321
                      },
                      "91-100": {
                        "gradient_l2": 7.773124739858839,
                        "train_acc": 0.8771037006974507,
                        "train_loss": 1.5688192723857033,
                        "val_acc": 0.7579292929292929,
                        "val_ce_original": 0.5348742501189312
                      }
                    }
                  },
                  "LagPair": {
                    "selected": {
                      "gradient_l2": 9.545354101392958,
                      "train_acc": 0.8538525132275132,
                      "train_loss": 1.6885667981924835,
                      "val_acc": 0.8066378066378066,
                      "val_ce_original": 0.5205914705163903
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 9.662871286604139,
                        "train_acc": 0.7324532527657527,
                        "train_loss": 2.346302610768212,
                        "val_acc": 0.6450601250601249,
                        "val_ce_original": 0.6632870800793171
                      },
                      "11-20": {
                        "gradient_l2": 8.987339353561403,
                        "train_acc": 0.8058711369648869,
                        "train_loss": 2.0080729401994635,
                        "val_acc": 0.7295517676767677,
                        "val_ce_original": 0.5623807979954614
                      },
                      "21-30": {
                        "gradient_l2": 9.063219941986931,
                        "train_acc": 0.8273393909331408,
                        "train_loss": 1.8607498629225623,
                        "val_acc": 0.7470328282828282,
                        "val_ce_original": 0.5341491920666563
                      },
                      "81-90": {
                        "gradient_l2": 7.98421220779419,
                        "train_acc": 0.8768083363395864,
                        "train_loss": 1.5339887977198319,
                        "val_acc": 0.754148027898028,
                        "val_ce_original": 0.5420595014674796
                      },
                      "91-100": {
                        "gradient_l2": 8.093363597657945,
                        "train_acc": 0.8836127645502645,
                        "train_loss": 1.5078094207412667,
                        "val_acc": 0.7554659692159693,
                        "val_ce_original": 0.5415334575292137
                      }
                    }
                  },
                  "PairCE": {
                    "selected": {
                      "gradient_l2": 9.039547284444174,
                      "train_acc": 0.8459821428571428,
                      "train_loss": 1.7259242712347596,
                      "val_acc": 0.8071939634439634,
                      "val_ce_original": 0.49808500293228364
                    },
                    "selected_epoch_median": 74.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.94533687432607,
                        "train_acc": 0.7388603294853295,
                        "train_loss": 2.321811585713316,
                        "val_acc": 0.613558201058201,
                        "val_ce_original": 0.6791618628634346
                      },
                      "11-20": {
                        "gradient_l2": 10.312567228741118,
                        "train_acc": 0.8079806998556999,
                        "train_loss": 1.992185118595759,
                        "val_acc": 0.7359066859066858,
                        "val_ce_original": 0.5636158110366927
                      },
                      "21-30": {
                        "gradient_l2": 10.277118160989549,
                        "train_acc": 0.8268048791486291,
                        "train_loss": 1.8721346902405773,
                        "val_acc": 0.751196188071188,
                        "val_ce_original": 0.5302466721998321
                      },
                      "81-90": {
                        "gradient_l2": 9.134140369627211,
                        "train_acc": 0.8641892887205387,
                        "train_loss": 1.6244902608019336,
                        "val_acc": 0.758606301106301,
                        "val_ce_original": 0.5301488599429527
                      },
                      "91-100": {
                        "gradient_l2": 9.15960332552592,
                        "train_acc": 0.8684849987974989,
                        "train_loss": 1.6020235817741466,
                        "val_acc": 0.7565328884078885,
                        "val_ce_original": 0.5348463067991865
                      }
                    }
                  },
                  "TwoEven": {
                    "selected": {
                      "gradient_l2": 7.7358179622226295,
                      "train_acc": 0.8392503908128908,
                      "train_loss": 1.7593414651023016,
                      "val_acc": 0.7937920875420875,
                      "val_ce_original": 0.5245039997001489
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 8.65953907966614,
                        "train_acc": 0.7221363185425685,
                        "train_loss": 2.378352646584864,
                        "val_acc": 0.6497342472342472,
                        "val_ce_original": 0.657560257282522
                      },
                      "11-20": {
                        "gradient_l2": 8.051881318622165,
                        "train_acc": 0.7921726942039442,
                        "train_loss": 2.06604516810841,
                        "val_acc": 0.7234048821548821,
                        "val_ce_original": 0.5664829867581527
                      },
                      "21-30": {
                        "gradient_l2": 8.124802403979832,
                        "train_acc": 0.8124406265031264,
                        "train_loss": 1.9392214361605822,
                        "val_acc": 0.7350919913419912,
                        "val_ce_original": 0.5415679498265187
                      },
                      "81-90": {
                        "gradient_l2": 7.5826926734712385,
                        "train_acc": 0.8624537788600288,
                        "train_loss": 1.6531398986224777,
                        "val_acc": 0.7434514790764791,
                        "val_ce_original": 0.5459605447947977
                      },
                      "91-100": {
                        "gradient_l2": 7.7597424321704445,
                        "train_acc": 0.8647651364838865,
                        "train_loss": 1.638744520550525,
                        "val_acc": 0.7456664862914862,
                        "val_ce_original": 0.5495412601364983
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -5.811841627315656,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "HalfTime": {
                  "accuracy_pp": 81.82539682539682,
                  "kappa": 0.6365079365079366,
                  "macro_f1": 0.8174936706881883,
                  "nll": 0.39057551013883907,
                  "parameters": 5826,
                  "recall": [
                    0.8107142857142858,
                    0.825793650793651
                  ]
                },
                "LagPair": {
                  "accuracy_pp": 81.43849206349206,
                  "kappa": 0.6287698412698413,
                  "macro_f1": 0.813877700758094,
                  "nll": 0.40844047819051843,
                  "parameters": 5826,
                  "recall": [
                    0.8169146825396825,
                    0.8118551587301588
                  ]
                },
                "PairCE": {
                  "accuracy_pp": 81.06150793650794,
                  "kappa": 0.6212301587301587,
                  "macro_f1": 0.8100195852543935,
                  "nll": 0.40677528745282077,
                  "parameters": 5506,
                  "recall": [
                    0.820734126984127,
                    0.8004960317460317
                  ]
                },
                "TwoEven": {
                  "accuracy_pp": 80.31994047619047,
                  "kappa": 0.6063988095238094,
                  "macro_f1": 0.8016582419225355,
                  "nll": 0.4233892280699387,
                  "parameters": 5826,
                  "recall": [
                    0.8007936507936507,
                    0.8056051587301589
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 0.014880952380952384,
          "fit_count": 144,
          "fit_seal_sha256": "3592fc61ed3621f1ad03d1c7634517cbd588efb5f1dbbd11f26d55bf8ec99a77",
          "hosts_sha256": "70a1b0ad4285290f6c250ad8eb701f00e964138ddb39635f749976992c7fc6b8",
          "intake_proof": {
            "analysis_receipt_sha256": "b2ee8656028724a4d4660f201fd2636b2a0acfdea262132bf3acada021e31342",
            "artifact_manifest_sha256": "b6ca90fd416c68c12f38b58ac2c38ae0ee6305e2420eca6fca46b7c7eafcfc75",
            "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
            "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx",
            "transfer_bytes": 81284467,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "protocol": "co",
          "round_id": "mvcnet-md5-colag-v1",
          "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "LagPair",
              "outer": 0,
              "primary_acc_ties": 23,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 99,
              "seed": 0,
              "source_only_shadow_epoch": 93,
              "task_id": "fit-LagPair-BNCI2014004-seed0-outer0"
            },
            {
              "arm": "LagPair",
              "outer": 1,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 7,
              "primary_epoch": 48,
              "seed": 0,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-LagPair-BNCI2014004-seed0-outer1"
            },
            {
              "arm": "PairCE",
              "outer": 4,
              "primary_acc_ties": 12,
              "primary_ce_tiebreaks": 8,
              "primary_epoch": 90,
              "seed": 0,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-PairCE-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "HalfTime",
              "outer": 4,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 76,
              "seed": 0,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-HalfTime-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "LagPair",
              "outer": 6,
              "primary_acc_ties": 22,
              "primary_ce_tiebreaks": 6,
              "primary_epoch": 81,
              "seed": 0,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-LagPair-BNCI2014004-seed0-outer6"
            },
            {
              "arm": "TwoEven",
              "outer": 1,
              "primary_acc_ties": 8,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 38,
              "seed": 1,
              "source_only_shadow_epoch": 59,
              "task_id": "fit-TwoEven-BNCI2014004-seed1-outer1"
            },
            {
              "arm": "LagPair",
              "outer": 3,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 29,
              "seed": 1,
              "source_only_shadow_epoch": 39,
              "task_id": "fit-LagPair-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "PairCE",
              "outer": 3,
              "primary_acc_ties": 19,
              "primary_ce_tiebreaks": 9,
              "primary_epoch": 77,
              "seed": 1,
              "source_only_shadow_epoch": 98,
              "task_id": "fit-PairCE-BNCI2014004-seed1-outer3"
            },
            {
              "arm": "HalfTime",
              "outer": 4,
              "primary_acc_ties": 11,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 68,
              "seed": 1,
              "source_only_shadow_epoch": 84,
              "task_id": "fit-HalfTime-BNCI2014004-seed1-outer4"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-colag-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-colag-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-colag-v1",
      "round_id": "mvcnet-md5-colag-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_colag_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-30T05:09:56.933623+00:00",
        "round_id": "mvcnet-md5-colag-v1",
        "run_prefix": "2026-12-30_mvcnet_colag_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T05:13:13.411361+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T05:14:05.805218+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T05:15:08.038960+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
                "execution_seconds": 59.04550623893738,
                "queue_seconds": 0.8174855709075928,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.86299180984497
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T05:45:53.770776+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
                "execution_seconds": 1635.0849232673645,
                "queue_seconds": 2.551379442214966,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1637.6363027095795
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T05:58:49.632834+00:00",
            "result": {
              "analysis_receipt_sha256": "b2ee8656028724a4d4660f201fd2636b2a0acfdea262132bf3acada021e31342",
              "artifact_manifest_sha256": "b6ca90fd416c68c12f38b58ac2c38ae0ee6305e2420eca6fca46b7c7eafcfc75",
              "contract_sha256": "ae4913de48fb76ab7fa4a2476ac3de1d3491eda04f2885ea3b4f52a8f5326dd1",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_colag_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_colag_lab10-tx",
              "transfer_bytes": 81284467,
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
          "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
          "datasets": {
            "BNCI2014001": {
              "by_test_session": {
                "1test": {
                  "accuracy_pp": {
                    "FullFine": 67.66975308641975,
                    "FullWide": 67.28395061728395,
                    "TaskFine": 73.53395061728395,
                    "TaskWide": 71.08410493827161
                  },
                  "by_person_pp": {
                    "FullFine": [
                      76.21527777777779,
                      43.576388888888886,
                      88.19444444444444,
                      59.72222222222222,
                      65.625,
                      57.46527777777778,
                      63.71527777777778,
                      75.34722222222221,
                      79.16666666666666
                    ],
                    "FullWide": [
                      78.47222222222221,
                      48.263888888888886,
                      88.88888888888889,
                      52.43055555555556,
                      63.888888888888886,
                      56.770833333333336,
                      60.59027777777777,
                      78.29861111111111,
                      77.95138888888889
                    ],
                    "TaskFine": [
                      82.46527777777779,
                      51.04166666666667,
                      92.1875,
                      68.75,
                      66.84027777777777,
                      65.45138888888889,
                      72.22222222222221,
                      78.64583333333334,
                      84.20138888888889
                    ],
                    "TaskWide": [
                      82.11805555555556,
                      44.96527777777778,
                      90.79861111111111,
                      61.45833333333333,
                      66.49305555555556,
                      60.763888888888886,
                      72.56944444444444,
                      78.64583333333334,
                      81.94444444444444
                    ]
                  },
                  "trials_by_person": [
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288,
                    288
                  ]
                }
              },
              "candidate_reference": {
                "by_person_pp": [
                  6.25,
                  7.465277777777778,
                  3.993055555555556,
                  9.027777777777779,
                  1.2152777777777777,
                  7.986111111111111,
                  8.506944444444445,
                  3.2986111111111107,
                  5.034722222222222
                ],
                "by_seed_pp": [
                  7.75462962962963,
                  3.973765432098765
                ],
                "fixed_trial_seed": 654,
                "harmed": 0,
                "left": "TaskFine",
                "lost_trial_seed": 350,
                "mean_pp": 5.864197530864198,
                "person_seed_pp": [
                  [
                    9.722222222222221,
                    2.7777777777777777
                  ],
                  [
                    8.680555555555555,
                    6.25
                  ],
                  [
                    4.166666666666667,
                    3.8194444444444446
                  ],
                  [
                    7.986111111111111,
                    10.069444444444445
                  ],
                  [
                    2.4305555555555554,
                    0.0
                  ],
                  [
                    6.25,
                    9.722222222222221
                  ],
                  [
                    18.055555555555557,
                    -1.0416666666666667
                  ],
                  [
                    5.208333333333333,
                    1.3888888888888888
                  ],
                  [
                    7.291666666666667,
                    2.7777777777777777
                  ]
                ],
                "right": "FullFine",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "FullWide": {
                  "candidate_control": {
                    "by_person_pp": [
                      3.993055555555556,
                      2.7777777777777777,
                      3.298611111111111,
                      16.319444444444443,
                      2.951388888888889,
                      8.680555555555555,
                      11.631944444444445,
                      0.3472222222222222,
                      6.25
                    ],
                    "by_seed_pp": [
                      7.137345679012346,
                      5.362654320987654
                    ],
                    "fixed_trial_seed": 658,
                    "harmed": 0,
                    "left": "TaskFine",
                    "lost_trial_seed": 334,
                    "mean_pp": 6.25,
                    "person_seed_pp": [
                      [
                        3.8194444444444446,
                        4.166666666666667
                      ],
                      [
                        -1.0416666666666667,
                        6.597222222222222
                      ],
                      [
                        3.4722222222222223,
                        3.125
                      ],
                      [
                        15.625,
                        17.01388888888889
                      ],
                      [
                        5.555555555555555,
                        0.3472222222222222
                      ],
                      [
                        10.416666666666666,
                        6.944444444444445
                      ],
                      [
                        15.625,
                        7.638888888888889
                      ],
                      [
                        1.3888888888888888,
                        -0.6944444444444444
                      ],
                      [
                        9.375,
                        3.125
                      ]
                    ],
                    "right": "FullWide",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.2569444444444446,
                      4.6875,
                      0.6944444444444444,
                      -7.291666666666667,
                      -1.7361111111111112,
                      -0.6944444444444446,
                      -3.125,
                      2.9513888888888893,
                      -1.215277777777778
                    ],
                    "by_seed_pp": [
                      0.6172839506172837,
                      -1.3888888888888886
                    ],
                    "fixed_trial_seed": 444,
                    "harmed": 1,
                    "left": "FullWide",
                    "lost_trial_seed": 464,
                    "mean_pp": -0.38580246913580246,
                    "person_seed_pp": [
                      [
                        5.902777777777778,
                        -1.3888888888888888
                      ],
                      [
                        9.722222222222221,
                        -0.3472222222222222
                      ],
                      [
                        0.6944444444444444,
                        0.6944444444444444
                      ],
                      [
                        -7.638888888888889,
                        -6.944444444444445
                      ],
                      [
                        -3.125,
                        -0.3472222222222222
                      ],
                      [
                        -4.166666666666667,
                        2.7777777777777777
                      ],
                      [
                        2.4305555555555554,
                        -8.680555555555555
                      ],
                      [
                        3.8194444444444446,
                        2.0833333333333335
                      ],
                      [
                        -2.0833333333333335,
                        -0.3472222222222222
                      ]
                    ],
                    "right": "FullFine",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  }
                },
                "TaskWide": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.3472222222222221,
                      6.076388888888889,
                      1.3888888888888888,
                      7.291666666666666,
                      0.3472222222222223,
                      4.6875,
                      -0.3472222222222223,
                      0.0,
                      2.2569444444444446
                    ],
                    "by_seed_pp": [
                      3.8194444444444446,
                      1.0802469135802468
                    ],
                    "fixed_trial_seed": 454,
                    "harmed": 0,
                    "left": "TaskFine",
                    "lost_trial_seed": 327,
                    "mean_pp": 2.449845679012346,
                    "person_seed_pp": [
                      [
                        2.4305555555555554,
                        -1.7361111111111112
                      ],
                      [
                        4.513888888888889,
                        7.638888888888889
                      ],
                      [
                        1.7361111111111112,
                        1.0416666666666667
                      ],
                      [
                        11.11111111111111,
                        3.4722222222222223
                      ],
                      [
                        3.4722222222222223,
                        -2.7777777777777777
                      ],
                      [
                        6.25,
                        3.125
                      ],
                      [
                        2.7777777777777777,
                        -3.4722222222222223
                      ],
                      [
                        0.3472222222222222,
                        -0.3472222222222222
                      ],
                      [
                        1.7361111111111112,
                        2.7777777777777777
                      ]
                    ],
                    "right": "TaskWide",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      5.902777777777779,
                      1.388888888888889,
                      2.6041666666666665,
                      1.7361111111111112,
                      0.8680555555555555,
                      3.298611111111111,
                      8.854166666666668,
                      3.2986111111111107,
                      2.7777777777777777
                    ],
                    "by_seed_pp": [
                      3.935185185185185,
                      2.8935185185185186
                    ],
                    "fixed_trial_seed": 622,
                    "harmed": 0,
                    "left": "TaskWide",
                    "lost_trial_seed": 445,
                    "mean_pp": 3.4143518518518525,
                    "person_seed_pp": [
                      [
                        7.291666666666667,
                        4.513888888888889
                      ],
                      [
                        4.166666666666667,
                        -1.3888888888888888
                      ],
                      [
                        2.4305555555555554,
                        2.7777777777777777
                      ],
                      [
                        -3.125,
                        6.597222222222222
                      ],
                      [
                        -1.0416666666666667,
                        2.7777777777777777
                      ],
                      [
                        0.0,
                        6.597222222222222
                      ],
                      [
                        15.277777777777779,
                        2.4305555555555554
                      ],
                      [
                        4.861111111111111,
                        1.7361111111111112
                      ],
                      [
                        5.555555555555555,
                        0.0
                      ]
                    ],
                    "right": "FullFine",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "FullFine": {
                    "selected": {
                      "gradient_l2": 26.4375565316942,
                      "train_acc": 0.9321256038647342,
                      "train_loss": 1.6999177551931806,
                      "val_acc": 0.7921455938697318,
                      "val_ce_original": 0.6646041199564934
                    },
                    "selected_epoch_median": 93.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.017063392533197,
                        "train_acc": 0.5041787439613526,
                        "train_loss": 4.977381202909681,
                        "val_acc": 0.3478927203065134,
                        "val_ce_original": 1.3677801920308008
                      },
                      "11-20": {
                        "gradient_l2": 16.185791148079765,
                        "train_acc": 0.7268840579710144,
                        "train_loss": 3.925354647636414,
                        "val_acc": 0.5503831417624521,
                        "val_ce_original": 1.1513427456219991
                      },
                      "21-30": {
                        "gradient_l2": 19.630807362662424,
                        "train_acc": 0.8087681159420289,
                        "train_loss": 3.2141350540849896,
                        "val_acc": 0.6563218390804598,
                        "val_ce_original": 0.927832644018862
                      },
                      "81-90": {
                        "gradient_l2": 25.76853258344862,
                        "train_acc": 0.9253623188405798,
                        "train_loss": 1.7086610716250208,
                        "val_acc": 0.7359195402298849,
                        "val_ce_original": 0.6922838842703237
                      },
                      "91-100": {
                        "gradient_l2": 26.10194862683614,
                        "train_acc": 0.9348067632850241,
                        "train_loss": 1.5932314789957471,
                        "val_acc": 0.7410919540229886,
                        "val_ce_original": 0.6787719357344839
                      }
                    }
                  },
                  "FullWide": {
                    "selected": {
                      "gradient_l2": 26.108297136094833,
                      "train_acc": 0.8420289855072464,
                      "train_loss": 2.6061050246159234,
                      "val_acc": 0.7768199233716475,
                      "val_ce_original": 0.7302182929383384
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.25876521004571,
                        "train_acc": 0.45280193236714983,
                        "train_loss": 5.16646707587772,
                        "val_acc": 0.33055555555555555,
                        "val_ce_original": 1.3739008453157213
                      },
                      "11-20": {
                        "gradient_l2": 12.683250003390842,
                        "train_acc": 0.6272463768115942,
                        "train_loss": 4.474463106857407,
                        "val_acc": 0.5377394636015326,
                        "val_ce_original": 1.2140333327982162
                      },
                      "21-30": {
                        "gradient_l2": 15.651677322387696,
                        "train_acc": 0.7045169082125603,
                        "train_loss": 3.9394129958417676,
                        "val_acc": 0.6334291187739463,
                        "val_ce_original": 1.0223559899462595
                      },
                      "81-90": {
                        "gradient_l2": 24.88087214893765,
                        "train_acc": 0.8441545893719806,
                        "train_loss": 2.573281941811244,
                        "val_acc": 0.7297892720306514,
                        "val_ce_original": 0.733685057858626
                      },
                      "91-100": {
                        "gradient_l2": 25.318226575851444,
                        "train_acc": 0.8515942028985507,
                        "train_loss": 2.4642638062437374,
                        "val_acc": 0.728639846743295,
                        "val_ce_original": 0.724884503417545
                      }
                    }
                  },
                  "TaskFine": {
                    "selected": {
                      "gradient_l2": 28.509882820977104,
                      "train_acc": 0.878743961352657,
                      "train_loss": 2.085023014081849,
                      "val_acc": 0.8515325670498084,
                      "val_ce_original": 0.5376395417584313
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 13.145881570710078,
                        "train_acc": 0.514951690821256,
                        "train_loss": 4.960829470886124,
                        "val_acc": 0.3833333333333333,
                        "val_ce_original": 1.3637768778536055
                      },
                      "11-20": {
                        "gradient_l2": 17.351827033360795,
                        "train_acc": 0.6991304347826087,
                        "train_loss": 4.025747364428309,
                        "val_acc": 0.6383141762452108,
                        "val_ce_original": 1.0964235891898473
                      },
                      "21-30": {
                        "gradient_l2": 21.514618629879422,
                        "train_acc": 0.7652173913043478,
                        "train_loss": 3.4028882801532747,
                        "val_acc": 0.7340996168582375,
                        "val_ce_original": 0.8236809326542748
                      },
                      "81-90": {
                        "gradient_l2": 29.06825013160705,
                        "train_acc": 0.8848550724637682,
                        "train_loss": 2.0363926093611453,
                        "val_acc": 0.8058429118773947,
                        "val_ce_original": 0.5506017107930448
                      },
                      "91-100": {
                        "gradient_l2": 29.788037141164143,
                        "train_acc": 0.8951690821256039,
                        "train_loss": 1.9214998110300963,
                        "val_acc": 0.8079501915708812,
                        "val_ce_original": 0.5399389569958051
                      }
                    }
                  },
                  "TaskWide": {
                    "selected": {
                      "gradient_l2": 25.492044554816353,
                      "train_acc": 0.8137681159420289,
                      "train_loss": 2.7681428359614477,
                      "val_acc": 0.8352490421455938,
                      "val_ce_original": 0.633552748295996
                    },
                    "selected_epoch_median": 94.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2
```
