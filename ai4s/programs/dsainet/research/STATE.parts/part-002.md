# State 阅读分段 2

完整脱敏文件：`ai4s/programs/dsainet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`97024970dae6caad6288784abdceeb34ed19e8d5bcca121a058f8e465f430a95`。UTF-8 字节范围：[500000, 1000000) / 1917037。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
_1_LC1r2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.387455463409424
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T11:42:54.385307+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "29024b327b5066e6d2e431132b85dec1de1592095bed0a3cf87222aa1e81d2c7",
                "execution_seconds": 270.00545597076416,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
                "transaction_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 270.00545597076416
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T17:42:48.166394+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "29024b327b5066e6d2e431132b85dec1de1592095bed0a3cf87222aa1e81d2c7",
                "execution_seconds": 21211.915272951126,
                "queue_seconds": 652.987076997757,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
                "transaction_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21864.902349948883
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-19T02:39:08.341612+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "29024b327b5066e6d2e431132b85dec1de1592095bed0a3cf87222aa1e81d2c7",
                "execution_seconds": 22522.801649808884,
                "queue_seconds": 652.987076997757,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
                "transaction_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 23175.78872680664
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-19T02:53:18.747231+00:00",
            "result": {
              "artifact_manifest_sha256": "4b65ba49e23d1971783027d728cac3ce13b2b816d6a21a2fbda9aa3d31d8aa86",
              "contract_sha256": "29024b327b5066e6d2e431132b85dec1de1592095bed0a3cf87222aa1e81d2c7",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
              "transaction_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "automatic_follow_up": false,
        "claim_created": false,
        "decision": "NO_SIGNAL",
        "exact_rule_kind": "P0_CUE_R1_INVESTMENT_RULE_V1",
        "frozen_gate_results": {
          "P0_vs_B0": {
            "both_seed_directions": true,
            "every_subject_mean_ge_minus3pp": false,
            "mean_accuracy": true,
            "mean_raw_nll_nonincrease": false,
            "pass": false
          },
          "P0_vs_S0": {
            "both_seed_directions": true,
            "every_subject_mean_ge_minus3pp": false,
            "mean_accuracy": true,
            "mean_raw_nll_nonincrease": false,
            "pass": false
          }
        },
        "reason": "Both exact frozen net-utility contrasts must pass; raw-NLL and subject-harm gates fail despite positive mean ACC.",
        "round_id": "p0-cue-r1-costcal-r1",
        "scope": "Exact P0-CUE-R1 current source6/select1/audit1 cue4 development protocol; not all P0 variants or general mechanisms."
      },
      "decision_record": "ai4s/programs/dsainet/research/p0-cue-r1-costcal-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-p0-cue-r1-costcal-r1",
      "round_id": "p0-cue-r1-costcal-r1",
      "run": {
        "bundle_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 64.974,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-10-23T18:30:41.320993+00:00",
        "round_id": "p0-cue-r1-costcal-r1",
        "run_prefix": "2026-10-24_dsainet_p0_cue_r1_costcal_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-23T18:34:06.718184+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-23T18:34:08.899929+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-23T18:34:25.883997+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4c85683a4e5e4732d4f52a7d71fb3d89afbf6fdaa73106c2d2ada33371677a59",
                "execution_seconds": 14.687018394470215,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
                "transaction_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14.687018394470215
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-23T18:36:49.048257+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4c85683a4e5e4732d4f52a7d71fb3d89afbf6fdaa73106c2d2ada33371677a59",
                "execution_seconds": 157.85014653205872,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
                "transaction_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 157.85014653205872
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-24T03:58:52.661204+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4c85683a4e5e4732d4f52a7d71fb3d89afbf6fdaa73106c2d2ada33371677a59",
                "execution_seconds": 11131.197738647461,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
                "transaction_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11131.197738647461
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-24T04:04:14.709491+00:00",
            "result": {
              "artifact_manifest_sha256": "122b7739c8f0f2309c13e23867a589b0e939c06146fe0562e914f69d93144729",
              "contract_sha256": "4c85683a4e5e4732d4f52a7d71fb3d89afbf6fdaa73106c2d2ada33371677a59",
              "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
              "transaction_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "automatic_follow_up": false,
        "claim_created": false,
        "decision": "NO_SIGNAL",
        "exact_rule_kind": "P0_CUE_R2_LS010_INVESTMENT_V1",
        "frozen_gate_results": {
          "P0_LS_vs_B0_CE": {
            "each_seed_strictly_positive": true,
            "mean_acc": true,
            "mean_raw_nll_nonincrease": true,
            "per_subject_floor": false
          },
          "P0_LS_vs_B0_LS": {
            "each_seed_strictly_positive": true,
            "mean_acc": true,
            "mean_raw_nll_nonincrease": true,
            "per_subject_floor": false
          },
          "P0_LS_vs_S0_CE": {
            "each_seed_strictly_positive": true,
            "mean_acc": true,
            "mean_raw_nll_nonincrease": true,
            "per_subject_floor": false
          },
          "P0_LS_vs_S0_LS": {
            "each_seed_strictly_positive": false,
            "mean_acc": true,
            "mean_raw_nll_nonincrease": true,
            "per_subject_floor": false
          }
        },
        "reason": "All four frozen subject-risk gates fail; P0-LS vs S0-LS also fails seed0 strict positivity, despite positive mean accuracy and lower raw NLL.",
        "round_id": "p0-cue-r2-recover53",
        "scope": "Fixed LS epsilon0.10 P0-CUE-R2 exposed development instance only, not all P0 variants."
      },
      "decision_record": "ai4s/programs/dsainet/research/p0-cue-r2-recover53_decision.yaml",
      "evidence_id": "AI4S-DSAINET-p0-cue-r2-recover53",
      "round_id": "p0-cue-r2-recover53",
      "run": {
        "bundle_id": "2026-10-28_dsainet_p0_cue_r2_recover53",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.283,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 55,
        "recorded_at": "2026-10-28T05:56:32.597587+00:00",
        "round_id": "p0-cue-r2-recover53",
        "run_prefix": "2026-10-28_dsainet_p0_cue_r2_recover53",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-28T05:59:00.326729+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-28T05:59:04.593813+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T05:59:41.513053+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1b19048a796f2a4366cc216c5d31b5c0145fc50af62c11b3ac31143464709006",
                "execution_seconds": 32.279359102249146,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1",
                "transaction_id": "2026-10-28_dsainet_p0_cue_r2_recover53-tx",
                "waiting_for_resources": false,
                "wall_seconds": 32.279359102249146
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T07:10:05.674845+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1b19048a796f2a4366cc216c5d31b5c0145fc50af62c11b3ac31143464709006",
                "execution_seconds": 979.5545961856842,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1",
                "transaction_id": "2026-10-28_dsainet_p0_cue_r2_recover53-tx",
                "waiting_for_resources": false,
                "wall_seconds": 979.5545961856842
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-28T07:17:00.320699+00:00",
            "result": {
              "artifact_manifest_sha256": "c0371f6c2a16f2c55a1b5e1851d00b39b6c6dcbbb0c91da39d0965a03658cc61",
              "contract_sha256": "1b19048a796f2a4366cc216c5d31b5c0145fc50af62c11b3ac31143464709006",
              "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1",
              "transaction_id": "2026-10-28_dsainet_p0_cue_r2_recover53-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "record": "ai4s/programs/dsainet/research/p0-cue-r3-cvar/closeout/REPORT.md",
        "scope": "independent recovered development artifacts; standard intake false"
      },
      "independent_revalidation": {
        "A_net_utility_pass": false,
        "B_parent_retention_pass": false,
        "audits": 18,
        "contract_sha256": "607b8efa174bb0c68cd2d4757710f47e9f41547e9ae1a331548da001b4e39b9c",
        "decision": "NO_SIGNAL_STOP_CUE4_CONTINUOUS_TUNING",
        "evidence_id": "DSAINET-P0-CUE-R3-CVAR-RECOVERED-ANALYSIS-20261028",
        "fits": 18,
        "follow_up_disposition": "STOP_CUE4_CONTINUOUS_TUNING; no further dispatch; preserve historical candidate and prior negative evidence",
        "formal_claim": false,
        "independent_index_sha256": "c0be0ac1654bf609c8c810ad25138bbea053fb4122b56183549574b27257d22f",
        "local_recompute_sha256": "e2ae64d16deaf9665e340079df26db78ff633439cb7041ee35ac5f4d102e99d0",
        "observed_at": "2026-10-28T14:42:12.755782+00:00",
        "original_run_status": "FAILED_PRESERVED",
        "proof_sha256": "f9881f8964083876693a01b06f7de461b30f28e5b36e467bdfb23f7477db1275",
        "reference_cells": 90,
        "remaining_campaign_hours_snapshot": 27.389751846326718,
        "report": "ai4s/programs/dsainet/research/p0-cue-r3-cvar/closeout/REPORT.md",
        "report_sha256": "c99d3b82b30de9082896f1fcf48dc8b060928e075768113d3ebda7b5d38c51e1",
        "result_sha256": "0ee56e29221335b331de32b050a410962ff396c900d779916aab594d574def29",
        "revalidation_status": "PASS_EXISTING_ARTIFACT_REVALIDATION",
        "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
        "standard_verified_intake": false,
        "transaction_id": "2026-10-28_dsainet_p0_cue_r3_cvar-tx"
      },
      "original_run_terminal_status": "FAILED",
      "round_id": "p0-cue-r3-cvar",
      "run": {
        "bundle_id": "2026-10-28_dsainet_p0_cue_r3_cvar",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 20,
        "recorded_at": "2026-10-28T10:58:36.968637+00:00",
        "round_id": "p0-cue-r3-cvar",
        "run_prefix": "2026-10-28_dsainet_p0_cue_r3_cvar",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-28T10:59:13.735443+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-28T10:59:15.937275+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T10:59:53.360798+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "607b8efa174bb0c68cd2d4757710f47e9f41547e9ae1a331548da001b4e39b9c",
                "execution_seconds": 35.16918325424194,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
                "transaction_id": "2026-10-28_dsainet_p0_cue_r3_cvar-tx",
                "waiting_for_resources": false,
                "wall_seconds": 35.16918325424194
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T11:01:15.463622+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "607b8efa174bb0c68cd2d4757710f47e9f41547e9ae1a331548da001b4e39b9c",
                "execution_seconds": 117.27505850791931,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
                "transaction_id": "2026-10-28_dsainet_p0_cue_r3_cvar-tx",
                "waiting_for_resources": false,
                "wall_seconds": 117.27505850791931
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-28T14:40:31.873519+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "607b8efa174bb0c68cd2d4757710f47e9f41547e9ae1a331548da001b4e39b9c",
                "execution_seconds": 1987.7884907722473,
                "queue_seconds": 6.154411554336548,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
                "transaction_id": "2026-10-28_dsainet_p0_cue_r3_cvar-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1993.9429023265839
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "G1_net_utility_pass": false,
        "G2_asymmetric_structure_pass": true,
        "G3_joint_prediction_pass": true,
        "I_ACC_supports_same_direction_interaction": false,
        "automatic_follow_up": false,
        "claim_created": false,
        "claim_status": "NOT_A_FORMAL_CLAIM",
        "contract_sha256": "259f683fa93b9910e311be410bbe058d394cb563b06fe38a5186624f1af03ccd",
        "decision": "NO_SIGNAL",
        "evidence_id": "DSAINET-P0-PF-R1-PACKFIX1-REVALIDATED-ANALYSIS-20261029",
        "exact_rule_kind": "P0_PF_R1_FROZEN_GATES_V1",
        "full_payload_local": false,
        "intake_scope": "remote_analysis_key_delivery_revalidated",
        "investment_decision": "NO_SIGNAL_STOP_PF_R1",
        "program_id": "dsainet",
        "reason": "G1 fails against matched LS anchors and R2 parent retention; I_ACC is negative. G2/G3 remain bounded exposed-development signals.",
        "recorded_at": "2026-10-29T11:56:23.546781+00:00",
        "research_id": "p0-pf-r1",
        "role": "exposed_development_revalidated_analysis",
        "round_id": "p0-pf-r1-science1-packfix1",
        "run_action": "NO_RUN",
        "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
        "schema_version": "dsainet-pf-r1-revalidated-analysis-decision-v1",
        "scope": "Fixed equal-probability-fusion PF-R1 exposed development instance; not closure of all asymmetric P0 structures.",
        "source_artifact_manifest_sha256": "cb6e9cebb2d53d73fc85ac05a103614a58633c4a1c482d5c65ad30c8c3defca4",
        "source_run_status": "COMPLETE_PRESERVED",
        "sources": {
          "acceptance": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/reports/KEY_DELIVERY_ACCEPTANCE.json",
            "sha256": "15e9cc9aa2b8ad9007c6fa8ce7bce324853e61d184c38c48bc47c114da3d16c4"
          },
          "delivery_receipt": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/KEY_EVIDENCE/DELIVERY_RECEIPT.json",
            "sha256": "678cfc64ffb8f030faab880db994ee07babb6c4958f344c6d638cbd5098b70b1"
          },
          "external_review": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/review/REVIEW_RESPONSE.md",
            "sha256": "e0793db95d8624d923bf3e50f8ce2b40777597ffaa0da7c4aea83b6e1f9199e3"
          },
          "external_trace": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/review/TRACE_META.json",
            "sha256": "d0d9bd5f201a13c13570678eadb9fc043747bd2f0485b9746995aa3e5794014b"
          },
          "independent_recompute": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/reports/INDEPENDENT_RECOMPUTE.json",
            "sha256": "073fe9dd2da7cacc2297b06abd3b5ad11eb7f46d303ef04cdf4f2c5d80d6100b"
          },
          "local_frozen_analysis": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/reports/LOCAL_RECOMPUTE.json",
            "sha256": "67b683561d39f318873a9357613b33fbd55c9ab6c2ea2da63a5e003e7d1d6a59"
          },
          "report": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/REPORT_ZH.md",
            "sha256": "7bab1bd5244fabeec95a632bd3d2451d1dc87efce9ab406a30c7509a10855e37"
          },
          "review_disposition": {
            "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/review/REVIEW_DISPOSITION.md",
            "sha256": "471dab8b04a09c9140c3dc4e9cc95290b6887d6652a68799181f609892fd0864"
          }
        },
        "standard_analysis_v1_intake": false,
        "standard_verified_intake": false
      },
      "decision_record": "ai4s/programs/dsainet/research/p0-pf-r1-science1-packfix1_decision.yaml",
      "evidence_id": "DSAINET-P0-PF-R1-PACKFIX1-REVALIDATED-ANALYSIS-20261029",
      "independent_revalidation": {
        "G1": false,
        "G2": true,
        "G3": true,
        "I": false,
        "acceptance": {
          "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/reports/KEY_DELIVERY_ACCEPTANCE.json",
          "sha256": "15e9cc9aa2b8ad9007c6fa8ce7bce324853e61d184c38c48bc47c114da3d16c4"
        },
        "audits": 90,
        "automatic_follow_up": false,
        "budget": {
          "closeout_included_hours": 4,
          "execution_seconds_this_run": 2356.4859709739685,
          "idle_or_stopped_refund_hours": 0,
          "original_start": "2026-10-23T13:28:00+00:00",
          "remaining_campaign_hours_snapshot": 23.153421013439015,
          "science_node_limit_hours": 23,
          "snapshot_at": "2026-10-29T11:56:23.546781+00:00",
          "total_hours": 157,
          "transaction_limit_hours": 27,
          "verified_resource_queue_seconds": 31055.862429380417
        },
        "contract_sha256": "259f683fa93b9910e311be410bbe058d394cb563b06fe38a5186624f1af03ccd",
        "decision": "NO_SIGNAL_STOP_PF_R1",
        "decision_record": {
          "path": "ai4s/programs/dsainet/research/p0-pf-r1-science1-packfix1_decision.yaml",
          "sha256": "395439da0f78dcd5dee102e645bf4b417c85001537cd2a90f68bb4c347179e15"
        },
        "delivery_receipt": {
          "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/KEY_EVIDENCE/DELIVERY_RECEIPT.json",
          "sha256": "678cfc64ffb8f030faab880db994ee07babb6c4958f344c6d638cbd5098b70b1"
        },
        "evidence_id": "DSAINET-P0-PF-R1-PACKFIX1-REVALIDATED-ANALYSIS-20261029",
        "external_review": {
          "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/review/REVIEW_RESPONSE.md",
          "sha256": "e0793db95d8624d923bf3e50f8ce2b40777597ffaa0da7c4aea83b6e1f9199e3"
        },
        "failed_audits": 0,
        "failed_fits": 0,
        "fits": 90,
        "follow_up_disposition": "STOP_FIXED_PF_R1; NO_NEW_EXPERIMENT; retain bounded structure clues, all old Runs and evidence",
        "formal_claim": false,
        "full_payload_local": false,
        "historical_cells": 90,
        "intake_scope": "remote_analysis_key_delivery_revalidated",
        "key_files_verified": 682,
        "observed_at": "2026-10-29T11:56:23.546781+00:00",
        "remote_artifact_files": 2008,
        "remote_full_artifact_verification": true,
        "report": {
          "path": "ai4s/programs/dsainet/research/p0-pf-r1/analysis_closeout/REPORT_ZH.md",
          "sha256": "7bab1bd5244fabeec95a632bd3d2451d1dc87efce9ab406a30c7509a10855e37"
        },
        "revalidation_status": "PASS_REVALIDATED_KEY_DELIVERY",
        "role": "exposed_development_revalidated_analysis",
        "round_id": "p0-pf-r1-science1-packfix1",
        "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
        "source_run_status": "COMPLETE_PRESERVED",
        "standard_analysis_v1_intake": false,
        "standard_verified_intake": false
      },
      "original_run_terminal_status": "COMPLETE_PRESERVED",
      "round_id": "p0-pf-r1-science1-packfix1",
      "run": {
        "bundle_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.41646869707033,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 91,
        "recorded_at": "2026-10-29T07:50:45.745950+00:00",
        "round_id": "p0-pf-r1-science1-packfix1",
        "run_prefix": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-29T07:51:48.299894+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-29T07:51:59.054452+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-29T07:54:14.469117+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "259f683fa93b9910e311be410bbe058d394cb563b06fe38a5186624f1af03ccd",
                "execution_seconds": 133.52719449996948,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
                "transaction_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 133.52719449996948
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-29T10:56:29.184369+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "259f683fa93b9910e311be410bbe058d394cb563b06fe38a5186624f1af03ccd",
                "execution_seconds": 2356.4859709739685,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
                "transaction_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2356.4859709739685
              }
            }
          }
        ]
      }
    },
    {
      "completed_at": "2026-11-05T13:09:08.803027+00:00",
      "decision": "STOP_FIXED_DS07_R1_NO_AUTOMATIC_EXPANSION",
      "decision_record": "ai4s/programs/dsainet/research/ds07-r1/analysis_20261105/DECISION.json",
      "evidence_id": "DSAINET-DS07-R1-MERGED-VERIFIED-ANALYSIS-20261105",
      "mixed_provenance": true,
      "round_id": "ds07-r1-audit18-r18fix1",
      "run": {
        "bundle_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 2,
        "recorded_at": "2026-11-05T12:11:18.488398+00:00",
        "round_id": "ds07-r1-audit18-r18fix1",
        "run_prefix": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-05T12:12:57.701803+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-05T12:18:13.335709+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-05T12:18:47.080909+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95372fc340bc257e5b42dd11c80ec909ab53e5f81defd1202693f750d6749caa",
                "execution_seconds": 32.21760702133179,
                "queue_seconds": 0.8470947742462158,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
                "transaction_id": "dsainet-ds07-r1-audit18-r18fix1",
                "waiting_for_resources": false,
                "wall_seconds": 33.064701795578
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-05T12:22:30.670116+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "95372fc340bc257e5b42dd11c80ec909ab53e5f81defd1202693f750d6749caa",
                "execution_seconds": 83.5814757347107,
                "queue_seconds": 0.8470947742462158,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
                "transaction_id": "dsainet-ds07-r1-audit18-r18fix1",
                "waiting_for_resources": false,
                "wall_seconds": 84.42857050895691
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-05T12:53:34.876208+00:00",
            "result": {
              "analysis_receipt_sha256": "50d281479aef6a12015c6c0c058c89b245db75e39326ab6107800b1c9c9d72d0",
              "artifact_manifest_sha256": "472328bb9c78bbf8b431cfaa8d1c6dd01fc061b6ff56f24d03c7f873e36bcc9c",
              "contract_sha256": "95372fc340bc257e5b42dd11c80ec909ab53e5f81defd1202693f750d6749caa",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
              "transaction_id": "dsainet-ds07-r1-audit18-r18fix1",
              "transfer_bytes": 1101797,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-window-spatial-r1-dispatch1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-window-spatial-r1-dispatch1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-window-spatial-r1-dispatch1",
      "round_id": "dsainet-window-spatial-r1-dispatch1",
      "run": {
        "bundle_id": "2026-11-22_dsainet_window_spatial_r1_bundle-dispatch1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 25,
        "recorded_at": "2026-11-21T17:57:55.718935+00:00",
        "round_id": "dsainet-window-spatial-r1-dispatch1",
        "run_prefix": "2026-11-22_dsainet_window_spatial_r1-dispatch1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-21T17:58:32.755119+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-21T17:58:36.062856+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-21T17:58:50.049602+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c73d6487de1a1a480b649bb6b3b4b0d9b2cf266eeeb1ee310336884992139d86",
                "execution_seconds": 2.0209758281707764,
                "queue_seconds": 11.022992372512817,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
                "transaction_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13.043968200683594
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-21T18:00:28.565232+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c73d6487de1a1a480b649bb6b3b4b0d9b2cf266eeeb1ee310336884992139d86",
                "execution_seconds": 2.2597105503082275,
                "queue_seconds": 109.2985532283783,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
                "transaction_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 111.55826377868652
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T02:24:23.539474+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "c73d6487de1a1a480b649bb6b3b4b0d9b2cf266eeeb1ee310336884992139d86",
                "execution_seconds": 522.7418484687805,
                "queue_seconds": 5994.925134897232,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
                "transaction_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6517.666983366013
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "PROMISING_INCOMPLETE",
        "disposition": "BASELINE_INADEQUATE",
        "round_id": "dsainet-b0-convtime-decoupling-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-convtime-decoupling-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-convtime-decoupling-r1",
      "round_id": "dsainet-b0-convtime-decoupling-r1",
      "run": {
        "bundle_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-22T03:38:10.802530+00:00",
        "round_id": "dsainet-b0-convtime-decoupling-r1",
        "run_prefix": "2026-11-22_dsainet_b0_convtime_decoupling_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-22T03:38:50.515651+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-22T03:38:54.052681+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T03:39:10.408463+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ab0b6240fdc8da9b4ec310e2913bd9a089f24be481e5dd70697827641c5524e9",
                "execution_seconds": 13.683139562606812,
                "queue_seconds": 1.914212942123413,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
                "transaction_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.597352504730225
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T08:41:27.725673+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ab0b6240fdc8da9b4ec310e2913bd9a089f24be481e5dd70697827641c5524e9",
                "execution_seconds": 707.0253300666809,
                "queue_seconds": 2.821622133255005,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
                "transaction_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 709.8469521999359
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-22T08:42:17.512156+00:00",
            "result": {
              "analysis_receipt_sha256": "b79407a37e0b4c1af719676f4b1cd638ef83794f7c37fd04404540bfc7e225db",
              "artifact_manifest_sha256": "318a09191bd94d98cd9777e3eddeda1081267faf36f88c4627e148e51fab5be2",
              "contract_sha256": "ab0b6240fdc8da9b4ec310e2913bd9a089f24be481e5dd70697827641c5524e9",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
              "transaction_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-tx",
              "transfer_bytes": 304128,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_UNIFORM_GRID_UTILITY_RISK",
        "round_id": "dsainet-b0-attention-token-grid-r1-py39fix1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-attention-token-grid-r1-py39fix1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-attention-token-grid-r1-py39fix1",
      "round_id": "dsainet-b0-attention-token-grid-r1-py39fix1",
      "run": {
        "bundle_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 25,
        "recorded_at": "2026-11-22T14:56:41.625852+00:00",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-11-22_dsainet_b0_attention_token_grid_r1-full-w1",
        "round_id": "dsainet-b0-attention-token-grid-r1-py39fix1",
        "run_prefix": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-22T14:57:24.189070+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-22T14:57:28.953692+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T14:57:44.179204+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "12b63a825011fbc1762c5a029554b6ef5d3ffb4a77396f96365c5d5fbfde1988",
                "execution_seconds": 12.524748802185059,
                "queue_seconds": 1.636237382888794,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
                "transaction_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14.160986185073853
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T14:58:16.378812+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "12b63a825011fbc1762c5a029554b6ef5d3ffb4a77396f96365c5d5fbfde1988",
                "execution_seconds": 43.07757639884949,
                "queue_seconds": 3.2690937519073486,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
                "transaction_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 46.346670150756836
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T15:38:16.642315+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "12b63a825011fbc1762c5a029554b6ef5d3ffb4a77396f96365c5d5fbfde1988",
                "execution_seconds": 1462.9576227664948,
                "queue_seconds": 4.869950771331787,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
                "transaction_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1467.8275735378265
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-22T15:43:36.143745+00:00",
            "result": {
              "analysis_receipt_sha256": "70792e9896c18fb97ca3cfdf97b6f6d7921d564ce61caa16d83255fe4c41731a",
              "artifact_manifest_sha256": "dbdbcbf51506c6ff731e2691f7684f8caf9faacbbae3b29bb9a104e1b5b8a924",
              "contract_sha256": "12b63a825011fbc1762c5a029554b6ef5d3ffb4a77396f96365c5d5fbfde1988",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
              "transaction_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-tx",
              "transfer_bytes": 404263,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SPATIAL_FIRST_UTILITY_RISK",
        "round_id": "dsainet-b0-spatial-first-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-spatial-first-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-spatial-first-r1",
      "round_id": "dsainet-b0-spatial-first-r1",
      "run": {
        "bundle_id": "2026-11-23_dsainet_b0_spatial_first_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-22T16:20:26.791740+00:00",
        "round_id": "dsainet-b0-spatial-first-r1",
        "run_prefix": "2026-11-23_dsainet_b0_spatial_first_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-22T16:21:05.713457+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-22T16:21:10.441420+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T16:21:25.530926+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bbbbeb684477a8f26cd3afc0c3acda4ae312a4db4fda8d2935e16bebf280c440",
                "execution_seconds": 1.89591646194458,
                "queue_seconds": 12.366474628448486,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_first_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 14.262391090393066
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-22T16:55:57.934814+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bbbbeb684477a8f26cd3afc0c3acda4ae312a4db4fda8d2935e16bebf280c440",
                "execution_seconds": 6.813194751739502,
                "queue_seconds": 2079.566842317581,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_first_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2086.3800370693207
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T01:46:05.461929+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bbbbeb684477a8f26cd3afc0c3acda4ae312a4db4fda8d2935e16bebf280c440",
                "execution_seconds": 1280.6854801177979,
                "queue_seconds": 14444.811123371124,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_first_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15725.496603488922
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-23T01:46:52.353568+00:00",
            "result": {
              "analysis_receipt_sha256": "05b1915867cc504e96977a036347555887a10a9b2056fb3f0824a82d0ad30bd0",
              "artifact_manifest_sha256": "226064469e6772ca2ac3ec747a582108f977da26307b79db0094298c50d17fe7",
              "contract_sha256": "bbbbeb684477a8f26cd3afc0c3acda4ae312a4db4fda8d2935e16bebf280c440",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
              "transaction_id": "2026-11-23_dsainet_b0_spatial_first_r1-tx",
              "transfer_bytes": 310668,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_POINTWISE_SHARING_UTILITY_RISK",
        "round_id": "dsainet-b0-convtime-pointwise-tying-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-convtime-pointwise-tying-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-convtime-pointwise-tying-r1",
      "round_id": "dsainet-b0-convtime-pointwise-tying-r1",
      "run": {
        "bundle_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1_gpucheck1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-23T02:28:42.497814+00:00",
        "round_id": "dsainet-b0-convtime-pointwise-tying-r1",
        "run_prefix": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-23T02:28:58.761418+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-23T02:29:03.139699+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T02:29:21.231877+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5047d967af17b3ca44800e1accb5d77f16bb560b804e769a05c3a7550a3b30c6",
                "execution_seconds": 13.681154251098633,
                "queue_seconds": 3.6527915000915527,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.333945751190186
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T04:41:53.023610+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5047d967af17b3ca44800e1accb5d77f16bb560b804e769a05c3a7550a3b30c6",
                "execution_seconds": 1446.8707582950592,
                "queue_seconds": 7.3119120597839355,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1454.1826703548431
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-23T05:05:37.025612+00:00",
            "result": {
              "analysis_receipt_sha256": "fa32040419c55dadcd395fb771d919c9ecf268967a7d376351f36c2d406e7858",
              "artifact_manifest_sha256": "8f09bf9811e8541218011d8fd9486a90bf887b0b429933b609f79a669a2e997c",
              "contract_sha256": "5047d967af17b3ca44800e1accb5d77f16bb560b804e769a05c3a7550a3b30c6",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
              "transaction_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-tx",
              "transfer_bytes": 320706,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_FIXED_SPATIAL_RADIUS",
        "round_id": "dsainet-b0-spatial-filter-radius-r1-repair1-gpu1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-spatial-filter-radius-r1-repair1-gpu1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-spatial-filter-radius-r1-repair1-gpu1",
      "round_id": "dsainet-b0-spatial-filter-radius-r1-repair1-gpu1",
      "run": {
        "bundle_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.2,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 2,
        "recorded_at": "2026-11-23T12:36:38.694321+00:00",
        "round_id": "dsainet-b0-spatial-filter-radius-r1-repair1-gpu1",
        "run_prefix": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-23T12:36:57.217848+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-23T12:37:00.892339+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T12:37:30.219241+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "64640ec460385163defd6d5549025e63ee5fe4875002df7cecb6b1edd8d9edb7",
                "execution_seconds": 24.993239641189575,
                "queue_seconds": 3.5369114875793457,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 28.53015112876892
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T12:40:47.148999+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "64640ec460385163defd6d5549025e63ee5fe4875002df7cecb6b1edd8d9edb7",
                "execution_seconds": 189.94289135932922,
                "queue_seconds": 3.5369114875793457,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 193.47980284690857
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-23T12:41:31.154230+00:00",
            "result": {
              "analysis_receipt_sha256": "873130bf291b629ab0648948ef490d124a86d4498fdcc350c313d8ae4e707b00",
              "artifact_manifest_sha256": "0b701b105fef1b63dff5021fe6d2cdb6532c432356f3b051ab2dc60b73982acf",
              "contract_sha256": "64640ec460385163defd6d5549025e63ee5fe4875002df7cecb6b1edd8d9edb7",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
              "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-tx",
              "transfer_bytes": 249101,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_CONVTIME_DC_SPLIT",
        "round_id": "dsainet-b0-convtime-dc-split-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-convtime-dc-split-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-convtime-dc-split-r1",
      "round_id": "dsainet-b0-convtime-dc-split-r1",
      "run": {
        "bundle_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1_analyzefix1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-23T13:07:07.215312+00:00",
        "round_id": "dsainet-b0-convtime-dc-split-r1",
        "run_prefix": "2026-11-23_dsainet_b0_convtime_dc_split_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-23T13:07:25.501698+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-23T13:07:28.929701+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T13:07:48.301517+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "04314e4ed9ae7a985c7ad0b4a773c980ccd2100cc67f978eb223af88170c3666",
                "execution_seconds": 14.949247360229492,
                "queue_seconds": 3.5171091556549072,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.4663565158844
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T14:33:51.615604+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "04314e4ed9ae7a985c7ad0b4a773c980ccd2100cc67f978eb223af88170c3666",
                "execution_seconds": 1363.4385616779327,
                "queue_seconds": 5.2341628074646,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1368.6727244853973
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-23T14:35:33.445084+00:00",
            "result": {
              "analysis_receipt_sha256": "7d2352337192a27108d04bd4c5097112f8dcfeffda1d2e672ac51ecc81aff80e",
              "artifact_manifest_sha256": "d8dcfd1fb0305c782758fcda1f97ee95e6d88d787932dee6284fe184f0064320",
              "contract_sha256": "04314e4ed9ae7a985c7ad0b4a773c980ccd2100cc67f978eb223af88170c3666",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
              "transaction_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-tx",
              "transfer_bytes": 320205,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SPATIAL_GRAPH_BASIS",
        "round_id": "dsainet-b0-spatial-graph-basis-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-spatial-graph-basis-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-spatial-graph-basis-r1",
      "round_id": "dsainet-b0-spatial-graph-basis-r1",
      "run": {
        "bundle_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-23T16:16:00.680904+00:00",
        "round_id": "dsainet-b0-spatial-graph-basis-r1",
        "run_prefix": "2026-11-24_dsainet_b0_spatial_graph_basis_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-23T16:16:34.025672+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-23T16:16:37.587285+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T16:17:22.061984+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "18e785e969bb51545bcf7ff590cfe09fc21824a979e34dbde8449d968296fd5a",
                "execution_seconds": 1.939897060394287,
                "queue_seconds": 41.6412410736084,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1",
                "transaction_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 43.581138134002686
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-24T01:12:05.605819+00:00",
            "result": {
              "analysis_receipt_sha256": "f73b655427f8a57d338e2a412c78dc27f52bbed8964971aebfb75bca2e214c2c",
              "artifact_manifest_sha256": "3a38b4e6ff67913b005b7cac153b1e6d91690b4f7bc341ec502751f368a39db0",
              "contract_sha256": "18e785e969bb51545bcf7ff590cfe09fc21824a979e34dbde8449d968296fd5a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1",
              "transaction_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-tx",
              "transfer_bytes": 319605,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_INTER_FFN_CENTER",
        "round_id": "dsainet-b0-inter-ffn-center-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-inter-ffn-center-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-inter-ffn-center-r1",
      "round_id": "dsainet-b0-inter-ffn-center-r1",
      "run": {
        "bundle_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-24T01:30:46.093364+00:00",
        "round_id": "dsainet-b0-inter-ffn-center-r1",
        "run_prefix": "2026-11-24_dsainet_b0_inter_ffn_center_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-24T01:31:13.376026+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-24T01:31:17.108078+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-24T01:31:49.219294+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b9e4bbb6c51ba171ba94d56065895854acd601375b088120bb9c9bcf5df5d6a6",
                "execution_seconds": 3.5913188457489014,
                "queue_seconds": 26.794955730438232,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1",
                "transaction_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 30.386274576187134
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-24T06:17:37.353976+00:00",
            "result": {
              "analysis_receipt_sha256": "f56036497ccdaa76970b437291022d69d6c508f74c8aa4a71319a1ef3c96a77a",
              "artifact_manifest_sha256": "7078dd962d983f81238cc28f0461da1fb2182451525a0adbdf9b7bdef1e4fdfd",
              "contract_sha256": "b9e4bbb6c51ba171ba94d56065895854acd601375b088120bb9c9bcf5df5d6a6",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1",
              "transaction_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-tx",
              "transfer_bytes": 321498,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_INTRA_FFN_AFFINE_QUOTIENT",
        "round_id": "dsainet-b0-intra-ffn-affine-quotient-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-intra-ffn-affine-quotient-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-intra-ffn-affine-quotient-r1",
      "round_id": "dsainet-b0-intra-ffn-affine-quotient-r1",
      "run": {
        "bundle_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-24T07:02:12.946760+00:00",
        "round_id": "dsainet-b0-intra-ffn-affine-quotient-r1",
        "run_prefix": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-24T07:02:41.625873+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-24T07:02:45.105685+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-24T07:03:05.606305+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "246b1d7f649255997325a9a8daff3b4bdbef75235f6ba46073487a804c064c48",
                "execution_seconds": 2.0920727252960205,
                "queue_seconds": 17.356343746185303,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
                "transaction_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 19.448416471481323
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-24T12:03:46.506804+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "246b1d7f649255997325a9a8daff3b4bdbef75235f6ba46073487a804c064c48",
                "execution_seconds": 1407.2610478401184,
                "queue_seconds": 5000.789640903473,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
                "transaction_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6408.050688743591
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-24T12:05:02.500735+00:00",
            "result": {
              "analysis_receipt_sha256": "e5c8f827f87e68a2d4449cdb985abf323a25f801bfafb93169b5c519454f5181",
              "artifact_manifest_sha256": "0120561cf5f13fb4fd7d82de304ea16d9b797c08ed79ff38b56fc7105dcdfbb5",
              "contract_sha256": "246b1d7f649255997325a9a8daff3b4bdbef75235f6ba46073487a804c064c48",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
              "transaction_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-tx",
              "transfer_bytes": 324411,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_PATCH_PREELU_POLYPHASE",
        "round_id": "dsainet-b0-patch-preelu-polyphase-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-b0-patch-preelu-polyphase-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-b0-patch-preelu-polyphase-r1",
      "round_id": "dsainet-b0-patch-preelu-polyphase-r1",
      "run": {
        "bundle_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-24T14:25:40.350010+00:00",
        "round_id": "dsainet-b0-patch-preelu-polyphase-r1",
        "run_prefix": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-24T14:26:12.626806+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-24T14:26:16.237347+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-24T14:27:16.954120+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9c6bc4425954a9520c116e432f404043d3860a3155bee8c15ce881d9dafbe59c",
                "execution_seconds": 57.345739126205444,
                "queue_seconds": 2.557934045791626,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
                "transaction_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.90367317199707
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-24T17:33:04.302507+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "9c6bc4425954a9520c116e432f404043d3860a3155bee8c15ce881d9dafbe59c",
                "execution_seconds": 884.5344159603119,
                "queue_seconds": 3.868722915649414,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
                "transaction_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 888.4031388759613
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-24T17:36:49.475013+00:00",
            "result": {
              "analysis_receipt_sha256": "b50c01287420d2e3fdea90944bada6495edf05645abd13197ccc22bfdd6fefd8",
              "artifact_manifest_sha256": "4dc762972ecc9e0363a2fa66dbf1b6b43dd0704cbe8e335e1f03de1a64e804ea",
              "contract_sha256": "9c6bc4425954a9520c116e432f404043d3860a3155bee8c15ce881d9dafbe59c",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
              "transaction_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-tx",
              "transfer_bytes": 327586,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_MASKED_CENTRAL_AUX",
        "round_id": "dsainet-b0-masked-central-aux-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/b0_masked_central_aux_20261126/recovery_45m/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-MASKED-CENTRAL-AUX-R1-RECOVERED-SCREEN",
      "round_id": "dsainet-b0-masked-central-aux-r1",
      "run": {
        "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.44,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 4,
        "recorded_at": "2026-11-26T12:56:06.573054+00:00",
        "recovery_parent_contract_sha256": "2245edea48bdb1b45e7f999caba049514e3a768afad645a86003f04d1424fc44",
        "recovery_parent_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-full-w1",
        "recovery_tasks": [
          "B0_s1_t5",
          "C0_s1_t5",
          "P0_s1_t5"
        ],
        "round_id": "dsainet-b0-masked-central-aux-r1-repair6",
        "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-26T12:56:55.726463+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-26T12:57:00.066742+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-26T12:57:05.624011+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "preflight",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c008db6ae84a449e832fd396362d43896cbfc879594a39f8336ecaf2a307af4f",
                "execution_seconds": 2.5811214447021484,
                "queue_seconds": 1.986557960510254,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1",
                "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.567679405212402
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-26T13:29:38.167694+00:00",
            "result": {
              "analysis_receipt_sha256": "6d197ea0e5dd670ced0d1335981769f24e471da6bd6ce1841faba2afdf89ad16",
              "artifact_manifest_sha256": "3bd658c70ce616407c635aeaf2182cd754f10151de79fb0910fe0f74b7a5db1a",
              "contract_sha256": "c008db6ae84a449e832fd396362d43896cbfc879594a39f8336ecaf2a307af4f",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/b0_masked_central_aux_20261126/recovery_45m/closeout/repair6_intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-tx",
              "transfer_bytes": 70085,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SPATIAL_PERSON_GRADIENT",
        "round_id": "dsainet-b0-spatial-person-gradient-r1-budget2"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261126/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-SPATIAL-PERSON-GRADIENT-R1-BUDGET2",
      "round_id": "dsainet-b0-spatial-person-gradient-r1-budget2",
      "run": {
        "bundle_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-27T06:19:31.796507+00:00",
        "recovery_parent_contract_sha256": "d05e713363f6eb31316338a88a7c3c161fc64734955fd4e22fa7f1cd9926170e",
        "recovery_parent_run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-full-w1",
        "round_id": "dsainet-b0-spatial-person-gradient-r1-budget2",
        "run_prefix": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T06:20:07.007074+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T06:20:10.569560+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T06:20:16.453828+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f92b4cedeb2a71499ce73ebdfcaa342bbb1bce7313532777fff89f7f2622704a",
                "execution_seconds": 3.9031822681427,
                "queue_seconds": 1.1475164890289307,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1",
                "transaction_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5.050698757171631
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-27T08:16:06.375635+00:00",
            "result": {
              "analysis_receipt_sha256": "3daa473411ea0daeda132162de9a6f49f455bba8854dc2777ffed236950c5b94",
              "artifact_manifest_sha256": "ce30046af333e58153f1d59ab986abb498914e1b20e54357eb709b1e65dda36e",
              "contract_sha256": "f92b4cedeb2a71499ce73ebdfcaa342bbb1bce7313532777fff89f7f2622704a",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261126/closeout/budget2_intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1",
              "transaction_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-tx",
              "transfer_bytes": 321966,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_INTER_TOKEN_AMPLITUDE",
        "round_id": "dsainet-b0-inter-token-amplitude-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261127/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-INTER-TOKEN-AMPLITUDE-R1",
      "round_id": "dsainet-b0-inter-token-amplitude-r1",
      "run": {
        "bundle_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-27T08:39:12.201432+00:00",
        "round_id": "dsainet-b0-inter-token-amplitude-r1",
        "run_prefix": "2026-11-27_dsainet_b0_inter_token_amplitude_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T08:39:45.572871+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T08:39:49.324803+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T08:39:54.948577+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e3a5f89ef867670c344f3da40e0fa90f75f4402858209717189e334872ca33fc",
                "execution_seconds": 2.646787405014038,
                "queue_seconds": 2.0093719959259033,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-full-w1",
                "transaction_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.656159400939941
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-27T13:06:27.142787+00:00",
            "result": {
              "analysis_receipt_sha256": "cfb4db8a71be221090f56c42bce26daa6f463fbbce347127475510f8d1b0e4b8",
              "artifact_manifest_sha256": "6543950aa73adcf9c71575206f569e07f88edd0463cbe7169f65f14256549bc0",
              "contract_sha256": "e3a5f89ef867670c344f3da40e0fa90f75f4402858209717189e334872ca33fc",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261127/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-full-w1",
              "transaction_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-tx",
              "transfer_bytes": 319599,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_CENTRAL_WAVEFORM_COMPLETION",
        "round_id": "dsainet-b0-central-waveform-completion-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261127b/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-CENTRAL-WAVEFORM-COMPLETION-R1",
      "round_id": "dsainet-b0-central-waveform-completion-r1",
      "run": {
        "bundle_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-27T14:06:18.266888+00:00",
        "round_id": "dsainet-b0-central-waveform-completion-r1",
        "run_prefix": "2026-11-27_dsainet_b0_central_waveform_completion_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T14:07:12.410975+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T14:07:17.148336+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T14:07:59.755031+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f750b909d54bbf5252845f35cfc50c7ee2a5bbcc6ea92cd723a142b57bd741e1",
                "execution_seconds": 3.049639940261841,
                "queue_seconds": 38.220099449157715,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-full-w1",
                "transaction_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 41.269739389419556
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-27T16:17:01.657226+00:00",
            "result": {
              "analysis_receipt_sha256": "e778d26f716b994db6def32e73f432fa26e3682c5f85aa03e95edcef4576e3fc",
              "artifact_manifest_sha256": "f3a3b6a871ab656b7288134703d498f2b7dd1b61426b90d788a5781657b1cc59",
              "contract_sha256": "f750b909d54bbf5252845f35cfc50c7ee2a5bbcc6ea92cd723a142b57bd741e1",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261127b/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-full-w1",
              "transaction_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-tx",
              "transfer_bytes": 323650,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_MATCHED_SCALE_INIT",
        "round_id": "dsainet-b0-matched-scale-init-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261128/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-MATCHED-SCALE-INIT-R1",
      "round_id": "dsainet-b0-matched-scale-init-r1",
      "run": {
        "bundle_id": "2026-11-28_dsainet_b0_matched_scale_init_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-27T17:09:17.498115+00:00",
        "round_id": "dsainet-b0-matched-scale-init-r1",
        "run_prefix": "2026-11-28_dsainet_b0_matched_scale_init_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T17:09:56.752878+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T17:10:01.150035+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T17:10:19.029452+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3b787dee63459858360f72d3efb410386f56ee33cd304c468eb9b3d30013d547",
                "execution_seconds": 15.340334177017212,
                "queue_seconds": 1.6395483016967773,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-full-w1",
                "transaction_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16.97988247871399
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-28T03:07:09.062249+00:00",
            "result": {
              "analysis_receipt_sha256": "52b6876ece33d03e17bfd206ce873c60628526cdd97ad0d0eafffed3152a1b83",
              "artifact_manifest_sha256": "3c2876a1671e95cae5ace8caa17b8ae017e1aee282f8cfc7512ada5e8e317d16",
              "contract_sha256": "3b787dee63459858360f72d3efb410386f56ee33cd304c468eb9b3d30013d547",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-full-w1",
              "transaction_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-tx",
              "transfer_bytes": 321331,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_PAIRED_LAG_SHAPE",
        "round_id": "dsainet-b0-paired-lag-shape-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261128b/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-PAIRED-LAG-SHAPE-R1",
      "round_id": "dsainet-b0-paired-lag-shape-r1",
      "run": {
        "bundle_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-28T03:22:02.399065+00:00",
        "round_id": "dsainet-b0-paired-lag-shape-r1",
        "run_prefix": "2026-11-28_dsainet_b0_paired_lag_shape_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-28T03:23:51.689365+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-28T03:23:56.742179+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T03:24:19.842609+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5d3e2201ad0ed133394d4102ce24d5121b902194db3484e3fbae5aa9a5da3402",
                "execution_seconds": 18.533995866775513,
                "queue_seconds": 3.1892049312591553,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-full-w1",
                "transaction_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 21.723200798034668
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-28T05:53:37.902478+00:00",
            "result": {
              "analysis_receipt_sha256": "12572115142ac1f81c26192258a01014ef602adb3f5cace43da69d4f2f5952ac",
              "artifact_manifest_sha256": "4883cfea744802bbbf2e35a896ab7c39c8cc9ca8a395e175347d787cca718b58",
              "contract_sha256": "5d3e2201ad0ed133394d4102ce24d5121b902194db3484e3fbae5aa9a5da3402",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128b/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-full-w1",
              "transaction_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-tx",
              "transfer_bytes": 332946,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_PHASE_CENTER_BANK",
        "round_id": "dsainet-b0-phase-center-bank-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261128c/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-PHASE-CENTER-BANK-R1",
      "round_id": "dsainet-b0-phase-center-bank-r1",
      "run": {
        "bundle_id": "2026-11-28_dsainet_b0_phase_center_bank_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-28T06:07:05.115515+00:00",
        "round_id": "dsainet-b0-phase-center-bank-r1",
        "run_prefix": "2026-11-28_dsainet_b0_phase_center_bank_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-28T06:08:04.374989+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-28T06:08:08.396185+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T06:08:25.448067+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9fb01090b967a066884286e2cb289373167dfcfad98df5ff2c57c3871c744c19",
                "execution_seconds": 12.391982555389404,
                "queue_seconds": 3.7437076568603516,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-full-w1",
                "transaction_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16.135690212249756
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-28T08:28:57.095484+00:00",
            "result": {
              "analysis_receipt_sha256": "e93433f314b7f7898d88db1570356648b618d68a30fb0b7c0c6e05cdf086553f",
              "artifact_manifest_sha256": "d739d626f0d968cb7fd699c7610ee3804759ef4754d6db99576cb216e499cfe8",
              "contract_sha256": "9fb01090b967a066884286e2cb289373167dfcfad98df5ff2c57c3871c744c19",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128c/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-full-w1",
              "transaction_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-tx",
              "transfer_bytes": 814595,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_LATERAL_HAND_READOUT",
        "round_id": "dsainet-b0-lateral-hand-readout-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261128d/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-LATERAL-HAND-READOUT-R1",
      "round_id": "dsainet-b0-lateral-hand-readout-r1",
      "run": {
        "bundle_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-28T08:38:35.834885+00:00",
        "round_id": "dsainet-b0-lateral-hand-readout-r1",
        "run_prefix": "2026-11-28_dsainet_b0_lateral_hand_readout_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-28T08:39:22.147335+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-28T08:39:27.301735+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T08:40:01.078533+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e41316d9cbd5e9c994c5c3d26d9909e88182b9674c68f97d883c8ae7e47986e4",
                "execution_seconds": 24.218071460723877,
                "queue_seconds": 7.883708953857422,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-full-w1",
                "transaction_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 32.1017804145813
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-28T11:05:58.563273+00:00",
            "result": {
              "analysis_receipt_sha256": "4503cdd61c1f4130e82fdbaa406bccf9b168bd78258e40918783309a0e656425",
              "artifact_manifest_sha256": "906b206b5070f51531984e71d8b8efce7e8fe48abe80f56e5d68247c94af1efe",
              "contract_sha256": "e41316d9cbd5e9c994c5c3d26d9909e88182b9674c68f97d883c8ae7e47986e4",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128d/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-full-w1",
              "transaction_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-tx",
              "transfer_bytes": 322145,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SOURCE_SCALE_SHRINKAGE",
        "round_id": "dsainet-b0-source-scale-shrinkage-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261129a/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-SOURCE-SCALE-SHRINKAGE-R1",
      "round_id": "dsainet-b0-source-scale-shrinkage-r1",
      "run": {
        "bundle_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-28T17:20:51.627568+00:00",
        "round_id": "dsainet-b0-source-scale-shrinkage-r1",
        "run_prefix": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-28T17:21:34.262355+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-28T17:21:39.172052+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T17:21:49.476355+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5f182453b6038a2bc24615955058a646a235e3023d9829d0dc02d035744837bf",
                "execution_seconds": 3.4840729236602783,
                "queue_seconds": 5.115790605545044,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-full-w1",
                "transaction_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 8.599863529205322
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-29T02:41:54.496945+00:00",
            "result": {
              "analysis_receipt_sha256": "130716029ff8671d8ed00474ce5630bbe7f820af68a42dab699c7d242da463f9",
              "artifact_manifest_sha256": "6ae0746f2125fa2ab72e9740bee69da605577fd73632633dca77ca2aae5385bf",
              "contract_sha256": "5f182453b6038a2bc24615955058a646a235e3023d9829d0dc02d035744837bf",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261129a/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-full-w1",
              "transaction_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-tx",
              "transfer_bytes": 326434,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_CONVTIME_BOUNDARY_SUPPORT",
        "round_id": "dsainet-b0-convtime-boundary-support-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261129b/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-CONVTIME-BOUNDARY-SUPPORT-R1",
      "round_id": "dsainet-b0-convtime-boundary-support-r1",
      "run": {
        "bundle_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-29T03:32:51.095503+00:00",
        "round_id": "dsainet-b0-convtime-boundary-support-r1",
        "run_prefix": "2026-11-29_dsainet_b0_convtime_boundary_support_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-29T03:33:47.501758+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-29T03:33:52.454440+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T03:34:02.112275+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "cb2bf77ce1d84a1afaf4232aae367efefeac4eabb42a05b1ed0757dbe9a399f2",
                "execution_seconds": 7.812169551849365,
                "queue_seconds": 0.8346498012542725,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-full-w1",
                "transaction_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.646819353103638
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-29T09:26:39.760259+00:00",
            "result": {
              "analysis_receipt_sha256": "660849a6993b1fcc2dea724ae31c98772aa03686d6d8e7ae0c2580f8f92abc66",
              "artifact_manifest_sha256": "51e6bc8ca821a0e2c01e3e818308ad47b50979d382b8e0aca2858a108347e0ea",
              "contract_sha256": "cb2bf77ce1d84a1afaf4232aae367efefeac4eabb42a05b1ed0757dbe9a399f2",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261129b/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-full-w1",
              "transaction_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-tx",
              "transfer_bytes": 327219,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_BAND_LIMITED_CENTRAL_COLUMNS",
        "round_id": "dsainet-b0-band-limited-central-columns-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/serial_screen_20261130/closeout/DECISION.json",
      "evidence_id": "AI4S-DSAINET-BAND-LIMITED-CENTRAL-COLUMNS-R1",
      "round_id": "dsainet-b0-band-limited-central-columns-r1",
      "run": {
        "bundle_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-11-29T17:16:33.614849+00:00",
        "round_id": "dsainet-b0-band-limited-central-columns-r1",
        "run_prefix": "2026-11-30_dsainet_b0_band_limited_central_columns_r1",
        "terminal_status": "COMPLETE_VERIFIED",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-29T17:17:33.640701+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-29T17:17:38.915295+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T17:17:52.369649+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9efb4aac5c2e5f4ae117032f67281ba47789da6baf6f174cb2997e12919e0806",
                "execution_seconds": 11.734946727752686,
                "queue_seconds": 0.8068978786468506,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1",
                "transaction_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12.541844606399536
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T17:18:13.793342+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9efb4aac5c2e5f4ae117032f67281ba47789da6baf6f174cb2997e12919e0806",
                "execution_seconds": 32.34894251823425,
                "queue_seconds": 1.6066784858703613,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1",
                "transaction_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 33.955621004104614
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-30T08:25:45.127405+00:00",
            "result": {
              "analysis_receipt_sha256": "d095133b6b27531a294f4add20c83660744c798f91d2669b314523b4b875e7e5",
              "artifact_manifest_sha256": "fc22f73be4c0243f430fbaafb236433d764eb7bbea443ca9f059a5784e89e26d",
              "contract_sha256": "9efb4aac5c2e5f4ae117032f67281ba47789da6baf6f174cb2997e12919e0806",
              "full_payload_local": false,
              "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261130/closeout/intake",
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1",
              "transaction_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-tx",
              "transfer_bytes": 4996012,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "round_id": "dsainet-spatial-bank-tied-projection-r1-repair-c0"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-spatial-bank-tied-projection-r1-repair-c0_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-spatial-bank-tied-projection-r1-repair-c0",
      "round_id": "dsainet-spatial-bank-tied-projection-r1-repair-c0",
      "run": {
        "bundle_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 56,
        "recorded_at": "2026-12-01T16:00:42.957396+00:00",
        "replaces_interrupted_run": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_queue1-full-w1",
        "round_id": "dsainet-spatial-bank-tied-projection-r1-repair-c0",
        "run_prefix": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0",
        "source_inventory": "ai4s/programs/dsainet/research/serial_screen_v42_20261201c/repair_c0/SOURCE_INVENTORY.json",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-01T16:01:10.809434+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-01T16:01:15.713300+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-01T16:01:27.365571+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae81200fe7451f173d047623c4c092253b30380191317ec7ae9941f172a11856",
                "execution_seconds": 9.173015117645264,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1",
                "transaction_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9.173015117645264
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-01T16:17:09.132953+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ae81200fe7451f173d047623c4c092253b30380191317ec7ae9941f172a11856",
                "execution_seconds": 872.1423418521881,
                "queue_seconds": 59.297850131988525,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1",
                "transaction_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-tx",
                "waiting_for_resources": false,
                "wall_seconds": 931.4401919841766
              }
            }
          }
        ],
        "user_authorization": "ai4s/programs/dsainet/research/serial_screen_v42_20261201c/repair_c0/REPAIR_AUTHORIZATION.md"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-spatial-projection-replication-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-spatial-projection-replication-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-spatial-projection-replication-r1",
      "round_id": "dsainet-spatial-projection-replication-r1",
      "run": {
        "bundle_id": "2026-12-02_dsainet_spatial_projection_replication_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-01T16:44:47.235218+00:00",
        "round_id": "dsainet-spatial-projection-replication-r1",
        "run_prefix": "2026-12-02_dsainet_spatial_projection_replication_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-01T16:45:08.175233+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-01T16:45:12.697829+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-01T16:45:25.403608+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "09dc1a80a340a897fcb16d047102525df092a41b8bf7b9d492b50c3d4ddf8a79",
                "execution_seconds": 7.6780524253845215,
                "queue_seconds": 1.784226417541504,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1",
                "transaction_id": "2026-12-02_dsainet_spatial_projection_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9.462278842926025
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T08:21:31.271278+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "09dc1a80a340a897fcb16d047102525df092a41b8bf7b9d492b50c3d4ddf8a79",
                "execution_seconds": 4428.8931183815,
                "queue_seconds": 5.610205411911011,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1",
                "transaction_id": "2026-12-02_dsainet_spatial_projection_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4434.503323793411
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-mid-cross-gate-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-mid-cross-gate-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-mid-cross-gate-r1",
      "round_id": "dsainet-mid-cross-gate-r1",
      "run": {
        "bundle_id": "2026-12-02_dsainet_mid_cross_gate_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-02T12:17:19.585672+00:00",
        "round_id": "dsainet-mid-cross-gate-r1",
        "run_prefix": "2026-12-02_dsainet_mid_cross_gate_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T12:18:13.788870+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T12:18:18.222497+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T12:18:43.113233+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "78a8b566307ba3eb9e95ca5211c31da68785957eff8c0142382b48edccc87df0",
                "execution_seconds": 16.9979350566864,
                "queue_seconds": 4.223341703414917,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
                "transaction_id": "2026-12-02_dsainet_mid_cross_gate_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21.22127676010132
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T12:37:58.240280+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "78a8b566307ba3eb9e95ca5211c31da68785957eff8c0142382b48edccc87df0",
                "execution_seconds": 1167.8410639762878,
                "queue_seconds": 8.53562617301941,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
                "transaction_id": "2026-12-02_dsainet_mid_cross_gate_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1176.3766901493073
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T13:31:12.986752+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "78a8b566307ba3eb9e95ca5211c31da68785957eff8c0142382b48edccc87df0",
                "execution_seconds": 4317.8659081459045,
                "queue_seconds": 12.382824182510376,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
                "transaction_id": "2026-12-02_dsainet_mid_cross_gate_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4330.248732328415
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-cov-conditioned-spatial-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-cov-conditioned-spatial-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-cov-conditioned-spatial-r1",
      "round_id": "dsainet-cov-conditioned-spatial-r1",
      "run": {
        "bundle_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-02T16:38:13.802503+00:00",
        "round_id": "dsainet-cov-conditioned-spatial-r1",
        "run_prefix": "2026-12-03_dsainet_cov_conditioned_spatial_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T16:38:49.975981+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T16:38:54.666171+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T16:39:34.884704+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8e0463f65477942f022286e8aa3209eb1f07ef55b20ba6b68b3b9a6fc68eaa7a",
                "execution_seconds": 30.979164838790894,
                "queue_seconds": 6.6357526779174805,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1",
                "transaction_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 37.614917516708374
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-03T03:44:30.802056+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8e0463f65477942f022286e8aa3209eb1f07ef55b20ba6b68b3b9a6fc68eaa7a",
                "execution_seconds": 10191.315531492233,
                "queue_seconds": 19.82405972480774,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1",
                "transaction_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10211.139591217041
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-paired-spacetime-rank-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-paired-spacetime-rank-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-paired-spacetime-rank-r1",
      "round_id": "dsainet-paired-spacetime-rank-r1",
      "run": {
        "bundle_id": "2026-12-03_dsainet_paired_spacetime_rank_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-03T09:46:37.947468+00:00",
        "round_id": "dsainet-paired-spacetime-rank-r1",
        "run_prefix": "2026-12-03_dsainet_paired_spacetime_rank_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-03T09:46:59.523890+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-03T09:47:04.591165+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-03T09:47:25.839097+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ebc89bb7a9a2061582731f1646ea8111f53f2ee568d3b7a18e525c125cecea23",
                "execution_seconds": 18.65488576889038,
                "queue_seconds": 0.9279570579528809,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1",
                "transaction_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.58284282684326
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-03T09:47:57.595610+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ebc89bb7a9a2061582731f1646ea8111f53f2ee568d3b7a18e525c125cecea23",
                "execution_seconds": 49.49733543395996,
                "queue_seconds": 1.8579206466674805,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1",
                "transaction_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 51.35525608062744
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-cross-route-own-value-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-cross-route-own-value-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-cross-route-own-value-r1",
      "round_id": "dsainet-cross-route-own-value-r1",
      "run": {
        "bundle_id": "2026-12-03_dsainet_cross_route_own_value_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-03T13:52:24.088136+00:00",
        "round_id": "dsainet-cross-route-own-value-r1",
        "run_prefix": "2026-12-03_dsainet_cross_route_own_value_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-03T13:52:55.524746+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-03_dsainet_cross_route_own_value_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-03T13:53:00.238196+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-03_dsainet_cross_route_own_value_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-03T13:53:25.130571+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-03_dsainet_cross_route_own_value_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b07f2f23678152525a27456d58aea6713ea3b6c3102d38cd3a6006a2063aeba4",
                "execution_seconds": 21.2950701713562,
                "queue_seconds": 1.9005165100097656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-03_dsainet_cross_route_own_value_r1-full-w1",
                "transaction_id": "2026-12-03_dsainet_cross_route_own_value_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 23.195586681365967
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-group-route-diversity-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-group-route-diversity-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-group-route-diversity-r1",
      "round_id": "dsainet-group-route-diversity-r1",
      "run": {
        "bundle_id": "2026-12-04_dsainet_group_route_diversity_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-03T16:32:43.311372+00:00",
        "round_id": "dsainet-group-route-diversity-r1",
        "run_prefix": "2026-12-04_dsainet_group_route_diversity_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-03T16:33:08.354310+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_group_route_diversity_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-03T16:33:12.914849+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_group_route_diversity_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-03T16:33:35.799272+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-04_dsainet_group_route_diversity_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f3718d4bda70cb5216322208a2141ad17f3df999c958919c05fa30cb7421c0cb",
                "execution_seconds": 19.380863666534424,
                "queue_seconds": 1.4633581638336182,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-04_dsainet_group_route_diversity_r1-full-w1",
                "transaction_id": "2026-12-04_dsainet_group_route_diversity_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20.844221830368042
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-group-route-replication-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-group-route-replication-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-group-route-replication-r1",
      "round_id": "dsainet-group-route-replication-r1",
      "run": {
        "bundle_id": "2026-12-04_dsainet_group_route_replication_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 163,
        "recorded_at": "2026-12-04T06:18:42.900120+00:00",
        "round_id": "dsainet-group-route-replication-r1",
        "run_prefix": "2026-12-04_dsainet_group_route_replication_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-04T06:19:05.687059+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_group_route_replication_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-04T06:19:11.038326+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_group_route_replication_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T06:19:23.057857+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-04_dsainet_group_route_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4dbbe731485ced45814a979e566433147f8d109da82506b5d0f6eb8a6eb71f8a",
                "execution_seconds": 9.211511135101318,
                "queue_seconds": 0.9497385025024414,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-04_dsainet_group_route_replication_r1-full-w1",
                "transaction_id": "2026-12-04_dsainet_group_route_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10.16124963760376
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-intra-direct-readout-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-intra-direct-readout-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-intra-direct-readout-r1",
      "round_id": "dsainet-intra-direct-readout-r1",
      "run": {
        "bundle_id": "2026-12-04_dsainet_intra_direct_readout_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-04T13:20:27.425027+00:00",
        "round_id": "dsainet-intra-direct-readout-r1",
        "run_prefix": "2026-12-04_dsainet_intra_direct_readout_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-04T13:21:26.037605+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_intra_direct_readout_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-04T13:21:32.349165+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_intra_direct_readout_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T13:21:45.507083+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-04_dsainet_intra_direct_readout_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ee9a33512eb3e7f7b0ea22d7949a40ebc6dbafcf4b4b275a243048a9517e33d6",
                "execution_seconds": 10.521520137786865,
                "queue_seconds": 0.9419536590576172,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-04_dsainet_intra_direct_readout_r1-full-w1",
                "transaction_id": "2026-12-04_dsainet_intra_direct_readout_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11.463473796844482
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-intra-direct-readout-replication-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-intra-direct-readout-replication-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-intra-direct-readout-replication-r1",
      "round_id": "dsainet-intra-direct-readout-replication-r1",
      "run": {
        "bundle_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 163,
        "recorded_at": "2026-12-04T15:23:08.886158+00:00",
        "round_id": "dsainet-intra-direct-readout-replication-r1",
        "run_prefix": "2026-12-04_dsainet_intra_direct_readout_replication_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-04T15:23:41.416508+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-04T15:23:46.191997+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T15:23:57.460238+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "29e0cfe62b427ae2f9c7e0251c2d19393400749049c699068292137513fa8570",
                "execution_seconds": 6.969991445541382,
                "queue_seconds": 1.3408162593841553,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-full-w1",
                "transaction_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.310807704925537
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-composed-spatial-trajectory-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-composed-spatial-trajectory-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-composed-spatial-trajectory-r1",
      "round_id": "dsainet-composed-spatial-trajectory-r1",
      "run": {
        "bundle_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-04T18:43:10.418566+00:00",
        "round_id": "dsainet-composed-spatial-trajectory-r1",
        "run_prefix": "2026-12-05_dsainet_composed_spatial_trajectory_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-04T18:43:43.366976+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-04T18:43:48.462888+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T18:44:04.875995+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "88da078ac9b6afa031e9a2f438427ba27b38034de59025497f0071cdf28c987d",
                "execution_seconds": 13.850631475448608,
                "queue_seconds": 0.9509432315826416,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14.80157470703125
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T18:44:30.188859+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "88da078ac9b6afa031e9a2f438427ba27b38034de59025497f0071cdf28c987d",
                "execution_seconds": 38.19957780838013,
                "queue_seconds": 1.8984601497650146,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 40.09803795814514
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T04:12:51.378436+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "88da078ac9b6afa031e9a2f438427ba27b38034de59025497f0071cdf28c987d",
                "execution_seconds": 3011.508501291275,
                "queue_seconds": 4.1752190589904785,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3015.6837203502655
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-05T04:17:37.837396+00:00",
            "result": {
              "analysis_receipt_sha256": "ba667d82d3566ed9e738210221ccdf2e4d7536d201bf76075e955cba668dd8cd",
              "artifact_manifest_sha256": "2549ec99b1b6b7afd84b059cf37293dd125ca28c6f12fb51265fe8bdf774ef3c",
              "contract_sha256": "88da078ac9b6afa031e9a2f438427ba27b38034de59025497f0071cdf28c987d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
              "transaction_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-tx",
              "transfer_bytes": 4986296,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-joint-activation-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coarse-joint-activation-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coarse-joint-activation-r1",
      "round_id": "dsainet-coarse-joint-activation-r1",
      "run": {
        "bundle_id": "2026-12-05_dsainet_coarse_joint_activation_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-05T05:13:13.722006+00:00",
        "round_id": "dsainet-coarse-joint-activation-r1",
        "run_prefix": "2026-12-05_dsainet_coarse_joint_activation_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-05T05:14:24.194074+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-05T05:14:29.486707+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T05:14:55.791564+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "7b9c51124ba5809be58ad2ac25acae63cef14b064e32947101cd7e0eb8f9e00e",
                "execution_seconds": 21.546196699142456,
                "queue_seconds": 3.0106542110443115,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_coarse_joint_activation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 24.556850910186768
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T06:57:07.723361+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "7b9c51124ba5809be58ad2ac25acae63cef14b064e32947101cd7e0eb8f9e00e",
                "execution_seconds": 5194.2221846580505,
                "queue_seconds": 78.92648601531982,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_coarse_joint_activation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5273.14867067337
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-05T07:04:33.732999+00:00",
            "result": {
              "analysis_receipt_sha256": "8ee510c069647062a1fe53db99d6d5e7de69c6d08c3fabb5b0a832a636b8ba7a",
              "artifact_manifest_sha256": "33b790d79aa6fe460c12cfed324fa526057ac8737a8548d4e8ae5e6163536ca7",
              "contract_sha256": "7b9c51124ba5809be58ad2ac25acae63cef14b064e32947101cd7e0eb8f9e00e",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
              "transaction_id": "2026-12-05_dsainet_coarse_joint_activation_r1-tx",
              "transfer_bytes": 4984149,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-local-gain-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coarse-local-gain-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coarse-local-gain-r1",
      "round_id": "dsainet-coarse-local-gain-r1",
      "run": {
        "bundle_id": "2026-12-05_dsainet_coarse_local_gain_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-05T07:44:28.797679+00:00",
        "round_id": "dsainet-coarse-local-gain-r1",
        "run_prefix": "2026-12-05_dsainet_coarse_local_gain_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-05T07:45:20.607727+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-05T07:45:25.807835+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T07:45:39.764066+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "285383c9bfced285caf73ed0d6800ff42b0c78f1f5f8a507d32a332541f85520",
                "execution_seconds": 11.315404891967773,
                "queue_seconds": 0.9496703147888184,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_coarse_local_gain_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12.265075206756592
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T07:46:08.576340+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "285383c9bfced285caf73ed0d6800ff42b0c78f1f5f8a507d32a332541f85520",
                "execution_seconds": 39.15422081947327,
                "queue_seconds": 1.9208245277404785,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_coarse_local_gain_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 41.075045347213745
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T16:33:02.453804+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "285383c9bfced285caf73ed0d6800ff42b0c78f1f5f8a507d32a332541f85520",
                "execution_seconds": 2864.5032744407654,
                "queue_seconds": 2.8940823078155518,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
                "transaction_id": "2026-12-05_dsainet_coarse_local_gain_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2867.397356748581
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-05T16:34:48.583648+00:00",
            "result": {
              "analysis_receipt_sha256": "87171ac6993c33bbd06f2d353e7818547a1e78b57d29d47aa22cb844c66b147d",
              "artifact_manifest_sha256": "fc0469cfc70f45de508a71a298f3ee176b087d31178d11b3e5538bd51ad4b5d9",
              "contract_sha256": "285383c9bfced285caf73ed0d6800ff42b0c78f1f5f8a507d32a332541f85520",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
              "transaction_id": "2026-12-05_dsainet_coarse_local_gain_r1-tx",
              "transfer_bytes": 4974578,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-temporal-tangent-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-inter-temporal-tangent-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-inter-temporal-tangent-r1",
      "round_id": "dsainet-inter-temporal-tangent-r1",
      "run": {
        "bundle_id": "2026-12-06_dsainet_inter_temporal_tangent_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-05T17:17:29.899479+00:00",
        "round_id": "dsainet-inter-temporal-tangent-r1",
        "run_prefix": "2026-12-06_dsainet_inter_temporal_tangent_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-05T17:17:59.510651+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-05T17:18:03.782571+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T17:18:16.755612+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "421ceb3744783e499529ce43af7ee36fb19475a0bcfd92bca83251d3a45c068a",
                "execution_seconds": 7.04767370223999,
                "queue_seconds": 3.7189126014709473,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10.766586303710938
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T17:19:40.777446+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "421ceb3744783e499529ce43af7ee36fb19475a0bcfd92bca83251d3a45c068a",
                "execution_seconds": 87.5640799999237,
                "queue_seconds": 7.2098658084869385,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 94.77394580841064
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T04:14:00.353948+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "421ceb3744783e499529ce43af7ee36fb19475a0bcfd92bca83251d3a45c068a",
                "execution_seconds": 4776.291086435318,
                "queue_seconds": 8.89096212387085,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4785.182048559189
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-06T04:14:59.659530+00:00",
            "result": {
              "analysis_receipt_sha256": "3d51533cde5ba384de6344224a0f4d9e321ad44921da752f3c7f572fc54f52a4",
              "artifact_manifest_sha256": "661684c8c3d60ea21b859f0e46ae91f10d5caaf7a0f4ec290121a0953f1367bf",
              "contract_sha256": "421ceb3744783e499529ce43af7ee36fb19475a0bcfd92bca83251d3a45c068a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
              "transaction_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-tx",
              "transfer_bytes": 4982561,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-local-span-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coarse-local-span-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coarse-local-span-r1",
      "round_id": "dsainet-coarse-local-span-r1",
      "run": {
        "bundle_id": "2026-12-06_dsainet_coarse_local_span_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-06T04:24:56.589188+00:00",
        "round_id": "dsainet-coarse-local-span-r1",
        "run_prefix": "2026-12-06_dsainet_coarse_local_span_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-06T04:27:01.904048+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-06T04:27:08.012026+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T04:27:21.604201+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "058387e3d908a5ce48774fb8a0840c7df055561a3307bb84b24ef420ee2a97e7",
                "execution_seconds": 8.764126539230347,
                "queue_seconds": 3.016995429992676,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_coarse_local_span_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11.781121969223022
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T04:27:56.029553+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "058387e3d908a5ce48774fb8a0840c7df055561a3307bb84b24ef420ee2a97e7",
                "execution_seconds": 41.131441831588745,
                "queue_seconds": 5.029842376708984,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_coarse_local_span_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 46.16128420829773
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T07:59:16.182384+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "058387e3d908a5ce48774fb8a0840c7df055561a3307bb84b24ef420ee2a97e7",
                "execution_seconds": 6769.521943092346,
                "queue_seconds": 3166.350595474243,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_coarse_local_span_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9935.87253856659
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-06T08:33:07.158174+00:00",
            "result": {
              "analysis_receipt_sha256": "f74c3c3732a082fc63f5b446c04beb5c90c602516dd6d633b037f3e2f41732a6",
              "artifact_manifest_sha256": "ea559054a4c6378e7aeba3e5d1df3cf66efdd0b82326f94bbdefbeff85592f28",
              "contract_sha256": "058387e3d908a5ce48774fb8a0840c7df055561a3307bb84b24ef420ee2a97e7",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
              "transaction_id": "2026-12-06_dsainet_coarse_local_span_r1-tx",
              "transfer_bytes": 4975422,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-static-span-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coarse-static-span-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coarse-static-span-r1",
      "round_id": "dsainet-coarse-static-span-r1",
      "run": {
        "bundle_id": "2026-12-06_dsainet_coarse_static_span_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 163,
        "recorded_at": "2026-12-06T11:28:15.960668+00:00",
        "round_id": "dsainet-coarse-static-span-r1",
        "run_prefix": "2026-12-06_dsainet_coarse_static_span_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-06T11:29:12.448680+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-06T11:29:19.414569+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T11:29:40.231447+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "882f063c12c9fbe8e9ada212cbce72bb7a0f21339ef13470779680ec19b59c9f",
                "execution_seconds": 14.626638412475586,
                "queue_seconds": 2.725572109222412,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_coarse_static_span_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.352210521697998
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T11:30:26.796920+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "882f063c12c9fbe8e9ada212cbce72bb7a0f21339ef13470779680ec19b59c9f",
                "execution_seconds": 58.512027740478516,
                "queue_seconds": 5.397721290588379,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_coarse_static_span_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 63.909749031066895
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T15:28:14.350638+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "882f063c12c9fbe8e9ada212cbce72bb7a0f21339ef13470779680ec19b59c9f",
                "execution_seconds": 6452.622212409973,
                "queue_seconds": 9.265104532241821,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
                "transaction_id": "2026-12-06_dsainet_coarse_static_span_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6461.887316942215
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-06T15:31:17.868999+00:00",
            "result": {
              "analysis_receipt_sha256": "f333af9e0156cd296f0878e8c54b455ddd08329af5394874bb21f99026af76f5",
              "artifact_manifest_sha256": "326f0004923c240a006855e3e8f2b30638a0d9aabb4b68e2ca0fa8e8fa915f57",
              "contract_sha256": "882f063c12c9fbe8e9ada212cbce72bb7a0f21339ef13470779680ec19b59c9f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
              "transaction_id": "2026-12-06_dsainet_coarse_static_span_r1-tx",
              "transfer_bytes": 7507980,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-head-consensus-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-inter-head-consensus-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-inter-head-consensus-r1",
      "round_id": "dsainet-inter-head-consensus-r1",
      "run": {
        "bundle_id": "2026-12-07_dsainet_inter_head_consensus_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-06T16:51:49.488362+00:00",
        "round_id": "dsainet-inter-head-consensus-r1",
        "run_prefix": "2026-12-07_dsainet_inter_head_consensus_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-06T16:52:45.817082+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-06T16:52:51.716546+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T16:53:08.315251+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "99dcf8c8ac91794e6b827ae9df0b44056a2f46180714838749b82b383ee8e4d8",
                "execution_seconds": 3.6942670345306396,
                "queue_seconds": 10.796984672546387,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
                "transaction_id": "2026-12-07_dsainet_inter_head_consensus_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 14.491251707077026
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T16:53:36.257747+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "99dcf8c8ac91794e6b827ae9df0b44056a2f46180714838749b82b383ee8e4d8",
                "execution_seconds": 3.769411563873291,
                "queue_seconds": 38.653221130371094,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
                "transaction_id": "2026-12-07_dsainet_inter_head_consensus_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 42.422632694244385
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T05:43:09.340405+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "99dcf8c8ac91794e6b827ae9df0b44056a2f46180714838749b82b383ee8e4d8",
                "execution_seconds": 4075.2218046188354,
                "queue_seconds": 191.32559752464294,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
                "transaction_id": "2026-12-07_dsainet_inter_head_consensus_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4266.547402143478
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-07T05:47:34.515135+00:00",
            "result": {
              "analysis_receipt_sha256": "cc5c686b23a1cf4b1e7abe6953a17c7111f82c4e7d1db98af9840525ab609c59",
              "artifact_manifest_sha256": "737f0248f0d32d8b720114bfb2bc4bb528f30e435dcc11be44d8b59e2595c10b",
              "contract_sha256": "99dcf8c8ac91794e6b827ae9df0b44056a2f46180714838749b82b383ee8e4d8",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
              "transaction_id": "2026-12-07_dsainet_inter_head_consensus_r1-tx",
              "transfer_bytes": 4989695,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-tokenizer-pair-coactivation-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-tokenizer-pair-coactivation-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-tokenizer-pair-coactivation-r1",
      "round_id": "dsainet-tokenizer-pair-coactivation-r1",
      "run": {
        "bundle_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g_bundle",
        "contract": "ai4s/programs/dsainet/research/tokenizer_pair_coactivation_20261207/CAPACITY2G_CONTRACT.yaml",
        "contract_sha256": "c678b68d8a8ed4942407dfcd4da9e0dfa226cd78a4346943f535933d06f11c18",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 105,
        "estimated_training_hours": 3.0519444444444446,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-07T13:06:50.320626+00:00",
        "recovery_of": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1-full-w1",
        "round_id": "dsainet-tokenizer-pair-coactivation-r1",
        "run_prefix": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-07T13:07:19.982198+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-07T13:07:25.060165+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T13:07:45.623123+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c678b68d8a8ed4942407dfcd4da9e0dfa226cd78a4346943f535933d06f11c18",
                "execution_seconds": 15.503586053848267,
                "queue_seconds": 2.5480260848999023,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
                "transaction_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.05161213874817
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T15:38:50.077538+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "c678b68d8a8ed4942407dfcd4da9e0dfa226cd78a4346943f535933d06f11c18",
                "execution_seconds": 8984.065811157227,
                "queue_seconds": 56.48896789550781,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
                "transaction_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9040.554779052734
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-07T15:40:31.767075+00:00",
            "result": {
              "analysis_receipt_sha256": "a9344a22289832d373da1c1f1c2b7b9b4a6e7c661848197177c078a6a016fdb3",
              "artifact_manifest_sha256": "b7f370a456d1b60cc606a16c4e587025fdd3d6066b3c18a524c423f32d5c6d81",
              "contract_sha256": "c678b68d8a8ed4942407dfcd4da9e0dfa226cd78a4346943f535933d06f11c18",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
              "transaction_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-tx",
              "transfer_bytes": 5006498,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-head-consensus-recheck-v1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-inter-head-consensus-recheck-v1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-inter-head-consensus-recheck-v1",
      "round_id": "dsainet-inter-head-consensus-recheck-v1",
      "run": {
        "bundle_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2_bundle",
        "contract": "ai4s/programs/dsainet/research/inter_head_consensus_recheck_20261208/capacity_repair2/REPAIR_CONTRACT.yaml",
        "contract_sha256": "a85c52f0379a8292e3a77df02f3b5311b1b2e7696436602c6efb69ca21e4720c",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 81,
        "estimated_training_hours": 6.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-08T07:26:38.722964+00:00",
        "recovery_of": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair1-full-w1",
        "replaces_interrupted_run": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair1-full-w1",
        "round_id": "dsainet-inter-head-consensus-recheck-v1",
        "run_prefix": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-08T07:31:21.550752+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-08T07:31:39.488200+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T07:32:20.419667+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a85c52f0379a8292e3a77df02f3b5311b1b2e7696436602c6efb69ca21e4720c",
                "execution_seconds": 34.51529812812805,
                "queue_seconds": 0.8722600936889648,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
                "transaction_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 35.38755822181702
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T07:33:52.093315+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a85c52f0379a8292e3a77df02f3b5311b1b2e7696436602c6efb69ca21e4720c",
                "execution_seconds": 125.41339802742004,
                "queue_seconds": 1.6549417972564697,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
                "transaction_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 127.06833982467651
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T08:44:14.118512+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "a85c52f0379a8292e3a77df02f3b5311b1b2e7696436602c6efb69ca21e4720c",
                "execution_seconds": 4307.627574443817,
                "queue_seconds": 2.9913182258605957,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
                "transaction_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4310.618892669678
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coscale-readout-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coscale-readout-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coscale-readout-r1",
      "round_id": "dsainet-coscale-readout-r1",
      "run": {
        "bundle_id": "2026-12-08_dsainet_coscale_readout_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-08T09:12:18.880060+00:00",
        "round_id": "dsainet-coscale-readout-r1",
        "run_prefix": "2026-12-08_dsainet_coscale_readout_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-08T09:15:27.534400+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-08T09:15:41.944143+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T09:16:15.970016+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4cb9494e1d96aca37a4ff93886bb6e70d4d2b88ddeb27753e4002941f70d67c2",
                "execution_seconds": 29.126806259155273,
                "queue_seconds": 2.3675575256347656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1",
                "transaction_id": "2026-12-08_dsainet_coscale_readout_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 31.49436378479004
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T10:27:56.172731+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4cb9494e1d96aca37a4ff93886bb6e70d4d2b88ddeb27753e4002941f70d67c2",
                "execution_seconds": 2457.778620481491,
                "queue_seconds": 3.7132184505462646,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1",
                "transaction_id": "2026-12-08_dsainet_coscale_readout_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2461.4918389320374
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-08T10:31:32.770137+00:00",
            "result": {
              "analysis_receipt_sha256": "40801164a0ba0786be4197d792dda4374b5a68711d7c697dc69071852cca8501",
              "artifact_manifest_sha256": "f9a71cbbbc6ced25e9f01e19340ced19d58483081e5d94dc10f8fffab29a05e3",
              "contract_sha256": "4cb9494e1d96aca37a4ff93886bb6e70d4d2b88ddeb27753e4002941f70d67c2",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1",
              "transaction_id": "2026-12-08_dsainet_coscale_readout_r1-tx",
              "transfer_bytes": 5007678,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-skip-bandwidth-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coarse-skip-bandwidth-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coarse-skip-bandwidth-r1",
      "round_id": "dsainet-coarse-skip-bandwidth-r1",
      "run": {
        "bundle_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-08T10:45:36.852573+00:00",
        "round_id": "dsainet-coarse-skip-bandwidth-r1",
        "run_prefix": "2026-12-08_dsainet_coarse_skip_bandwidth_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-08T10:48:39.688045+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-08T10:48:55.685581+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T10:49:34.757820+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ea5f43fdc4bc6e13cd51259bf1874a1d216e46abc9798a04d365228456a6a0eb",
                "execution_seconds": 33.61810231208801,
                "queue_seconds": 1.1622729301452637,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
                "transaction_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 34.780375242233276
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T13:09:19.555805+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ea5f43fdc4bc6e13cd51259bf1874a1d216e46abc9798a04d365228456a6a0eb",
                "execution_seconds": 8088.038018465042,
                "queue_seconds": 319.32767701148987,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
                "transaction_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8407.365695476532
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-08T14:32:01.792796+00:00",
            "result": {
              "analysis_receipt_sha256": "70b9ac0c3b0182bd8bd4e9295c70f7f3cc24199328e95365246134013ead45c7",
              "artifact_manifest_sha256": "3da9902df7e4b311a785962201218dce6e16324e87c73b8c3f854e695bb88c80",
              "contract_sha256": "ea5f43fdc4bc6e13cd51259bf1874a1d216e46abc9798a04d365228456a6a0eb",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
              "transaction_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-tx",
              "transfer_bytes": 5032593,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-value-reference-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-inter-value-reference-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-inter-value-reference-r1",
      "round_id": "dsainet-inter-value-reference-r1",
      "run": {
        "bundle_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1_bundle",
        "contract": "ai4s/programs/dsainet/research/inter_value_reference_20261208_torch113_repair1/REPAIR_CONTRACT.yaml",
        "contract_sha256": "45997a3ac59ffcdea4a86493fce34e8d58ef823f528d674ef89bb3c3c466021a",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.967,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-08T14:48:58.065185+00:00",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-12-08_dsainet_inter_value_reference_r1-full-w1",
        "round_id": "dsainet-inter-value-reference-r1",
        "run_prefix": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-08T14:49:30.494429+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-08T14:49:36.338728+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T14:49:53.475735+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "45997a3ac59ffcdea4a86493fce34e8d58ef823f528d674ef89bb3c3c466021a",
                "execution_seconds": 10.83261489868164,
                "queue_seconds": 0.9591083526611328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
                "transaction_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11.791723251342773
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T17:19:54.637757+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "45997a3ac59ffcdea4a86493fce34e8d58ef823f528d674ef89bb3c3c466021a",
                "execution_seconds": 8976.095683336258,
                "queue_seconds": 5.053004264831543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
                "transaction_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8981.14868760109
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-08T17:29:16.641951+00:00",
            "result": {
              "analysis_receipt_sha256": "d64938a49b04059b542aff5358c71d05b8a6588a0a347138114dfa0f29a9a679",
              "artifact_manifest_sha256": "d10b45d2e4c49f3256b3a873643275f22d1efb7950df80a5fc51303e8aedc9fc",
              "contract_sha256": "45997a3ac59ffcdea4a86493fce34e8d58ef823f528d674ef89bb3c3c466021a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
              "transaction_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-tx",
              "transfer_bytes": 5086299,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-ffn-cross-gate-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-inter-ffn-cross-gate-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-inter-ffn-cross-gate-r1",
      "round_id": "dsainet-inter-ffn-cross-gate-r1",
      "run": {
        "bundle_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-08T17:41:45.999544+00:00",
        "round_id": "dsainet-inter-ffn-cross-gate-r1",
        "run_prefix": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-08T17:42:39.303514+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-08T17:43:07.718718+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T17:43:27.675700+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
                "execution_seconds": 14.762951374053955,
                "queue_seconds": 0.8147790431976318,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
                "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.577730417251587
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T17:43:59.312636+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
                "execution_seconds": 46.36871290206909,
                "queue_seconds": 0.8147790431976318,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
                "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 47.183491945266724
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T17:44:43.809856+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
                "execution_seconds": 89.95930981636047,
                "queue_seconds": 1.7127904891967773,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
                "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 91.67210030555725
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-09T09:16:53.509250+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
                "execution_seconds": 9188.201730966568,
                "queue_seconds": 1.7127904891967773,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
                "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9189.914521455765
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-09T10:15:19.521887+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
                "execution_seconds": 59461.64339208603,
                "queue_seconds": 23.51571750640869,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
                "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59485.15910959244
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-09T10:15:49.410528+00:00",
            "result": {
              "analysis_receipt_sha256": "2bc710f43e751f806ff5cad0ae78af8ec6e6e8d6d24cb10efcca583a6ce4a918",
              "artifact_manifest_sha256": "3fde81075c6edec9944e44bea6f76da193a600f0ce9e336ac0696aafe16449a9",
              "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
              "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
              "transfer_bytes": 5070710,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-tokenizer-pair-differential-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-tokenizer-pair-differential-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-tokenizer-pair-differential-r1",
      "round_id": "dsainet-tokenizer-pair-differential-r1",
      "run": {
        "bundle_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-09T10:26:55.563359+00:00",
        "round_id": "dsainet-tokenizer-pair-differential-r1",
        "run_prefix": "2026-12-09_dsainet_tokenizer_pair_differential_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-09T10:27:49.580363+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-09T10:28:04.863238+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-09T10:28:19.453370+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f0501bec74d06a8009a243977092525731f496f03e0c7c294462afef7956c2e5",
                "execution_seconds": 9.847906589508057,
                "queue_seconds": 0.9629597663879395,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
                "transaction_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10.810866355895996
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-09T10:29:46.992279+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f0501bec74d06a8009a243977092525731f496f03e0c7c294462afef7956c2e5",
                "execution_seconds": 96.61713409423828,
                "queue_seconds": 1.730837345123291,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
                "transaction_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 98.34797143936157
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-09T13:53:13.124573+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f0501bec74d06a8009a243977092525731f496f03e0c7c294462afef7956c2e5",
                "execution_seconds": 12196.492280244827,
                "queue_seconds": 46.77259874343872,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
                "transaction_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12243.264878988266
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-09T13:53:49.937044+00:00",
            "result": {
              "analysis_receipt_sha256": "85972cb904f7484bfe3d2100e744f51cc97368eb8211c26732db21bdbc0e706a",
              "artifact_manifest_sha256": "b169753aebf0c21c03c7e4a87a0ed18b8074cf545e5e522897efa7e0241572dd",
              "contract_sha256": "f0501bec74d06a8009a243977092525731f496f03e0c7c294462afef7956c2e5",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
              "transaction_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-tx",
              "transfer_bytes": 5063355,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-token-pyramid-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-token-pyramid-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-token-pyramid-r1",
      "round_id": "dsainet-token-pyramid-r1",
      "run": {
        "bundle_id": "2026-12-10_dsainet_token_pyramid_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 14.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-09T16:48:36.361555+00:00",
        "round_id": "dsainet-token-pyramid-r1",
        "run_prefix": "2026-12-10_dsainet_token_pyramid_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-09T16:49:11.344417+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-09T16:49:46.553171+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-09T16:50:02.132224+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "fc58e57c201ba288928a75e9e80c70d2ab6131387848add999fa6c53238222ca",
                "execution_seconds": 5.39270806312561,
                "queue_seconds": 5.435716390609741,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
                "transaction_id": "2026-12-10_dsainet_token_pyramid_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 10.828424453735352
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-10T04:44:53.877605+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "fc58e57c201ba288928a75e9e80c70d2ab6131387848add999fa6c53238222ca",
                "execution_seconds": 21649.586170196533,
                "queue_seconds": 42.15080451965332,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
                "transaction_id": "2026-12-10_dsainet_token_pyramid_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21691.736974716187
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-10T07:03:21.651929+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 47521.33923959732,
                "contract_sha256": "fc58e57c201ba288928a75e9e80c70d2ab6131387848add999fa6c53238222ca",
                "execution_seconds": 25779.785439252853,
                "queue_seconds": 89.13330030441284,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
                "stopped_between_segments_seconds": 21652.420500040054,
                "transaction_id": "2026-12-10_dsainet_token_pyramid_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 25868.918739557266
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-10T07:08:38.154626+00:00",
            "result": {
              "analysis_receipt_sha256": "4e508d7e23e8af3f8f01f2e4e34a94ab915e81a0d477baf8289935a055487c2b",
              "artifact_manifest_sha256": "94775e62c345c9d80bf9a7e9fe260869145472fe4077daa677a9acee255a6222",
              "contract_sha256": "fc58e57c201ba288928a75e9e80c70d2ab6131387848add999fa6c53238222ca",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
              "transaction_id": "2026-12-10_dsainet_token_pyramid_r1-tx",
              "transfer_bytes": 3528424,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-persistent-spatial-slots-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-persistent-spatial-slots-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-persistent-spatial-slots-r1",
      "round_id": "dsainet-persistent-spatial-slots-r1",
      "run": {
        "bundle_id": "2026-12-10_dsainet_persistent_spatial_slots_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-10T07:20:25.936978+00:00",
        "round_id": "dsainet-persistent-spatial-slots-r1",
        "run_prefix": "2026-12-10_dsainet_persistent_spatial_slots_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-10T07:21:02.264882+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-10T07:21:48.393398+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-10T07:22:16.369394+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6c1c01e621e7f4bcb329f1e80c2b1a394f7645e1e36a768a71d2be18e218008c",
                "execution_seconds": 7.963728427886963,
                "queue_seconds": 15.887284994125366,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
                "transaction_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 23.85101342201233
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-10T11:27:44.177708+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "6c1c01e621e7f4bcb329f1e80c2b1a394f7645e1e36a768a71d2be18e218008c",
                "execution_seconds": 11218.43096113205,
                "queue_seconds": 57.51816964149475,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
                "transaction_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11275.949130773544
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-10T11:29:15.720855+00:00",
            "result": {
              "analysis_receipt_sha256": "24456019b749542ca662c5dc6f2cc2e2a7546284848c2a3c622b8c7b5c46e4f9",
              "artifact_manifest_sha256": "465721ac37a70cf58e8f482697d8b09d46b13a04de94b9d43132c4d068d35e4b",
              "contract_sha256": "6c1c01e621e7f4bcb329f1e80c2b1a394f7645e1e36a768a71d2be18e218008c",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
              "transaction_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-tx",
              "transfer_bytes": 3441545,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-ordered-segment-evidence-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-ordered-segment-evidence-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-ordered-segment-evidence-r1",
      "round_id": "dsainet-ordered-segment-evidence-r1",
      "run": {
        "bundle_id": "2026-12-10_dsainet_ordered_segment_evidence_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-10T15:34:09.704738+00:00",
        "round_id": "dsainet-ordered-segment-evidence-r1",
        "run_prefix": "2026-12-10_dsainet_ordered_segment_evidence_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-10T15:34:36.073574+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-10T15:35:18.897951+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-10T15:35:48.511675+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "47f4e20ec051b84607a4a9aecb7a5d398ede108f856438de3b95ceca5db20856",
                "execution_seconds": 5.573224306106567,
                "queue_seconds": 19.95268416404724,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
                "transaction_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 25.52590847015381
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-11T15:23:52.962557+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "47f4e20ec051b84607a4a9aecb7a5d398ede108f856438de3b95ceca5db20856",
                "execution_seconds": 19533.79918909073,
                "queue_seconds": 38.209625005722046,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
                "transaction_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19572.00881409645
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-11T16:27:49.866114+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 87427.25063586235,
                "contract_sha256": "47f4e20ec051b84607a4a9aecb7a5d398ede108f856438de3b95ceca5db20856",
                "execution_seconds": 20978.76995563507,
                "queue_seconds": 66.37258815765381,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
                "stopped_between_segments_seconds": 66382.10809206963,
                "transaction_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21045.142543792725
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-11T16:29:24.950954+00:00",
            "result": {
              "analysis_receipt_sha256": "a304cb6efb0174f27e0452a7c92315f4d8fcc289dc26b6a434093a470f37e009",
              "artifact_manifest_sha256": "5571670ba0b5cefec9a5d23b90b6006e7595dd089628a9ffc375edd8632d036c",
              "contract_sha256": "47f4e20ec051b84607a4a9aecb7a5d398ede108f856438de3b95ceca5db20856",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
              "transaction_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-tx",
              "transfer_bytes": 3531959,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-trial-spatial-canceller-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-trial-spatial-canceller-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-trial-spatial-canceller-r1",
      "round_id": "dsainet-trial-spatial-canceller-r1",
      "run": {
        "bundle_id": "2026-12-12_dsainet_trial_spatial_canceller_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-11T16:54:45.695774+00:00",
        "round_id": "dsainet-trial-spatial-canceller-r1",
        "run_prefix": "2026-12-12_dsainet_trial_spatial_canceller_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-11T16:55:47.213307+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-11T16:55:52.194987+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-11T16:56:09.495413+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "cfb05937f4a51e25350da8a36b1ce50b2d7f044005dddcceab0c681ce57bc418",
                "execution_seconds": 4.901208162307739,
                "queue_seconds": 8.484560012817383,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
                "transaction_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13.385768175125122
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-12T12:42:15.041358+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 45652.28395938873,
                "contract_sha256": "cfb05937f4a51e25350da8a36b1ce50b2d7f044005dddcceab0c681ce57bc418",
                "execution_seconds": 15603.628221273422,
                "queue_seconds": 56.50176978111267,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
                "stopped_between_segments_seconds": 29992.153968334198,
                "transaction_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15660.129991054535
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-12T12:45:43.039480+00:00",
            "result": {
              "analysis_receipt_sha256": "2b10a7b4a509e136beb8fe7c41fb89dec6fd66f79600d5ece2a0af35514be7d9",
              "artifact_manifest_sha256": "4726cef9e807c238b34affc0c24aeab795f17368e5eecf24af62e6557c27d9b6",
              "contract_sha256": "cfb05937f4a51e25350da8a36b1ce50b2d7f044005dddcceab0c681ce57bc418",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
              "transaction_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-tx",
              "transfer_bytes": 3519699,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-decay-memory-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-coarse-decay-memory-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-coarse-decay-memory-r1",
      "round_id": "dsainet-coarse-decay-memory-r1",
      "run": {
        "bundle_id": "2026-12-12_dsainet_coarse_decay_memory_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-12T12:58:55.947194+00:00",
        "round_id": "dsainet-coarse-decay-memory-r1",
        "run_prefix": "2026-12-12_dsainet_coarse_decay_memory_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-12T13:00:19.723795+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-12T13:00:26.897888+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-12T13:00:43.490321+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d8ef42dbd648d7b492117e97f9425d7304fba459b84ad5e7ecd4cf18fb691d84",
                "execution_seconds": 4.401505470275879,
                "queue_seconds": 8.700047492980957,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
                "transaction_id": "2026-12-12_dsainet_coarse_decay_memory_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13.101552963256836
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-12T18:11:11.016584+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d8ef42dbd648d7b492117e97f9425d7304fba459b84ad5e7ecd4cf18fb691d84",
                "execution_seconds": 7748.210691690445,
                "queue_seconds": 28.604050397872925,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
                "transaction_id": "2026-12-12_dsainet_coarse_decay_memory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7776.814742088318
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T05:01:17.905459+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 21518.27958726883,
                "contract_sha256": "d8ef42dbd648d7b492117e97f9425d7304fba459b84ad5e7ecd4cf18fb691d84",
                "execution_seconds": 10048.239961147308,
                "queue_seconds": 73.20776319503784,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
                "stopped_between_segments_seconds": 11396.831862926483,
                "transaction_id": "2026-12-12_dsainet_coarse_decay_memory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10121.447724342346
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-13T05:08:48.164450+00:00",
            "result": {
              "analysis_receipt_sha256": "c344fd078f11d92d742a715901a229e9ce109bab5495427e903e03d2aa4a6912",
              "artifact_manifest_sha256": "8d871bb6d843c5d221c1b4c60402fc53827bc3ef0752cf6787939c756d1fa508",
              "contract_sha256": "d8ef42dbd648d7b492117e97f9425d7304fba459b84ad5e7ecd4cf18fb691d84",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
              "transaction_id": "2026-12-12_dsainet_coarse_decay_memory_r1-tx",
              "transfer_bytes": 3393096,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-ordered-cell-pooling-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-ordered-cell-pooling-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-ordered-cell-pooling-r1",
      "round_id": "dsainet-ordered-cell-pooling-r1",
      "run": {
        "bundle_id": "2026-12-13_dsainet_ordered_cell_pooling_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-13T05:53:30.611960+00:00",
        "round_id": "dsainet-ordered-cell-pooling-r1",
        "run_prefix": "2026-12-13_dsainet_ordered_cell_pooling_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-13T05:54:27.612732+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-13T05:54:32.743061+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T05:54:51.627036+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 4.16111946105957,
                "queue_seconds": 10.835356712341309,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 14.996476173400879
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T05:55:31.600465+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 39.069602251052856,
                "queue_seconds": 15.905254602432251,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 54.97485685348511
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T05:55:52.477674+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 45.888694286346436,
                "queue_seconds": 29.959348917007446,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 75.84804320335388
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T07:46:19.538920+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 6594.759600877762,
                "queue_seconds": 32.21066164970398,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6626.970262527466
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T07:48:25.237604+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 6783.915077209473,
                "queue_seconds": 44.83857083320618,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 6828.753648042679
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T07:48:47.367109+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 6784.198687791824,
                "queue_seconds": 66.67751431465149,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6850.876202106476
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T09:39:32.085675+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 10116.478473186493,
                "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
                "execution_seconds": 9852.929040670395,
                "queue_seconds": 78.20105218887329,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
                "stopped_between_segments_seconds": 185.34838032722473,
                "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9931.130092859268
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-13T09:41:18.722049+00:00",
            "result": {
              "analysis_receipt_sha256": "eb60f2054c9a5cffb6fc9121aaad66e11186cdf35320cb1a881eeedf2a2d7597",
              "artifact_manifest_sha256": "3b1d3583f10dfce731ad2dfe5f28fb67d2dfc950fcd11fbde02bb64b47b9b855",
              "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
              "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
              "transfer_bytes": 3397720,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "REVIEW",
        "round_id": "dsainet-dispersion-conditioned-tokens-r1",
        "scientific_release": "REVIEW"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-dispersion-conditioned-tokens-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-dispersion-conditioned-tokens-r1",
      "round_id": "dsainet-dispersion-conditioned-tokens-r1",
      "run": {
        "bundle_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-13T12:07:58.734365+00:00",
        "round_id": "dsainet-dispersion-conditioned-tokens-r1",
        "run_prefix": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-13T12:09:55.886841+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-13T12:10:01.443170+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T12:10:24.064509+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
                "execution_seconds": 5.279014587402344,
                "queue_seconds": 13.51007866859436,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.789093255996704
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T12:10:58.773582+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
                "execution_seconds": 40.00616812705994,
                "queue_seconds": 13.51007866859436,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 53.5162467956543
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T12:11:49.655335+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
                "execution_seconds": 76.79843330383301,
                "queue_seconds": 27.57927417755127,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 104.37770748138428
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T15:21:11.204226+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
                "execution_seconds": 11438.695475578308,
                "queue_seconds": 27.57927417755127,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
                "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11466.27474975586
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T16:35:57.471527+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 15848.946707963943,
                "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
                "execution_seconds": 15583.900768518448,
                "queue_seconds": 92.06519722938538,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
                "stopped_between_segments_seconds": 172.98074221611023,
                "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15675.965965747833
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-13T16:38:24.274759+00:00",
            "result": {
              "analysis_receipt_sha256": "e3b930385abe9e4320e7922089ec4291e86cd717dd94b9ac5fdeba09239de0b2",
              "artifact_manifest_sha256": "a0882807ef5dfd63633d65d319153ed8e34e0267c1e5e2b8f7628a01187502ee",
              "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
              "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
              "transfer_bytes": 4899971,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-crossed-view-pairing-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-crossed-view-pairing-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-crossed-view-pairing-r1",
      "round_id": "dsainet-crossed-view-pairing-r1",
      "run": {
        "bundle_id": "2026-12-14_dsainet_crossed_view_pairing_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-13T16:55:36.120380+00:00",
        "round_id": "dsainet-crossed-view-pairing-r1",
        "run_prefix": "2026-12-14_dsainet_crossed_view_pairing_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-13T16:57:14.379719+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-13T16:57:20.734419+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T16:57:38.221685+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
                "execution_seconds": 5.397477865219116,
                "queue_seconds": 7.88756799697876,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13.285045862197876
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T16:58:50.607376+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
                "execution_seconds": 51.789490699768066,
                "queue_seconds": 33.87164807319641,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 85.66113877296448
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-13T16:59:39.023589+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
                "execution_seconds": 98.59915161132812,
                "queue_seconds": 35.47952389717102,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 134.07867550849915
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T05:12:40.399198+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
                "execution_seconds": 8942.212813138962,
                "queue_seconds": 35.47952389717102,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8977.692337036133
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T05:19:03.050169+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
                "execution_seconds": 44429.78091645241,
                "queue_seconds": 69.4235692024231,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 44499.20448565483
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T06:13:44.294029+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 47635.034029483795,
                "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
                "execution_seconds": 12084.917182922363,
                "queue_seconds": 79.51299285888672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
                "stopped_between_segments_seconds": 35470.603853702545,
                "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12164.43017578125
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-14T06:16:05.067473+00:00",
            "result": {
              "analysis_receipt_sha256": "95f726219006bd543c9c1e2cfd0a5afd493174b7ad380b0f9a92ac44c3836858",
              "artifact_manifest_sha256": "6a7324d62f6676c016d1a0030bddebfaa28b5c820ed3f7f1577e674f67a254ca",
              "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
              "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
              "transfer_bytes": 4895297,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-shell-path-contrast-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-shell-path-contrast-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-shell-path-contrast-r1",
      "round_id": "dsainet-shell-path-contrast-r1",
      "run": {
        "bundle_id": "2026-12-14_dsainet_shell_path_contrast_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-14T06:49:58.379628+00:00",
        "round_id": "dsainet-shell-path-contrast-r1",
        "run_prefix": "2026-12-14_dsainet_shell_path_contrast_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-14T06:51:12.872008+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-14T06:51:20.282142+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T06:51:36.650073+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ab637c72895afc205b6157d5493985e983f1a4d43ba4b0bc4ce3d9f1ba40e808",
                "execution_seconds": 4.936419248580933,
                "queue_seconds": 7.583035230636597,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_shell_path_contrast_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 12.51945447921753
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T06:52:24.391699+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ab637c72895afc205b6157d5493985e983f1a4d43ba4b0bc4ce3d9f1ba40e808",
                "execution_seconds": 39.70478820800781,
                "queue_seconds": 20.54143261909485,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_shell_path_contrast_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 60.24622082710266
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T09:46:04.228772+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ab637c72895afc205b6157d5493985e983f1a4d43ba4b0bc4ce3d9f1ba40e808",
                "execution_seconds": 8565.805986881256,
                "queue_seconds": 32.445897579193115,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_shell_path_contrast_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8598.25188446045
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-14T09:48:59.024750+00:00",
            "result": {
              "analysis_receipt_sha256": "aeca7910b7f6467169b835ad04f2a747a1e3a5f9a60293c90f1977eb8ea9d698",
              "artifact_manifest_sha256": "95294045df6451d313f17fdd6c1180575cda90618f2bcdcfdda770e86ec1567f",
              "contract_sha256": "ab637c72895afc205b6157d5493985e983f1a4d43ba4b0bc4ce3d9f1ba40e808",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
              "transaction_id": "2026-12-14_dsainet_shell_path_contrast_r1-tx",
              "transfer_bytes": 4613295,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-nested-rate-attention-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-nested-rate-attention-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-nested-rate-attention-r1",
      "round_id": "dsainet-nested-rate-attention-r1",
      "run": {
        "bundle_id": "2026-12-14_dsainet_nested_rate_attention_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-14T10:21:36.136102+00:00",
        "round_id": "dsainet-nested-rate-attention-r1",
        "run_prefix": "2026-12-14_dsainet_nested_rate_attention_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-14T10:22:44.193764+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-14T10:22:49.286460+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T10:23:09.270115+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
                "execution_seconds": 4.903264045715332,
                "queue_seconds": 10.834865093231201,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 15.738129138946533
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T10:23:38.338599+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
                "execution_seconds": 32.009159088134766,
                "queue_seconds": 12.790911674499512,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 44.80007076263428
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T10:24:02.080168+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
                "execution_seconds": 43.49973249435425,
                "queue_seconds": 25.056870222091675,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 68.55660271644592
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T10:24:26.549350+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
                "execution_seconds": 66.88133907318115,
                "queue_seconds": 26.11987805366516,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 93.00121712684631
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T17:25:16.505434+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
                "execution_seconds": 15372.931082963943,
                "queue_seconds": 1322.2462990283966,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
                "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16695.17738199234
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-14T17:27:40.925139+00:00",
            "result": {
              "analysis_receipt_sha256": "366111e295364dd53a7f491e898f8817beb0756fc6886bd45857ff722b7c202f",
              "artifact_manifest_sha256": "1bf7de2bb978f9e5fe48a7e9830e0b2ffebf3711818f99636d15ab0dc30f2fd5",
              "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
              "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
              "transfer_bytes": 4879337,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-nested-rate-replication-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-nested-rate-replication-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-nested-rate-replication-r1",
      "round_id": "dsainet-nested-rate-replication-r1",
      "run": {
        "bundle_id": "2026-12-15_dsainet_nested_rate_replication_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 44.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 163,
        "recorded_at": "2026-12-14T18:04:46.866113+00:00",
        "round_id": "dsainet-nested-rate-replication-r1",
        "run_prefix": "2026-12-15_dsainet_nested_rate_replication_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-14T18:05:43.652563+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-14T18:05:48.804540+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T18:06:24.228629+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
                "execution_seconds": 17.072901487350464,
                "queue_seconds": 14.005807161331177,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 31.07870864868164
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T18:06:47.034950+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
                "execution_seconds": 39.866175413131714,
                "queue_seconds": 14.005807161331177,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 53.87198257446289
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-14T18:07:21.455808+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
                "execution_seconds": 60.071285009384155,
                "queue_seconds": 28.23149538040161,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 88.30278038978577
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T08:58:25.047147+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
                "execution_seconds": 18187.569313764572,
                "queue_seconds": 28.23149538040161,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18215.800809144974
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T09:03:35.969122+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
                "execution_seconds": 53814.33221912384,
                "queue_seconds": 46.87574911117554,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 53861.207968235016
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T09:22:05.747089+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 54905.67698979378,
                "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
                "execution_seconds": 19270.639981031418,
                "queue_seconds": 49.82828116416931,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
                "stopped_between_segments_seconds": 35585.20872759819,
                "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19320.468262195587
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-15T09:26:40.937224+00:00",
            "result": {
              "analysis_receipt_sha256": "67901aab1e6dbeb96f4d111fe7fadccda31132159a3fb5f47c421739bf28e8b4",
              "artifact_manifest_sha256": "d904739d810dcde54594f9dd5f1905b9af6ccb67d6967b0fece3dbac6cd8bc37",
              "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
              "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
              "transfer_bytes": 10930285,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-spatial-axis-delay-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-spatial-axis-delay-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-spatial-axis-delay-r1",
      "round_id": "dsainet-spatial-axis-delay-r1",
      "run": {
        "bundle_id": "2026-12-15_dsainet_spatial_axis_delay_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 28.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-15T12:49:49.296248+00:00",
        "round_id": "dsainet-spatial-axis-delay-r1",
        "run_prefix": "2026-12-15_dsainet_spatial_axis_delay_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-15T12:53:10.661497+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-15T12:53:18.188313+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T12:53:47.419764+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 5.161287546157837,
                "queue_seconds": 20.473294019699097,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 25.634581565856934
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T12:55:16.289208+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 5.2974324226379395,
                "queue_seconds": 109.1825385093689,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 114.47997093200684
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T12:56:41.549217+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 5.419201135635376,
                "queue_seconds": 194.35408282279968,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 199.77328395843506
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T13:47:14.398165+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 2953.6891260147095,
                "queue_seconds": 278.99266266822815,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3232.6817886829376
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-15T15:06:32.361949+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 5303.692241191864,
                "queue_seconds": 2687.113439798355,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7990.805680990219
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T07:25:45.019993+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 11024.131536483765,
                "queue_seconds": 2718.2747461795807,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13742.406282663345
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T07:31:44.659188+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 67097.3495297432,
                "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
                "execution_seconds": 11064.967339277267,
                "queue_seconds": 2737.867130756378,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
                "stopped_between_segments_seconds": 53294.51505970955,
                "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13802.834470033646
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T07:34:51.122100+00:00",
            "result": {
              "analysis_receipt_sha256": "08412d8a0a5bedeb64192901af479aa170c789af13784d9faa19295727b9e6df",
              "artifact_manifest_sha256": "d6865ced7f13c02474270c8ee8488fc00d52c1b8797d5facb01f3bf3eb6b885d",
              "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
              "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
              "transfer_bytes": 4872295,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-cross-half-spatial-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-cross-half-spatial-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-cross-half-spatial-r1",
      "round_id": "dsainet-cross-half-spatial-r1",
      "run": {
        "bundle_id": "2026-12-16_dsainet_cross_half_spatial_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 28.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-16T07:54:46.990815+00:00",
        "round_id": "dsainet-cross-half-spatial-r1",
        "run_prefix": "2026-12-16_dsainet_cross_half_spatial_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T07:56:01.029313+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T07:56:05.927705+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T07:56:25.194273+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "43f836a52a51ff57c74ca8349d874531ad3b205a4f324853d6f9bd4739784285",
                "execution_seconds": 13.419532775878906,
                "queue_seconds": 2.6681690216064453,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_cross_half_spatial_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16.08770179748535
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T08:37:38.223619+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "43f836a52a51ff57c74ca8349d874531ad3b205a4f324853d6f9bd4739784285",
                "execution_seconds": 1892.1982421875,
                "queue_seconds": 7.405817985534668,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_cross_half_spatial_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1899.6040601730347
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T08:39:41.400268+00:00",
            "result": {
              "analysis_receipt_sha256": "a158a88720c4676fc4d9d8235134fc05dcdd3ce1546af2ac56b84a2876460063",
              "artifact_manifest_sha256": "d39b06e697d289631b82aafd9609b52ffbc534da810b8b1c2f2d624af0b231b7",
              "contract_sha256": "43f836a52a51ff57c74ca8349d874531ad3b205a4f324853d6f9bd4739784285",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
              "transaction_id": "2026-12-16_dsainet_cross_half_spatial_r1-tx",
              "transfer_bytes": 4859431,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-time-mode-allocation-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-time-mode-allocation-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-time-mode-allocation-r1",
      "round_id": "dsainet-time-mode-allocation-r1",
      "run": {
        "bundle_id": "2026-12-16_dsainet_time_mode_allocation_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 25.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-16T09:01:20.323179+00:00",
        "round_id": "dsainet-time-mode-allocation-r1",
        "run_prefix": "2026-12-16_dsainet_time_mode_allocation_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T09:02:35.420269+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T09:02:40.954543+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T09:02:57.239319+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e79f8ed5a085f96bee3884d28517115d2e05b4c0b9434706ad35e8730509d6d9",
                "execution_seconds": 5.641207695007324,
                "queue_seconds": 6.694846153259277,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_time_mode_allocation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12.336053848266602
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T10:25:05.051034+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "e79f8ed5a085f96bee3884d28517115d2e05b4c0b9434706ad35e8730509d6d9",
                "execution_seconds": 3366.4608566761017,
                "queue_seconds": 18.824692010879517,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_time_mode_allocation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3385.285548686981
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T10:27:49.855735+00:00",
            "result": {
              "analysis_receipt_sha256": "7e00311013393ceeda47041c26be670687bfe9b74b2e94358c94ee77d2b24cff",
              "artifact_manifest_sha256": "9ff5bef6c6a6fdd7a91f1b75fa855ebd64e2fa639d985ffa487fb28814c804de",
              "contract_sha256": "e79f8ed5a085f96bee3884d28517115d2e05b4c0b9434706ad35e8730509d6d9",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
              "transaction_id": "2026-12-16_dsainet_time_mode_allocation_r1-tx",
              "transfer_bytes": 4861928,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-filter-covariance-contrast-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-filter-covariance-contrast-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-filter-covariance-contrast-r1",
      "round_id": "dsainet-filter-covariance-contrast-r1",
      "run": {
        "bundle_id": "2026-12-16_dsainet_filter_covariance_contrast_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 28.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-16T10:44:51.014699+00:00",
        "round_id": "dsainet-filter-covariance-contrast-r1",
        "run_prefix": "2026-12-16_dsainet_filter_covariance_contrast_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T10:46:16.725480+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T10:46:22.264931+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T10:46:39.771337+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ae7078bb11ceee75070634fa1f44476cdf1b1ed80495f6380913ca86ee7e3392",
                "execution_seconds": 3.493363618850708,
                "queue_seconds": 11.453763246536255,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 14.947126865386963
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T12:39:10.474196+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ae7078bb11ceee75070634fa1f44476cdf1b1ed80495f6380913ca86ee7e3392",
                "execution_seconds": 5636.210493326187,
                "queue_seconds": 679.1929521560669,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6315.403445482254
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T12:41:11.841923+00:00",
            "result": {
              "analysis_receipt_sha256": "5d9b743c9059d55df0b2061667ceaed582b39e5a6a73508c9fc38f22c5e003de",
              "artifact_manifest_sha256": "6224e7b1bd2c0df945babfb6eccb7992d7a4335095a2866d6ab4d10f9ee82b49",
              "contract_sha256": "ae7078bb11ceee75070634fa1f44476cdf1b1ed80495f6380913ca86ee7e3392",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
              "transaction_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-tx",
              "transfer_bytes": 4865790,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-gain-split-stem-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-gain-split-stem-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-gain-split-stem-r1",
      "round_id": "dsainet-gain-split-stem-r1",
      "run": {
        "bundle_id": "2026-12-16_dsainet_gain_split_stem_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 28.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-16T13:20:00.012179+00:00",
        "round_id": "dsainet-gain-split-stem-r1",
        "run_prefix": "2026-12-16_dsainet_gain_split_stem_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T13:21:00.378630+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T13:21:05.851841+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T13:21:14.640259+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3ebd09548a07b5584ff0f9bff494607da4b94858275b7ce3cba45fff899521ee",
                "execution_seconds": 2.924750804901123,
                "queue_seconds": 3.0858490467071533,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_gain_split_stem_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6.010599851608276
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T14:22:23.607782+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3ebd09548a07b5584ff0f9bff494607da4b94858275b7ce3cba45fff899521ee",
                "execution_seconds": 3159.021992444992,
                "queue_seconds": 11.467863321304321,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_gain_split_stem_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3170.4898557662964
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T14:24:38.465777+00:00",
            "result": {
              "analysis_receipt_sha256": "c09bacf2d76b8cf5b831f50acd568d3f170353026d054d3b713baad16a55ce4a",
              "artifact_manifest_sha256": "23c4fba5d6a9413c423633876592808070a69d3f8a8a5bfa8b123f9eada2bfc8",
              "contract_sha256": "3ebd09548a07b5584ff0f9bff494607da4b94858275b7ce3cba45fff899521ee",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1",
              "transaction_id": "2026-12-16_dsainet_gain_split_stem_r1-tx",
              "transfer_bytes": 4858610,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-sensor-power-wave-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-sensor-power-wave-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-sensor-power-wave-r1",
      "round_id": "dsainet-sensor-power-wave-r1",
      "run": {
        "bundle_id": "2026-12-16_dsainet_sensor_power_wave_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 28.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 73,
        "recorded_at": "2026-12-16T14:49:53.721970+00:00",
        "round_id": "dsainet-sensor-power-wave-r1",
        "run_prefix": "2026-12-16_dsainet_sensor_power_wave_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T14:50:53.484143+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T14:51:01.916043+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T14:51:11.480768+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "055ba5d336dd12e791250d704fd580cc1654736d973fe71df72fda73a83f1968",
                "execution_seconds": 3.509498119354248,
                "queue_seconds": 2.21705961227417,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_sensor_power_wave_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 5.726557731628418
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T15:39:46.703781+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "055ba5d336dd12e791250d704fd580cc1654736d973fe71df72fda73a83f1968",
                "execution_seconds": 2479.8007543087006,
                "queue_seconds": 10.364850759506226,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_sensor_power_wave_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2490.165605068207
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T15:41:56.555966+00:00",
            "result": {
              "analysis_receipt_sha256": "f92bc0974eb507b86ad08ce7df03972de9dc6eec3f2541e8297c07ac4eacdd53",
              "artifact_manifest_sha256": "803ba34f0d244b64a3f99d226f73d0842bb5316edaf32d32ef2b904b13e075fa",
              "contract_sha256": "055ba5d336dd12e791250d704fd580cc1654736d973fe71df72fda73a83f1968",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
              "transaction_id": "2026-12-16_dsainet_sensor_power_wave_r1-tx",
              "transfer_bytes": 4829255,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-lag-relation-split-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-lag-relation-split-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-lag-relation-split-r1",
      "round_id": "dsainet-lag-relation-split-r1",
      "run": {
        "bundle_id": "2026-12-16_dsainet_lag_relation_split_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-16T16:06:11.899063+00:00",
        "round_id": "dsainet-lag-relation-split-r1",
        "run_prefix": "2026-12-16_dsainet_lag_relation_split_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T16:07:02.173936+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T16:07:07.551492+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T16:07:15.847310+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "aa0f3e1e909c7cd6f49fd7840bee3a4b34c45b9339be3e073d3177050aaa743f",
                "execution_seconds": 4.353221893310547,
                "queue_seconds": 0.3033442497253418,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_lag_relation_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 4.656566143035889
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T17:28:09.218654+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "aa0f3e1e909c7cd6f49fd7840bee3a4b34c45b9339be3e073d3177050aaa743f",
                "execution_seconds": 1716.8785154819489,
                "queue_seconds": 8.455781936645508,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
                "transaction_id": "2026-12-16_dsainet_lag_relation_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1725.3342974185944
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T17:54:16.782801+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 6316.008117437363,
                "contract_sha256": "aa0f3e1e909c7cd6f49fd7840bee3a4b34c45b9339be3e073d3177050aaa743f",
                "execution_seconds": 2586.5736830234528,
                "queue_seconds": 34.188034534454346,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
                "stopped_between_segments_seconds": 3695.2463998794556,
                "transaction_id": "2026-12-16_dsainet_lag_relation_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2620.761717557907
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T17:55:48.144014+00:00",
            "result": {
              "analysis_receipt_sha256": "4d2e66168bc7f984ce1c3d57e8e170a18bc801e7f4e882d2a24dd956611eaa06",
              "artifact_manifest_sha256": "4ab1acd526677294a5d902192258b695a116a1bb3cd06fe565f3bfb305fa4853",
              "contract_sha256": "aa0f3e1e909c7cd6f49fd7840bee3a4b34c45b9339be3e073d3177050aaa743f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
              "transaction_id": "2026-12-16_dsainet_lag_relation_split_r1-tx",
              "transfer_bytes": 3258223,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-mirror-pair-encoding-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-mirror-pair-encoding-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-mirror-pair-encoding-r1",
      "round_id": "dsainet-mirror-pair-encoding-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_mirror_pair_encoding_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-16T18:27:36.212137+00:00",
        "round_id": "dsainet-mirror-pair-encoding-r1",
        "run_prefix": "2026-12-17_dsainet_mirror_pair_encoding_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T18:28:38.687450+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T18:28:46.787253+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T18:28:58.024405+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "10a658e47800064cd95a853a8c28fbfbe007f4f29f91b01e962cb96e4e8fba95",
                "execution_seconds": 3.4636213779449463,
                "queue_seconds": 4.062665700912476,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 7.526287078857422
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T19:49:15.204898+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "10a658e47800064cd95a853a8c28fbfbe007f4f29f91b01e962cb96e4e8fba95",
                "execution_seconds": 4122.345430850983,
                "queue_seconds": 14.616151094436646,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4136.961581945419
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T19:50:43.155396+00:00",
            "result": {
              "analysis_receipt_sha256": "d94938f898afcc71b913ba05eaf02795cefafa695f2970719338ebecdd522c4c",
              "artifact_manifest_sha256": "30578442d2ec1efc5d3777fc236010e8e5f8edf67ffd32bbaebd67af124a79b6",
              "contract_sha256": "10a658e47800064cd95a853a8c28fbfbe007f4f29f91b01e962cb96e4e8fba95",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-tx",
              "transfer_bytes": 3263467,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-harmonic-key-attention-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-harmonic-key-attention-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-harmonic-key-attention-r1",
      "round_id": "dsainet-harmonic-key-attention-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_harmonic_key_attention_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-16T20:39:01.723655+00:00",
        "round_id": "dsainet-harmonic-key-attention-r1",
        "run_prefix": "2026-12-17_dsainet_harmonic_key_attention_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T20:39:48.519473+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T20:39:53.387808+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T20:40:01.097594+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "77f6056dd0d37d64012df4a1e70b1b4d7c939ba229b8ce5df65bf075a9524362",
                "execution_seconds": 3.9281115531921387,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_harmonic_key_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3.9281115531921387
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T21:34:08.016513+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "77f6056dd0d37d64012df4a1e70b1b4d7c939ba229b8ce5df65bf075a9524362",
                "execution_seconds": 2838.7113399505615,
                "queue_seconds": 17.339200496673584,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_harmonic_key_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2856.050540447235
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T21:35:39.411531+00:00",
            "result": {
              "analysis_receipt_sha256": "154dfe20bd273820cd0dd7df8f7c4dfa28d0458e8f419a19b67cd5502e839e2a",
              "artifact_manifest_sha256": "713c5543a1b8fe16d262666b58d9c6e291b991fa609b1e7157e7d9577f3b87e9",
              "contract_sha256": "77f6056dd0d37d64012df4a1e70b1b4d7c939ba229b8ce5df65bf075a9524362",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_harmonic_key_attention_r1-tx",
              "transfer_bytes": 3253576,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-class-pair-exchange-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-class-pair-exchange-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-class-pair-exchange-r1",
      "round_id": "dsainet-class-pair-exchange-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_class_pair_exchange_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-16T21:55:48.325673+00:00",
        "round_id": "dsainet-class-pair-exchange-r1",
        "run_prefix": "2026-12-17_dsainet_class_pair_exchange_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T21:56:33.184519+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T21:56:38.080696+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T21:56:45.555386+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d46cf753c76fc815e84ecfbbd4eda97a779c65c89ee507d3a85989beb5b52274",
                "execution_seconds": 4.123756408691406,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_class_pair_exchange_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.123756408691406
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T22:51:19.588142+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "d46cf753c76fc815e84ecfbbd4eda97a779c65c89ee507d3a85989beb5b52274",
                "execution_seconds": 2762.968820810318,
                "queue_seconds": 13.672133684158325,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_class_pair_exchange_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2776.6409544944763
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T22:52:49.869560+00:00",
            "result": {
              "analysis_receipt_sha256": "f23effb8e262a991cca438003e65ae04276de6fce6d567e07e918c2c5bc6ea50",
              "artifact_manifest_sha256": "532d5780d590d169d6345bf90ed1ae29ca596cc4c8a03474445dfb503533e4ca",
              "contract_sha256": "d46cf753c76fc815e84ecfbbd4eda97a779c65c89ee507d3a85989beb5b52274",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_class_pair_exchange_r1-tx",
              "transfer_bytes": 3235613,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-trial-distribution-split-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-trial-distribution-split-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-trial-distribution-split-r1",
      "round_id": "dsainet-trial-distribution-split-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_trial_distribution_split_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-16T23:24:17.810646+00:00",
        "round_id": "dsainet-trial-distribution-split-r1",
        "run_prefix": "2026-12-17_dsainet_trial_distribution_split_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T23:25:03.616708+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T23:25:08.741644+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T23:25:16.180533+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3e32e5bb67d47034731f531fc01bb0baf704542d727202bf38f897e1bd7af69d",
                "execution_seconds": 3.5106852054595947,
                "queue_seconds": 0.7446703910827637,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_trial_distribution_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 4.255355596542358
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T00:09:34.957936+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3e32e5bb67d47034731f531fc01bb0baf704542d727202bf38f897e1bd7af69d",
                "execution_seconds": 2353.8838019371033,
                "queue_seconds": 55.21199083328247,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_trial_distribution_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2409.0957927703857
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T00:10:59.112630+00:00",
            "result": {
              "analysis_receipt_sha256": "9969582552fd65cd4c71168928b61b2757b3c0730fab67f9a09ed4e1f5d5ee45",
              "artifact_manifest_sha256": "5b934439bfc0275992ebdbebf9ab527d43e9ecc9d74f4122bf08474553365e17",
              "contract_sha256": "3e32e5bb67d47034731f531fc01bb0baf704542d727202bf38f897e1bd7af69d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_trial_distribution_split_r1-tx",
              "transfer_bytes": 3252843,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-remote-context-memory-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-remote-context-memory-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-remote-context-memory-r1",
      "round_id": "dsainet-remote-context-memory-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_remote_context_memory_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T00:25:38.178168+00:00",
        "round_id": "dsainet-remote-context-memory-r1",
        "run_prefix": "2026-12-17_dsainet_remote_context_memory_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T00:26:23.511292+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T00:26:28.452760+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T00:26:36.005461+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4fc175e28c32d86067195375c96e7d648361dfe26bc5487db3bf22540f3e85be",
                "execution_seconds": 4.112858295440674,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_remote_context_memory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.112858295440674
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T01:10:53.765060+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4fc175e28c32d86067195375c96e7d648361dfe26bc5487db3bf22540f3e85be",
                "execution_seconds": 1811.6064631938934,
                "queue_seconds": 11.736027956008911,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_remote_context_memory_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1823.3424911499023
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T01:12:18.917624+00:00",
            "result": {
              "analysis_receipt_sha256": "e287b3467f9f6a977ae47e15aacb9bdaf96ccd047c7d61d6035d988514ad87f9",
              "artifact_manifest_sha256": "51da1dea14c00c52487f263ee2c7510dc209c29a6ee0ddd35d43098ef19d67c4",
              "contract_sha256": "4fc175e28c32d86067195375c96e7d648361dfe26bc5487db3bf22540f3e85be",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_remote_context_memory_r1-tx",
              "transfer_bytes": 3162568,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-level-tangent-network-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-level-tangent-network-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-level-tangent-network-r1",
      "round_id": "dsainet-level-tangent-network-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_level_tangent_network_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T01:34:44.712780+00:00",
        "round_id": "dsainet-level-tangent-network-r1",
        "run_prefix": "2026-12-17_dsainet_level_tangent_network_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T01:35:37.549260+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T01:35:43.115475+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T01:35:51.428717+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "040ae8eba680fabaa61098d9f5a21af7cc331530756b155d7da4228c95dd2f0d",
                "execution_seconds": 4.162210702896118,
                "queue_seconds": 0.2845485210418701,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_level_tangent_network_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 4.446759223937988
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T02:36:22.205246+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "040ae8eba680fabaa61098d9f5a21af7cc331530756b155d7da4228c95dd2f0d",
                "execution_seconds": 3273.8806431293488,
                "queue_seconds": 58.688414335250854,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_level_tangent_network_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3332.5690574645996
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T02:37:50.603469+00:00",
            "result": {
              "analysis_receipt_sha256": "28d18eb8e96e7196bd66a3afd33fea0e0070ffe966203ecaccf59add2b2dd72f",
              "artifact_manifest_sha256": "09e4e5eb882957693a50ad84ba57758e4fdb353660298fc8bab4bbdcfe7aea18",
              "contract_sha256": "040ae8eba680fabaa61098d9f5a21af7cc331530756b155d7da4228c95dd2f0d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_level_tangent_network_r1-tx",
              "transfer_bytes": 3248839,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-filter-time-coupling-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-filter-time-coupling-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-filter-time-coupling-r1",
      "round_id": "dsainet-filter-time-coupling-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_filter_time_coupling_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T04:08:10.724074+00:00",
        "round_id": "dsainet-filter-time-coupling-r1",
        "run_prefix": "2026-12-17_dsainet_filter_time_coupling_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T04:09:03.836954+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T04:09:08.801131+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T04:09:16.469131+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9b1470cefeef6cb1e3dc61b544dd6a1e4526e273f6497df1e4028ed069706948",
                "execution_seconds": 4.077857494354248,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_filter_time_coupling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.077857494354248
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T07:20:20.567082+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "9b1470cefeef6cb1e3dc61b544dd6a1e4526e273f6497df1e4028ed069706948",
                "execution_seconds": 4734.146941184998,
                "queue_seconds": 32.90937685966492,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_filter_time_coupling_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4767.0563180446625
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T07:41:31.326030+00:00",
            "result": {
              "analysis_receipt_sha256": "d3bb363e9c154173c5885462cd09b05c867a06c0393ef3366e69ed0fa9c07db9",
              "artifact_manifest_sha256": "f64101a5046fec16b57c7ef00d18e2a573a1409b8198f08b1ae1e188674fd089",
              "contract_sha256": "9b1470cefeef6cb1e3dc61b544dd6a1e4526e273f6497df1e4028ed069706948",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_filter_time_coupling_r1-tx",
              "transfer_bytes": 3257287,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-set-time-assignment-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-set-time-assignment-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-set-time-assignment-r1",
      "round_id": "dsainet-set-time-assignment-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_set_time_assignment_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T09:07:07.190468+00:00",
        "round_id": "dsainet-set-time-assignment-r1",
        "run_prefix": "2026-12-17_dsainet_set_time_assignment_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T09:10:58.111615+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T09:11:13.467811+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T09:11:41.715105+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f29cd7394c4c1a49602f26c1d8c0c4a66d0583fcac18f3cc3b9c743b3f67ed47",
                "execution_seconds": 10.87377643585205,
                "queue_seconds": 13.298686504364014,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_set_time_assignment_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 24.172462940216064
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T13:13:23.696655+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f29cd7394c4c1a49602f26c1d8c0c4a66d0583fcac18f3cc3b9c743b3f67ed47",
                "execution_seconds": 8178.659584283829,
                "queue_seconds": 39.93332886695862,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_set_time_assignment_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8218.592913150787
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T13:15:38.437646+00:00",
            "result": {
              "analysis_receipt_sha256": "8750eccd96dda6a4e9cdacfeeacc2490ec62b6d1fc67911cd8edd0230d1fe911",
              "artifact_manifest_sha256": "b8cfad7cd4d58f1bc22ccd460fac43c6b24f8224d494478e8809a71b3b1b059e",
              "contract_sha256": "f29cd7394c4c1a49602f26c1d8c0c4a66d0583fcac18f3cc3b9c743b3f67ed47",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_set_time_assignment_r1-tx",
              "transfer_bytes": 3166208,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-spatial-composition-anchor-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-spatial-composition-anchor-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-spatial-composition-anchor-r1",
      "round_id": "dsainet-spatial-composition-anchor-r1",
      "run": {
        "bundle_id": "2026-12-17_dsainet_spatial_composition_anchor_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T14:00:11.999357+00:00",
        "round_id": "dsainet-spatial-composition-anchor-r1",
        "run_prefix": "2026-12-17_dsainet_spatial_composition_anchor_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T14:01:22.998638+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T14:01:29.349656+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T14:01:38.589102+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8dba027e617b53493f849eaf5e5db3771bae8ea992332a013a834b35ce4c796a",
                "execution_seconds": 5.135751008987427,
                "queue_seconds": 0.31908249855041504,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 5.454833507537842
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T14:02:46.352798+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8dba027e617b53493f849eaf5e5db3771bae8ea992332a013a834b35ce4c796a",
                "execution_seconds": 45.24917769432068,
                "queue_seconds": 27.92629361152649,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 73.17547130584717
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T15:16:00.460915+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8dba027e617b53493f849eaf5e5db3771bae8ea992332a013a834b35ce4c796a",
                "execution_seconds": 4439.51896238327,
                "queue_seconds": 27.92629361152649,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4467.445255994797
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T16:38:25.375944+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8dba027e617b53493f849eaf5e5db3771bae8ea992332a013a834b35ce4c796a",
                "execution_seconds": 9334.902169704437,
                "queue_seconds": 42.12063956260681,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
                "transaction_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9377.022809267044
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T16:39:57.389310+00:00",
            "result": {
              "analysis_receipt_sha256": "6de5cf1c128be5e8278c1414b5fc772cca0f8a4e1d0d8f846019c8136f11e8ae",
              "artifact_manifest_sha256": "b7b7a454f73c8825467d1bb780dc6501341611d1116253f52859568767a60160",
              "contract_sha256": "8dba027e617b53493f849eaf5e5db3771bae8ea992332a013a834b35ce4c796a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
              "transaction_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-tx",
              "transfer_bytes": 3225114,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-edge-envelope-split-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-edge-envelope-split-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-edge-envelope-split-r1",
      "round_id": "dsainet-edge-envelope-split-r1",
      "run": {
        "bundle_id": "2026-12-18_dsainet_edge_envelope_split_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T17:38:22.719535+00:00",
        "round_id": "dsainet-edge-envelope-split-r1",
        "run_prefix": "2026-12-18_dsainet_edge_envelope_split_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T17:39:19.176041+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T17:39:24.509150+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T17:39:33.109131+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 4.629720449447632,
                "queue_seconds": 0.1104269027709961,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 4.740147352218628
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T17:40:14.627404+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 33.46707797050476,
                "queue_seconds": 12.815218687057495,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 46.282296657562256
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T17:41:47.462371+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 113.475665807724,
                "queue_seconds": 25.59302282333374,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 139.06868863105774
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T18:54:23.534569+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 4469.676507949829,
                "queue_seconds": 25.59302282333374,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4495.269530773163
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T20:00:36.750002+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 8226.432089567184,
                "queue_seconds": 25.59302282333374,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8252.025112390518
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T20:05:22.474818+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 8711.665572881699,
                "queue_seconds": 42.690571308135986,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 8754.356144189835
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T20:34:15.670619+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 10207.21952676773,
                "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
                "execution_seconds": 9628.408922433853,
                "queue_seconds": 97.41869330406189,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
                "stopped_between_segments_seconds": 481.3919110298157,
                "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9725.827615737915
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T20:35:55.305040+00:00",
            "result": {
              "analysis_receipt_sha256": "19c9958e1f1b2c9ce6cba32636175183864608d053fb18623d49bb22daa2cedd",
              "artifact_manifest_sha256": "f506d8a5f8eedd653f254fea5684101f6ad8a4e38b1eba7b8fe879b92276d9c6",
              "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
              "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
              "transfer_bytes": 3260040,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-orthogonal-wave-steering-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-orthogonal-wave-steering-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-orthogonal-wave-steering-r1",
      "round_id": "dsainet-orthogonal-wave-steering-r1",
      "run": {
        "bundle_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 21.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-17T21:16:12.339743+00:00",
        "round_id": "dsainet-orthogonal-wave-steering-r1",
        "run_prefix": "2026-12-18_dsainet_orthogonal_wave_steering_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T21:17:08.010231+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T21:17:13.381312+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T21:17:33.212844+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
                "execution_seconds": 4.748611688613892,
                "queue_seconds": 11.139242887496948,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.88785457611084
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T21:19:19.073129+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
                "execution_seconds": 98.13060641288757,
                "queue_seconds": 23.638538599014282,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 121.76914501190186
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T21:34:15.464478+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
                "execution_seconds": 994.4926011562347,
                "queue_seconds": 23.638538599014282,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1018.131139755249
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T22:55:49.398839+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
                "execution_seconds": 5888.572364091873,
                "queue_seconds": 23.638538599014282,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5912.210902690887
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T00:40:43.890594+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
                "execution_seconds": 11984.896604537964,
                "queue_seconds": 38.353107213974,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12023.249711751938
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-18T00:42:16.598850+00:00",
            "result": {
              "analysis_receipt_sha256": "75d5b991410ae73cd13ca8e7a6ef58b2ab562ad45c3b5b1325cc08d60978d781",
              "artifact_manifest_sha256": "635c0d0496f5775579781d984d713640680e6cfe8fe45aae8abaf004cb881107",
              "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
              "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
              "transfer_bytes": 3271346,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-cross-filter-prediction-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-cross-filter-prediction-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-cross-filter-prediction-r1",
      "round_id": "dsainet-cross-filter-prediction-r1",
      "run": {
        "bundle_id": "2026-12-18_dsainet_cross_filter_prediction_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-18T01:40:07.197290+00:00",
        "round_id": "dsainet-cross-filter-prediction-r1",
        "run_prefix": "2026-12-18_dsainet_cross_filter_prediction_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T01:40:59.037345+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T01:41:04.371158+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T01:41:24.154811+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 5.363220453262329,
                "queue_seconds": 10.621945858001709,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.985166311264038
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T01:42:51.699487+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 43.9369215965271,
                "queue_seconds": 59.602805376052856,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 103.53972697257996
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T01:53:43.620801+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 594.816507101059,
                "queue_seconds": 160.64018750190735,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 755.4566946029663
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T02:54:23.292129+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 4234.577931165695,
                "queue_seconds": 160.64018750190735,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4395.2181186676025
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T04:16:10.693729+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 9142.128977775574,
                "queue_seconds": 160.64018750190735,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9302.769165277481
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T04:53:13.003981+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 11094.145573854446,
                "queue_seconds": 160.64018750190735,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11254.785761356354
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T04:55:14.797697+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 11483.302311182022,
                "queue_seconds": 163.62956881523132,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 11646.931879997253
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T05:31:00.554180+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 13582.48258137703,
                "queue_seconds": 210.28027367591858,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13792.762855052948
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T05:31:30.166173+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 13803.473148345947,
                "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
                "execution_seconds": 13207.967512130737,
                "queue_seconds": 210.28027367591858,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
                "stopped_between_segments_seconds": 385.2253625392914,
                "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13418.247785806656
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-18T05:33:13.066835+00:00",
            "result": {
              "analysis_receipt_sha256": "825d3a348255474a256dc795f99706ca75a87451bf24c7a1d72445bea2fbce0d",
              "artifact_manifest_sha256": "db442c550d8bcd27f686995a23d7ff8908418bd039bc9939e34d8975552a294c",
              "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
              "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
              "transfer_bytes": 3268668,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-time-lag-bridge-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-time-lag-bridge-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-time-lag-bridge-r1",
      "round_id": "dsainet-time-lag-bridge-r1",
      "run": {
        "bundle_id": "2026-12-18_dsainet_time_lag_bridge_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 29.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-18T07:17:49.396630+00:00",
        "round_id": "dsainet-time-lag-bridge-r1",
        "run_prefix": "2026-12-18_dsainet_time_lag_bridge_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T07:18:38.492833+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T07:18:43.873630+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T07:19:06.753042+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "cc88129cf4dea50ad474e04a61b7a06af490087b884937a5893e21d27efb44ca",
                "execution_seconds": 5.195434093475342,
                "queue_seconds": 13.500946283340454,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_time_lag_bridge_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.696380376815796
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T07:20:41.409983+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "cc88129cf4dea50ad474e04a61b7a06af490087b884937a5893e21d27efb44ca",
                "execution_seconds": 87.35955309867859,
                "queue_seconds": 26.00469708442688,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_time_lag_bridge_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 113.36425018310547
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T08:06:31.036205+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "cc88129cf4dea50ad474e04a61b7a06af490087b884937a5893e21d27efb44ca",
                "execution_seconds": 2837.0538959503174,
                "queue_seconds": 26.00469708442688,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_time_lag_bridge_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2863.0585930347443
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T09:13:19.942181+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "cc88129cf4dea50ad474e04a61b7a06af490087b884937a5893e21d27efb44ca",
                "execution_seconds": 5261.277483463287,
                "queue_seconds": 27.534842014312744,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_time_lag_bridge_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5288.8123254776
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-18T09:15:03.416932+00:00",
            "result": {
              "analysis_receipt_sha256": "6f77091d3fb3e2cdf2bb54e7e302bed1320d11a0783ae791eae0d952b0dd77ee",
              "artifact_manifest_sha256": "8541042a6e2476dd0cc6ac4eda6890b88092530037ec5a7585dcda1b663f3be0",
              "contract_sha256": "cc88129cf4dea50ad474e04a61b7a06af490087b884937a5893e21d27efb44ca",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
              "transaction_id": "2026-12-18_dsainet_time_lag_bridge_r1-tx",
              "transfer_bytes": 3268979,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-lag-relation-cultivation-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-lag-relation-cultivation-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-lag-relation-cultivation-r1",
      "round_id": "dsainet-lag-relation-cultivation-r1",
      "run": {
        "bundle_id": "2026-12-18_dsainet_lag_relation_cultivation_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 44.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 109,
        "recorded_at": "2026-12-18T09:46:45.228589+00:00",
        "round_id": "dsainet-lag-relation-cultivation-r1",
        "run_prefix": "2026-12-18_dsainet_lag_relation_cultivation_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T09:47:51.992086+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T09:47:57.601677+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T09:48:22.045577+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4b37a4176ed8b79184a5cbb3f98f4c15a1e697329e8378110500eaa47e3a245b",
                "execution_seconds": 19.794987201690674,
                "queue_seconds": 2.2391364574432373,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 22.03412365913391
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T09:49:02.469989+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4b37a4176ed8b79184a5cbb3f98f4c15a1e697329e8378110500eaa47e3a245b",
                "execution_seconds": 57.60920858383179,
                "queue_seconds": 4.867931365966797,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 62.477139949798584
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T13:30:18.639515+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4b37a4176ed8b79184a5cbb3f98f4c15a1e697329e8378110500eaa47e3a245b",
                "execution_seconds": 3359.3355355262756,
                "queue_seconds": 6.734246492385864,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3366.0697820186615
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-18T13:40:29.779464+00:00",
            "result": {
              "analysis_receipt_sha256": "4f7d0210c4f5e81e77a610c70c36ee8f3a05ac6829350a9e6b6eeebbcc80dbfd",
              "artifact_manifest_sha256": "19f2ebf438aafd040381541bc9c94e12dc021bc8d6729ca1994857ce722cf16a",
              "contract_sha256": "4b37a4176ed8b79184a5cbb3f98f4c15a1e697329e8378110500eaa47e3a245b",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
              "transaction_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-tx",
              "transfer_bytes": 7287362,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-lag-geometry-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-lag-geometry-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-lag-geometry-r1",
      "round_id": "dsainet-lag-geometry-r1",
      "run": {
        "bundle_id": "2026-12-18_dsainet_lag_geometry_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 60.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 127,
        "recorded_at": "2026-12-18T15:17:37.853230+00:00",
        "round_id": "dsainet-lag-geometry-r1",
        "run_prefix": "2026-12-18_dsainet_lag_geometry_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T15:18:51.721335+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T15:19:13.081558+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T15:19:23.266332+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 4.324257135391235,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.324257135391235
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T15:19:53.650389+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 16.335455894470215,
                "queue_seconds": 18.439881324768066,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 34.77533721923828
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T15:20:39.788139+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 62.45366811752319,
                "queue_seconds": 18.439881324768066,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 80.89354944229126
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T15:21:19.483817+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 83.09800577163696,
                "queue_seconds": 37.48309373855591,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 120.58109951019287
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T17:49:39.562413+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 8983.456511735916,
                "queue_seconds": 37.48309373855591,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9020.939605474472
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T20:00:14.582321+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 16818.260787963867,
                "queue_seconds": 37.48309373855591,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16855.743881702423
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T00:39:14.561370+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 33116.87258005142,
                "queue_seconds": 37.48309373855591,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 33154.35567378998
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T00:46:09.585175+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 33973.293723106384,
                "queue_seconds": 38.37432312965393,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 34011.66804623604
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T00:52:55.541110+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 34379.23417425156,
                "queue_seconds": 38.37432312965393,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 34417.60849738121
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T01:39:03.055819+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 37145.644904613495,
                "queue_seconds": 39.29703903198242,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 37184.94194364548
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T01:40:17.026198+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "calendar_wall_seconds": 37220.867204904556,
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 36347.359693050385,
                "queue_seconds": 39.29703903198242,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "stopped_between_segments_seconds": 834.2104728221893,
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 36386.65673208237
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T01:54:11.355900+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 38050.85519170761,
                "queue_seconds": 40.081045389175415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 38090.93623709679
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T02:00:15.008172+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "calendar_wall_seconds": 38445.65975904465,
                "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
                "execution_seconds": 36805.48679947853,
                "queue_seconds": 40.081045389175415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
                "stopped_between_segments_seconds": 1600.091914176941,
                "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 36845.567844867706
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-19T02:04:22.189834+00:00",
            "result": {
              "analysis_receipt_sha256": "712bd196e087febf2a8f8c2ed4d0a9c8b0045e7ea4cbaa12015434212c283c47",
              "artifact_manifest_sha256": "7f381362cc9b9bf88a0eccffa9d9cb0c5564d948d383b78bf1d9c1fcfbfc3608",
              "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
              "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
              "transfer_bytes": 8624998,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-lag-physionet-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-lag-physionet-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-lag-physionet-r1",
      "round_id": "dsainet-lag-physionet-r1",
      "run": {
        "bundle_id": "2026-12-19_dsainet_lag_physionet_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 100.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 121,
        "recorded_at": "2026-12-19T11:15:54.795570+00:00",
        "round_id": "dsainet-lag-physionet-r1",
        "run_prefix": "2026-12-19_dsainet_lag_physionet_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-19T11:17:12.765980+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-19T11:17:26.739454+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T11:17:36.078366+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f97ce0089042c20f90a67215f6c520658b92346412cca3be2d1879802d04c409",
                "execution_seconds": 6.977957248687744,
                "queue_seconds": 0.9763281345367432,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
                "transaction_id": "2026-12-19_dsainet_lag_physionet_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7.954285383224487
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T11:18:27.793646+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f97ce0089042c20f90a67215f6c520658b92346412cca3be2d1879802d04c409",
                "execution_seconds": 57.852012395858765,
                "queue_seconds": 1.9130163192749023,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
                "transaction_id": "2026-12-19_dsainet_lag_physionet_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.76502871513367
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T13:28:05.846219+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f97ce0089042c20f90a67215f6c520658b92346412cca3be2d1879802d04c409",
                "execution_seconds": 6498.658521413803,
                "queue_seconds": 7.984309911727905,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
                "transaction_id": "2026-12-19_dsainet_lag_physionet_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6506.642831325531
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-19T13:32:11.949857+00:00",
            "result": {
              "analysis_receipt_sha256": "d56eba652190bb639152e3abbaeb4de35608966c1dec296566d82a5d3e388eca",
              "artifact_manifest_sha256": "cb8bf305521c00e9d301cb4f210f9c45b22c298ceb53e1c71a40fbcf53f28978",
              "contract_sha256": "f97ce0089042c20f90a67215f6c520658b92346412cca3be2d1879802d04c409",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
              "transaction_id": "2026-12-19_dsainet_lag_physionet_r1-tx",
              "transfer_bytes": 12161267,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-branch-relation-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-branch-relation-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-branch-relation-r1",
      "round_id": "dsainet-branch-relation-r1",
      "run": {
        "bundle_id": "2026-12-19_dsainet_branch_relation_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 60.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 161,
        "recorded_at": "2026-12-19T14:32:10.063702+00:00",
        "round_id": "dsainet-branch-relation-r1",
        "run_prefix": "2026-12-19_dsainet_branch_relation_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-19T14:33:32.423079+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-19T14:33:45.300681+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T14:33:55.494634+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2c1392c618f9c38d4e9d910044b3acb414cdfd332ae7f5ce52031dd33520733a",
                "execution_seconds": 4.367990255355835,
                "queue_seconds": 2.941664457321167,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
                "transaction_id": "2026-12-19_dsainet_branch_relation_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 7.309654712677002
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T14:35:11.616713+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2c1392c618f9c38d4e9d910044b3acb414cdfd332ae7f5ce52031dd33520733a",
                "execution_seconds": 66.92626643180847,
                "queue_seconds": 16.49913716316223,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
                "transaction_id": "2026-12-19_dsainet_branch_relation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 83.4254035949707
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T19:06:06.806511+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2c1392c618f9c38d4e9d910044b3acb414cdfd332ae7f5ce52031dd33520733a",
                "execution_seconds": 16036.081905841827,
                "queue_seconds": 45.30029630661011,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
                "transaction_id": "2026-12-19_dsainet_branch_relation_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16081.382202148438
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-19T19:09:16.820201+00:00",
            "result": {
              "analysis_receipt_sha256": "3d17cf649361afcbb603d356d5d8a958106da43e3f5c83f8364ca74060282f24",
              "artifact_manifest_sha256": "c03bd54fc1a36ec842163750f25dd4c7a0d44ff2780d9af7324a7abea54bf9a4",
              "contract_sha256": "2c1392c618f9c38d4e9d910044b3acb414cdfd332ae7f5ce52031dd33520733a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
              "transaction_id": "2026-12-19_dsainet_branch_relation_r1-tx",
              "transfer_bytes": 17437113,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-reciprocal-channel-mix-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-reciprocal-channel-mix-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-reciprocal-channel-mix-r1",
      "round_id": "dsainet-reciprocal-channel-mix-r1",
      "run": {
        "bundle_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 29.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-20T05:26:05.566696+00:00",
        "round_id": "dsainet-reciprocal-channel-mix-r1",
        "run_prefix": "2026-12-20_dsainet_reciprocal_channel_mix_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-20T05:27:03.662411+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-20T05:27:08.605647+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T05:27:15.986560+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5b0ea6e97bb3d434ab5a9c25faa6359cd3fdd8c9eb6dff49c76743a58a0a842b",
                "execution_seconds": 4.531009674072266,
                "queue_seconds": 0.9744412899017334,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5.505450963973999
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T05:27:42.154219+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "5b0ea6e97bb3d434ab5a9c25faa6359cd3fdd8c9eb6dff49c76743a58a0a842b",
                "execution_seconds": 29.736140251159668,
                "queue_seconds": 1.9129140377044678,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 31.649054288864136
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T06:10:31.849810+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "5b0ea6e97bb3d434ab5a9c25faa6359cd3fdd8c9eb6dff49c76743a58a0a842b",
                "execution_seconds": 1064.4808807373047,
                "queue_seconds": 2.8808391094207764,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1067.3617198467255
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-20T06:12:14.841305+00:00",
            "result": {
              "analysis_receipt_sha256": "82aecab32fc6755e7f0ca3ff796a230c56a3865e11672280dcd6b3f8e5bc728c",
              "artifact_manifest_sha256": "f8e7cf9bb0ee97ad2ec7eaa323df025c82ddeb292ab6a021a52987acdb1f785e",
              "contract_sha256": "5b0ea6e97bb3d434ab5a9c25faa6359cd3fdd8c9eb6dff49c76743a58a0a842b",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
              "transaction_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-tx",
              "transfer_bytes": 3247891,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-query-set-attention-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-query-set-attention-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-query-set-attention-r1",
      "round_id": "dsainet-query-set-attention-r1",
      "run": {
        "bundle_id": "2026-12-20_dsainet_query_set_attention_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 29.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-20T07:23:36.338855+00:00",
        "round_id": "dsainet-query-set-attention-r1",
        "run_prefix": "2026-12-20_dsainet_query_set_attention_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-20T07:24:43.081040+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-20T07:24:50.162790+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:24:59.787225+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
                "execution_seconds": 5.414406061172485,
                "queue_seconds": 2.1705546379089355,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7.584960699081421
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:25:31.157125+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
                "execution_seconds": 33.93924593925476,
                "queue_seconds": 5.028814792633057,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 38.96806073188782
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:28:00.041362+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
                "execution_seconds": 182.79254412651062,
                "queue_seconds": 5.028814792633057,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 187.82135891914368
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:43:54.864143+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
                "execution_seconds": 1137.6098465919495,
                "queue_seconds": 5.028814792633057,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1142.6386613845825
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:51:17.761452+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
                "execution_seconds": 1345.046419620514,
                "queue_seconds": 12.77084994316101,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1357.817269563675
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-20T07:53:18.161257+00:00",
            "result": {
              "analysis_receipt_sha256": "5bb2235fcfba5b65449c3607f74b2471e8133f6dd2d85dc94569b60e637ed003",
              "artifact_manifest_sha256": "216ced75cb7accc84f2e103116c0dad325b735d642ec8815c1390f7be5929b2f",
              "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
              "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
              "transfer_bytes": 3246605,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-wave-axis-tokenizer-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-wave-axis-tokenizer-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-wave-axis-tokenizer-r1",
      "round_id": "dsainet-wave-axis-tokenizer-r1",
      "run": {
        "bundle_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 29.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 49,
        "recorded_at": "2026-12-20T09:03:27.305134+00:00",
        "round_id": "dsainet-wave-axis-tokenizer-r1",
        "run_prefix": "2026-12-20_dsainet_wave_axis_tokenizer_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-20T09:05:42.297822+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-20T09:05:49.908994+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T09:06:00.676203+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f5a506e8f669c6a1c5aa6fad8e30f0583c4de14c298cb6a9749f76f78985cb33",
                "execution_seconds": 7.961559772491455,
                "queue_seconds": 0.9957921504974365,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.957351922988892
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T09:22:38.643227+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f5a506e8f669c6a1c5aa6fad8e30f0583c4de14c298cb6a9749f76f78985cb33",
                "execution_seconds": 1004.5837123394012,
                "queue_seconds": 1.942453384399414,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1006.5261657238007
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T09:27:03.207737+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f5a506e8f669c6a1c5aa6fad8e30f0583c4de14c298cb6a9749f76f78985cb33",
                "execution_seconds": 1128.2412691116333,
                "queue_seconds": 4.1227569580078125,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1132.364026069641
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-20T09:28:57.765060+00:00",
            "result": {
              "analysis_receipt_sha256": "cafffc45d42785b5d67b1a5f2773547321f6c774316b4af68ecac039e61083cb",
              "artifact_manifest_sha256": "30ee51fd4f86e327ead277c509dc807c2e7036fb86f9195152d106c67fe5b963",
              "contract_sha256": "f5a506e8f669c6a1c5aa6fad8e30f0583c4de14c298cb6a9749f76f78985cb33",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
              "transaction_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-tx",
              "transfer_bytes": 3247500,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "round_id": "dsainet-spatial-response-split-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-spatial-response-split-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-spatial-response-split-r1",
      "round_id": "dsainet-spatial-response-split-r1",
      "run": {
        "bundle_id": "2026-12-20_dsainet_spatial_response_split_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 72.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 121,
        "recorded_at": "2026-12-20T11:18:05.903017+00:00",
        "round_id": "dsainet-spatial-response-split-r1",
        "run_prefix": "2026-12-20_dsainet_spatial_response_split_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-20T11:19:27.563593+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-20T11:19:33.433495+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T11:19:53.925158+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 4.105730295181274,
                "queue_seconds": 12.73598051071167,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 16.841710805892944
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T11:21:39.764541+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 102.35315799713135,
                "queue_seconds": 20.25312042236328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 122.60627841949463
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T11:44:05.631955+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 1434.1594653129578,
                "queue_seconds": 34.304741859436035,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1468.4642071723938
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T12:45:26.068775+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 5112.078796863556,
                "queue_seconds": 34.304741859436035,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5146.383538722992
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T13:45:22.422748+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 8670.683336734772,
                "queue_seconds": 72.95453381538391,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8743.637870550156
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T14:45:45.832272+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 12255.910782337189,
                "queue_seconds": 111.20654845237732,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12367.117330789566
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T15:45:56.910548+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 15443.626934289932,
                "queue_seconds": 534.6456611156464,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15978.272595405579
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T16:49:17.842338+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 19244.69644355774,
                "queue_seconds": 534.6456611156464,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19779.342104673386
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T17:16:24.602710+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 20840.189425230026,
                "queue_seconds": 565.9629898071289,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21406.152415037155
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T18:16:43.780882+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 23318.25443148613,
                "queue_seconds": 1706.9510343074799,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 25025.20546579361
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T19:16:39.076390+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 24716.452833890915,
                "queue_seconds": 3904.35742020607,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 28620.810254096985
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T20:16:45.736370+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 25816.645236968994,
                "queue_seconds": 6410.621262550354,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 32227.266499519348
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T21:16:32.364144+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 27132.583961725235,
                "queue_seconds": 8681.67917585373,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 35814.263137578964
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T22:16:26.930805+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 28146.329881429672,
                "queue_seconds": 11262.608004808426,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 39408.9378862381
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T23:16:42.643607+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 30654.02098917961,
                "queue_seconds": 12370.614435434341,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 43024.63542461395
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T00:16:42.864707+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 30654.63739657402,
                "queue_seconds": 15970.094908475876,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 46624.732305049896
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T01:16:53.647367+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 32974.168016672134,
                "queue_seconds": 17261.496628284454,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 50235.66464495659
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T02:16:47.584375+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 36551.63001155853,
                "queue_seconds": 17278.31380057335,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 53829.94381213188
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T03:16:52.670268+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 40156.73754930496,
                "queue_seconds": 17278.31380057335,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 57435.05134987831
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T04:36:04.393639+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 43255.12909388542,
                "queue_seconds": 18929.92220711708,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 62185.0513010025
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T05:35:43.849057+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 46553.53139734268,
                "queue_seconds": 19211.041870117188,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 65764.57326745987
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T06:35:34.478934+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 50144.31974983215,
                "queue_seconds": 19211.041870117188,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 69355.36161994934
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T07:34:51.171416+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 53701.06851911545,
                "queue_seconds": 19211.041870117188,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 72912.11038923264
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T08:19:55.623478+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 56365.83544254303,
                "queue_seconds": 19250.786648750305,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 75616.62209129333
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T09:01:33.417304+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 58825.74340748787,
                "queue_seconds": 19288.737333536148,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 78114.48074102402
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T09:36:33.272052+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 60903.423407793045,
                "queue_seconds": 19310.925628900528,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 80214.34903669357
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:08:24.578644+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 62772.99176859856,
                "queue_seconds": 19352.77317595482,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 82125.76494455338
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:22:10.801662+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 63599.23724389076,
                "queue_seconds": 19352.77317595482,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 82952.01041984558
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:31:23.186384+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 63680.78253531456,
                "queue_seconds": 19352.77317595482,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 83033.55571126938
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:36:49.362187+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 63680.78253531456,
                "queue_seconds": 19352.77317595482,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 83033.55571126938
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:37:13.006807+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 64482.3762114048,
                "queue_seconds": 19371.873471021652,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 83854.24968242645
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T10:41:43.814738+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 64736.66552948952,
                "queue_seconds": 19388.407389879227,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 84125.07291936874
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T11:02:22.353814+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 65939.06997513771,
                "queue_seconds": 19424.49750328064,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 85363.56747841835
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T11:27:13.816846+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 67430.58502674103,
                "queue_seconds": 19424.49750328064,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 86855.08253002167
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T11:40:37.001439+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 68143.53429412842,
                "queue_seconds": 19514.740869998932,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 87658.27516412735
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T11:55:54.240767+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 68731.60027313232,
                "queue_seconds": 19843.93002796173,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 88575.53030109406
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T12:21:29.346137+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
                "execution_seconds": 69815.90908646584,
                "queue_seconds": 20248.49651670456,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
                "stopped_gap_charged_seconds": 798.5113205909729,
                "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 90064.4056031704
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-21T12:24:53.762018+00:00",
            "result": {
              "analysis_receipt_sha256": "b38d1c58175cbe46bbb95f714ffa169b5ad3682e7b65ec81f64a482d41fb6dc9",
              "artifact_manifest_sha256": "2f743228e1a6c246cb3ea6fb3873171fb6d06be416564a2ed6b775dec08653a5",
              "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
              "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
              "transfer_bytes": 16708878,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-spatial-diagonal-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-spatial-diagonal-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-spatial-diagonal-r1",
      "round_id": "dsainet-spatial-diagonal-r1",
      "run": {
        "bundle_id": "2026-12-21_dsainet_spatial_diagonal_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 78.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 121,
        "recorded_at": "2026-12-21T13:36:16.976103+00:00",
        "round_id": "dsainet-spatial-diagonal-r1",
        "run_prefix": "2026-12-21_dsainet_spatial_diagonal_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-21T13:37:00.631648+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-21T13:37:06.185545+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T13:37:13.263525+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 3.1485304832458496,
                "queue_seconds": 2.2265684604644775,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5.375098943710327
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T13:37:37.996385+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 27.907806396484375,
                "queue_seconds": 2.2265684604644775,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 30.134374856948853
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T13:38:12.059417+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 59.607874631881714,
                "queue_seconds": 4.54662823677063,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 64.15450286865234
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T14:35:49.475486+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 3517.1135251522064,
                "queue_seconds": 4.54662823677063,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3521.660153388977
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T15:02:07.569741+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 5095.241134881973,
                "queue_seconds": 4.54662823677063,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5099.787763118744
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T15:31:14.072636+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 6780.625351190567,
                "queue_seconds": 4.54662823677063,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6785.171979427338
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T15:34:01.030810+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 6979.077227592468,
                "queue_seconds": 34.19996428489685,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 7013.277191877365
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T05:23:11.856817+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
                "execution_seconds": 10734.12701177597,
                "queue_seconds": 2672.615127801895,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
                "stopped_gap_charged_seconds": 195.65248560905457,
                "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13406.742139577866
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T05:26:54.587689+00:00",
            "result": {
              "analysis_receipt_sha25
```
