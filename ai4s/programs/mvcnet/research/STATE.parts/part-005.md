# State 阅读分段 5

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`204edb9cb530ad45281a3572d9dc706e58c6855973df835b416501cdbc63e475`。UTF-8 字节范围：[2000000, 2124675) / 2124675。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
mvcnet-cue-aligned-two-arm-full-lab10-r1",
      "source_run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1-full-w1"
    },
    {
      "authorized_at": "2026-11-08T11:29:07.476976+00:00",
      "reason": "reuse 36 immutable fits; restore original qualification definitions and run only sealed checks",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1.yaml",
      "repair_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1_decision.yaml",
      "source_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1",
      "source_run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1-full-w1"
    },
    {
      "authorized_at": "2026-11-08T11:33:19.088227+00:00",
      "reason": "check-only 3h Transaction cap; same original 36 fits, matrix and stopped accounting",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2.yaml",
      "repair_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1_decision.yaml",
      "source_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1-sealfix1",
      "source_run_id": "2026-11-06_mvcnet_cue4_b0_ce_lab10_full_r1_py39fix1_sealfix1-full-w1"
    },
    {
      "authorized_at": "2026-11-29T17:32:09.502343+00:00",
      "budget_reset": false,
      "queue_credit_seconds": 0,
      "reason": "user-authorized one-time GPU retry of the sole technical failure; original INVALID and 31 source assets retained",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/REPAIR_AUTHORIZATION.md",
      "repair_authorization_sha256": "fd55773826df17765fe75090cfa3e93a372e31520bd92c315ec00e8d3bce49af",
      "repair_contract": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/runtime/repair2/transaction_contract.yaml",
      "repair_contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
      "repair_round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
      "repair_run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
      "source_capture_sha256": "40a4dd5beffd919c04d0c3f8f23d2e7013ec01f72833efecb6aa1cdd57b835f7",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-pseudotarget-001-004-diagnostic-v1_decision.yaml",
      "source_decision_record_sha256": "d37a583463fa4e8bcb2906a08449c183abdaddcd6be3b78f4fde67ef933b9414",
      "source_preservation_manifest_sha256": "2145342291a118fbf2814504c9f66d9b2bc6116d16d7278354bfddedc0f7afa0",
      "source_round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
      "source_run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_r1-full-w1",
      "stopped_time_credit": false
    },
    {
      "authorized_at": "2026-11-30T15:54:20.163416+00:00",
      "budget_reset": false,
      "queue_credit_seconds": 0,
      "reason": "user-authorized 31 verified imports, 19 first starts and 4 switch-card retries",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_recovery1/RECOVERY_AUTHORITY.md",
      "repair_authorization_sha256": "6e794fee3dc0fd84184b6c9f62d9e988fad5b33367fdd86aab9309b1438fd0b6",
      "repair_contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_recovery1/transaction_contract.yaml",
      "repair_contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
      "repair_round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
      "repair_run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-session-covariance-augmentation-001-development-v1_decision.yaml",
      "source_decision_record_sha256": "b4a80f04bdc07040254066d94adf28fccbef61ce2990a16ca030fe6d09bae79e",
      "source_manifest_sha256": "a8f1786ee711cca8fe92ead37fedb3b31c58bed48e8f6ab6074de43ca7c36ec2",
      "source_round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
      "source_run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10-full-w1"
    },
    {
      "authorized_at": "2026-12-03T16:14:37.796089+00:00",
      "budget_reset": false,
      "reason": "repair CUDA telemetry startup before repeating three source-only qualifications",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair1/RECOVERY_AUTHORITY.md",
      "repair_authorization_sha256": "65fcb6fb1c4061d0cc4a2339bd1f0d58903ecfffa0232741ee31c6d921b67414",
      "repair_contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair1/REPAIR1_CONTRACT.yaml",
      "repair_contract_sha256": "a2e813e0287abab044b36be964f44497221b2474368465796f42efe46c2dfe03",
      "repair_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "repair_run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair1-full-w1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-trial-difference-001-development-v1_decision.yaml",
      "source_decision_record_sha256": "753a87c0117ad0b98d0f37be9adda1ad1c49f4ad23aa718e11deda4761a486d5",
      "source_execution_seconds": 32.9691698551178,
      "source_queue_seconds": 12.512935161590576,
      "source_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "source_run_id": "2026-12-03_mvcnet_paired_trial_difference_001_lab10-full-w1"
    },
    {
      "authorized_at": "2026-12-04T06:25:30.070295+00:00",
      "budget_reset": false,
      "parent_53_hash_audit": {
        "path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/PARENT_53_HASH_AUDIT.json",
        "sha256": "1a6392d9fc4a95478b4c1303b96888e8bc97712478da462cc0b15acc59f5595b"
      },
      "parent_checkpoint_inspection_sha256": "93a4e3bcb698e686da5b373b0c91c84204630670be4139c7326d5ca8949bce7a",
      "reason": "repeat only the failed R seed0/outer3 fit and check, reuse the 53 audited pairs",
      "remaining_hours_at_authorization": 19.187,
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/RECOVERY_AUTHORITY.md",
      "repair_authorization_sha256": "ecded4eda5c6e848ffb10b7577f80c16f366eb70983a250f4e577d9d4c26ffb9",
      "repair_contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/REPAIR2_CONTRACT.yaml",
      "repair_contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
      "repair_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "repair_run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-trial-difference-001-development-v1_repair1_decision.yaml",
      "source_decision_record_sha256": "1085c0b2d0bb45a85c480fe16e312b21c1759c5a80de60adc2040ad513cf5dff",
      "source_execution_seconds": 13991.029628276825,
      "source_queue_seconds": 3.3741908073425293,
      "source_round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "source_run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair1-full-w1"
    },
    {
      "authorized_at": "2026-12-05T05:08:41.540008+00:00",
      "reason": "non-operative implementation repair",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cross-person-neighbor-mix-002-development-v1-repair1.yaml",
      "repair_round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-person-neighbor-mix-002-development-v1_decision.yaml",
      "source_round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1",
      "source_run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10-full-w1"
    }
  ],
  "last_decision": {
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
  "last_remote_verified_analysis": {
    "analysis_report": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/REPORT.md",
    "claim_release": "none",
    "decision": "NO_SIGNAL",
    "decision_record": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/DECISION.json",
    "evidence_id": "AI4S-MVCNET-mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
    "registered_at": "2026-10-23T18:51:33.808954+00:00",
    "replayed_checks": 72
  },
  "last_remote_verified_intake": {
    "artifact_manifest_sha256": "22ed7b9b61f5514c2178e88cef65b6d137f4604ad4de62c34ab829294fb7e9f3",
    "local_full_intake": false,
    "received_results": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/downloaded_results",
    "remote_run_root": "[REDACTED_MACHINE]",
    "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
    "verification_record": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/REMOTE_FULL_VERIFICATION.json",
    "verified": true,
    "verified_at": "2026-10-23T18:51:33.808954+00:00"
  },
  "last_round_evidence": {
    "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-band-conditional-readout-002-development-v1_decision.yaml",
    "evidence_id": "AI4S-MVCNET-mvcnet-cross-band-conditional-readout-002-development-v1",
    "role": "exact_negative_boundary"
  },
  "last_run_reconciliation": "ai4s/programs/mvcnet/research/acm-r1/factorial/CONTROLLER_RECONCILIATION_20261116.json",
  "last_verified_intake": {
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
  "last_verified_preflight": {
    "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-bundle",
    "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/DIAGNOSTIC_GPU2_CONTRACT.json",
    "evidence_role": "engineering_preflight_only_no_performance_claim",
    "executor_id": "lab10",
    "intake": {
      "analysis_receipt_sha256": "f7f16867cac0ab5c09cc11b5018ca9eec96fb8503cb88eafee0556eeda2fdb81",
      "artifact_manifest_sha256": "78e10cd6133f41e3bab8b477844cfc260de9d5758a541ba1f9e656b8e2b4921a",
      "contract_sha256": "50604a5f59b2de0d96fc5e05e479d80f4c387139e5e278034e655a7fa89a5d65",
      "full_payload_local": false,
      "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake",
      "intake_scope": "analysis_v1",
      "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
      "run_status": "complete",
      "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-tx",
      "transfer_bytes": 67708,
      "verified": true
    },
    "interpretation_boundary": "Runtime-capacity evidence only; it is not a B0 comparison, candidate result, or paper claim.",
    "operation_id": "mvcnet:engineering_preflight:2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
    "preflight": {
      "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake/diagnostic_result.json",
      "artifact_sha256": "a5e02652b85702fc786a2a12979b62fb2828b01f51d4c441b9002367591d8a88",
      "first_nonfinite": null,
      "peak_memory_observed_mib": 7107,
      "peak_memory_status": "source_only_diagnostic_observed",
      "profile_kind": "one_coordinate_first_epoch_nonfinite_diagnostic",
      "target_samples_scored": 0,
      "task_evidence_sha256": "86e26dfb0d722ffac6468630a2ae9970637c781e5a22ac2f1ed90632027ccef4",
      "updates": 58,
      "validation_samples_scored": 0
    },
    "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1"
  },
  "operation_history": [
    {
      "bundle_id": "2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight_bundle_r14_basedir_retry",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-r03-vcn-p1-lab10-seed78-independent-confirmation-v1.1.yaml",
      "executor_id": "lab10",
      "expected_artifact": "b0_preflight.json",
      "intake": {
        "intake_path": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
        "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-08-31T14:47:26.736270+00:00"
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
      "preflight": {
        "artifact": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry/b0_preflight.json",
        "environment_fingerprint": "617ff7880890f57f005ed5dbf1cbc67350538a5fe87e87baabcb37abef04d830",
        "peak_memory_observed_mib": 7727,
        "peak_memory_status": "pid_delta_observed_during_full_100_epoch_B0"
      },
      "registered_at": "2026-08-31T14:49:30.572733+00:00",
      "remote_completion": "adopted_after_controller_gap_no_intake_asserted",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "READY_NEXT_ROUND",
      "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-08-31T14:49:42.964638+00:00"
    },
    {
      "bundle_id": "2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight_bundle_r1_fixed1024",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-r03-vcn-p1-lab10-p1-preflight-v1.2.yaml",
      "executor_id": "lab10",
      "expected_artifact": "p1_preflight.json",
      "intake": {
        "intake_path": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
        "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-08-31T16:03:48.663779+00:00"
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
      "preflight": {
        "arm": "P1",
        "artifact": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024/p1_preflight.json",
        "environment_fingerprint": "617ff7880890f57f005ed5dbf1cbc67350538a5fe87e87baabcb37abef04d830",
        "peak_memory_observed_mib": 7723,
        "peak_memory_status": "pid_delta_observed_during_full_100_epoch_P1"
      },
      "registered_at": "2026-08-31T15:27:29.783436+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "READY_NEXT_ROUND",
      "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-08-31T16:04:03.567877+00:00"
    },
    {
      "bundle_id": "2026-09-03_ai4s_mvcnet_scva_p0_preflight_bundle_lab10_r1",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-p0-preflight-lab10-v0.1.yaml",
      "executor_id": "lab10",
      "expected_artifact": "p0_preflight.json",
      "intake": {
        "intake_path": "results/logs/remote/2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
        "run_id": "2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-09-02T19:58:57.056274+00:00"
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
      "preflight": {
        "arm": "P0",
        "artifact": "results/logs/remote/2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1/p0_preflight.json",
        "environment_fingerprint": "617ff7880890f57f005ed5dbf1cbc67350538a5fe87e87baabcb37abef04d830",
        "peak_memory_observed_mib": 7723,
        "peak_memory_status": "pid_delta_observed_during_full_100_epoch_P0"
      },
      "registered_at": "2026-09-02T18:51:23.815425+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-09-02T19:59:01.683294+00:00"
    },
    {
      "bundle_id": "2026-09-03_ai4s_mvcnet_vogd_v0_1_preflight_bundle_lab10_r1",
      "closed_at": "2026-09-05T10:41:17.496197+00:00",
      "closure_reason": "user authorized closing old VOGD active_operation for Transaction v2 admission",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-vogd-v0.1-lab10-preflight.yaml",
      "executor_id": "lab10",
      "expected_artifact": "vogd_preflight.json",
      "intake_verified": false,
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-09-03_ai4s_mvcnet_vogd_v0_1_preflight_lab10_r1-pilot-w1",
      "registered_at": "2026-09-03T14:33:48.373561+00:00",
      "remote_process_status": "NOT_OBSERVED_BY_THIS_CLOSURE",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY_NEXT_ROUND",
      "run_id": "2026-09-03_ai4s_mvcnet_vogd_v0_1_preflight_lab10_r1-pilot-w1",
      "scientific_interpretation": "NONE; no success, negative boundary or claim inferred",
      "status": "CLOSED_BY_USER"
    },
    {
      "bundle_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-bundle",
      "contract": "ai4s/programs/mvcnet/research/cross_subject_block_exchange_20261120/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "4be1ba2a866b39ddbe3674bcaa6c5938b0273b70cc78eed63d066b8d79339594",
        "artifact_manifest_sha256": "6aaa3015eedfbee3ad5dd649851f4c3a104d889f5176a8cccd57826b308e64f5",
        "contract_sha256": "617926b42b2e2eb55cf03e2efeb58abe847619aade39ac1bdfcc4019c9eeca8b",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/cross_subject_block_exchange_20261120/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-tx",
        "transfer_bytes": 56300,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/cross_subject_block_exchange_20261120/qualification_intake/qualification_result.json",
        "artifact_sha256": "69b275613d3926d8f1239828ee3388b9fa27de68f0c04286f969a925377ea737",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "S0": 7619,
          "W0": 7619,
          "X0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-20T15:54:03.323043+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-20T16:39:32.978469+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/envelope_preserving_rotation_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "71c17e2123a3ff5fae173348c0588ea682f6e12c64d37eb94b996d28ef90eead",
        "artifact_manifest_sha256": "262dc26b0e7fb3c9152214137b85a72ecc9a46360506edf514e81be615ea2363",
        "contract_sha256": "c8293baa7e81a12d1cb86ac8edd36d57b08e1322dcf698eb25c980caba657992",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/envelope_preserving_rotation_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-tx",
        "transfer_bytes": 56255,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/envelope_preserving_rotation_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "2d74d1e822fcab82385f1990f4b8d121ab9b0bd03c916208c029227f6cebde96",
        "peak_memory_observed_mib": 7631,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "C0": 7631,
          "I0": 7631,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-21T17:25:25.769844+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-21T17:29:20.654058+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/physical_time_pooling_125hz_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "0265c27c9607a71db5313c10cc449ccff03060b6bd30dcf8804f78c8726c555a",
        "artifact_manifest_sha256": "c425eb72f5c3720f8a94f28256b1989220f5f3f3f02462e5cb9ac98aafb03d65",
        "contract_sha256": "3fa61783780822ff67495f39d082f06d20db908ad8d322ee4d6476383e7c3e4b",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/physical_time_pooling_125hz_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-tx",
        "transfer_bytes": 55922,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_rate125_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/physical_time_pooling_125hz_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "85040499532ab7e1537e395d3e56a419f3164e94b3b2ada4bd9ca339fe2beee6",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "A125": 6151,
          "S0": 7619,
          "T125": 6111
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-22T09:24:38.602634+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-22T09:27:27.300840+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/asymmetric_auxiliary_rate_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "843596ae743e33d7fd2b73cee3bc8ec3e75d62515053cb92efb55bdc4ae8e2e9",
        "artifact_manifest_sha256": "65279220228850b8852ff07b703c491e3b00dfe4ad009f70b85c003e00b3cfcf",
        "contract_sha256": "d3ed266514baaa75fda1ea401cc763c8f13ae875a7a3c475b81dee21021afc81",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/asymmetric_auxiliary_rate_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-tx",
        "transfer_bytes": 55902,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_auxrate_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/asymmetric_auxiliary_rate_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "6b18a57729d56764be6d85941cc34dc5fb369e0845864620e7b4f3720d44895a",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "F125": 6315,
          "L500": 6315,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-22T15:04:04.681461+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-22T15:13:58.228615+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/spatial_auxiliary_basis_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "ce88b718c2257a2fd873048f55228c0c643ab4e09062073267af05d32a42612e",
        "artifact_manifest_sha256": "17341fdb08051901103bbc8980d7c21f2a3755d87d23b834a93496872592e080",
        "contract_sha256": "a3d6e73eda27fc10d9cf2321aa31499ec6e7c351c56483cdefef3e757a80071d",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/spatial_auxiliary_basis_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-tx",
        "transfer_bytes": 55842,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_auxspace_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/spatial_auxiliary_basis_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "59801441ba35e956d7fbb6c90f8beb399d8b8f1f49bbdb236e0097a16416899c",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "J8": 6287,
          "P8": 6287,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-22T15:23:02.905983+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-22T15:26:11.168509+00:00"
    },
    {
      "bundle_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "7f86999f1486a6aad2a28ff5a620f879ef4ea5b1bb5b01090e09406f2d4cadf2",
        "artifact_manifest_sha256": "5d1bcbf3bd0a0956c7cb49ea0d9c0509795a19fb93b999528ccad66e1cf2e751",
        "contract_sha256": "d65f929f0bb36d51225846d878c6e14cd99ea8751ac6eea03991dec4b6006fdc",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-tx",
        "transfer_bytes": 56007,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/qualification_intake/qualification_result.json",
        "artifact_sha256": "6687de6410e50b48358f0ac14af2100e4b1d23e50f522ea9e38e6ee15e13d977",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "H0": 7619,
          "K0": 7619,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-23T02:41:38.671283+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-23T02:52:19.638528+00:00"
    },
    {
      "bundle_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "17ff181fda91b4c21da381cf7c91b2992c6918dab1bb744aeea0184a37e2d42c",
        "artifact_manifest_sha256": "954c42e83fa37da2a85ab0ead642c06c1546ad1e048758542cb5d47dbc6f3e54",
        "contract_sha256": "bf546927f022abe901122fc048c4144c09d352b31596db323e0111dcd7e18e30",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-tx",
        "transfer_bytes": 55993,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/qualification_intake/qualification_result.json",
        "artifact_sha256": "b027923e38a2b5d6ae376c4f326616a47f05a598d6ab1715a2e0a1439ac08c59",
        "peak_memory_observed_mib": 7621,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "D0": 7621,
          "I0": 7621,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-23T13:17:16.714019+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-23T13:33:12.026271+00:00"
    },
    {
      "bundle_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/central_row_augmentation_20261126/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "5d337c367dd3c06f3161336a987b5d96819907ff4e3f3bafd961877947d7966b",
        "artifact_manifest_sha256": "a9315022707d9bc6c89a4618fe2ce4efa9933632c53e844ef5f6ce3930e208f6",
        "contract_sha256": "bb3030c4db5cde48250dc344868e64ee7755d695e14626f606d5c6e2353d3fc1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/central_row_augmentation_20261126/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-tx",
        "transfer_bytes": 55983,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-26_mvcnet_centralrow_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/central_row_augmentation_20261126/qualification_intake/qualification_result.json",
        "artifact_sha256": "6fdc9b4f0be86366426f7686baca15b5ac02d2758f0c95def0ac0db44e4a7497",
        "peak_memory_observed_mib": 7627,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7627,
          "J0": 7627,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-26T08:43:06.488066+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-26T09:03:09.867068+00:00"
    },
    {
      "bundle_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_pool_antialias_20261127/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "636294bce617d9c69b7763a14825dc17e342f76c9bf041890b78d46b6b258700",
        "artifact_manifest_sha256": "aba09233f09b234fa61a830934c1c5963fe7a58005a6a82a3c80b520c1925596",
        "contract_sha256": "141ba0f6554b10e16218680c0e377863f416cda64108449e171be188d095f6b1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_pool_antialias_20261127/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-tx",
        "transfer_bytes": 56254,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_pool_antialias_20261127/qualification_intake/qualification_result.json",
        "artifact_sha256": "9169132289397272e7446ffe4f2290f5cc26ef27bd85ad1ef2b9eeff51928035",
        "peak_memory_observed_mib": 7695,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7695,
          "J0": 7619,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-27T07:05:05.699073+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-27T07:07:54.636657+00:00"
    },
    {
      "bundle_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "6e34a11b5c0899fb4c5763e52e8f6630dd83321618c001114864d200e7006d60",
        "artifact_manifest_sha256": "9fae176b45ba82f56abfb47bd11d28f06cd413a9ae4c5c314653be4dd7f0beb3",
        "contract_sha256": "4e0e6b376c6c22e0fca6fe77e137b190bcedc0daa9efca3dc7e7023ca92ba8ce",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-tx",
        "transfer_bytes": 56336,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/qualification_intake/qualification_result.json",
        "artifact_sha256": "0ab47830d0400f193a53b708e6b618c13079d9c229b20e3918a7d21cceb1b3af",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7619,
          "J0": 7619,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-27T14:27:11.373935+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-27T14:43:15.786025+00:00"
    },
    {
      "bundle_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification-bundle",
      "completed_at": "2026-11-27T18:15:39.478972+00:00",
      "contract": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_class": "MISSING_HISTORICAL_CR_CALLBACK_AND_INCOMPLETE_DRIVER_TELEMETRY",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification-full-w1",
      "registered_at": "2026-11-27T18:05:45.588104+00:00",
      "remote_capture": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/QUALIFICATION_FAILED_PARTIAL_004.json",
      "remote_capture_sha256": "985f9da4f5baf84e840597bbfaee212a87268f448de18a3b08c5c034829c7e01",
      "repair_run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification-full-w1",
      "status": "FAILED",
      "verified_intake": false
    },
    {
      "bundle_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/QUALIFICATION_REPAIR_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "d3acede5ab98e3763d170de93b4387009b98c9b02469a1d42ee86718e32de1ed",
        "artifact_manifest_sha256": "f7efed9915f209d3b07eb7933c14203a300d3deeddcbc4424dac1c2fcd47ba2d",
        "contract_sha256": "71ba4cb12a63df4a7546803bca5fc3a98ce35ba3d0705006d2360e10e53e7bb1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/qualification_repair_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-tx",
        "transfer_bytes": 163525,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/qualification_repair_intake/qualification_result.json",
        "artifact_sha256": "6885393366fcdc9a3a9e6c36dcbc10eb7ad93bd910db6a95540c97ea1315c366",
        "peak_memory_observed_mib": 6415,
        "peak_memory_status": "nine_job_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "BNCI2014002/G0": 6415,
          "BNCI2014002/J0": 6415,
          "BNCI2014002/S0": 6415,
          "BNCI2014004/G0": 6131,
          "BNCI2014004/J0": 6131,
          "BNCI2014004/S0": 6131,
          "Zhou2016/G0": 6399,
          "Zhou2016/J0": 6399,
          "Zhou2016/S0": 6399
        },
        "profile_kind": "nine_job_source_only_five_epoch"
      },
      "registered_at": "2026-11-27T18:16:55.563304+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-27T18:22:08.074195+00:00"
    },
    {
      "bundle_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification-bundle",
      "completed_at": "2026-11-28T05:54:55.645030+00:00",
      "contract": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_class": "USER_SUPERSEDED_CAPACITY_POLICY_ZERO_ATTEMPTS",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_reference_rank1_001_lab10_qualification-full-w1",
      "registered_at": "2026-11-28T03:55:43.551451+00:00",
      "remote_capture_sha256": "15458f3bafae4d9fba091d6ffb20e8521e5efc8bf1aa791118719969d52a232f",
      "replacement_run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification-full-w1",
      "status": "FAILED",
      "verified_intake": false
    },
    {
      "bundle_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/QUALIFICATION_MEMORY_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "47206a9d7361ba6f5fba6cf2a3894d2a06fc8a6e402b588ff10b323a69dfb79d",
        "artifact_manifest_sha256": "46f128395190149641b1289b92742fc7d825323bde7009b00df3b1965a8cfbf7",
        "contract_sha256": "29d062697b194301ec0b9271234feab36f35b7070607cfa4be59563a3d0b994d",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/qualification_memory_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-tx",
        "transfer_bytes": 56907,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/qualification_memory_intake/qualification_result.json",
        "artifact_sha256": "839760a806f00be4caa9d7bdb96f65bab68734ca27cd942bcf24d92d9547f591",
        "peak_memory_observed_mib": 7647,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7647,
          "J0": 7647,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-28T05:54:59.569550+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-28T05:58:34.024402+00:00"
    },
    {
      "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-bundle",
      "closed_at": "2026-11-28T13:06:35.628666+00:00",
      "consumed_attempts_per_task": 1,
      "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "forensic_manifest": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_failure/SHA256SUMS",
      "forensic_manifest_sha256": "eb46e140eef704dd9de13982b65fc5d88656dd9f720a86e9624cf5a11d0463f6",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_damvnet_001_lab10_qualification-full-w1",
      "outer_evaluations": 0,
      "registered_at": "2026-11-28T12:56:43.018619+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-full-w1",
      "science_decision": null,
      "scientific_fits": 0,
      "status": "FAILED_ENGINEERING",
      "technical_result": "P0_OOM_AND_F0_TELEMETRY_FAILURE",
      "timing": {
        "contract_sha256": "53d725d83e2bfdad52e26dd067536848047f742d6efcc0a3414d016d2df777f2",
        "execution_seconds": 190.43292617797852,
        "queue_seconds": 8.783488273620605,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-full-w1",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-tx",
        "waiting_for_resources": false,
        "wall_seconds": 199.21641445159912
      }
    },
    {
      "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-bundle",
      "closed_at": "2026-11-28T13:38:37.360399+00:00",
      "consumed_attempts_per_task": 1,
      "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair1/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "forensic_manifest": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair1/failure/SHA256SUMS",
      "forensic_manifest_sha256": "6e48e2bfcb21b0aec73c9cf3184685db21bd6616a17043c4f51d6b861d579ffd",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-full-w1",
      "outer_evaluations": 0,
      "registered_at": "2026-11-28T13:25:27.467936+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-full-w1",
      "science_decision": null,
      "scientific_fits": 0,
      "status": "FAILED_ENGINEERING",
      "technical_result": "P0_F0_SAMPLER_IMPORT_ERROR",
      "timing": {
        "contract_sha256": "c566ceb1896a4aa5ba378ffb6b5222930761e7e0860255ed2b1e1f24d3c6fb42",
        "execution_seconds": 11.52593183517456,
        "queue_seconds": 567.9003531932831,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-full-w1",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-tx",
        "waiting_for_resources": false,
        "wall_seconds": 579.4262850284576
      }
    },
    {
      "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-bundle",
      "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair2/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "b0_preflight.json",
      "intake": {
        "analysis_receipt_sha256": "6d56de59388594a20659bfb461c38d57d243bcad50f0132d2c84203a52de25f3",
        "artifact_manifest_sha256": "7e37afeee12b4ec699b33ff09e3e5cd7d635f09935af280685eefd9bd286db9a",
        "contract_sha256": "ab62aee5fc3794f709026ab9c42844c5af4b785210371a102a3e9eaffa69169f",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair2/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-tx",
        "transfer_bytes": 39157,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair2/qualification_intake/qualification_result.json",
        "artifact_sha256": "4de06ef8376a30044ac73896bb098698c94469b453a68b353bde2adf6c8694e3",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "two_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "F0": 7619,
          "P0": 7619
        },
        "profile_kind": "two_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-28T13:45:20.011246+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-28T13:50:20.881395+00:00"
    },
    {
      "bundle_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-bundle",
      "contract": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "65600d2c5862a3d4b468b666ae61972f2147ae49e1fcd0d8d2d9e3e662314dc7",
        "artifact_manifest_sha256": "57bd221a0b2a685c62db1f7a26502f3ae358081dfa660d6d91ad8fa53dc9077f",
        "contract_sha256": "6a4a27e87786a50b03f94b6fa98f71d939bc4e872e39a7fbfc3ef3fa485b2d5a",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-tx",
        "transfer_bytes": 26082,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/qualification_intake/qualification_result.json",
        "artifact_sha256": "738fd69ba22b96b78f998dc135515c69e21941c1b1543aa4d831519a10d6ce0c",
        "environment_fingerprint": null,
        "full_process_peak_memory_mib_by_dataset": {
          "001": 2707,
          "004": 1817
        },
        "peak_memory_observed_mib": 2707,
        "peak_memory_status": "full_process_synthetic_b16_one_adam_step_observed",
        "profile_kind": "synthetic_short_step_gpu",
        "scope_boundary": "Synthetic one-step GPU wiring/resource preflight only; not a 100-epoch profile, scientific result, or performance claim.",
        "task_evidence_sha256": {
          "qualification-001": "49a1f9b6a409517fe568b6e6dba22f3647309828f0d9f0b1570b12a6d1253b95",
          "qualification-004": "29a46e55caf78242ea123cdeb5bdbd352bbde43beb8697234a575b4c0ddcc623"
        }
      },
      "registered_at": "2026-11-29T16:48:30.435149+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-29T16:56:05.763936+00:00"
    },
    {
      "archived_at": "2026-11-30T10:20:37.921872+00:00",
      "bundle_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification-repair1-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05/qualification_failure_capture/FAILURE_RECEIPT.json",
      "failure_receipt_sha256": "0e3115d4a48c11c384dcb453cb4d7ac7f123d7494641a0bac0520038c2495fd1",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification-full-w1",
      "registered_at": "2026-11-30T09:51:56.829193+00:00",
      "remote_status": "FAILED",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification-full-w1",
      "scientific_effect_evaluated": false,
      "status": "FAILED_ENGINEERING_QUALIFICATION"
    },
    {
      "bundle_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_retry1/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "b0_preflight.json",
      "intake": {
        "analysis_receipt_sha256": "f13174d8e69d04209ee45814c73b8c6c3d864b04bed098a37d45cb1036ecfafd",
        "artifact_manifest_sha256": "1661e445f6369bfd2a6aca8ebe4b62d48dc6e9743b3574d1ba0627c630d0fb4d",
        "contract_sha256": "c2d757f41a9ea2c379c008dd60107f25b7019d4e2182c61c2b914c7b7ca09312",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_retry1/qualification_r1_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-tx",
        "transfer_bytes": 38432,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_retry1/qualification_r1_intake/qualification_result.json",
        "artifact_sha256": "cbdcf2c255aa0bbff9a488fc39829fc2b0c3c0dca246dc516031a1c1ce72025d",
        "peak_memory_observed_mib": 9022,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 9022,
          "M": 9022,
          "P": 9022
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-30T10:29:58.855907+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-30T12:27:51.306270+00:00"
    },
    {
      "bundle_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification-bundle-r3",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17/qualification_failure_capture/FAILURE_RECEIPT.json",
      "failure_receipt_sha256": "28d567f5ca91beb1bfe1eccf13904a4cc6c67ff2acb2434326c1d0b73dbc19c5",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification-full-w1",
      "recorded_at": "2026-12-01T13:21:32.921438+00:00",
      "registered_at": "2026-12-01T13:11:06.871587+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "root_cause": "immutable bundle lacks checksum-bound host worker at ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/worker.py; exit before source or CUDA training",
      "run_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification-full-w1",
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "target_samples_scored": 0,
      "terminal_engineering_status": "FAILED"
    },
    {
      "bundle_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery1-bundle-r3",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery1/QUALIFICATION_RECOVERY1_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery2/PARENT_CLOSEOUT.json",
      "failure_receipt_sha256": "a33f93b228f72d148d3113e04b415c5507341dcc1420358d554e2b78f7d27e78",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery1-full-w1",
      "recorded_at": "2026-12-01T14:33:59.198228+00:00",
      "registered_at": "2026-12-01T13:39:32.662848+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery1-full-w1",
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "terminal_engineering_status": "FAILED"
    },
    {
      "bundle_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery2-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery2/QUALIFICATION_RECOVERY2_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failed_qualification_arms": [
        "C"
      ],
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery3/PARENT_CLOSEOUT.json",
      "failure_receipt_sha256": "8d36a51844c5bd41b3380315bdecc03db3a57f0b36e99066414f9e7b191f1255",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery2-full-w1",
      "recorded_at": "2026-12-01T16:05:31.795856+00:00",
      "registered_at": "2026-12-01T14:45:36.224902+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "reused_qualification_arms": [
        "G0",
        "P"
      ],
      "run_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery2-full-w1",
      "scheduler_counts": {
        "completed": 2,
        "failed": 1,
        "pending": 0,
        "reservation_sync_failures": [],
        "resource_probe_failures": [],
        "running": 0,
        "total": 3
      },
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "target_samples_scored": 0,
      "terminal_engineering_status": "FAILED",
      "verified": false
    },
    {
      "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery3-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery3/QUALIFICATION_RECOVERY3_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_reason": "RuntimeError: Unable to find a valid cuDNN algorithm to run convolution",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery3/TERMINAL_RECEIPT.json",
      "failure_receipt_sha256": "2125d1c5e3023f612799a796efac754de49a7f8891b1219d4f46f40905428c28",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery3-full-w1",
      "recorded_at": "2026-12-01T16:11:20.798966+00:00",
      "registered_at": "2026-12-01T16:08:40.866623+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery3-full-w1",
      "scheduler_counts": {
        "completed": 0,
        "failed": 1,
        "pending": 0,
        "running": 0,
        "total": 1
      },
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "target_samples_scored": 0,
      "terminal_engineering_status": "FAILED",
      "verified": false
    },
    {
      "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery4/QUALIFICATION_RECOVERY4_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "3ed016f02c2d84dbd32002cf1f344b5ce6da4fb79b83133d7eb95234ed566254",
        "artifact_manifest_sha256": "62f75763bc5f9a40918ba7eef8f41878edc8c078737628edc2d434dc1793358c",
        "contract_sha256": "9c459b79e94e97b8f87504a9c24e8846ad938516b31d9915b42af192d6ae551d",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery4/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-tx",
        "transfer_bytes": 68149,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery4/qualification_intake/qualification_result.json",
        "artifact_sha256": "30ebccd0b9fc599a8e7bc780b940871ce3471431951d972681e2765b003452f8",
        "environment_family": "lab10-mieeg-cuda",
        "environment_fingerprint": "ee0dae875737797185a212a786bf3bad5e09cfb95c21759f59963c6522fccbbf",
        "peak_memory_observed_mib": 7747,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "C": 7057,
          "G0": 7619,
          "P": 7747
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-12-01T16:18:13.820513+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-01T16:59:35.722355+00:00"
    },
    {
      "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/QUALIFICATION_RECOVERY5_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "bb73b0a2f60a3d650c5a5391f1467c2846aa7293bca393eee1654736188b8d40",
        "artifact_manifest_sha256": "cabe724a45bf0f84af198740cda90b9ac31c1451d4dcef122030fa94fe8e77b0",
        "contract_sha256": "ed08ba2fc24301f86c194ba32ae9cab8cf87333fb5d5aaa094e7912489c1e3ed",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-tx",
        "transfer_bytes": 76096,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/qualification_intake/qualification_result.json",
        "artifact_sha256": "7cd2fbfb1557f9161f23a525674f2095edafd6b4c38e138d561f253854b188e3",
        "environment_family": "lab10-mieeg-cuda",
        "environment_fingerprint": "ee0dae875737797185a212a786bf3bad5e09cfb95c21759f59963c6522fccbbf",
        "peak_memory_observed_mib": 7747,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "C": 3687,
          "G0": 7619,
          "P": 7747
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-12-02T08:45:57.066215+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-02T08:53:46.747891+00:00"
    },
    {
      "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/DIAGNOSTIC_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "diagnostic_result.json",
      "intake": {
        "analysis_receipt_sha256": "c25b75a957a6fe279aade5faa70185f432ed896f2dec06e87287e7fe952eb3c5",
        "artifact_manifest_sha256": "2206ce09c36791d31c3c1851a02da8775b9c8e5d0c208c12f5d2ae150a3ffd9b",
        "contract_sha256": "0e319e91c4ea9082b80804d5446bac46eebd178051b3a31244048b38bd5973c2",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-tx",
        "transfer_bytes": 64963,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_intake/diagnostic_result.json",
        "artifact_sha256": "019fbe3e1ccd447f3056db6b5f767d7528b277059fa0c466e6162aaf68d0e539",
        "first_nonfinite": null,
        "peak_memory_observed_mib": 7107,
        "peak_memory_status": "source_only_diagnostic_observed",
        "profile_kind": "one_coordinate_first_epoch_nonfinite_diagnostic",
        "target_samples_scored": 0,
        "task_evidence_sha256": "23a2a1491560f44a2213cf0b03d83a67a04d43dba2272e6dfa385b736d92b8af",
        "updates": 58,
        "validation_samples_scored": 0
      },
      "registered_at": "2026-12-04T06:06:57.003737+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "INVALID",
      "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-04T06:14:48.065494+00:00"
    },
    {
      "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/DIAGNOSTIC_GPU2_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "diagnostic_result.json",
      "intake": {
        "analysis_receipt_sha256": "f7f16867cac0ab5c09cc11b5018ca9eec96fb8503cb88eafee0556eeda2fdb81",
        "artifact_manifest_sha256": "78e10cd6133f41e3bab8b477844cfc260de9d5758a541ba1f9e656b8e2b4921a",
        "contract_sha256": "50604a5f59b2de0d96fc5e05e479d80f4c387139e5e278034e655a7fa89a5d65",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-tx",
        "transfer_bytes": 67708,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake/diagnostic_result.json",
        "artifact_sha256": "a5e02652b85702fc786a2a12979b62fb2828b01f51d4c441b9002367591d8a88",
        "first_nonfinite": null,
        "peak_memory_observed_mib": 7107,
        "peak_memory_status": "source_only_diagnostic_observed",
        "profile_kind": "one_coordinate_first_epoch_nonfinite_diagnostic",
        "target_samples_scored": 0,
        "task_evidence_sha256": "86e26dfb0d722ffac6468630a2ae9970637c781e5a22ac2f1ed90632027ccef4",
        "updates": 58,
        "validation_samples_scored": 0
      },
      "registered_at": "2026-12-04T06:14:51.589147+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "INVALID",
      "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-04T06:18:34.722483+00:00"
    }
  ],
  "paused": false,
  "pending_execution_budget": {
    "accounting_started_at": "2026-11-04T13:54:00+00:00",
    "auto_budget_extension_authorized": false,
    "automatic_training_retries": 0,
    "budget_reset": false,
    "closeout_reserve_hours": 6,
    "duration_hours": 42,
    "engineering_repairs": 1,
    "operations": [
      "upload",
      "launch",
      "probe",
      "fetch",
      "intake"
    ],
    "queue_credit_seconds": 0,
    "repair_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/AUTHORIZATION.json",
    "repair_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
    "repair_contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
    "source_run_id": "2026-11-04_mvcnet_acm_r1_lab10_r1_repair1-full-w1",
    "stage2_authorized": false,
    "stopped_time_credit": false,
    "transaction_hours": 4
  },
  "prelaunch_supersessions": [
    {
      "bundle_id": "2026-09-15_mvcnet_ccf_lab10_bundle_r2",
      "dispatch_status": "PENDING_UPLOAD",
      "dispatch_units": 147,
      "estimated_training_hours": 9.188,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 149,
      "recorded_at": "2026-09-15T17:26:41.540391+00:00",
      "recovery_of": "2026-09-15_mvcnet_ccf_lab10_r1-full-w1",
      "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r2",
      "run_prefix": "2026-09-15_mvcnet_ccf_lab10_r2",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-09-15T17:27:14.655612+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-09-15_mvcnet_ccf_lab10_r2-full-w1"
          }
        }
      ]
    }
  ],
  "program_id": "mvcnet",
  "provenance_corrections": [
    {
      "previous": {
        "intake_path": "results/logs/remote/2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1",
        "run_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-09-03T11:34:40.725862+00:00"
      },
      "reason": "manual TAPR verified intake did not refresh last_verified_intake; correct pointer without changing decisions or budget",
      "replacement": {
        "artifact_manifest_sha256": "c7fab3f9dc8f664e0a3d7f7b2ceee0798932a28d1f08ffc62cc5a7bd27d5d065",
        "contract_sha256": "87d7eecf49066a5d37be3fb2ec895c86c549941977d8599c05679fd825233253",
        "intake_path": "results/logs/remote/2026-09-07_mvcnet_tapr_lab10_r5-full-w1",
        "pointer_corrected_at": "2026-09-07T06:12:49.977039+00:00",
        "run_id": "2026-09-07_mvcnet_tapr_lab10_r5-full-w1",
        "run_status": "complete",
        "transaction_id": "mvcnet-tapr-tx-20260907-r5",
        "verification_record": "ai4s/programs/mvcnet/research/tapr_r4_r5_analysis/r5_verified_intake.json",
        "verified": true
      }
    }
  ],
  "retired_continuations": [
    {
      "campaign_id": "mvcnet-scva-autonomous-3r-20260903",
      "continuation_id": "mvcnet:mvcnet-scva-autonomous-3r-20260903:slot-3",
      "created_at": "2026-09-03T11:34:17.066475+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.2_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "parent_round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "parent_verified_intake": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1",
      "program_id": "mvcnet",
      "reason": "legacy campaign retired at v2 admission",
      "retired_at": "2026-09-05T10:41:17.496197+00:00",
      "round_slot": 3,
      "status": "PENDING_CONTRACT"
    }
  ],
  "run_control": {
    "continuation_policy_version": "evidence_to_design_v1",
    "continue_after_positive": false,
    "max_rounds": 1,
    "monitor": "blocking",
    "night_budget_hours": 14.0,
    "queue_time_policy": "exclude_resource_wait",
    "round_index": 0,
    "started_at": "2026-12-08T17:06:36.688909+00:00"
  },
  "schema_version": "mieeg-ai4s-state-v1",
  "source_recovery_history": [
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "frozen_transaction_timeout",
        "estimate_note": "frozen execution timeout, separate from the qualification-derived process-hour estimate",
        "excluded": {
          "queue_hours": 0.0,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 0.0,
        "expected_training_hours": 7.918,
        "reason": "fits remaining budget",
        "remaining_hours": 11.152,
        "shortfall_hours": 0.0,
        "spent_hours": 3.848,
        "total_hours": 15.0
      },
      "fresh_fit_task_ids": [
        "fit-K0-001-seed0-outer4",
        "fit-K0-001-seed0-outer5",
        "fit-K0-001-seed0-outer6",
        "fit-K0-001-seed0-outer7",
        "fit-K0-001-seed0-outer8",
        "fit-K0-001-seed4-outer0",
        "fit-K0-001-seed4-outer1",
        "fit-K0-001-seed4-outer2",
        "fit-K0-001-seed4-outer3",
        "fit-K0-001-seed4-outer4",
        "fit-K0-001-seed4-outer5",
        "fit-K0-001-seed4-outer6",
        "fit-K0-001-seed4-outer7",
        "fit-K0-001-seed4-outer8",
        "fit-S0-001-seed0-outer1",
        "fit-S0-001-seed0-outer2",
        "fit-S0-001-seed0-outer3",
        "fit-S0-001-seed0-outer4",
        "fit-S0-001-seed0-outer5",
        "fit-S0-001-seed0-outer6",
        "fit-S0-001-seed0-outer7",
        "fit-S0-001-seed0-outer8",
        "fit-S0-001-seed4-outer0",
        "fit-S0-001-seed4-outer1",
        "fit-S0-001-seed4-outer2",
        "fit-S0-001-seed4-outer3",
        "fit-S0-001-seed4-outer4",
        "fit-S0-001-seed4-outer5",
        "fit-S0-001-seed4-outer6",
        "fit-S0-001-seed4-outer7",
        "fit-S0-001-seed4-outer8"
      ],
      "registered_at": "2026-11-23T06:30:10.765478+00:00",
      "replacement_contract_sha256": "5203100406b966ec7c6c0b4d4eeaa8f7b306ca6d7ec0d8594230aaa82ffd9ae5",
      "replacement_run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_repair1-full-w1",
      "reused_task_ids": [
        "fit-H0-001-seed0-outer0",
        "fit-H0-001-seed0-outer1",
        "fit-H0-001-seed0-outer2",
        "fit-H0-001-seed0-outer3",
        "fit-H0-001-seed0-outer4",
        "fit-H0-001-seed0-outer5",
        "fit-H0-001-seed0-outer6",
        "fit-H0-001-seed0-outer7",
        "fit-H0-001-seed0-outer8",
        "fit-H0-001-seed4-outer0",
        "fit-H0-001-seed4-outer1",
        "fit-H0-001-seed4-outer2",
        "fit-H0-001-seed4-outer3",
        "fit-H0-001-seed4-outer4",
        "fit-H0-001-seed4-outer5",
        "fit-H0-001-seed4-outer6",
        "fit-H0-001-seed4-outer7",
        "fit-H0-001-seed4-outer8",
        "fit-K0-001-seed0-outer0",
        "fit-K0-001-seed0-outer1",
        "fit-K0-001-seed0-outer2",
        "fit-K0-001-seed0-outer3",
        "fit-S0-001-seed0-outer0"
      ],
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "be191c0a80f5299d49b73a6099dd695ff66ecb300603c60209f30f2ab6fa0df2",
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/repair1/SOURCE_CAPTURE.json",
        "sha256": "c5e9a01a73bcf8d79103c49d32bd86715c8e4f8d90d7370288b13fbeb4643067"
      },
      "source_run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "be191c0a80f5299d49b73a6099dd695ff66ecb300603c60209f30f2ab6fa0df2",
        "execution_seconds": 9615.973244667053,
        "queue_seconds": 1.7761497497558594,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10-full-w1",
        "transaction_id": "2026-11-23_mvcnet_reflectcvc_001_lab10-tx",
        "waiting_for_resources": false,
        "wall_seconds": 9617.749394416809
      }
    },
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "frozen_transaction_timeout",
        "estimate_note": "frozen execution timeout, separate from the qualification-derived process-hour estimate",
        "excluded": {
          "queue_hours": 0.001,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 0.001,
        "expected_training_hours": 8.0,
        "reason": "fits remaining budget",
        "remaining_hours": 11.957,
        "shortfall_hours": 0.0,
        "spent_hours": 12.043,
        "total_hours": 24.0
      },
      "fresh_fit_task_ids": [
        "fit-D0-001-seed0-outer7",
        "fit-D0-001-seed0-outer8",
        "fit-D0-001-seed4-outer0",
        "fit-D0-001-seed4-outer1",
        "fit-D0-001-seed4-outer2",
        "fit-D0-001-seed4-outer3",
        "fit-D0-001-seed4-outer4",
        "fit-D0-001-seed4-outer5",
        "fit-D0-001-seed4-outer6",
        "fit-D0-001-seed4-outer7",
        "fit-D0-001-seed4-outer8",
        "fit-S0-001-seed0-outer3",
        "fit-S0-001-seed0-outer4",
        "fit-S0-001-seed0-outer5",
        "fit-S0-001-seed0-outer6",
        "fit-S0-001-seed0-outer7",
        "fit-S0-001-seed0-outer8",
        "fit-S0-001-seed4-outer0",
        "fit-S0-001-seed4-outer1",
        "fit-S0-001-seed4-outer2",
        "fit-S0-001-seed4-outer3",
        "fit-S0-001-seed4-outer4",
        "fit-S0-001-seed4-outer5",
        "fit-S0-001-seed4-outer6",
        "fit-S0-001-seed4-outer7",
        "fit-S0-001-seed4-outer8"
      ],
      "registered_at": "2026-11-24T01:15:03.583553+00:00",
      "replacement_contract_sha256": "ee228aa1ed837eb1f83e88a39624283c3ec041dfba3a236297b0f95ac8da239d",
      "replacement_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-full-w1",
      "reused_task_ids": [
        "fit-D0-001-seed0-outer0",
        "fit-D0-001-seed0-outer1",
        "fit-D0-001-seed0-outer2",
        "fit-D0-001-seed0-outer3",
        "fit-D0-001-seed0-outer4",
        "fit-D0-001-seed0-outer5",
        "fit-D0-001-seed0-outer6",
        "fit-I0-001-seed0-outer0",
        "fit-I0-001-seed0-outer1",
        "fit-I0-001-seed0-outer2",
        "fit-I0-001-seed0-outer3",
        "fit-I0-001-seed0-outer4",
        "fit-I0-001-seed0-outer5",
        "fit-I0-001-seed0-outer6",
        "fit-I0-001-seed0-outer7",
        "fit-I0-001-seed0-outer8",
        "fit-I0-001-seed4-outer0",
        "fit-I0-001-seed4-outer1",
        "fit-I0-001-seed4-outer2",
        "fit-I0-001-seed4-outer3",
        "fit-I0-001-seed4-outer4",
        "fit-I0-001-seed4-outer5",
        "fit-I0-001-seed4-outer6",
        "fit-I0-001-seed4-outer7",
        "fit-I0-001-seed4-outer8",
        "fit-S0-001-seed0-outer0",
        "fit-S0-001-seed0-outer1",
        "fit-S0-001-seed0-outer2"
      ],
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "12578c24b50b29c67bd65ac860da7b591ec64c6c4bf32133b92e7dc81acc6066",
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/repair1/SOURCE_CAPTURE.json",
        "sha256": "1611b5b22a958e53ffb448fe6a46f779baaf25f53ef8c971bfe9649f71d459b7"
      },
      "source_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "12578c24b50b29c67bd65ac860da7b591ec64c6c4bf32133b92e7dc81acc6066",
        "execution_seconds": 13019.206773042679,
        "queue_seconds": 1.8278789520263672,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10-full-w1",
        "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10-tx",
        "waiting_for_resources": false,
        "wall_seconds": 13021.034651994705
      }
    },
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "frozen_transaction_timeout",
        "estimate_note": "frozen execution timeout, separate from the qualification-derived process-hour estimate",
        "excluded": {
          "queue_hours": 4.545,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 4.545,
        "expected_training_hours": 7.0,
        "reason": "fits remaining budget",
        "remaining_hours": 11.263,
        "shortfall_hours": 0.0,
        "spent_hours": 18.737,
        "total_hours": 30.0
      },
      "fresh_fit_task_ids": [
        "fit-D0-001-seed4-outer5",
        "fit-D0-001-seed4-outer6",
        "fit-D0-001-seed4-outer7",
        "fit-D0-001-seed4-outer8",
        "fit-S0-001-seed4-outer6",
        "fit-S0-001-seed4-outer7",
        "fit-S0-001-seed4-outer8"
      ],
      "registered_at": "2026-11-24T12:29:21.058598+00:00",
      "replacement_contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
      "replacement_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
      "reused_task_ids": [
        "fit-D0-001-seed0-outer0",
        "fit-D0-001-seed0-outer1",
        "fit-D0-001-seed0-outer2",
        "fit-D0-001-seed0-outer3",
        "fit-D0-001-seed0-outer4",
        "fit-D0-001-seed0-outer5",
        "fit-D0-001-seed0-outer6",
        "fit-D0-001-seed0-outer7",
        "fit-D0-001-seed0-outer8",
        "fit-D0-001-seed4-outer0",
        "fit-D0-001-seed4-outer1",
        "fit-D0-001-seed4-outer2",
        "fit-D0-001-seed4-outer3",
        "fit-D0-001-seed4-outer4",
        "fit-I0-001-seed0-outer0",
        "fit-I0-001-seed0-outer1",
        "fit-I0-001-seed0-outer2",
        "fit-I0-001-seed0-outer3",
        "fit-I0-001-seed0-outer4",
        "fit-I0-001-seed0-outer5",
        "fit-I0-001-seed0-outer6",
        "fit-I0-001-seed0-outer7",
        "fit-I0-001-seed0-outer8",
        "fit-I0-001-seed4-outer0",
        "fit-I0-001-seed4-outer1",
        "fit-I0-001-seed4-outer2",
        "fit-I0-001-seed4-outer3",
        "fit-I0-001-seed4-outer4",
        "fit-I0-001-seed4-outer5",
        "fit-I0-001-seed4-outer6",
        "fit-I0-001-seed4-outer7",
        "fit-I0-001-seed4-outer8",
        "fit-S0-001-seed0-outer0",
        "fit-S0-001-seed0-outer1",
        "fit-S0-001-seed0-outer2",
        "fit-S0-001-seed0-outer3",
        "fit-S0-001-seed0-outer4",
        "fit-S0-001-seed0-outer5",
        "fit-S0-001-seed0-outer6",
        "fit-S0-001-seed0-outer7",
        "fit-S0-001-seed0-outer8",
        "fit-S0-001-seed4-outer0",
        "fit-S0-001-seed4-outer1",
        "fit-S0-001-seed4-outer2",
        "fit-S0-001-seed4-outer3",
        "fit-S0-001-seed4-outer4",
        "fit-S0-001-seed4-outer5"
      ],
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "ee228aa1ed837eb1f83e88a39624283c3ec041dfba3a236297b0f95ac8da239d",
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/repair2/SOURCE_CAPTURE.json",
        "sha256": "4cd2f7fd32b2cd83a7912e225322d6ef139603868217fca6dfa3041f9d590949"
      },
      "source_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "ee228aa1ed837eb1f83e88a39624283c3ec041dfba3a236297b0f95ac8da239d",
        "execution_seconds": 10152.82060432434,
        "queue_seconds": 16361.61447429657,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-full-w1",
        "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-tx",
        "waiting_for_resources": false,
        "wall_seconds": 26514.43507862091
      }
    },
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "runtime_anchor",
        "estimate_note": "registered runtime anchor planning estimate, not measured runtime",
        "excluded": {
          "queue_hours": 0.024,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 0.024,
        "expected_training_hours": 4.125,
        "reason": "fits remaining budget",
        "remaining_hours": 44.825,
        "shortfall_hours": 0.0,
        "spent_hours": 3.175,
        "total_hours": 48.0
      },
      "budget_check": {
        "cap_seconds": 172800,
        "closeout_reserve_seconds": 3600,
        "prior_verified_queue_seconds": 583.1742627620697,
        "remaining_seconds": 161365.3798558712,
        "transaction_timeout_seconds": 157494
      },
      "deferred_fit_count": 0,
      "fresh_fit_count": 30,
      "registered_at": "2026-11-28T16:05:16.812560+00:00",
      "replacement_contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
      "replacement_run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
      "reused_fit_count": 6,
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "5322b3c4a9a71deb3aae27fe3494d7e1c072065e55b9fb848936121b41de0102",
      "source_failure_record": {
        "failure_input_sha256": "a03c96e877aef732f3bb250c79834cddca12918cabbd3aa30774b0418e6a25f4",
        "path": "ai4s/programs/mvcnet/research/mvcnet-damvnet-001-development-v1_decision.yaml",
        "sha256": "699a392095bdf592aaaafef440f96f9135ae13964be9c883f9206c6280a2821e"
      },
      "source_ledger": {
        "path": "ai4s/programs/mvcnet/research/damvnet_001_20261128/runtime/recovery1/source_failure/transaction_status.json",
        "sha256": "4a4d7d7a855a8160363f798a062b0f936f396835d475968e1d2eeb1e007f37d7"
      },
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/damvnet_001_20261128/runtime/recovery1/SOURCE_CAPTURE.json",
        "sha256": "4ad423517b80d01cc0792d509353a0de3817ecefb037080585ea9299171833dd"
      },
      "source_run_id": "2026-11-28_mvcnet_damvnet_001_lab10-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "5322b3c4a9a71deb3aae27fe3494d7e1c072065e55b9fb848936121b41de0102",
        "execution_seconds": 7340.50480389595,
        "queue_seconds": 86.04651975631714,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10-full-w1",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10-tx",
        "waiting_for_resources": false,
        "wall_seconds": 7426.5513236522675
      }
    }
  ],
  "status": "WAITING_REMOTE",
  "updated_at": "2026-12-09T12:18:59.218781+00:00",
  "v3_follow_up": {
    "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-band-conditional-readout-002-development-v1_decision.yaml",
    "evidence_id": "AI4S-MVCNET-mvcnet-cross-band-conditional-readout-002-development-v1",
    "next_design": null,
    "reason": "mvcnet_cross_band_conditional_readout_002_single_development_round"
  },
  "vbr_r1_repair1_recovery": {
    "authorization_ref": "ai4s/programs/mvcnet/research/vbr-r1/execution/REPAIR1_AUTHORIZATION.json",
    "authorization_sha256": "48ede83524b13817920f342fbdcfa159cce0ddbe1ff9e719c338a40b4c62bfac",
    "campaign_budget_reset": false,
    "closeout_reserve_hours": 6,
    "contract_file_sha256": "d276bcbd0ed19b3fbbe77bc6ca782e23a5396b9287301525b26fe338c8aebff7",
    "contract_sha256": "2a0238f72648bf88011df9e711165081a03b310bbbaf04da8cd91b683feaa337",
    "dispatch_started": false,
    "new_fits_started": 0,
    "replacement_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair1",
    "source_failure_receipt_sha256": "d33b7257cd38b38ae0b56da519ffbcfd0b942229a3f2b2bbdc46f359346a407b",
    "source_failure_record_sha256": "91f8368394c93fa44072910cb7aca526293a39376d104eea37e83268e7b5978e",
    "source_invalid_retained": true,
    "source_round_id": "mvcnet-vbr-r1-screen-lab10-r1",
    "source_run_id": "2026-10-24_mvcnet_vbr_r1_lab10_r1-full-w1",
    "status": "READY_FOR_RECORD_RUN_NOT_REGISTERED_NOT_DISPATCHED",
    "transaction_cap_hours": 180,
    "transaction_id": "mvcnet-vbr-r1-tx-20261024-r1-repair1"
  },
  "vbr_r1_repair2_packfix1_recovery": {
    "authorization_ref": "ai4s/programs/mvcnet/research/vbr-r1/execution/REPAIR2_PACKFIX1_AUTHORIZATION.json",
    "authorization_sha256": "752672ce5101703222a3f0114a50d6906d2b98a20dd74f0357951bf4783cb2af",
    "campaign_budget_reset": false,
    "closeout_reserve_hours": 6,
    "completed_qualification_manifest_sha256": "cf44e6ba526da9067656180f7d873760c0f454403e4feb96ac7133d7dbfae9a6",
    "contract_sha256": "43e22c0e6dae8958a4ea73d828cf2cd066bdaaae712d4933bef6efdd5c0e8b8a",
    "dispatch_started": false,
    "fresh_qualification_task_ids": [
      "qualification-P0-seed69-outer0-replica1"
    ],
    "replacement_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair2-packfix1",
    "reused_technical_task_ids": [
      "qualification-B0-seed69-outer0",
      "qualification-B0-seed69-outer0-replica1",
      "qualification-N0-seed69-outer0",
      "qualification-N0-seed69-outer0-replica1",
      "qualification-P0-seed69-outer0",
      "qualification-S0-seed69-outer0",
      "qualification-S0-seed69-outer0-replica1"
    ],
    "science_fits_started": 0,
    "source_failure_record_sha256": "0e35b965f9d2d2b678ac8d54796ea6a60d81f31b522a6f95010e162cfe42c4b1",
    "source_invalid_retained": true,
    "source_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair1",
    "source_run_id": "2026-10-24_mvcnet_vbr_r1_lab10_r1_repair1-full-w1",
    "status": "READY_FOR_RECORD_RUN_NOT_DISPATCHED",
    "transaction_cap_hours": 170,
    "transaction_id": "mvcnet-vbr-r1-tx-20261025-r1-repair2-packfix1"
  },
  "vbr_r1_repair3_packfix2_recovery": {
    "authorization_ref": "ai4s/programs/mvcnet/research/vbr-r1/execution/repair3/AUTHORIZATION_PACKFIX2.json",
    "authorization_sha256": "d723cb60e21d810dabc9155b20909640f372ae518ffd1ad11adb0e812b389b1e",
    "campaign_budget_reset": false,
    "closeout_reserve_hours": 6,
    "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
    "cumulative_budget_hours": 275,
    "dispatch_started": false,
    "qualification_task_ids": [
      "qualification-B0-seed69-outer0",
      "qualification-B0-seed69-outer0-replica1",
      "qualification-S0-seed69-outer0",
      "qualification-S0-seed69-outer0-replica1",
      "qualification-N0-seed69-outer0",
      "qualification-N0-seed69-outer0-replica1",
      "qualification-P0-seed69-outer0",
      "qualification-P0-seed69-outer0-replica1"
    ],
    "qualification_verification_sha256": "6a7ffd4b42868dd5fe4f25f0a031b8e834cb66ded052a696559bb30bb7d54df4",
    "replacement_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair3",
    "science_cap_hours": 238,
    "science_fits_started": 0,
    "source_failure_record_sha256": "18ff60487d354d1d03fc036937cc71917b91c25e4416491cbd7e551da41209ba",
    "source_invalid_retained": true,
    "source_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair2-packfix1",
    "source_run_id": "2026-10-25_mvcnet_vbr_r1_lab10_r1_repair2_packfix1-full-w1",
    "status": "READY_FOR_RECORD_RUN_NOT_DISPATCHED",
    "transaction_cap_hours": 237.25,
    "transaction_id": "mvcnet-vbr-r1-tx-20261028-r1-repair3-packfix2"
  },
  "withdrawn_rounds": [
    {
      "bundle_id": "2026-08-31_ai4s_mvcnet_r02_seed78_b0p1_bundle_r1",
      "decision": "WITHDRAWN_BY_USER_NO_SCIENTIFIC_INTERPRETATION",
      "executor_id": "ccmu_lab",
      "intake_status": "intentionally_not_fetched_or_intaked",
      "reason": "user_ended_current_round_and_selected_lab10_for_next_round",
      "recorded_at": "2026-08-31",
      "remote_check_run_id": "2026-08-31_ai4s_mvcnet_r02_seed78_b0p1-check",
      "remote_check_status": "complete",
      "round_id": "mvcnet-r02-vcn-p1-independent-seed-confirmation-v0.1",
      "run_prefix": "2026-08-31_ai4s_mvcnet_r02_seed78_b0p1"
    }
  ],
  "xsn_r1_closeout": {
    "decision": "NO_SIGNAL",
    "evidence_id": "AI4S-MVCNET-mvcnet-xsn-r1-screen-lab10-r1-budget480",
    "final_cost": {
      "path": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/FINAL_COST.json",
      "sha256": "8ee531f98eccc7f46d5d7edea9bb7a861163e726057a6e01d294fb4b29cf2cf0"
    },
    "new_training_authorized": false,
    "precise_closure": {
      "path": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/PRECISE_CLOSURE.json",
      "sha256": "12220f30e8a993c7c3748c9bb8940235628e26f2473ba316c5b604a0f4355c6d"
    },
    "report": {
      "path": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/REPORT.md",
      "sha256": "c3a9f81f7f6bd436483fc48904b249669dc3d6fa78ef79ac5953b88132898a7a"
    }
  }
}

```
