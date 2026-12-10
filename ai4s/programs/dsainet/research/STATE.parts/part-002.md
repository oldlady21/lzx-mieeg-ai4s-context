# State 阅读分段 2

完整脱敏文件：`ai4s/programs/dsainet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`3de8e94cd1b485a807d2e3ecb1f81f44687fc1af920b16e60754b5f49b85fd01`。UTF-8 字节范围：[500000, 1000000) / 1332614。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
s": [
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
    }
  ],
  "continuation_history": [
    {
      "bundle_id": "2026-08-31_dsainet_ai4s_early_scale_merge_r2",
      "campaign_id": "dsainet-ai4s-spatial-anchor-v1-2026-08-31",
      "consumed_at": "2026-08-31T13:44:46.713851+00:00",
      "continuation_id": "dsainet:dsainet-ai4s-spatial-anchor-v1-2026-08-31:slot-2",
      "contract": "research/dsainet-r02-early-scale-merge-v0.1.yaml",
      "created_at": "2026-08-31T13:26:11.666415+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-08-31T13:40:25.030452+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/archive/programs/dsainet/research/dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1",
      "parent_round_id": "dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1",
      "parent_verified_intake": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r3-full-w1",
      "program_id": "dsainet",
      "round_id": "dsainet-r02-early-scale-merge-v0.1",
      "round_slot": 2,
      "run_prefix": "2026-08-31_dsainet_ai4s_early_scale_merge_r2",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3",
      "campaign_id": "dsainet-ai4s-spatial-anchor-v1-2026-08-31",
      "consumed_at": "2026-09-01T02:31:40.352686+00:00",
      "continuation_id": "dsainet:dsainet-ai4s-spatial-anchor-v1-2026-08-31:slot-3",
      "contract": "research/dsainet-r03-role-specific-token-pooling-v0.1.yaml",
      "created_at": "2026-08-31T17:12:17.452491+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-08-31T17:39:15.252927+00:00",
      "parent_decision": "PROMISING_INCOMPLETE",
      "parent_decision_record": "ai4s/archive/programs/dsainet/research/dsainet-r02-early-scale-merge-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r02-early-scale-merge-v0.1",
      "parent_round_id": "dsainet-r02-early-scale-merge-v0.1",
      "parent_verified_intake": "2026-08-31_dsainet_ai4s_early_scale_merge_r2-full-w1",
      "program_id": "dsainet",
      "round_id": "dsainet-r03-role-specific-token-pooling-v0.1",
      "round_slot": 3,
      "run_prefix": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-06_dsainet_inter_attention_lesion_r1",
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "consumed_at": "2026-09-06T09:21:16.563981+00:00",
      "continuation_id": "dsainet:dsainet-role-pooling-confirmation-v1-2026-09-06:slot-2",
      "contract": "research/dsainet-r02-inter-attention-lesion-v0.1.yaml",
      "created_at": "2026-09-05T21:25:16.034729+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-09-06T09:20:26.076828+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-confirm-role-pooling-seed23-repair2-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-confirm-role-pooling-seed23-repair2-v0.1",
      "parent_round_id": "dsainet-confirm-role-pooling-seed23-repair2-v0.1",
      "parent_verified_intake": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4-full-w1",
      "program_id": "dsainet",
      "research_gate": {
        "hypothesis_id": "identity-skip-inter-attention-vs-native",
        "module_id": "dsainet-inter-attention-lesion-v0.1",
        "paired_seed_cap": 5,
        "paired_seeds_after_freeze": [
          0,
          1
        ],
        "transition": "SCREEN_NEW"
      },
      "round_id": "dsainet-r02-inter-attention-lesion-v0.1",
      "round_slot": 2,
      "run_prefix": "2026-09-06_dsainet_inter_attention_lesion_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-06_dsainet_ilud_v0_1_r3",
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "consumed_at": "2026-09-06T11:46:40.636271+00:00",
      "continuation_id": "dsainet:dsainet-role-pooling-confirmation-v1-2026-09-06:slot-3",
      "contract": "research/dsainet-r03-ilud-v0.1-r3.yaml",
      "created_at": "2026-09-06T11:26:15.251961+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-09-06T11:46:05.744357+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-r02-inter-attention-lesion-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r02-inter-attention-lesion-v0.1",
      "parent_round_id": "dsainet-r02-inter-attention-lesion-v0.1",
      "parent_verified_intake": "2026-09-06_dsainet_inter_attention_lesion_r1-full-w1",
      "program_id": "dsainet",
      "research_gate": {
        "hypothesis_id": "ilud-source-linear-access-v0.1",
        "module_id": "dsainet-inter-stage-label-utility",
        "paired_seed_cap": 5,
        "paired_seeds_after_freeze": [
          0,
          1
        ],
        "transition": "DIAGNOSE_ONCE"
      },
      "round_id": "dsainet-r03-ilud-v0.1-r3",
      "round_slot": 3,
      "run_prefix": "2026-09-06_dsainet_ilud_v0_1_r3",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-07_dsainet_dnrua_v0_1",
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "consumed_at": "2026-09-06T17:38:02.528360+00:00",
      "continuation_id": "dsainet:dsainet-role-pooling-confirmation-v1-2026-09-06:slot-4",
      "contract": "research/dsainet-r04-dnrua-v0.1.yaml",
      "created_at": "2026-09-06T16:45:39.030296+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-09-06T17:37:31.562176+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-r03-ilud-v0.1-r4_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r03-ilud-v0.1-r4",
      "parent_round_id": "dsainet-r03-ilud-v0.1-r4",
      "parent_verified_intake": "2026-09-06_dsainet_ilud_v0_1_r4-full-w1",
      "program_id": "dsainet",
      "research_gate": {
        "hypothesis_id": "dnrua-native-readout-v0.1",
        "module_id": "dsainet-native-message-direction-audit",
        "paired_seed_cap": 5,
        "paired_seeds_after_freeze": [
          0,
          1
        ],
        "transition": "DIAGNOSE_ONCE"
      },
      "round_id": "dsainet-r04-dnrua-v0.1",
      "round_slot": 4,
      "run_prefix": "2026-09-07_dsainet_dnrua_v0_1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-07_dsainet_mroa_v0_1",
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "consumed_at": "2026-09-06T18:12:48.002027+00:00",
      "continuation_id": "dsainet:dsainet-role-pooling-confirmation-v1-2026-09-06:slot-5",
      "contract": "research/dsainet-r05-mroa-v0.1.yaml",
      "created_at": "2026-09-06T17:47:47.396760+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-09-06T18:12:34.550177+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-r04-dnrua-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r04-dnrua-v0.1",
      "parent_round_id": "dsainet-r04-dnrua-v0.1",
      "parent_verified_intake": "2026-09-07_dsainet_dnrua_v0_1-full-w1",
      "program_id": "dsainet",
      "research_gate": {
        "hypothesis_id": "mroa-label-free-proxy-v0.1",
        "module_id": "dsainet-message-risk-observability",
        "paired_seed_cap": 5,
        "paired_seeds_after_freeze": [
          0,
          1
        ],
        "transition": "DIAGNOSE_ONCE"
      },
      "round_id": "dsainet-r05-mroa-v0.1",
      "round_slot": 5,
      "run_prefix": "2026-09-07_dsainet_mroa_v0_1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-07_dsainet_cgmw_v0_1",
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "consumed_at": "2026-09-06T18:27:57.954111+00:00",
      "continuation_id": "dsainet:dsainet-role-pooling-confirmation-v1-2026-09-06:slot-6",
      "contract": "research/dsainet-r06-cgmw-v0.1.yaml",
      "created_at": "2026-09-06T18:25:08.026414+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-09-06T18:27:57.215904+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-r05-mroa-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r05-mroa-v0.1",
      "parent_round_id": "dsainet-r05-mroa-v0.1",
      "parent_verified_intake": "2026-09-07_dsainet_mroa_v0_1-full-w1",
      "program_id": "dsainet",
      "research_gate": {
        "hypothesis_id": "cgmw-preconf-median-withhold-v0.1",
        "module_id": "dsainet-message-risk-observability",
        "paired_seed_cap": 5,
        "paired_seeds_after_freeze": [
          0,
          1
        ],
        "transition": "DIAGNOSE_ONCE"
      },
      "round_id": "dsainet-r06-cgmw-v0.1",
      "round_slot": 6,
      "run_prefix": "2026-09-07_dsainet_cgmw_v0_1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-07_dsainet_tapl_v0_1",
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "consumed_at": "2026-09-06T18:43:21.916477+00:00",
      "continuation_id": "dsainet:dsainet-role-pooling-confirmation-v1-2026-09-06:slot-7",
      "contract": "research/dsainet-r07-tapl-v0.1.yaml",
      "created_at": "2026-09-06T18:40:21.412751+00:00",
      "executor_id": "ccmu_lab",
      "frozen_at": "2026-09-06T18:43:21.185845+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-r06-cgmw-v0.1_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r06-cgmw-v0.1",
      "parent_round_id": "dsainet-r06-cgmw-v0.1",
      "parent_verified_intake": "2026-09-07_dsainet_cgmw_v0_1-full-w1",
      "program_id": "dsainet",
      "research_gate": {
        "hypothesis_id": "tapl-uniform-mean-vs-native-v0.1",
        "module_id": "dsainet-token-attention-pooling",
        "paired_seed_cap": 5,
        "paired_seeds_after_freeze": [
          0,
          1
        ],
        "transition": "DIAGNOSE_ONCE"
      },
      "round_id": "dsainet-r07-tapl-v0.1",
      "round_slot": 7,
      "run_prefix": "2026-09-07_dsainet_tapl_v0_1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "campaign_id": "dsainet-ttpp-v1-2026-09-07",
      "continuation_id": "dsainet:dsainet-ttpp-v1-2026-09-07:slot-2",
      "created_at": "2026-09-08T05:31:00.828500+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/programs/dsainet/research/dsainet-r01-ttpp-lab10-remaining-v0.2_decision.yaml",
      "parent_evidence_id": "AI4S-DSAINET-dsainet-r01-ttpp-lab10-remaining-v0.2",
      "parent_round_id": "dsainet-r01-ttpp-lab10-remaining-v0.2",
      "parent_verified_intake": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
      "previous_status": "PENDING_CONTRACT",
      "program_id": "dsainet",
      "round_slot": 2,
      "status": "SUPERSEDED_BY_NEW_CAMPAIGN",
      "supersede_reason": "User authorized RORA-v0.1 on Lab10: 36 frozen D/U checkpoints and 72 fixed source-only probes; no backbone training; one diagnostic round only.",
      "superseded_at": "2026-09-08T08:02:48.076204+00:00",
      "superseded_by_campaign_id": "dsainet-rora-v1-2026-09-08"
    },
    {
      "budget_hours": 64,
      "budget_snapshot": {
        "anchor_cache_seconds_each": 22.502154052257538,
        "audit_cache_remaining": [
          "AUDITCACHE_s0_t0",
          "AUDITCACHE_s0_t1",
          "AUDITCACHE_s0_t2",
          "AUDITCACHE_s0_t3",
          "AUDITCACHE_s0_t4",
          "AUDITCACHE_s0_t5",
          "AUDITCACHE_s0_t6",
          "AUDITCACHE_s0_t7",
          "AUDITCACHE_s0_t8",
          "AUDITCACHE_s1_t0",
          "AUDITCACHE_s1_t1",
          "AUDITCACHE_s1_t2",
          "AUDITCACHE_s1_t3",
          "AUDITCACHE_s1_t4",
          "AUDITCACHE_s1_t5",
          "AUDITCACHE_s1_t6",
          "AUDITCACHE_s1_t7",
          "AUDITCACHE_s1_t8",
          "AUDITCACHE_s2_t0",
          "AUDITCACHE_s2_t1",
          "AUDITCACHE_s2_t2",
          "AUDITCACHE_s2_t3",
          "AUDITCACHE_s2_t4",
          "AUDITCACHE_s2_t5",
          "AUDITCACHE_s2_t6",
          "AUDITCACHE_s2_t7",
          "AUDITCACHE_s2_t8"
        ],
        "audit_seconds_each": 14.48308526724577,
        "audits_remaining": [
          "GL_s0_t0",
          "GL_s0_t1",
          "GL_s0_t2",
          "GL_s0_t3",
          "GL_s0_t4",
          "GL_s0_t5",
          "GL_s0_t6",
          "GL_s0_t7",
          "GL_s0_t8",
          "GL_s1_t0",
          "GL_s1_t1",
          "GL_s1_t2",
          "GL_s1_t3",
          "GL_s1_t4",
          "GL_s1_t5",
          "GL_s1_t6",
          "GL_s1_t7",
          "GL_s1_t8",
          "GL_s2_t0",
          "GL_s2_t1",
          "GL_s2_t2",
          "GL_s2_t3",
          "GL_s2_t4",
          "GL_s2_t5",
          "GL_s2_t6",
          "GL_s2_t7",
          "GL_s2_t8",
          "GG_s0_t0",
          "GG_s0_t1",
          "GG_s0_t2",
          "GG_s0_t3",
          "GG_s0_t4",
          "GG_s0_t5",
          "GG_s0_t6",
          "GG_s0_t7",
          "GG_s0_t8",
          "GG_s1_t0",
          "GG_s1_t1",
          "GG_s1_t2",
          "GG_s1_t3",
          "GG_s1_t4",
          "GG_s1_t5",
          "GG_s1_t6",
          "GG_s1_t7",
          "GG_s1_t8",
          "GG_s2_t0",
          "GG_s2_t1",
          "GG_s2_t2",
          "GG_s2_t3",
          "GG_s2_t4",
          "GG_s2_t5",
          "GG_s2_t6",
          "GG_s2_t7",
          "GG_s2_t8",
          "LL_s0_t0",
          "LL_s0_t1",
          "LL_s0_t2",
          "LL_s0_t3",
          "LL_s0_t4",
          "LL_s0_t5",
          "LL_s0_t6",
          "LL_s0_t7",
          "LL_s0_t8",
          "LL_s1_t0",
          "LL_s1_t1",
          "LL_s1_t2",
          "LL_s1_t3",
          "LL_s1_t4",
          "LL_s1_t5",
          "LL_s1_t6",
          "LL_s1_t7",
          "LL_s1_t8",
          "LL_s2_t0",
          "LL_s2_t1",
          "LL_s2_t2",
          "LL_s2_t3",
          "LL_s2_t4",
          "LL_s2_t5",
          "LL_s2_t6",
          "LL_s2_t7",
          "LL_s2_t8",
          "G_s0_t0",
          "G_s0_t1",
          "G_s0_t2",
          "G_s0_t3",
          "G_s0_t4",
          "G_s0_t5",
          "G_s0_t6",
          "G_s0_t7",
          "G_s0_t8",
          "G_s1_t0",
          "G_s1_t1",
          "G_s1_t2",
          "G_s1_t3",
          "G_s1_t4",
          "G_s1_t5",
          "G_s1_t6",
          "G_s1_t7",
          "G_s1_t8",
          "G_s2_t0",
          "G_s2_t1",
          "G_s2_t2",
          "G_s2_t3",
          "G_s2_t4",
          "G_s2_t5",
          "G_s2_t6",
          "G_s2_t7",
          "G_s2_t8",
          "L_s0_t0",
          "L_s0_t1",
          "L_s0_t2",
          "L_s0_t3",
          "L_s0_t4",
          "L_s0_t5",
          "L_s0_t6",
          "L_s0_t7",
          "L_s0_t8",
          "L_s1_t0",
          "L_s1_t1",
          "L_s1_t2",
          "L_s1_t3",
          "L_s1_t4",
          "L_s1_t5",
          "L_s1_t6",
          "L_s1_t7",
          "L_s1_t8",
          "L_s2_t0",
          "L_s2_t1",
          "L_s2_t2",
          "L_s2_t3",
          "L_s2_t4",
          "L_s2_t5",
          "L_s2_t6",
          "L_s2_t7",
          "L_s2_t8",
          "GW_s0_t0",
          "GW_s0_t1",
          "GW_s0_t2",
          "GW_s0_t3",
          "GW_s0_t4",
          "GW_s0_t5",
          "GW_s0_t6",
          "GW_s0_t7",
          "GW_s0_t8",
          "GW_s1_t0",
          "GW_s1_t1",
          "GW_s1_t2",
          "GW_s1_t3",
          "GW_s1_t4",
          "GW_s1_t5",
          "GW_s1_t6",
          "GW_s1_t7",
          "GW_s1_t8",
          "GW_s2_t0",
          "GW_s2_t1",
          "GW_s2_t2",
          "GW_s2_t3",
          "GW_s2_t4",
          "GW_s2_t5",
          "GW_s2_t6",
          "GW_s2_t7",
          "GW_s2_t8",
          "LW_s0_t0",
          "LW_s0_t1",
          "LW_s0_t2",
          "LW_s0_t3",
          "LW_s0_t4",
          "LW_s0_t5",
          "LW_s0_t6",
          "LW_s0_t7",
          "LW_s0_t8",
          "LW_s1_t0",
          "LW_s1_t1",
          "LW_s1_t2",
          "LW_s1_t3",
          "LW_s1_t4",
          "LW_s1_t5",
          "LW_s1_t6",
          "LW_s1_t7",
          "LW_s1_t8",
          "LW_s2_t0",
          "LW_s2_t1",
          "LW_s2_t2",
          "LW_s2_t3",
          "LW_s2_t4",
          "LW_s2_t5",
          "LW_s2_t6",
          "LW_s2_t7",
          "LW_s2_t8"
        ],
        "budget_hours": 64,
        "budget_seconds": 230400.0,
        "budget_supplement_sha256": "bf13e0aaba73b91129d3db44058cd0f9daec7ac2dd40e0dde6a008cc0457e7da",
        "cache_remaining": [],
        "closeout_seconds": 3600,
        "conservative_capacity_slots": 1,
        "contract_sha256": "3666bec81ef4aab5bc6a437fb0fde27f9684f0c64f365b04be42ab29d40542ef",
        "current_node_remaining_seconds": 89026.73486685753,
        "current_resource_queue_seconds": 660.7560687065125,
        "family_profile_commitment_mib": 1235,
        "fit_seconds_each": 457.0878318399191,
        "fits_remaining": [
          "GL_s0_t1",
          "GL_s0_t5",
          "GL_s0_t6",
          "GL_s0_t7",
          "GL_s0_t8",
          "GL_s1_t0",
          "GL_s1_t1",
          "GL_s1_t2",
          "GL_s1_t3",
          "GL_s1_t4",
          "GL_s1_t5",
          "GL_s1_t6",
          "GL_s1_t7",
          "GL_s1_t8",
          "GL_s2_t0",
          "GL_s2_t1",
          "GL_s2_t2",
          "GL_s2_t3",
          "GL_s2_t4",
          "GL_s2_t5",
          "GL_s2_t6",
          "GL_s2_t7",
          "GL_s2_t8",
          "GG_s0_t1",
          "GG_s0_t5",
          "GG_s0_t6",
          "GG_s0_t7",
          "GG_s0_t8",
          "GG_s1_t0",
          "GG_s1_t1",
          "GG_s1_t2",
          "GG_s1_t3",
          "GG_s1_t4",
          "GG_s1_t5",
          "GG_s1_t6",
          "GG_s1_t7",
          "GG_s1_t8",
          "GG_s2_t0",
          "GG_s2_t1",
          "GG_s2_t2",
          "GG_s2_t3",
          "GG_s2_t4",
          "GG_s2_t5",
          "GG_s2_t6",
          "GG_s2_t7",
          "GG_s2_t8",
          "LL_s0_t1",
          "LL_s0_t4",
          "LL_s0_t5",
          "LL_s0_t6",
          "LL_s0_t7",
          "LL_s0_t8",
          "LL_s1_t0",
          "LL_s1_t1",
          "LL_s1_t2",
          "LL_s1_t3",
          "LL_s1_t4",
          "LL_s1_t5",
          "LL_s1_t6",
          "LL_s1_t7",
          "LL_s1_t8",
          "LL_s2_t0",
          "LL_s2_t1",
          "LL_s2_t2",
          "LL_s2_t3",
          "LL_s2_t4",
          "LL_s2_t5",
          "LL_s2_t6",
          "LL_s2_t7",
          "LL_s2_t8",
          "G_s0_t1",
          "G_s0_t4",
          "G_s0_t5",
          "G_s0_t6",
          "G_s0_t7",
          "G_s0_t8",
          "G_s1_t0",
          "G_s1_t1",
          "G_s1_t2",
          "G_s1_t3",
          "G_s1_t4",
          "G_s1_t6",
          "G_s1_t7",
          "G_s1_t8",
          "G_s2_t0",
          "G_s2_t1",
          "G_s2_t2",
          "G_s2_t3",
          "G_s2_t4",
          "G_s2_t5",
          "G_s2_t6",
          "G_s2_t7",
          "G_s2_t8",
          "L_s0_t1",
          "L_s0_t3",
          "L_s0_t4",
          "L_s0_t5",
          "L_s0_t6",
          "L_s0_t7",
          "L_s0_t8",
          "L_s1_t0",
          "L_s1_t1",
          "L_s1_t2",
          "L_s1_t3",
          "L_s1_t4",
          "L_s1_t5",
          "L_s1_t6",
          "L_s1_t7",
          "L_s1_t8",
          "L_s2_t0",
          "L_s2_t1",
          "L_s2_t2",
          "L_s2_t3",
          "L_s2_t4",
          "L_s2_t5",
          "L_s2_t6",
          "L_s2_t7",
          "L_s2_t8",
          "GW_s0_t1",
          "GW_s0_t3",
          "GW_s0_t4",
          "GW_s0_t5",
          "GW_s0_t6",
          "GW_s0_t7",
          "GW_s0_t8",
          "GW_s1_t0",
          "GW_s1_t1",
          "GW_s1_t2",
          "GW_s1_t3",
          "GW_s1_t4",
          "GW_s1_t5",
          "GW_s1_t6",
          "GW_s1_t7",
          "GW_s1_t8",
          "GW_s2_t0",
          "GW_s2_t1",
          "GW_s2_t2",
          "GW_s2_t3",
          "GW_s2_t4",
          "GW_s2_t5",
          "GW_s2_t6",
          "GW_s2_t7",
          "GW_s2_t8",
          "LW_s0_t1",
          "LW_s0_t4",
          "LW_s0_t5",
          "LW_s0_t6",
          "LW_s0_t7",
          "LW_s0_t8",
          "LW_s1_t0",
          "LW_s1_t1",
          "LW_s1_t2",
          "LW_s1_t3",
          "LW_s1_t4",
          "LW_s1_t5",
          "LW_s1_t6",
          "LW_s1_t7",
          "LW_s1_t8",
          "LW_s2_t0",
          "LW_s2_t1",
          "LW_s2_t2",
          "LW_s2_t3",
          "LW_s2_t4",
          "LW_s2_t5",
          "LW_s2_t6",
          "LW_s2_t7",
          "LW_s2_t8"
        ],
        "measured_profile_sha256": "0ea3578d2d1989052c2947c3bf184222ecca0df0cab59f5d9cf7adef2f4217cd",
        "node_remaining_seconds": {
          "screen": 89026.73486685753,
          "tech": null
        },
        "old_budget_transferred": false,
        "original_budget_hours": 48,
        "phase_wall_seconds": {
          "anchor_cache": 0.0,
          "audit": 2737.3031155094504,
          "audit_cache": 607.5581594109535,
          "closeout": 3600.0,
          "fit": 76333.66791726649,
          "temperature": 94.6578426361084
        },
        "previous_supplement_hours": 8,
        "previous_supplement_sha256": "f3f525bd825093d5190af1355aa3a879c3366cc0ad05563f751e4d53092435b0",
        "previous_total_budget_hours": 56,
        "queue_seconds_verified": 660.7560687065125,
        "reads_scientific_effects": false,
        "remaining_anchor_cache_count": 0,
        "remaining_audit_cache_count": 27,
        "remaining_audit_count": 189,
        "remaining_fit_count": 167,
        "remaining_seconds": 108325.57206082344,
        "remaining_temperature_fit_count": 216,
        "required_seconds": 83373.187034823,
        "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
        "spent_execution_and_preparation_seconds": 122735.18400788307,
        "status": "PASS",
        "temperature_seconds_each": 0.4382307529449463,
        "transaction_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-tx",
        "transaction_remaining_seconds": 88819.10651254654,
        "transaction_spent_seconds": 83980.89348745346,
        "verified_resource_wait_seconds": 660.7560687065125
      },
      "cache_completed": 27,
      "checked_at": "2026-10-20T15:24:35.898857+00:00",
      "formal_audit_authorized": 189,
      "formal_audit_completed": 0,
      "formal_fit_completed": 22,
      "formal_fit_remaining": 167,
      "missing_success_telemetry": [
        "GG_s0_t2",
        "GG_s0_t3",
        "GL_s0_t4",
        "GW_s0_t2",
        "G_s0_t2",
        "G_s0_t3",
        "LL_s0_t2",
        "LL_s0_t3",
        "LW_s0_t2",
        "L_s0_t2"
      ],
      "normalization_cache_checks": "27/27 PASS; corrupt controls 27/27 rejected",
      "other_stages_authorized": false,
      "recovery_id": "2026-10-20_NRC1repair3_standardizer_r1",
      "report": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/repair_standardizer/REPORT.md",
      "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
      "scientific_claim": false,
      "source_file_count": 831,
      "source_hash_errors": [],
      "status": "BLOCKED_INCOMPLETE_PRESERVED_TELEMETRY",
      "technical_audit_completed": 8,
      "technical_fit_completed": 8,
      "worker_dispatched": false,
      "worker_import": "PASS; not end-to-end GPU qualification"
    },
    {
      "audits_required": 189,
      "cumulative_budget_hours": 64,
      "dispatch_state": "WAITING_GPU_CAPACITY",
      "fits_not_retrained": 12,
      "gpus_observed": 10,
      "independent_replays_authorized": 10,
      "latest_monitor": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_telemetry/STATUS_20261021_1515.md",
      "local_tests_passed": 19,
      "original_fit_artifacts_preserved": 22,
      "original_start_and_costs_preserved": true,
      "other_stages_authorized": false,
      "pid": "[REDACTED_MACHINE]",
      "qualification": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_telemetry/REAL_QUALIFICATION_FINAL64.json",
      "real_entry_checks_passed": 5,
      "recorded_at": "2026-10-20T16:21:31.739981+00:00",
      "recovery_id": "2026-10-20_NRC1repair3_telemetry_r1",
      "remaining_fits_after_replays": 167,
      "replay_completed": 0,
      "replay_pending": 10,
      "replay_running": 0,
      "report": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_telemetry/REPORT.md",
      "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
      "scientific_effects_read": false,
      "screen_timeout_hours": 64,
      "source_files_hash_verified": 831,
      "status": "FAILED",
      "supplement_sha256": "879c1a59daa5ff50853c1b6fa4b870dda4069a741bd755c7c127ec68375016cd",
      "transaction_timeout_hours": 64
    },
    {
      "additional_hours": 24,
      "audits_required": 189,
      "authorized_replays": 10,
      "checked_at": "2026-10-21T11:16:29.803656+00:00",
      "cumulative_budget_hours": 88,
      "original_campaign_start": 1792387110,
      "original_completed_fits": 22,
      "other_stages_authorized": false,
      "phases": {
        "fits_remaining167": {
          "attempts": [],
          "completed": null,
          "failed": null,
          "families": null,
          "journals": 0,
          "pending": null,
          "resource_admission": null,
          "running": null,
          "running_tasks": null,
          "total": null,
          "updated_at": null,
          "verified_journal_results": []
        },
        "fits_replay10": {
          "attempts": [
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 3,
              "task_id": "GG_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 3,
              "task_id": "GW_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 0,
              "task_id": "GL_s0_t4"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 3,
              "task_id": "LL_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 0,
              "task_id": "G_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 0,
              "task_id": "L_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 3,
              "task_id": "LW_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 3,
              "task_id": "G_s0_t3"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 0,
              "task_id": "GG_s0_t3"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 3,
              "task_id": "LL_s0_t3"
            }
          ],
          "completed": 10,
          "failed": 0,
          "families": {
            "dsa-nrc-v0.1-NRC1:fit:a0c95f6604d28c48:99e31cab575ba5db:f3c06e0663085629": {
              "calibration_source": "unknown_family_serial_start",
              "commitment": 3072,
              "expand_after_measurement": true,
              "failed": false,
              "limit": 189,
              "max_family_jobs": 189,
              "peak": 907
            }
          },
          "journals": 10,
          "pending": 0,
          "resource_admission": {},
          "running": 0,
          "running_tasks": {},
          "total": 10,
          "updated_at": "2026-10-21T07:57:50.912895+00:00",
          "verified_journal_results": [
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 3,
              "task_id": "GG_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 0,
              "task_id": "L_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 3,
              "task_id": "LL_s0_t3"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 3,
              "task_id": "GW_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 0,
              "task_id": "GG_s0_t3"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 0,
              "task_id": "G_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 0,
              "task_id": "GL_s0_t4"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 3,
              "task_id": "G_s0_t3"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 907,
              "physical_gpu": 3,
              "task_id": "LL_s0_t2"
            },
            {
              "exit_code": 0,
              "full_process_memory": true,
              "peak_memory_mib": 895,
              "physical_gpu": 3,
              "task_id": "LW_s0_t2"
            }
          ]
        }
      },
      "pid": "[REDACTED_MACHINE]",
      "preserved_full_telemetry_fits": 12,
      "preserved_original_files": 886,
      "qualification": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_scope88/QUALIFICATION_FINAL.json",
      "recovery_id": "2026-10-21_NRC1repair3_scope88_r1",
      "remaining_other_fits": 167,
      "report": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_scope88/REPAIR_NOTES.md",
      "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
      "scientific_effects_read": false,
      "snapshot": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_scope88/STATUS.json",
      "status": "FAILED",
      "supplement_sha256": "4a7d7655706ffc01019e941a9fcab5f19b44a71621040d6986900bdadfb135d6"
    },
    {
      "additional_hours": 0,
      "audits_required": 189,
      "checked_at": "2026-10-21T11:46:16.383126+00:00",
      "cumulative_budget_hours": 88,
      "dispatch_observation": "WAITING_RESOURCE_ADMISSION_NO_WORKER_YET",
      "dynamic_expansion_configured": true,
      "dynamic_expansion_observed": false,
      "original_campaign_start": 1792387110,
      "original_completed_fits": 22,
      "other_stages_authorized": false,
      "phases": {
        "audit": {
          "completed": null,
          "failed": null,
          "families": null,
          "journals": 0,
          "pending": null,
          "resource_admission": null,
          "running": null,
          "running_tasks": null,
          "total": null,
          "updated_at": null,
          "verified_results": []
        },
        "fits_remaining167": {
          "completed": null,
          "failed": null,
          "families": null,
          "journals": 0,
          "pending": null,
          "resource_admission": null,
          "running": null,
          "running_tasks": null,
          "total": null,
          "updated_at": null,
          "verified_results": []
        }
      },
      "pid": "[REDACTED_MACHINE]",
      "preservation_errors": [],
      "preserved_full_telemetry_fits": 12,
      "preserved_original_files": 1021,
      "promoted_replays": 10,
      "qualification": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_intake88/QUALIFICATION_FINAL.json",
      "recovery_id": "2026-10-21_NRC1repair3_intake88_r1",
      "remaining_fits_authorized": 167,
      "remaining_seconds": 122556.2725687027,
      "replay_dispatch_count": 0,
      "report": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_intake88/REPAIR_NOTES.md",
      "resource_admission_check": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_intake88/RESOURCE_ADMISSION_CHECK.json",
      "reused_successful_replays": 10,
      "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
      "scientific_effects_read": false,
      "snapshot": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_intake88/STATUS.json",
      "status": "RUNNING",
      "supplement_sha256": "f9fe47411a0186d751a29f6739d529f048b16b259158a0415d0749c8630edddb"
    },
    {
      "additional_hours": 0,
      "audits_required": 189,
      "checked_at": "2026-10-21T16:01:20.847881+00:00",
      "cumulative_budget_hours": 88,
      "dispatch_observation": "WAITING_RESOURCE_ADMISSION_NO_WORKER_YET",
      "dynamic_expansion_configured": true,
      "dynamic_expansion_observed": false,
      "historical_wait_deduction_authorized": false,
      "old_scheduler_stop_receipt": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_resource88/STOP_RECEIPT.json",
      "original_campaign_start": 1792387110,
      "original_completed_fits": 22,
      "other_stages_authorized": false,
      "phases": {
        "audit": {
          "completed": null,
          "failed": null,
          "families": null,
          "journals": 0,
          "pending": null,
          "resource_admission": null,
          "running": null,
          "running_tasks": null,
          "total": null,
          "updated_at": null,
          "verified_results": []
        },
        "fits_remaining167": {
          "completed": 0,
          "failed": 0,
          "families": {
            "dsa-nrc-v0.1-NRC1:fit:a0c95f6604d28c48:99e31cab575ba5db:f3c06e0663085629": {
              "calibration_source": "unknown_family_serial_start",
              "commitment": 3072,
              "expand_after_measurement": true,
              "failed": false,
              "limit": 1,
              "max_family_jobs": 189,
              "peak": 0
            }
          },
          "journals": 0,
          "pending": 167,
          "resource_admission": {
            "0": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 166,
              "observed_utilization_pct": 89,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2906,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "1": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 5,
              "observed_free_mib": 289,
              "observed_utilization_pct": 98,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2783,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "2": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 172,
              "observed_utilization_pct": 94,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2900,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "3": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 32,
              "observed_utilization_pct": 89,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -3040,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "4": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 5,
              "observed_free_mib": 289,
              "observed_utilization_pct": 99,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2783,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "5": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 170,
              "observed_utilization_pct": 91,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2902,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "6": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 164,
              "observed_utilization_pct": 93,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2908,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "7": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 164,
              "observed_utilization_pct": 67,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2908,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "8": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 4,
              "observed_free_mib": 168,
              "observed_utilization_pct": 91,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2904,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            },
            "9": {
              "eligibility": "insufficient_reserved_memory",
              "existing_compute_processes": 5,
              "observed_free_mib": 293,
              "observed_utilization_pct": 99,
              "pool_capacity_available": false,
              "post_launch_headroom_mib": -2779,
              "reserve_mib": 0,
              "task_id": "GL_s0_t1"
            }
          },
          "running": 0,
          "running_tasks": {},
          "total": 167,
          "updated_at": "2026-10-21T16:01:16.739897+00:00",
          "verified_results": []
        }
      },
      "pid": "[REDACTED_MACHINE]",
      "preservation_errors": [],
      "preserved_full_telemetry_fits": 12,
      "preserved_original_files": 1155,
      "promoted_replays": 10,
      "qualification": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_resource88/QUALIFICATION_FINAL.json",
      "recovery_id": "2026-10-21_NRC1repair3_resource88_r1",
      "remaining_fits_authorized": 167,
      "remaining_seconds": 111200.98102760315,
      "replay_dispatch_count": 0,
      "report": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_resource88/REPAIR_NOTES.md",
      "resource_admission_check": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_resource88/CLOCK_SCAN_CHECK.json",
      "reused_successful_replays": 10,
      "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
      "scientific_effects_read": false,
      "snapshot": "ai4s/programs/dsainet/research/dsa-nrc-v0.1/execution/recovery_resource88/STATUS.json",
      "status": "RUNNING",
      "supplement_sha256": "d0994874ea99b7e3453dd48ea240b0593122b9585f06386c3f0c6c1a51320e2f"
    }
  ],
  "continuation_preparation": {
    "automatic_continuation_authorized": true,
    "expected_reused_formal_fits": 1087,
    "helper_alive": true,
    "helper_pid": 2241926,
    "record": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-resume11/WITHDRAWAL_RECEIPT.json",
    "remaining_execution_hours": 21.13990393982993,
    "remaining_formal_fits": 3,
    "retained_epochs": [
      93,
      96
    ],
    "round_id": "dsa-pfc-xds-v0.1-physionet-resume11",
    "status": "REMOTE_RUNNING"
  },
  "controlled_withdrawal": {
    "added_budget_seconds": 0,
    "automatic_training_retries": 0,
    "gpu_ids": [
      0,
      1,
      3,
      4,
      5,
      6,
      7,
      8,
      9
    ],
    "helper_pid": 2241926,
    "helper_script_sha256": "bddf42a54ad15a27d1bd3a3bfa7068fbb08d4f13f629b089290e1eb059581620",
    "retained_initialized_tasks": [
      "physionet_B0_s2_t59",
      "physionet_B0_s4_t59"
    ],
    "retained_tasks_first_real_step_pass": true,
    "scientific_intake": false,
    "status": "REQUEUE_RUNNING",
    "successful_fit_count": 1085,
    "training_configuration_changed": false,
    "updated_at": "2026-10-07T15:49:36.583151+00:00",
    "withdrawn": [
      {
        "actual_cuda_mib": 0,
        "capacity": {
          "assessment": {
            "eligibility": "eligible",
            "existing_compute_processes": 3,
            "post_launch_headroom_mib": 2123,
            "reserve_mib": 0
          },
          "callback_completed_under_lock": false,
          "checks": 873,
          "commitment_mib": 2048,
          "contract_commitment_mib": 2048,
          "free_mib": 4171,
          "gpu": 3,
          "gpu_uuid": "GPU-b97c52a6-7497-cd20-3475-d9a15ec08f84",
          "new_reservation_created": false,
          "own_mib": 0,
          "peer_pending_mib": 5390,
          "required_mib": 7438,
          "reserve_once_mib": 0,
          "status": "WAITING_CAPACITY_BEFORE_FIT",
          "wait_seconds": 4047.2349444292486
        },
        "files": [
          "pre_cuda_capacity.json"
        ],
        "pid": "[REDACTED_MACHINE]",
        "pid_starttimes": {
          "2018308": 2577289616
        },
        "task_id": "physionet_B0_s1_t92",
        "zero_training_steps_proven": true
      },
      {
        "actual_cuda_mib": 0,
        "capacity": {
          "assessment": {
            "eligibility": "eligible",
            "existing_compute_processes": 3,
            "post_launch_headroom_mib": 2123,
            "reserve_mib": 0
          },
          "callback_completed_under_lock": false,
          "checks": 873,
          "commitment_mib": 2048,
          "contract_commitment_mib": 2048,
          "free_mib": 4171,
          "gpu": 3,
          "gpu_uuid": "GPU-b97c52a6-7497-cd20-3475-d9a15ec08f84",
          "new_reservation_created": false,
          "own_mib": 0,
          "peer_pending_mib": 5390,
          "required_mib": 7438,
          "reserve_once_mib": 0,
          "status": "WAITING_CAPACITY_BEFORE_FIT",
          "wait_seconds": 4048.801216699183
        },
        "files": [
          "pre_cuda_capacity.json"
        ],
        "pid": "[REDACTED_MACHINE]",
        "pid_starttimes": {
          "2018328": 2577289659
        },
        "task_id": "physionet_B0_s4_t101",
        "zero_training_steps_proven": true
      },
      {
        "actual_cuda_mib": 0,
        "capacity": {
          "assessment": {
            "eligibility": "eligible",
            "existing_compute_processes": 3,
            "post_launch_headroom_mib": 2123,
            "reserve_mib": 0
          },
          "callback_completed_under_lock": false,
          "checks": 873,
          "commitment_mib": 2048,
          "contract_commitment_mib": 2048,
          "free_mib": 4171,
          "gpu": 3,
          "gpu_uuid": "GPU-b97c52a6-7497-cd20-3475-d9a15ec08f84",
          "new_reservation_created": false,
          "own_mib": 0,
          "peer_pending_mib": 5390,
          "required_mib": 7438,
          "reserve_once_mib": 0,
          "status": "WAITING_CAPACITY_BEFORE_FIT",
          "wait_seconds": 4044.8290573097765
        },
        "files": [
          "pre_cuda_capacity.json"
        ],
        "pid": "[REDACTED_MACHINE]",
        "pid_starttimes": {
          "2018344": 2577289701
        },
        "task_id": "physionet_B0_s3_t102",
        "zero_training_steps_proven": true
      }
    ]
  },
  "current_research_preparation": {
    "budget_authorization_ref": "ai4s/programs/dsainet/research/p0-ord-ec-r1/preparation/BUDGET_AUTHORIZATION_163.json",
    "continuation_status_ref": "programs\\dsainet\\research\\p0-ord-ec-r1\\CONTINUATION_STATUS.json",
    "execution_authorization_ref": "programs\\dsainet\\research\\p0-ord-ec-r1\\science_bundle\\EXECUTION_AUTHORIZATION.json",
    "external_review": "PASS_LIMITED_DATA_ROLE_AND_SEAL_SCOPE",
    "necessary_reachability_pass": true,
    "new_science_authorized": true,
    "parent_qualification": 36,
    "prediction_qualification": 108,
    "record": "ai4s/programs/dsainet/research/p0-ord-ec-r1/PREPARATION_REPORT.md",
    "research_id": "p0-ord-ec-r1",
    "scientific_fits": 0,
    "ssh_host": "[REDACTED_MACHINE]",
    "status": "COMPLETE_VERIFIED_NO_SIGNAL",
    "technical_fits": 6,
    "upload_performed": true
  },
  "dataset_recovery_runs": {
    "004": {
      "active_run": {
        "bundle_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 53.401,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 92,
        "recorded_at": "2026-09-29T11:52:52.302678+00:00",
        "round_id": "dsa-pfc-xds-v0.1-repair4-004",
        "run_prefix": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-29T11:53:17.289895+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-29T11:54:10.792201+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T11:54:29.764645+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
                "execution_seconds": 8.670788764953613,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.670788764953613
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T11:59:07.915109+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
                "execution_seconds": 286.8270494937897,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 286.8270494937897
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T11:59:59.895810+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
                "execution_seconds": 338.80351996421814,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 338.80351996421814
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T12:00:52.393675+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
                "execution_seconds": 391.31048250198364,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 391.31048250198364
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T12:01:43.317791+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
                "execution_seconds": 431.8802402019501,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 431.8802402019501
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-29T12:02:33.984315+00:00",
            "result": {
              "artifact_manifest_sha256": "980380a769bee64ba871c5e42c4311c3356676c35e68e5a2c1389d395f4e5a7a",
              "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
              "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
              "verified": true
            }
          }
        ]
      },
      "analysis": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair4/RESULT_ANALYSIS_004.md",
      "analysis_pending": false,
      "claim_release": false,
      "does_not_control_physionet_recipe": true,
      "evidence_id": "AI4S-DSAINET-dsa-pfc-xds-v0.1-repair4-004",
      "intake": {
        "artifact_manifest_sha256": "980380a769bee64ba871c5e42c4311c3356676c35e68e5a2c1389d395f4e5a7a",
        "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
        "intake_path": "results/logs/remote/2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
        "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
        "verified": true,
        "verified_at": null
      }
    }
  },
  "dataset_separation_authorization": {
    "authorization_ref": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair4/AUTHORIZATION.md",
    "budget_extended": false,
    "registered_at": "2026-09-29T12:02:54.050134+00:00",
    "scopes": [
      "004",
      "physionet"
    ],
    "whole_claim_requires_both": true
  },
  "devicefix1_recovery": {
    "budget_authority_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/devicefix1/BUDGET_AUTHORITY.json",
    "budget_authority_sha256": "0d5cd9313870c766edfc238d571b1147ff8cebe6d830ff677104a0c31a1cf7f5",
    "campaign_id": "dsainet-ds07-r1",
    "failure_proof_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/devicefix1/FAILURE_PROOF.json",
    "failure_proof_sha256": "3b73f29709b6e739e0306dd39a3ab2a93eae20f2a60f5228e747e0572fd7af2f",
    "local_replay_receipt_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/devicefix1/LOCAL_REPLAY_RECEIPT.json",
    "local_replay_receipt_sha256": "5d3399bea2811185d5071a37f1ffba4c49a188c8b4aab1fa88df34b137420a7c",
    "previous_total_hours": 296,
    "recovered_at": "2026-11-04T06:25:28.927092+00:00",
    "replacement_round_id": "ds07-r1-science1-devicefix1",
    "reuse_contract_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/summaryfix1/REUSE_CONTRACT.json",
    "reuse_contract_sha256": "80030c85e3f00bbdb57d50c7076cbcc65d70a4e93ca74bd45efaccf4733dba77",
    "science_ceiling_hours": 41,
    "source_run_id": "2026-11-03_dsainet_ds07_r1_science1-summaryfix1-full-w1",
    "status": "READY_NOT_REGISTERED",
    "technical_ceiling_hours": 2,
    "total_hours": 312,
    "transaction_ceiling_hours": 47
  },
  "direction_control": {
    "attention_scale": {
      "date": "2026-09-17",
      "record": "ai4s/programs/dsainet/research/ATTENTION_SCALE_PAUSE_20260917.md",
      "scope": "new research, diagnostics and submissions in attention-scale; resume only on explicit user request",
      "status": "PAUSED_BY_USER"
    },
    "mechanism_research": {
      "authority": "User: 停止机制挖掘，回到原样冻结P0，开始性能确认，进行下一轮扩大研究",
      "date": "2026-09-28",
      "scope": "No further A/E complementarity, Coarse-E specificity, attention-scale or gain-attribution mechanism studies; retain historical evidence.",
      "status": "STOPPED_BY_USER"
    },
    "next_direction": {
      "active_run": null,
      "closure_record": "ai4s/programs/dsainet/research/P0_CANDIDATE_RETENTION_20261010.md",
      "entry": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1/RESEARCH_PLAN.md",
      "execution_authorized": false,
      "inherits_previous_campaign_budget": false,
      "name": "DSA-PFC-XDS-v0.1",
      "proposed_hours": 72,
      "scientific_result": true,
      "selected_scope": "unchanged P0/native B0, five seeds, all9 BNCI004 and all109 PhysioNet subject LOSO",
      "status": "CLOSED_BY_USER",
      "user_selected_scientific_scope": true
    },
    "p0_candidate_disposition": {
      "authority": "User explicitly retains P0 as historical performance candidate, structural experience and candidate innovation while closing its unchanged broad cross-dataset stable superiority claim.",
      "candidate_id": "DSA-AEL-P0-FROZEN-20260927",
      "candidate_innovation_verified": false,
      "claim_disposition": "CLOSE_UNCHANGED_P0_BROAD_CROSS_DATASET_STABLE_SUPERIORITY",
      "claim_ledger_reviews_unchanged": true,
      "date": "2026-10-10",
      "design_disposition": "Retain unchanged P0 implementation, all artifacts, dataset-specific historical evidence, candidate innovation and structural design lessons.",
      "direction_id": "P0-RETAIN-INNOVATION-CANDIDATE-CLOSE-BROAD-CLAIM-20261010",
      "formal_claim_release": false,
      "historical_verdicts_unchanged": true,
      "new_execution_authorized": false,
      "next_contrast": null,
      "next_design": null,
      "record": "ai4s/programs/dsainet/research/P0_CANDIDATE_RETENTION_20261010.md",
      "role": "user_direction_control_not_external_claim_judgement",
      "source_evidence_ids": [
        "AI4S-DSAINET-dsa-pfc-xds-v0.1-repair4-004",
        "AI4S-DSAINET-dsa-pfc-xds-v0.1-physionet-target-resume16",
        "LOCAL-DSAINET-PFC-ZHOU-20261010"
      ]
    },
    "post_checkpoint_gain_attribution": {
      "branches": [
        "PCR",
        "FRA",
        "SPAR",
        "DSA-OT"
      ],
      "date": "2026-09-21",
      "record": "ai4s/programs/dsainet/research/ATTRIBUTION_BRANCH_CLOSURE_20260921.md",
      "scope": "no new fits, diagnostic expansions or rescue; retain historical conclusions and evidence",
      "status": "STOPPED_BY_USER"
    }
  },
  "direction_control_history": [
    {
      "field": "next_direction",
      "prior": {
        "active_run": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
        "entry": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1/RESEARCH_PLAN.md",
        "execution_authorized": true,
        "inherits_previous_campaign_budget": false,
        "name": "DSA-PFC-XDS-v0.1",
        "proposed_hours": 72,
        "scientific_result": false,
        "selected_scope": "unchanged P0/native B0, five seeds, all9 BNCI004 and all109 PhysioNet subject LOSO",
        "status": "RUNNING",
        "user_selected_scientific_scope": true
      },
      "reason": "Reconcile stale historical RUNNING pointer after completed campaign and current user closure",
      "record": "ai4s/programs/dsainet/research/P0_CANDIDATE_RETENTION_20261010.md"
    },
    {
      "field": "next_research_preparation",
      "prior": {
        "authorization_ref": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-resume1/AUTHORIZATION.md",
        "budget_extended": false,
        "new_formal_fits": 1052,
        "note": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-resume1/RESUME_NOTE.md",
        "p0_preserved": true,
        "recorded_at": "2026-09-30T05:53:38.338268+00:00",
        "research_id": "dsa-pfc-xds-v0.1",
        "reused_formal_fits": 38,
        "round_id": "dsa-pfc-xds-v0.1-physionet-resume1",
        "run_id": "2026-09-30_dsainet_pfc_xds_v0_1_physionet_resume1-full-w1",
        "scientific_result": false,
        "scope_id": "physionet-all-subjects-five-seed-loso",
        "seeds": [
          0,
          1,
          2,
          3,
          4
        ],
        "status": "RUNNING_PHYSIONET_FROZEN_CONFIRMATION",
        "subject_count": 109
      },
      "reason": "Preserve historical preparation pointer while registering the user-requested next RCD design; no historical result or execution state changed",
      "record": "ai4s/programs/dsainet/research/dsa-rcd-v0.1/DESIGN_TRANSITION.json"
    }
  ],
  "engineering_operation_history": [
    {
      "authorization_ref": "ai4s/programs/dsainet/research/ds07-r1/preparation/AUTHORIZATION.json",
      "authorized_tasks": [
        "N",
        "C",
        "S",
        "R"
      ],
      "completed_technical_arms": [],
      "contract": "ai4s/programs/dsainet/research/ds07-r1/preparation/engineering_contract.json",
      "contract_sha256": "076e3b6b8bb44455fbf4d910e6c6dcf217687cefcab9c53a601367ec80f003f1",
      "epochs_each": 5,
      "executor_id": "lab10",
      "failure": "NameError timezone undefined in runner budget consumer before model initialization",
      "governance_chain_id": "dsainet-transaction-v3.3",
      "host": "[REDACTED_MACHINE]",
      "kind": "engineering_technical_qualification",
      "last_observed_resource_wait_seconds": 1842.242424249649,
      "last_probe_at": "2026-11-01T23:11:22.419684+08:00",
      "last_verified_resource_wait_seconds": 1842.242424249649,
      "launched": true,
      "operation_id": "dsainet:ds07-r1:tech1",
      "postprocess_pid": "[REDACTED_MACHINE]",
      "postprocess_receipt": "ai4s/programs/dsainet/research/ds07-r1/preparation/POSTPROCESS_LAUNCH_RECEIPT.json",
      "postprocess_status": "STOP_TECH_CLOSURE_FAILED",
      "qualification_batches_each": 8,
      "registered_at": "2026-11-01T04:50:56.179587+00:00",
      "remaining_budget_hours_at_last_probe": -6.552328478906549,
      "remote_manifest_sha256": "30f866a2f95270cf9c28a019c89ece4cab1dd3ebb83a600271194cf527176cfb",
      "remote_pid": "[REDACTED_MACHINE]",
      "remote_root": "[REDACTED_MACHINE]",
      "remote_status": "TECH_DRIVER_FAILED",
      "repair_preparation": {
        "run_id": "2026-11-01_dsainet_ds07_r1_tech1-repair1",
        "science_dispatch_allowed": false,
        "status": "AUTHORIZED_PREPARING"
      },
      "research_id": "ds07-r1",
      "run_id": "2026-11-01_dsainet_ds07_r1_tech1",
      "science_cost_estimate": "UNKNOWN_NO_EPOCH_MEASUREMENT",
      "scientific_dispatch_allowed": false,
      "status": "FAILED",
      "status_report": "ai4s/programs/dsainet/research/ds07-r1/preparation/STATUS_REPORT_20261101_LATE.md",
      "technical_acceptance": "FAILED_BEFORE_QUALIFICATION",
      "technical_scope_only": true,
      "uploaded": true
    },
    {
      "authorization_ref": "ai4s/programs/dsainet/research/ds07-r1/preparation/AUTHORIZATION.json",
      "authorized_tasks": [
        "N",
        "C",
        "S",
        "R"
      ],
      "completed_technical_arms": [],
      "contract": "ai4s/programs/dsainet/research/ds07-r1/preparation/engineering_contract.json",
      "contract_sha256": "1c5a607320df4657f07225434990e013dc55f723aaf9b1984da6e2cca3b7efbc",
      "epochs_each": 5,
      "executor_id": "lab10",
      "failure": "unexpected authorized bundle destination; guard retained old Run suffix; zero children and qualifications",
      "governance_chain_id": "dsainet-transaction-v3.3",
      "host": "[REDACTED_MACHINE]",
      "kind": "engineering_technical_qualification",
      "last_observed_resource_wait_seconds": 0,
      "last_probe_at": null,
      "last_verified_resource_wait_seconds": 0,
      "launched": true,
      "operation_id": "dsainet:ds07-r1:tech1-repair1",
      "parent_failed_run": "2026-11-01_dsainet_ds07_r1_tech1",
      "postprocess_pid": null,
      "postprocess_status": "STOP_TECH_CLOSURE_FAILED",
      "qualification_batches_each": 8,
      "real_budget_preflight": "PASS",
      "registered_at": "2026-11-01T15:41:48.747461+00:00",
      "remaining_budget_at_launch": 3.0133486600895734,
      "remote_manifest_sha256": "cd7812cfa9477fb9dd327638e3be8f3addcbebcb9d3788eb7d2f21906c6a9790",
      "remote_pid": "[REDACTED_MACHINE]",
      "remote_root": "[REDACTED_MACHINE]",
      "remote_status": "FAILED_BEFORE_QUEUE",
      "research_id": "ds07-r1",
      "run_id": "2026-11-01_dsainet_ds07_r1_tech1-repair1",
      "science_cost_estimate": "PENDING_REPAIR_TECH",
      "scientific_dispatch_allowed": false,
      "status": "FAILED",
      "technical_acceptance": "PENDING_REPAIR_TECH",
      "technical_scope_only": true,
      "uploaded": true
    },
    {
      "authorization_ref": "ai4s/programs/dsainet/research/ds07-r1/preparation/AUTHORIZATION.json",
      "authorized_tasks": [
        "N",
        "C",
        "S",
        "R"
      ],
      "budget_report_time_utc": "2026-11-02T06:45:44.981441+00:00",
      "closed_for_followup_at": "2026-11-02T11:43:00.395+00:00",
      "completed_technical_arms": [
        "N",
        "C",
        "S",
        "R"
      ],
      "contract": "ai4s/programs/dsainet/research/ds07-r1/preparation/engineering_contract.json",
      "contract_sha256": "95cca71e70b08b6da3c134d1fcf15591df084bc16b781f2c9388af6d19a8fc6d",
      "epochs_each": 5,
      "executor_id": "lab10",
      "governance_chain_id": "dsainet-transaction-v3.3",
      "host": "[REDACTED_MACHINE]",
      "kind": "engineering_technical_qualification",
      "last_observed_resource_wait_seconds": 20067.248963356018,
      "last_probe_at": "2026-11-02T14:28:29.072162+08:00",
      "last_verified_resource_wait_seconds": 20067.248963356018,
      "launched": true,
      "monitor_powershell": "[REDACTED_MACHINE]",
      "operation_id": "dsainet:ds07-r1:tech1-repair1-packfix1",
      "original_status": "FAILED_TECH_CLOSURE",
      "parent_failed_run": "2026-11-01_dsainet_ds07_r1_tech1-repair1",
      "postprocess_pid": "[REDACTED_MACHINE]",
      "postprocess_status": "STOP_TECH_CLOSURE_FAILED",
      "qualification_batches_each": 8,
      "real_budget_preflight": "PASS_ON_LAB10_REAL_CONSUMER",
      "registered_at": "2026-11-01T15:47:25.299688+00:00",
      "remaining_budget_hours_at_last_probe": -6.183192823180224,
      "remaining_budget_hours_at_report_time": -6.470945410837203,
      "remote_manifest_sha256": "1412aac8206873e4adf1349893e42b01957b93d714ab616736a23d555fe2b85a",
      "remote_pid": "[REDACTED_MACHINE]",
      "remote_root": "[REDACTED_MACHINE]",
      "remote_status": "FOUR_ARMS_COMPLETED_CLOSURE_BLOCKED",
      "research_id": "ds07-r1",
      "run_id": "2026-11-01_dsainet_ds07_r1_tech1-repair1-packfix1",
      "science_cost_estimate": "PROVISIONAL_NOT_GATE_ELIGIBLE",
      "scientific_dispatch_allowed": false,
      "scientific_interpretation": "NONE; telemetry closure failure preserved",
      "status": "FAILED",
      "status_report": "ai4s/programs/dsainet/research/ds07-r1/repair1/STATUS_REPORT_20261102.md",
      "technical_acceptance": "BLOCKED_N_FULL_PROCESS_MEMORY_TAIL",
      "technical_scope_only": true,
      "technical_startup_preflight": "PASS_TO_CAPACITY_BOUNDARY_NO_GPU_CHILD",
      "uploaded": true
    }
  ],
  "engineering_recovery": {
    "attempt_class": "external_host_interruption_unarchived",
    "reason": "User authorized R03 continuation after server-side interruptions; preserve r3r3 as unarchived engineering evidence and rerun the unchanged frozen 36-unit matrix under a new immutable GPU0 Bundle.",
    "recorded_at": "2026-09-05T02:55:15.841447+00:00",
    "recovered_from": "2026-09-02_dsainet_ai4s_role_specific_token_pooling_r3r3-full-w1"
  },
  "engineering_recovery_history": [
    {
      "contract_sha256": "d82104284d7dadd6a47831998c32727a97bca76aff0236c224fd56bfad02f243",
      "failure_proof_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/readerfix1/FAILURE_PROOF.json",
      "failure_proof_sha256": "603b251d599280190614e3de9bff7abca1a292d3e7f7308c94e7f3a1edece5dc",
      "repair_id": "readerfix1",
      "replacement_round_id": "ds07-r1-science1-readerfix1",
      "scientific_disposition": "NONE",
      "source_run_id": "2026-11-02_dsainet_ds07_r1_science1-full-w1",
      "status": "ENGINEERING_INVALID_SOURCE_ARCHIVED"
    },
    {
      "contract_sha256": "ee394e5bc6ddf2b0bf5603fd8dc10419e5b88e2e36f9c032db8df5e8d77afb68",
      "failure_proof_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/telemetryfix1/FAILURE_PROOF.json",
      "failure_proof_sha256": "09c3bfa6b5498a16f01a7e306015e318c8e5af403f9937d9c5bd5d27a73c195c",
      "repair_id": "telemetryfix1",
      "replacement_round_id": "ds07-r1-science1-telemetryfix1",
      "scientific_disposition": "NONE",
      "source_run_id": "2026-11-02_dsainet_ds07_r1_science1-readerfix1-full-w1",
      "status": "ENGINEERING_INVALID_SOURCE_ARCHIVED"
    },
    {
      "contract_sha256": "e72dd5f020f21d4b52fb749265c08a3759befee5507f392ccf5b7355e019b59e",
      "failure_proof_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/summaryfix1/FAILURE_PROOF.json",
      "failure_proof_sha256": "ddc071fdf3a34d914d644d1e72b403f01388fee0002883b0e41a3d9bb3270893",
      "repair_id": "summaryfix1",
      "replacement_round_id": "ds07-r1-science1-summaryfix1",
      "scientific_disposition": "NONE",
      "source_run_id": "2026-11-03_dsainet_ds07_r1_science1-telemetryfix1-full-w1",
      "status": "ENGINEERING_INVALID_SOURCE_ARCHIVED"
    },
    {
      "contract_sha256": "b9824b039bc8dcaaaa907ac8a1c7cdfd0d03b90cbb7a73cc82438edce1c748ef",
      "failure_proof_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/devicefix1/FAILURE_PROOF.json",
      "failure_proof_sha256": "3b73f29709b6e739e0306dd39a3ab2a93eae20f2a60f5228e747e0572fd7af2f",
      "repair_id": "devicefix1",
      "replacement_round_id": "ds07-r1-science1-devicefix1",
      "scientific_disposition": "NONE",
      "source_run_id": "2026-11-03_dsainet_ds07_r1_science1-summaryfix1-full-w1",
      "status": "ENGINEERING_INVALID_SOURCE_ARCHIVED"
    },
    {
      "authorization_ref": "ai4s/programs/dsainet/research/b0_spatial_filter_radius_repair1_20261123/AUTHORIZATION.md",
      "contract_sha256": "68c335464cec00edfac0b499a51964588e39e3a6fb0454ed15224a329b79ab1a",
      "inherited_task_ids": [
        "B0_s0_t3",
        "B0_s0_t4",
        "B0_s0_t5",
        "B0_s1_t3",
        "B0_s1_t4",
        "B0_s1_t5",
        "C0_s0_t3",
        "C0_s0_t4",
        "C0_s0_t5",
        "C0_s1_t3",
        "C0_s1_t4",
        "C0_s1_t5",
        "P0_s0_t3",
        "P0_s0_t4",
        "P0_s0_t5",
        "P0_s1_t3",
        "P0_s1_t5"
      ],
      "inventory_sha256": "7e4d942edaf25a728738e55504784a47818699d3f469e5651d2ecc1ccc1d727d",
      "kind": "radius_cudnn_single_task_repair1",
      "pinned_gpu": 7,
      "previous_active_run": {
        "bundle_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-11-23T06:50:49.801581+00:00",
        "round_id": "dsainet-b0-spatial-filter-radius-r1",
        "run_prefix": "2026-11-23_dsainet_b0_spatial_filter_radius_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-23T06:55:31.861739+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-23T06:55:54.981265+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T06:57:20.596594+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4e426521b0b1e32dae933f6fc49cd85a51c29192885aa79ad6b40ee23ec15724",
                "execution_seconds": 2.1204333305358887,
                "queue_seconds": 82.03466510772705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 84.15509843826294
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T12:25:44.451725+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "4e426521b0b1e32dae933f6fc49cd85a51c29192885aa79ad6b40ee23ec15724",
                "execution_seconds": 2803.303638935089,
                "queue_seconds": 10774.293335676193,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13577.596974611282
              }
            }
          }
        ]
      },
      "previous_authorization": {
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
        "authorization_ref": "ai4s/programs/dsainet/research/b0_spatial_filter_radius_20261123/AUTHORIZATION.md",
        "campaign_id": "dsainet-b0-spatial-filter-radius-20261123",
        "executor_id": "lab10",
        "recorded_at": "2026-11-23T06:50:42.923221+00:00",
        "research_scope": {
          "allow_new_module": false,
          "allowed_module_ids": [
            "dsainet.native-spatial-filter-radius.r1"
          ],
          "allowed_stages": [
            "source_native_spatial_filter_radius"
          ],
          "data_scope_id": "bnci001-cue4-exposed-A04-A06-no-target",
          "question_id": "tokenizer-fixed-radius-space-versus-time"
        },
        "source_sha256": "16e820ef2ced62b6e398e0d8b6f1d615668f0d3cc06dc8d3eb58b3ec214b3291"
      },
      "recorded_at": "2026-11-23T12:34:35.520834+00:00",
      "retry_task_ids": [
        "P0_s1_t4"
      ],
      "scientific_result": false,
      "source_identity": {
        "contract_sha256": "4e426521b0b1e32dae933f6fc49cd85a51c29192885aa79ad6b40ee23ec15724",
        "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1",
        "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-tx"
      }
    },
    {
      "authorization_ref": "ai4s/programs/dsainet/research/b0_spatial_filter_radius_repair1_20261123/AUTHORIZATION.md",
      "contract_sha256": "64640ec460385163defd6d5549025e63ee5fe4875002df7cecb6b1edd8d9edb7",
      "inherited_task_ids": [
        "B0_s0_t3",
        "B0_s0_t4",
        "B0_s0_t5",
        "B0_s1_t3",
        "B0_s1_t4",
        "B0_s1_t5",
        "C0_s0_t3",
        "C0_s0_t4",
        "C0_s0_t5",
        "C0_s1_t3",
        "C0_s1_t4",
        "C0_s1_t5",
        "P0_s0_t3",
        "P0_s0_t4",
        "P0_s0_t5",
        "P0_s1_t3",
        "P0_s1_t5"
      ],
      "inventory_sha256": "7e4d942edaf25a728738e55504784a47818699d3f469e5651d2ecc1ccc1d727d",
      "kind": "radius_cudnn_repair1_gpu_allowlist_preworker_fix",
      "pinned_gpu": 7,
      "previous_active_run": {
        "bundle_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.2,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 2,
        "recorded_at": "2026-11-23T12:34:35.520834+00:00",
        "round_id": "dsainet-b0-spatial-filter-radius-r1-repair1",
        "run_prefix": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-23T12:34:54.229876+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-23T12:34:57.723502+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-23T12:35:30.425213+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "68c335464cec00edfac0b499a51964588e39e3a6fb0454ed15224a329b79ab1a",
                "execution_seconds": 1.8123822212219238,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1-full-w1",
                "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1.8123822212219238
              }
            }
          }
        ]
      },
      "previous_authorization": {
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
        "authorization_ref": "ai4s/programs/dsainet/research/b0_spatial_filter_radius_repair1_20261123/AUTHORIZATION.md",
        "campaign_id": "dsainet-b0-spatial-filter-radius-20261123",
        "executor_id": "lab10",
        "recorded_at": "2026-11-23T12:34:35.520834+00:00",
        "repair_contract_sha256": "68c335464cec00edfac0b499a51964588e39e3a6fb0454ed15224a329b79ab1a",
        "repair_task_ids": [
          "P0_s1_t4"
        ],
        "research_scope": {
          "allow_new_module": false,
          "allowed_module_ids": [
            "dsainet.native-spatial-filter-radius.r1"
          ],
          "allowed_stages": [
            "source_native_spatial_filter_radius"
          ],
          "data_scope_id": "bnci001-cue4-exposed-A04-A06-no-target",
          "question_id": "tokenizer-fixed-radius-space-versus-time"
        },
        "source_sha256": "16e820ef2ced62b6e398e0d8b6f1d615668f0d3cc06dc8d3eb58b3ec214b3291"
      },
      "recorded_at": "2026-11-23T12:36:38.693771+00:00",
      "retry_task_ids": [
        "P0_s1_t4"
      ],
      "scientific_result": false,
      "source_identity": {
        "contract_sha256": "4e426521b0b1e32dae933f6fc49cd85a51c29192885aa79ad6b40ee23ec15724",
        "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-full-w1",
        "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1-tx"
      }
    }
  ],
  "evidence_status": "campaign_active_with_archived_evidence_only_no_claim_release",
  "external_interruption_recovery": {
    "failed_run_id": "2026-12-08_dsainet_inter_value_reference_r1-full-w1",
    "reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
    "recorded_at": "2026-12-08T14:48:58.065185+00:00",
    "replacement_round_id": "dsainet-inter-value-reference-r1",
    "report": "ai4s/programs/dsainet/research/inter_value_reference_20261208_torch113_repair1/REDEPLOYMENT.json",
    "research_gate": {
      "hypothesis_id": "aligned-receiver-reference-in-cross-scale-values",
      "module_id": "dsainet.inter-value-reference.r1",
      "paired_seed_cap": 5,
      "paired_seeds_after_freeze": [
        0,
        1
      ],
      "transition": "SCREEN_NEW"
    }
  },
  "failed_attempts": [
    {
      "engineering_reason": "Pilot task plan must be a JSON list; repaired only its one-element PowerShell serialization.",
      "failed_run": {
        "bundle_id": "2026-08-29_dsainet_ai4s_capacity_structure_r2",
        "estimated_training_hours": 0.879,
        "planned_units": 18,
        "recorded_at": "2026-08-29T13:13:47.266947+00:00",
        "round_id": "dsainet-r02-shared-mean-vs-generic-residual-v0.1",
        "run_prefix": "2026-08-29_dsainet_ai4s_capacity_structure_r2"
      },
      "failed_run_id": "2026-08-29_dsainet_ai4s_capacity_structure_r2-pilot-w1",
      "formal_status": {
        "detail": "entrypoint exit=2",
        "stage": "pilot",
        "status": "failed",
        "updated_at": "2026-08-29T13:15:20.241731+00:00"
      },
      "retry_recorded_at": "2026-08-29T13:18:25.129656+00:00",
      "round_id": "dsainet-r02-shared-mean-vs-generic-residual-v0.1"
    },
    {
      "engineering_reason": "User-authorized engineering-only recovery: repair the verified singleton pilot task-plan serialization; preserve O1 scientific contract and failed r3 evidence.",
      "failed_run": {
        "bundle_id": "2026-08-30_dsainet_ai4s_crossed_intra_ownership_r3",
        "estimated_training_hours": 0.879,
        "planned_units": 18,
        "recorded_at": "2026-08-29T22:43:45.875543+00:00",
        "round_id": "dsainet-r03-crossed-intra-ownership-v0.1",
        "run_prefix": "2026-08-30_dsainet_ai4s_crossed_intra_ownership_r3"
      },
      "failed_run_id": "2026-08-30_dsainet_ai4s_crossed_intra_ownership_r3-pilot-w1",
      "formal_status": {
        "detail": "entrypoint exit=2",
        "stage": "pilot",
        "status": "failed",
        "updated_at": "2026-08-29T22:44:53.399894+00:00"
      },
      "retry_recorded_at": "2026-08-30T02:00:50.408618+00:00",
      "round_id": "dsainet-r03-crossed-intra-ownership-v0.1"
    },
    {
      "attempt_class": "scheduler_contract_invalid",
      "engineering_reason": "User authorized engineering-only r2 recovery: route the unchanged zero-training B0 diagnostic matrix through ccmu_lane_executor so the mandatory scheduler_metrics and scheduler_report are emitted; preserve r1 archive.",
      "failed_run": {
        "bundle_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r1",
        "estimated_training_hours": 0.879,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 18,
        "recorded_at": "2026-08-31T12:10:18.557884+00:00",
        "round_id": "dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1",
        "run_prefix": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r1"
      },
      "failed_run_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r1-pilot-w1",
      "formal_status": {
        "detail": "branch-conditioned spatial sensitivity pilot completed with identity parity",
        "stage": "pilot",
        "status": "complete",
        "updated_at": "2026-08-31T12:11:28.143407+00:00"
      },
      "retry_recorded_at": "2026-08-31T12:18:08.252275+00:00",
      "round_id": "dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1",
      "scheduler_report": {
        "algorithm_id": "ccmu-lane-autopilot-v3",
        "autopilot_eligible": false,
        "bundle_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r1",
        "classification": "invalid",
        "controller_status": "process_succeeded",
        "formal_run_status": "complete",
        "generated_at": "2026-08-31T12:11:29.315078+00:00",
        "observed": {},
        "plan_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r1-schedule",
        "profile_fingerprint": "de31bf612d965172c9fee7e4e9bb77efc0b29cbe2252d00101ebf11658fe2802",
        "reasons": [
          "scheduler_metrics.json is missing"
        ],
        "run_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r1-pilot-w1",
        "schema_version": "ccmu-scheduler-report-v2",
        "stage": "pilot",
        "workers_per_gpu": 1
      }
    },
    {
      "engineering_reason": "User-authorized engineering-only r3 recovery: serialize the unchanged one-unit pilot plan as an explicit JSON list; preserve r2 failed archive and frozen diagnostic contract.",
      "failed_run": {
        "bundle_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r2",
        "estimated_training_hours": 0.879,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 18,
        "recorded_at": "2026-08-31T12:18:08.252275+00:00",
        "round_id": "dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1",
        "run_prefix": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r2"
      },
      "failed_run_id": "2026-08-31_dsainet_ai4s_branch_conditioned_spatial_sensitivity_r2-pilot-w1",
      "formal_status": {
        "detail": "entrypoint exit=2",
        "stage": "pilot",
        "status": "failed",
        "updated_at": "2026-08-31T12:19:42.649002+00:00"
      },
      "retry_recorded_at": "2026-08-31T12:22:15.027529+00:00",
      "round_id": "dsainet-r01-branch-conditioned-spatial-sensitivity-v0.1"
    },
    {
      "attempt_class": "external_host_interruption_unarchived",
      "engineering_reason": "Host reboot terminated the unarchived full run before formal failure or archive generation; rerun the unchanged frozen R03 matrix under a new immutable Bundle.",
      "failed_run": {
        "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3",
        "estimated_training_hours": 1.759,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 36,
        "recorded_at": "2026-09-01T02:31:40.352686+00:00",
        "round_id": "dsainet-r03-role-specific-token-pooling-v0.1",
        "run_prefix": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3"
      },
      "failed_run_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3-full-w1",
      "formal_status": {
        "formal_run_status_before_interruption": "running",
        "status": "unarchived_external_interruption"
      },
      "interruption_evidence": {
        "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3",
        "evidence_summary": "At remote observation the active full-run process was absent, no transfer archive existed, and host uptime was below 11 minutes. The started P2 task log predated the inferred reboot. The host reboot therefore terminated the run before the remote runner could write a formal failure or archive.",
        "formal_run_status": "running",
        "host_reboot_observed": true,
        "last_task_log_at": "2026-09-01T12:26:17.579+08:00",
        "observed_uptime_seconds_less_than": 660,
        "process_not_running": true,
        "remote_observed_at": "2026-09-01T13:13:15+08:00",
        "run_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3-full-w1",
        "schema_version": "mieeg-ai4s-external-interruption-evidence-v1",
        "scope_boundary": "This is engineering interruption evidence only. No partial C2/P2 output may be reused for scientific comparison, decision, or claim.",
        "stage": "full",
        "transfer_archive_present": false
      },
      "retry_recorded_at": "2026-09-01T05:17:44.161706+00:00",
      "round_id": "dsainet-r03-role-specific-token-pooling-v0.1"
    },
    {
      "attempt_class": "external_host_interruption_unarchived",
      "engineering_reason": "Second host reboot interrupted an unarchived full run after P2 seed0 subject8 stopped progressing; rerun the unchanged frozen matrix under a fresh Bundle with the audited 900-second per-task failure bound.",
      "failed_run": {
        "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r1",
        "estimated_training_hours": 1.759,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 36,
        "recorded_at": "2026-09-01T05:17:44.161706+00:00",
        "round_id": "dsainet-r03-role-specific-token-pooling-v0.1",
        "run_prefix": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r1"
      },
      "failed_run_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r1-full-w1",
      "formal_status": {
        "formal_run_status_before_interruption": "running",
        "status": "unarchived_external_interruption"
      },
      "interruption_evidence": {
        "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r1",
        "evidence_summary": "C2 completed 18 lane task launches and P2 seed-0 launched 9 tasks. The final P2 seed-0 subject-8 task wrote epochs through 33/100, then made no further progress. The host booted at 18:00:09 and was only six minutes old at observation; the active process was absent, formal status was still running, and no transfer archive existed.",
        "formal_run_status": "running",
        "host_boot_at": "2026-09-01T18:00:09+08:00",
        "host_reboot_observed": true,
        "last_task_progress_at": "2026-09-01T16:27:43+08:00",
        "matrix_task_count": 36,
        "observed_lane_task_logs": 27,
        "observed_uptime_seconds_less_than": 420,
        "process_not_running": true,
        "remote_observed_at": "2026-09-01T18:07:05+08:00",
        "run_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r1-full-w1",
        "schema_version": "mieeg-ai4s-external-interruption-evidence-v1",
        "scope_boundary": "This is engineering interruption evidence only. The 27 unarchived task artifacts are not eligible for scientific comparison, result freezing, decision, or claim.",
        "stage": "full",
        "stalled_task": "screen_p2_s0_t8",
        "stalled_task_last_epoch": 33,
        "transfer_archive_present": false
      },
      "retry_recorded_at": "2026-09-01T12:13:28.844690+00:00",
      "round_id": "dsainet-r03-role-specific-token-pooling-v0.1"
    },
    {
      "attempt_class": "external_host_interruption_unarchived",
      "engineering_reason": "User authorized continuation on isolated GPU0; preserve third reboot as unarchived engineering interruption and rerun unchanged frozen R03 matrix under a new immutable Bundle.",
      "failed_run": {
        "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r2",
        "estimated_training_hours": 1.759,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 36,
        "recorded_at": "2026-09-01T12:13:28.844690+00:00",
        "round_id": "dsainet-r03-role-specific-token-pooling-v0.1",
        "run_prefix": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r2"
      },
      "failed_run_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r2-full-w1",
      "formal_status": {
        "formal_run_status_before_interruption": "running",
        "status": "unarchived_external_interruption"
      },
      "interruption_evidence": {
        "bundle_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r2",
        "evidence_summary": "The third full attempt was absent after the host reboot. Formal status remained running and no transfer archive existed. Only six lane task logs were observed, so the full matrix was incomplete.",
        "formal_run_status": "running",
        "host_boot_at": "2026-09-01T22:07:20+08:00",
        "host_reboot_observed": true,
        "matrix_task_count": 36,
        "observed_lane_task_logs": 6,
        "observed_uptime_seconds_less_than": 660,
        "process_not_running": true,
        "remote_observed_at": "2026-09-01T22:17:53+08:00",
        "run_id": "2026-09-01_dsainet_ai4s_role_specific_token_pooling_r3r2-full-w1",
        "schema_version": "mieeg-ai4s-external-interruption-evidence-v1",
        "scope_boundary": "This is engineering interruption evidence only. The six unarchived task artifacts are not eligible for scientific comparison, result freezing, decision, or claim.",
        "stage": "full",
        "transfer_archive_present": false
      },
      "retry_recorded_at": "2026-09-02T10:21:26.809453+00:00",
      "round_id": "dsainet-r03-role-specific-token-pooling-v0.1"
    },
    {
      "attempt_class": "external_host_interruption_unarchived",
      "engineering_reason": "User authorized R03 continuation after server-side interruptions; preserve r3r3 as unarchived engineering evidence and rerun the unchanged frozen 36-unit matrix under a new immutable GPU0 Bundle.",
      "failed_run": {
        "bundle_id": "2026-09-02_dsainet_ai4s_role_specific_token_pooling_r3r3",
        "estimated_training_hours": 1.759,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 36,
        "recorded_at": "2026-09-02T10:21:26.809453+00:00",
        "round_id": "dsainet-r03-role-specific-token-pooling-v0.1",
        "run_prefix": "2026-09-02_dsainet_ai4s_role_specific_token_pooling_r3r3"
      },
      "failed_run_id": "2026-09-02_dsainet_ai4s_role_specific_token_pooling_r3r3-full-w1",
      "formal_status": {
        "formal_run_status_before_interruption": "running",
        "status": "unarchived_external_interruption"
      },
      "interruption_evidence": {
        "bundle_id": "2026-09-02_dsainet_ai4s_role_specific_token_pooling_r3r3",
        "evidence_summary": "The full-run process was absent, formal status remained running, and no transfer archive existed after the host rebooted at 22:13:53+08:00. The preceding boot at 21:41 also lasted only 31 minutes.",
        "formal_run_status": "running",
        "host_boot_at": "2026-09-02T22:13:53+08:00",
        "host_reboot_observed": true,
        "observed_uptime_seconds_less_than": 900,
        "process_not_running": true,
        "remote_observed_at": "2026-09-02T22:28:06+08:00",
        "run_id": "2026-09-02_dsainet_ai4s_role_specific_token_pooling_r3r3-full-w1",
        "schema_version": "mieeg-ai4s-external-interruption-evidence-v1",
        "scope_boundary": "This is engineering interruption evidence only. Any partial full-run artifacts are not eligible for scientific comparison, result freezing, decision, or claim.",
        "stage": "full",
        "transfer_archive_present": false
      },
      "retry_recorded_at": "2026-09-05T02:55:15.841447+00:00",
      "round_id": "dsainet-r03-role-specific-token-pooling-v0.1"
    },
    {
      "attempt_class": "user_confirmed_external_host_interruption_unarchived",
      "engineering_reason": "User explicitly authorized the Lab10 replacement after confirming the ccmu host reboot was manual; the full 54-task matrix replaces the interrupted unarchived Run and its partial artifacts remain ineligible.",
      "failed_run": {
        "bundle_id": "2026-09-07_dsainet_ttpp_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.056,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 55,
        "recorded_at": "2026-09-07T07:58:41.100037+00:00",
        "round_id": "dsainet-r01-ttpp-v0.1",
        "run_prefix": "2026-09-07_dsainet_ttpp_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T08:00:09.551555+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T08:00:26.332393+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:00:53.811004+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 27.32974934577942,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 27.32974934577942
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:03:47.407482+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 200.93548679351807,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 200.93548679351807
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:04:04.686789+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 218.2122642993927,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 218.2122642993927
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:05:36.053365+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 309.58458852767944,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 309.58458852767944
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:07:07.537298+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 401.0740888118744,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 401.0740888118744
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:08:38.958837+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 492.4795138835907,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 492.4795138835907
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:10:10.243717+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 583.7872195243835,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 583.7872195243835
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:11:41.549187+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 675.0961074829102,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 675.0961074829102
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:13:12.764597+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 766.3140320777893,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 766.3140320777893
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:14:45.203541+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 858.6954791545868,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 858.6954791545868
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:16:16.547880+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 950.1013650894165,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 950.1013650894165
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:17:47.843749+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1041.3872587680817,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1041.3872587680817
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:19:19.170716+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1132.7187187671661,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1132.7187187671661
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:20:50.271624+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1223.8297233581543,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1223.8297233581543
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:22:21.472466+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1315.0340762138367,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1315.0340762138367
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:23:52.968553+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1406.5336124897003,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1406.5336124897003
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:25:24.493817+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1498.061488866806,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1498.061488866806
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:26:55.828406+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1589.4019961357117,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1589.4019961357117
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:28:27.209291+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1680.777736902237,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1680.777736902237
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:29:58.484512+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1772.063435792923,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1772.063435792923
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:31:29.665251+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1863.2491528987885,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1863.2491528987885
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:33:00.736332+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 1954.320158958435,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1954.320158958435
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:34:32.026473+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 2045.6141362190247,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2045.6141362190247
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:36:03.328090+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 2136.9137768745422,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2136.9137768745422
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:37:34.875198+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 2228.459602832794,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2228.459602832794
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:39:06.208149+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 2319.804042339325,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2319.804042339325
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:40:37.454588+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 2411.056348323822,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2411.056348323822
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T08:42:08.685453+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 2502.293130636215,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2502.293130636215
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T10:52:31.438862+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "67506f4e49013fb8da79b594b453692466cd594cc891ad16367f5277d5018075",
                "execution_seconds": 10325.152110338211,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_ttpp_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10325.152110338211
              }
            }
          }
        ]
      },
      "failed_run_id": "2026-09-07_dsainet_ttpp_v0_1-full-w1",
      "interruption_report": "ai4s/programs/dsainet/research/train-time-position-prior/LAB10_RECOVERY.md",
      "partial_artifacts_eligible": false,
      "recorded_at": "2026-09-07T15:27:27.666744+00:00",
      "round_id": "dsainet-r01-ttpp-v0.1"
    },
    {
      "attempt_class": "engineering_capacity_recovery",
      "campaign_id": "dsainet-cmcr-v0.1-2026-09-15",
      "failed_run_id": "2026-09-16_dsainet_cmcr_v0_1_repair3-full-w1",
      "recorded_at": "2026-09-16T15:49:22.447834+00:00",
      "recovery_run_id": "2026-09-16_dsainet_cmcr_v0_1_recovery4-full-w1",
      "retry_task_ids": [
        "b0_s1_t8",
        "c0_s1_t6",
        "c0_s1_t7",
        "c0_s1_t8",
        "c0_s1_t5",
        "b0_s1_t7",
        "s0_s1_t8",
        "n0_s1_t8"
      ],
      "reused_task_ids": [
        "b0_s0_t0",
        "b0_s0_t1",
        "b0_s0_t2",
        "b0_s0_t3",
        "b0_s0_t4",
        "b0_s0_t5",
        "b0_s0_t6",
        "b0_s0_t7",
        "b0_s0_t8",
        "b0_s1_t0",
        "b0_s1_t1",
        "b0_s1_t2",
        "b0_s1_t3",
        "b0_s1_t4",
        "b0_s1_t5",
        "b0_s1_t6",
        "c0_s0_t0",
        "c0_s0_t1",
        "c0_s0_t2",
        "c0_s0_t3",
        "c0_s0_t4",
        "c0_s0_t5",
        "c0_s0_t6",
        "c0_s0_t7",
        "c0_s0_t8",
        "c0_s1_t0",
        "c0_s1_t1",
        "c0_s1_t2",
        "c0_s1_t3",
        "c0_s1_t4",
        "n0_s0_t0",
        "n0_s0_t1",
        "n0_s0_t2",
        "n0_s0_t3",
        "n0_s0_t4",
        "n0_s0_t5",
        "n0_s0_t6",
        "n0_s0_t7",
        "n0_s0_t8",
        "n0_s1_t0",
        "n0_s1_t1",
        "n0_s1_t2",
        "n0_s1_t3",
        "n0_s1_t4",
        "n0_s1_t5",
        "n0_s1_t6",
        "n0_s1_t7",
        "p0_s0_t0",
        "p0_s0_t1",
        "p0_s0_t2",
        "p0_s0_t3",
        "p0_s0_t4",
        "p0_s0_t5",
        "p0_s0_t6",
        "p0_s0_t7",
        "p0_s0_t8",
        "p0_s1_t0",
        "p0_s1_t1",
        "p0_s1_t2",
        "p0_s1_t3",
        "p0_s1_t4",
        "p0_s1_t5",
        "p0_s1_t6",
        "p0_s1_t7",
        "p0_s1_t8",
        "s0_s0_t0",
        "s0_s0_t1",
        "s0_s0_t2",
        "s0_s0_t3",
        "s0_s0_t4",
        "s0_s0_t5",
        "s0_s0_t6",
        "s0_s0_t7",
        "s0_s0_t8",
        "s0_s1_t0",
        "s0_s1_t1",
        "s0_s1_t2",
        "s0_s1_t3",
        "s0_s1_t4",
        "s0_s1_t5",
        "s0_s1_t6",
        "s0_s1_t7"
      ],
      "scientific_decision": false
    },
    {
      "attempt_class": "engineering_capacity_recovery",
      "failed_run_id": "2026-09-16_dsainet_cmcr_v0_1_recovery4-full-w1",
      "recorded_at": "2026-09-16T16:46:12.750352+00:00",
      "recovery_run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
      "retry_task_ids": [
        "b0_s1_t8",
        "c0_s1_t6",
        "c0_s1_t7",
        "c0_s1_t8",
        "c0_s1_t5",
        "b0_s1_t7",
        "s0_s1_t8",
        "n0_s1_t8"
      ],
      "scientific_decision": false,
      "source_results_from": "2026-09-16_dsainet_cmcr_v0_1_repair3-full-w1"
    },
    {
      "attempt_class": "explicit_fut_capacity_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair2/AUTHORIZATION.md",
      "campaign_id": "dsainet-fut-v0.1-20260924",
      "failed_run_id": "2026-09-24_dsainet_fut_v0_1-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-24_dsainet_fut_v0_1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.884,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 433,
        "recorded_at": "2026-09-24T01:43:59.044857+00:00",
        "round_id": "dsa-fut-v0.1",
        "run_prefix": "2026-09-24_dsainet_fut_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T01:44:45.516451+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_dsainet_fut_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T01:44:46.931203+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_dsainet_fut_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T01:45:02.199690+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-24_dsainet_fut_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "da74c32481f4261c1a7529edda6e2366d4b29a3287aab98e9031ac8b9b5eb5a4",
                "execution_seconds": 11.393534421920776,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_dsainet_fut_v0_1-full-w1",
                "transaction_id": "2026-09-24_dsainet_fut_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11.393534421920776
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T06:08:43.449960+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-24_dsainet_fut_v0_1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "da74c32481f4261c1a7529edda6e2366d4b29a3287aab98e9031ac8b9b5eb5a4",
                "execution_seconds": 1660.6660592556,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_dsainet_fut_v0_1-full-w1",
                "transaction_id": "2026-09-24_dsainet_fut_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1660.6660592556
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-24T06:21:18.753117+00:00",
      "rerun_task_ids": [
        "P0_s0_t1__SELF__real",
        "C0_s0_t1__SELF__real",
        "B0_s0_t1__SELF__within_subject_permuted",
        "C0_s0_t1__SELF__within_subject_permuted",
        "S0_s0_t1__SELF__within_subject_permuted",
        "B0_s0_t2__SELF__real",
        "P0_s0_t2__SELF__real",
        "C0_s0_t2__SELF__real",
        "S0_s0_t2__SELF__real",
        "B0_s0_t2__SELF__within_subject_permuted",
        "P0_s0_t2__SELF__within_subject_permuted",
        "C0_s0_t2__SELF__within_subject_permuted",
        "S0_s0_t2__SELF__within_subject_permuted",
        "B0_s0_t3__SELF__real",
        "P0_s0_t3__SELF__real",
        "C0_s0_t3__SELF__real",
        "S0_s0_t3__SELF__real",
        "B0_s0_t3__SELF__within_subject_permuted",
        "P0_s0_t3__SELF__within_subject_permuted",
        "S0_s0_t3__SELF__within_subject_permuted",
        "B0_s0_t4__SELF__real",
        "P0_s0_t4__SELF__real",
        "C0_s0_t4__SELF__real",
        "S0_s0_t4__SELF__real",
        "B0_s0_t4__SELF__within_subject_permuted",
        "P0_s0_t4__SELF__within_subject_permuted",
        "C0_s0_t4__SELF__within_subject_permuted",
        "S0_s0_t4__SELF__within_subject_permuted",
        "B0_s0_t5__SELF__real",
        "P0_s0_t5__SELF__real",
        "C0_s0_t5__SELF__real",
        "S0_s0_t5__SELF__real",
        "B0_s0_t5__SELF__within_subject_permuted",
        "P0_s0_t5__SELF__within_subject_permuted",
        "C0_s0_t5__SELF__within_subject_permuted",
        "S0_s0_t5__SELF__within_subject_permuted",
        "B0_s0_t6__SELF__real",
        "P0_s0_t6__SELF__real",
        "C0_s0_t6__SELF__real",
        "S0_s0_t6__SELF__real",
        "B0_s0_t6__SELF__within_subject_permuted",
        "P0_s0_t6__SELF__within_subject_permuted",
        "C0_s0_t6__SELF__within_subject_permuted",
        "S0_s0_t6__SELF__within_subject_permuted",
        "B0_s0_t7__SELF__real",
        "P0_s0_t7__SELF__real",
        "C0_s0_t7__SELF__real",
        "S0_s0_t7__SELF__real",
        "B0_s0_t7__SELF__within_subject_permuted",
        "P0_s0_t7__SELF__within_subject_permuted",
        "C0_s0_t7__SELF__within_subject_permuted",
        "S0_s0_t7__SELF__within_subject_permuted",
        "B0_s0_t8__SELF__real",
        "P0_s0_t8__SELF__real",
        "C0_s0_t8__SELF__real",
        "S0_s0_t8__SELF__real",
        "B0_s0_t8__SELF__within_subject_permuted",
        "P0_s0_t8__SELF__within_subject_permuted",
        "C0_s0_t8__SELF__within_subject_permuted",
        "S0_s0_t8__SELF__within_subject_permuted",
        "B0_s1_t0__SELF__real",
        "P0_s1_t0__SELF__real",
        "C0_s1_t0__SELF__real",
        "S0_s1_t0__SELF__real",
        "B0_s1_t0__SELF__within_subject_permuted",
        "P0_s1_t0__SELF__within_subject_permuted",
        "C0_s1_t0__SELF__within_subject_permuted",
        "S0_s1_t0__SELF__within_subject_permuted",
        "B0_s1_t1__SELF__real",
        "P0_s1_t1__SELF__real",
        "C0_s1_t1__SELF__real",
        "S0_s1_t1__SELF__real",
        "B0_s1_t1__SELF__within_subject_permuted",
        "P0_s1_t1__SELF__within_subject_permuted",
        "C0_s1_t1__SELF__within_subject_permuted",
        "S0_s1_t1__SELF__within_subject_permuted",
        "B0_s1_t2__SELF__real",
        "P0_s1_t2__SELF__real",
        "C0_s1_t2__SELF__real",
        "S0_s1_t2__SELF__real",
        "B0_s1_t2__SELF__within_subject_permuted",
        "P0_s1_t2__SELF__within_subject_permuted",
        "C0_s1_t2__SELF__within_subject_permuted",
        "S0_s1_t2__SELF__within_subject_permuted",
        "B0_s1_t3__SELF__real",
        "P0_s1_t3__SELF__real",
        "C0_s1_t3__SELF__real",
        "S0_s1_t3__SELF__real",
        "B0_s1_t3__SELF__within_subject_permuted",
        "P0_s1_t3__SELF__within_subject_permuted",
        "C0_s1_t3__SELF__within_subject_permuted",
        "S0_s1_t3__SELF__within_subject_permuted",
        "B0_s1_t4__SELF__real",
        "P0_s1_t4__SELF__real",
        "C0_s1_t4__SELF__real",
        "S0_s1_t4__SELF__real",
        "B0_s1_t4__SELF__within_subject_permuted",
        "P0_s1_t4__SELF__within_subject_permuted",
        "C0_s1_t4__SELF__within_subject_permuted",
        "S0_s1_t4__SELF__within_subject_permuted",
        "B0_s1_t5__SELF__real",
        "P0_s1_t5__SELF__real",
        "C0_s1_t5__SELF__real",
        "S0_s1_t5__SELF__real",
        "B0_s1_t5__SELF__within_subject_permuted",
        "P0_s1_t5__SELF__within_subject_permuted",
        "C0_s1_t5__SELF__within_subject_permuted",
        "S0_s1_t5__SELF__within_subject_permuted",
        "B0_s1_t6__SELF__real",
        "P0_s1_t6__SELF__real",
        "C0_s1_t6__SELF__real",
        "S0_s1_t6__SELF__real",
        "B0_s1_t6__SELF__within_subject_permuted",
        "P0_s1_t6__SELF__within_subject_permuted",
        "C0_s1_t6__SELF__within_subject_permuted",
        "S0_s1_t6__SELF__within_subject_permuted",
        "B0_s1_t7__SELF__real",
        "P0_s1_t7__SELF__real",
        "C0_s1_t7__SELF__real",
        "S0_s1_t7__SELF__real",
        "B0_s1_t7__SELF__within_subject_permuted",
        "P0_s1_t7__SELF__within_subject_permuted",
        "C0_s1_t7__SELF__within_subject_permuted",
        "S0_s1_t7__SELF__within_subject_permuted",
        "B0_s1_t8__SELF__real",
        "P0_s1_t8__SELF__real",
        "C0_s1_t8__SELF__real",
        "S0_s1_t8__SELF__real",
        "B0_s1_t8__SELF__within_subject_permuted",
        "P0_s1_t8__SELF__within_subject_permuted",
        "C0_s1_t8__SELF__within_subject_permuted",
        "S0_s1_t8__SELF__within_subject_permuted",
        "S0_s0_t0__SELF__real",
        "P0_s0_t0__SELF__real",
        "C0_s0_t3__SELF__within_subject_permuted",
        "P0_s0_t0__DIRECT__real",
        "B0_s0_t2__DIRECT__real",
        "C0_s0_t2__DIRECT__within_subject_permuted",
        "B0_s0_t3__CROSS__within_subject_permuted",
        "P0_s0_t3__CROSS__within_subject_permuted",
        "C0_s0_t4__CROSS__within_subject_permuted",
        "B0_s0_t5__DIRECT__real",
        "P0_s0_t5__DIRECT__real",
        "S0_s0_t5__DIRECT__real",
        "B0_s0_t5__DIRECT__within_subject_permuted",
        "P0_s0_t5__DIRECT__within_subject_permuted",
        "C0_s0_t5__DIRECT__within_subject_permuted",
        "S0_s0_t5__DIRECT__within_subject_permuted",
        "B0_s0_t6__DIRECT__real",
        "P0_s0_t6__DIRECT__real",
        "C0_s0_t6__DIRECT__real",
        "S0_s0_t6__DIRECT__real",
        "B0_s0_t6__DIRECT__within_subject_permuted",
        "P0_s0_t6__DIRECT__within_subject_permuted",
        "C0_s0_t6__DIRECT__within_subject_permuted",
        "S0_s0_t6__DIRECT__within_subject_permuted",
        "B0_s0_t7__DIRECT__real",
        "P0_s0_t7__DIRECT__real",
        "C0_s0_t7__DIRECT__real",
        "S0_s0_t7__DIRECT__real",
        "B0_s0_t7__DIRECT__within_subject_permuted",
        "P0_s0_t7__DIRECT__within_subject_permuted",
        "C0_s0_t7__DIRECT__within_subject_permuted",
        "S0_s0_t7__DIRECT__within_subject_permuted",
        "B0_s0_t8__DIRECT__real",
        "P0_s0_t8__DIRECT__real",
        "C0_s0_t8__DIRECT__real",
        "S0_s0_t8__DIRECT__real",
        "B0_s0_t8__DIRECT__within_subject_permuted",
        "P0_s0_t8__DIRECT__within_subject_permuted",
        "C0_s0_t8__DIRECT__within_subject_permuted",
        "S0_s0_t8__DIRECT__within_subject_permuted",
        "B0_s1_t0__DIRECT__real",
        "P0_s1_t0__DIRECT__real",
        "C0_s1_t0__DIRECT__real",
        "S0_s1_t0__DIRECT__real",
        "B0_s1_t0__DIRECT__within_subject_permuted",
        "P0_s1_t0__DIRECT__within_subject_permuted",
        "C0_s1_t0__DIRECT__within_subject_permuted",
        "S0_s1_t0__DIRECT__within_subject_permuted",
        "B0_s1_t1__DIRECT__real",
        "P0_s1_t1__DIRECT__real",
        "C0_s1_t1__DIRECT__real",
        "S0_s1_t1__DIRECT__real",
        "B0_s1_t1__DIRECT__within_subject_permuted",
        "P0_s1_t1__DIRECT__within_subject_permuted",
        "C0_s1_t1__DIRECT__within_subject_permuted",
        "S0_s1_t1__DIRECT__within_subject_permuted",
        "B0_s1_t2__DIRECT__real",
        "P0_s1_t2__DIRECT__real",
        "C0_s1_t2__DIRECT__real",
        "S0_s1_t2__DIRECT__real",
        "B0_s1_t2__DIRECT__within_subject_permuted",
        "P0_s1_t2__DIRECT__within_subject_permuted",
        "C0_s1_t2__DIRECT__within_subject_permuted",
        "S0_s1_t2__DIRECT__within_subject_permuted",
        "B0_s1_t3__DIRECT__real",
        "P0_s1_t3__DIRECT__real",
        "C0_s1_t3__DIRECT__real",
        "S0_s1_t3__DIRECT__real",
        "B0_s1_t3__DIRECT__within_subject_permuted",
        "P0_s1_t3__DIRECT__within_subject_permuted",
        "C0_s1_t3__DIRECT__within_subject_permuted",
        "S0_s1_t3__DIRECT__within_subject_permuted",
        "B0_s1_t4__DIRECT__real",
        "P0_s1_t4__DIRECT__real",
        "C0_s1_t4__DIRECT__real",
        "S0_s1_t4__DIRECT__real",
        "B0_s1_t4__DIRECT__within_subject_permuted",
        "P0_s1_t4__DIRECT__within_subject_permuted",
        "C0_s1_t4__DIRECT__within_subject_permuted",
        "S0_s1_t4__DIRECT__within_subject_permuted",
        "B0_s1_t5__DIRECT__real",
        "P0_s1_t5__DIRECT__real",
        "C0_s1_t5__DIRECT__real",
        "S0_s1_t5__DIRECT__real",
        "B0_s1_t5__DIRECT__within_subject_permuted",
        "P0_s1_t5__DIRECT__within_subject_permuted",
        "C0_s1_t5__DIRECT__within_subject_permuted",
        "S0_s1_t5__DIRECT__within_subject_permuted",
        "B0_s1_t6__DIRECT__real",
        "P0_s1_t6__DIRECT__real",
        "C0_s1_t6__DIRECT__real",
        "S0_s1_t6__DIRECT__real",
        "B0_s1_t6__DIRECT__within_subject_permuted",
        "P0_s1_t6__DIRECT__within_subject_permuted",
        "C0_s1_t6__DIRECT__within_subject_permuted",
        "S0_s1_t6__DIRECT__within_subject_permuted",
        "B0_s1_t7__DIRECT__real",
        "P0_s1_t7__DIRECT__real",
        "C0_s1_t7__DIRECT__real",
        "S0_s1_t7__DIRECT__real",
        "B0_s1_t7__DIRECT__within_subject_permuted",
        "P0_s1_t7__DIRECT__within_subject_permuted",
        "C0_s1_t7__DIRECT__within_subject_permuted",
        "S0_s1_t7__DIRECT__within_subject_permuted",
        "B0_s1_t8__DIRECT__real",
        "P0_s1_t8__DIRECT__real",
        "C0_s1_t8__DIRECT__real",
        "S0_s1_t8__DIRECT__real",
        "B0_s1_t8__DIRECT__within_subject_permuted",
        "P0_s1_t8__DIRECT__within_subject_permuted",
        "C0_s1_t8__DIRECT__within_subject_permuted",
        "S0_s1_t8__DIRECT__within_subject_permuted",
        "C0_s0_t5__DIRECT__real",
        "S0_s0_t5__CROSS__real",
        "C0_s0_t6__CROSS__real",
        "C0_s0_t6__CROSS__within_subject_permuted",
        "C0_s0_t8__CROSS__within_subject_permuted",
        "S0_s0_t8__CROSS__within_subject_permuted",
        "B0_s1_t0__CROSS__real",
        "P0_s1_t0__CROSS__real",
        "C0_s1_t0__CROSS__real",
        "S0_s1_t0__CROSS__real",
        "B0_s1_t0__CROSS__within_subject_permuted",
        "P0_s1_t0__CROSS__within_subject_permuted",
        "C0_s1_t0__CROSS__within_subject_permuted",
        "S0_s1_t0__CROSS__within_subject_permuted",
        "B0_s1_t1__CROSS__real",
        "P0_s1_t1__CROSS__real",
        "C0_s1_t1__CROSS__real",
        "S0_s1_t1__CROSS__real",
        "B0_s1_t1__CROSS__within_subject_permuted",
        "P0_s1_t1__CROSS__within_subject_permuted",
        "S0_s1_t1__CROSS__within_subject_permuted",
        "B0_s1_t2__CROSS__real",
        "P0_s1_t2__CROSS__real",
        "C0_s1_t2__CROSS__real",
        "S0_s1_t2__CROSS__real",
        "B0_s1_t2__CROSS__within_subject_permuted",
        "P0_s1_t2__CROSS__within_subject_permuted",
        "C0_s1_t2__CROSS__within_subject_permuted",
        "S0_s1_t2__CROSS__within_subject_permuted",
        "B0_s1_t3__CROSS__real",
        "P0_s1_t3__CROSS__real",
        "C0_s1_t3__CROSS__real",
        "S0_s1_t3__CROSS__real",
        "B0_s1_t3__CROSS__within_subject_permuted",
        "P0_s1_t3__CROSS__within_subject_permuted",
        "C0_s1_t3__CROSS__within_subject_permuted",
        "S0_s1_t3__CROSS__within_subject_permuted",
        "B0_s1_t4__CROSS__real",
        "P0_s1_t4__CROSS__real",
        "C0_s1_t4__CROSS__real",
        "S0_s1_t4__CROSS__real",
        "B0_s1_t4__CROSS__within_subject_permuted",
        "P0_s1_t4__CROSS__within_subject_permuted",
        "C0_s1_t4__CROSS__within_subject_permuted",
        "S0_s1_t4__CROSS__within_subject_permuted",
        "B0_s1_t5__CROSS__real",
        "P0_s1_t5__CROSS__real",
        "C0_s1_t5__CROSS__real",
        "S0_s1_t5__CROSS__real",
        "B0_s1_t5__CROSS__within_subject_permuted",
        "P0_s1_t5__CROSS__within_subject_permuted",
        "C0_s1_t5__CROSS__within_subject_permuted",
        "S0_s1_t5__CROSS__within_subject_permuted",
        "B0_s1_t6__CROSS__real",
        "P0_s1_t6__CROSS__real",
        "C0_s1_t6__CROSS__real",
        "S0_s1_t6__CROSS__real",
        "B0_s1_t6__CROSS__within_subject_permuted",
        "P0_s1_t6__CROSS__within_subject_permuted",
        "C0_s1_t6__CROSS__within_subject_permuted",
        "S0_s1_t6__CROSS__within_subject_permuted",
        "B0_s1_t7__CROSS__real",
        "P0_s1_t7__CROSS__real",
        "C0_s1_t7__CROSS__real",
        "S0_s1_t7__CROSS__real",
        "B0_s1_t7__CROSS__within_subject_permuted",
        "P0_s1_t7__CROSS__within_subject_permuted",
        "C0_s1_t7__CROSS__within_subject_permuted",
        "S0_s1_t7__CROSS__within_subject_permuted",
        "B0_s1_t8__CROSS__real",
        "P0_s1_t8__CROSS__real",
        "C0_s1_t8__CROSS__real",
        "S0_s1_t8__CROSS__real",
        "B0_s1_t8__CROSS__within_subject_permuted",
        "P0_s1_t8__CROSS__within_subject_permuted",
        "C0_s1_t8__CROSS__within_subject_permuted",
        "S0_s1_t8__CROSS__within_subject_permuted",
        "C0_s1_t1__CROSS__within_subject_permuted",
        "S0_s0_t7__CROSS__within_subject_permuted"
      ],
      "reused_task_ids": [
        "B0_s0_t0__CROSS__real",
        "B0_s0_t0__CROSS__within_subject_permuted",
        "B0_s0_t0__DIRECT__real",
        "B0_s0_t0__DIRECT__within_subject_permuted",
        "B0_s0_t0__SELF__real",
        "B0_s0_t0__SELF__within_subject_permuted",
        "B0_s0_t1__CROSS__real",
        "B0_s0_t1__CROSS__within_subject_permuted",
        "B0_s0_t1__DIRECT__real",
        "B0_s0_t1__DIRECT__within_subject_permuted",
        "B0_s0_t1__SELF__real",
        "B0_s0_t2__CROSS__real",
        "B0_s0_t2__CROSS__within_subject_permuted",
        "B0_s0_t2__DIRECT__within_subject_permuted",
        "B0_s0_t3__CROSS__real",
        "B0_s0_t3__DIRECT__real",
        "B0_s0_t3__DIRECT__within_subject_permuted",
        "B0_s0_t4__CROSS__real",
        "B0_s0_t4__CROSS__within_subject_permuted",
        "B0_s0_t4__DIRECT__real",
        "B0_s0_t4__DIRECT__within_subject_permuted",
        "B0_s0_t5__CROSS__real",
        "B0_s0_t5__CROSS__within_subject_permuted",
        "B0_s0_t6__CROSS__real",
        "B0_s0_t6__CROSS__within_subject_permuted",
        "B0_s0_t7__CROSS__real",
        "B0_s0_t7__CROSS__within_subject_permuted",
        "B0_s0_t8__CROSS__real",
        "B0_s0_t8__CROSS__within_subject_permuted",
        "C0_s0_t0__CROSS__real",
        "C0_s0_t0__CROSS__within_subject_permuted",
        "C0_s0_t0__DIRECT__real",
        "C0_s0_t0__DIRECT__within_subject_permuted",
        "C0_s0_t0__SELF__real",
        "C0_s0_t0__SELF__within_subject_permuted",
        "C0_s0_t1__CROSS__real",
        "C0_s0_t1__CROSS__within_subject_permuted",
        "C0_s0_t1__DIRECT__real",
        "C0_s0_t1__DIRECT__within_subject_permuted",
        "C0_s0_t2__CROSS__real",
        "C0_s0_t2__CROSS__within_subject_permuted",
        "C0_s0_t2__DIRECT__real",
        "C0_s0_t3__CROSS__real",
        "C0_s0_t3__CROSS__within_subject_permuted",
        "C0_s0_t3__DIRECT__real",
        "C0_s0_t3__DIRECT__within_subject_permuted",
        "C0_s0_t4__CROSS__real",
        "C0_s0_t4__DIRECT__real",
        "C0_s0_t4__DIRECT__within_subject_permuted",
        "C0_s0_t5__CROSS__real",
        "C0_s0_t5__CROSS__within_subject_permuted",
        "C0_s0_t7__CROSS__real",
        "C0_s0_t7__CROSS__within_subject_permuted",
        "C0_s0_t8__CROSS__real",
        "P0_s0_t0__CROSS__real",
        "P0_s0_t0__CROSS__within_subject_permuted",
        "P0_s0_t0__DIRECT__within_subject_permuted",
        "P0_s0_t0__SELF__within_subject_permuted",
        "P0_s0_t1__CROSS__real",
        "P0_s0_t1__CROSS__within_subject_permuted",
        "P0_s0_t1__DIRECT__real",
        "P0_s0_t1__DIRECT__within_subject_permuted",
        "P0_s0_t1__SELF__within_subject_permuted",
        "P0_s0_t2__CROSS__real",
        "P0_s0_t2__CROSS__within_subject_permuted",
        "P0_s0_t2__DIRECT__real",
        "P0_s0_t2__DIRECT__within_subject_permuted",
        "P0_s0_t3__CROSS__real",
        "P0_s0_t3__DIRECT__real",
        "P0_s0_t3__DIRECT__within_subject_permuted",
        "P0_s0_t4__CROSS__real",
        "P0_s0_t4__CROSS__within_subject_permuted",
        "P0_s0_t4__DIRECT__real",
        "P0_s0_t4__DIRECT__within_subject_permuted",
        "P0_s0_t5__CROSS__real",
        "P0_s0_t5__CROSS__within_subject_permuted",
        "P0_s0_t6__CROSS__real",
        "P0_s0_t6__CROSS__within_subject_permuted",
        "P0_s0_t7__CROSS__real",
        "P0_s0_t7__CROSS__within_subject_permuted",
        "P0_s0_t8__CROSS__real",
        "P0_s0_t8__CROSS__within_subject_permuted",
        "S0_s0_t0__CROSS__real",
        "S0_s0_t0__CROSS__within_subject_permuted",
        "S0_s0_t0__DIRECT__real",
        "S0_s0_t0__DIRECT__within_subject_permuted",
        "S0_s0_t0__SELF__within_subject_permuted",
        "S0_s0_t1__CROSS__real",
        "S0_s0_t1__CROSS__within_subject_permuted",
        "S0_s0_t1__DIRECT__real",
        "S0_s0_t1__DIRECT__within_subject_permuted",
        "S0_s0_t1__SELF__real",
        "S0_s0_t2__CROSS__real",
        "S0_s0_t2__CROSS__within_subject_permuted",
        "S0_s0_t2__DIRECT__real",
        "S0_s0_t2__DIRECT__within_subject_permuted",
        "S0_s0_t3__CROSS__real",
        "S0_s0_t3__CROSS__within_subject_permuted",
        "S0_s0_t3__DIRECT__real",
        "S0_s0_t3__DIRECT__within_subject_permuted",
        "S0_s0_t4__CROSS__real",
        "S0_s0_t4__CROSS__within_subject_permuted",
        "S0_s0_t4__DIRECT__real",
        "S0_s0_t4__DIRECT__within_subject_permuted",
        "S0_s0_t5__CROSS__within_subject_permuted",
        "S0_s0_t6__CROSS__real",
        "S0_s0_t6__CROSS__within_subject_permuted",
        "S0_s0_t7__CROSS__real",
        "S0_s0_t8__CROSS__real"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair2/SOURCE_REUSE_MANIFEST.json",
        "sha256": "36ef5b973230cf11bb82779244c3b99e7b3b32930271ed7fe5a5cc78bfdc52b5"
      }
    },
    {
      "attempt_class": "explicit_fut_capacity_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair3/AUTHORIZATION.md",
      "campaign_id": "dsainet-fut-v0.1-20260924",
      "failed_run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-24_dsainet_fut_v0_1_repair2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 5.185,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 433,
        "recorded_at": "2026-09-24T06:21:57.162734+00:00",
        "round_id": "dsa-fut-v0.1-repair2",
        "run_prefix": "2026-09-24_dsainet_fut_v0_1_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T06:22:32.860792+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T06:22:34.408878+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T06:22:55.986257+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c0079193203e370a4c3534751d660f4c16f43a4373e42bc771172b46998085e3",
                "execution_seconds": 17.31287980079651,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-24_dsainet_fut_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.31287980079651
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T06:24:17.294311+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c0079193203e370a4c3534751d660f4c16f43a4373e42bc771172b46998085e3",
                "execution_seconds": 98.61843156814575,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_dsainet_fut_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-24_dsainet_fut_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 98.61843156814575
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-24T13:52:11.524544+00:00",
      "rerun_task_ids": [
        "P0_s0_t5__DIRECT__real",
        "B0_s0_t5__DIRECT__within_subject_permuted",
        "S0_s0_t6__DIRECT__real",
        "P0_s0_t5__DIRECT__within_subject_permuted",
        "C0_s0_t6__DIRECT__real",
        "B0_s0_t6__DIRECT__real",
        "S0_s0_t6__DIRECT__within_subject_permuted",
        "P0_s0_t6__DIRECT__real",
        "C0_s0_t6__DIRECT__within_subject_permuted",
        "B0_s0_t6__DIRECT__within_subject_permuted",
        "S0_s0_t7__DIRECT__real",
        "P0_s0_t6__DIRECT__within_subject_permuted",
        "C0_s0_t7__DIRECT__real",
        "B0_s0_t7__DIRECT__real",
        "S0_s0_t7__DIRECT__within_subject_permuted",
        "P0_s0_t7__DIRECT__real",
        "C0_s0_t7__DIRECT__within_subject_permuted",
        "B0_s0_t7__DIRECT__within_subject_permuted",
        "S0_s0_t8__DIRECT__real",
        "P0_s0_t7__DIRECT__within_subject_permuted",
        "C0_s0_t8__DIRECT__real",
        "B0_s0_t8__DIRECT__real",
        "S0_s0_t8__DIRECT__within_subject_permuted",
        "P0_s0_t8__DIRECT__real",
        "C0_s0_t8__DIRECT__within_subject_permuted",
        "B0_s0_t8__DIRECT__within_subject_permuted",
        "S0_s1_t0__DIRECT__real",
        "P0_s0_t8__DIRECT__within_subject_permuted",
        "C0_s1_t0__DIRECT__real",
        "B0_s1_t0__DIRECT__real",
        "S0_s1_t0__DIRECT__within_subject_permuted",
        "P0_s1_t0__DIRECT__real",
        "C0_s1_t0__DIRECT__within_subject_permuted",
        "B0_s1_t0__DIRECT__within_subject_permuted",
        "S0_s1_t1__DIRECT__real",
        "P0_s1_t0__DIRECT__within_subject_permuted",
        "C0_s1_t1__DIRECT__real",
        "B0_s1_t1__DIRECT__real",
        "S0_s1_t1__DIRECT__within_subject_permuted",
        "P0_s1_t1__DIRECT__real",
        "C0_s1_t1__DIRECT__within_subject_permuted",
        "B0_s1_t1__DIRECT__within_subject_permuted",
        "S0_s1_t2__DIRECT__real",
        "P0_s1_t1__DIRECT__within_subject_permuted",
        "C0_s1_t2__DIRECT__real",
        "B0_s1_t2__DIRECT__real",
        "S0_s1_t2__DIRECT__within_subject_permuted",
        "P0_s1_t2__DIRECT__real",
        "C0_s1_t2__DIRECT__within_subject_permuted",
        "B0_s1_t2__DIRECT__within_subject_permuted",
        "S0_s1_t3__DIRECT__real",
        "P0_s1_t2__DIRECT__within_subject_permuted",
        "C0_s1_t3__DIRECT__real",
        "B0_s1_t3__DIRECT__real",
        "S0_s1_t3__DIRECT__within_subject_permuted",
        "P0_s1_t3__DIRECT__real",
        "C0_s1_t3__DIRECT__within_subject_permuted",
        "B0_s1_t3__DIRECT__within_subject_permuted",
        "S0_s1_t4__DIRECT__real",
        "P0_s1_t3__DIRECT__within_subject_permuted",
        "C0_s1_t4__DIRECT__real",
        "B0_s1_t4__DIRECT__real",
        "S0_s1_t4__DIRECT__within_subject_permuted",
        "P0_s1_t4__DIRECT__real",
        "C0_s1_t4__DIRECT__within_subject_permuted",
        "B0_s1_t4__DIRECT__within_subject_permuted",
        "S0_s1_t5__DIRECT__real",
        "P0_s1_t4__DIRECT__within_subject_permuted",
        "C0_s1_t5__DIRECT__real",
        "B0_s1_t5__DIRECT__real",
        "S0_s1_t5__DIRECT__within_subject_permuted",
        "P0_s1_t5__DIRECT__real",
        "C0_s1_t5__DIRECT__within_subject_permuted",
        "B0_s1_t5__DIRECT__within_subject_permuted",
        "S0_s1_t6__DIRECT__real",
        "P0_s1_t5__DIRECT__within_subject_permuted",
        "C0_s1_t6__DIRECT__real",
        "B0_s1_t6__DIRECT__real",
        "S0_s1_t6__DIRECT__within_subject_permuted",
        "P0_s1_t6__DIRECT__real",
        "C0_s1_t6__DIRECT__within_subject_permuted",
        "B0_s1_t6__DIRECT__within_subject_permuted",
        "C0_s1_t7__DIRECT__real",
        "B0_s1_t7__DIRECT__real",
        "S0_s1_t7__DIRECT__within_subject_permuted",
        "P0_s1_t7__DIRECT__real",
        "C0_s1_t7__DIRECT__within_subject_permuted",
        "B0_s1_t7__DIRECT__within_subject_permuted",
        "S0_s1_t8__DIRECT__real",
        "P0_s1_t7__DIRECT__within_subject_permuted",
        "C0_s1_t8__DIRECT__real",
        "B0_s1_t8__DIRECT__real",
        "S0_s1_t8__DIRECT__within_subject_permuted",
        "P0_s1_t8__DIRECT__real",
        "C0_s1_t8__DIRECT__within_subject_permuted",
        "B0_s1_t8__DIRECT__within_subject_permuted",
        "P0_s1_t8__DIRECT__within_subject_permuted",
        "C0_s0_t5__DIRECT__real",
        "C0_s0_t5__DIRECT__within_subject_permuted"
      ],
      "reused_task_ids": [
        "B0_s0_t0__CROSS__real",
        "B0_s0_t0__CROSS__within_subject_permuted",
        "B0_s0_t0__DIRECT__real",
        "B0_s0_t0__DIRECT__within_subject_permuted",
        "B0_s0_t0__SELF__real",
        "B0_s0_t0__SELF__within_subject_permuted",
        "B0_s0_t1__CROSS__real",
        "B0_s0_t1__CROSS__within_subject_permuted",
        "B0_s0_t1__DIRECT__real",
        "B0_s0_t1__DIRECT__within_subject_permuted",
        "B0_s0_t1__SELF__real",
        "B0_s0_t1__SELF__within_subject_permuted",
        "B0_s0_t2__CROSS__real",
        "B0_s0_t2__CROSS__within_subject_permuted",
        "B0_s0_t2__DIRECT__real",
        "B0_s0_t2__DIRECT__within_subject_permuted",
        "B0_s0_t2__SELF__real",
        "B0_s0_t2__SELF__within_subject_permuted",
        "B0_s0_t3__CROSS__real",
        "B0_s0_t3__CROSS__within_subject_permuted",
        "B0_s0_t3__DIRECT__real",
        "B0_s0_t3__DIRECT__within_subject_permuted",
        "B0_s0_t3__SELF__real",
        "B0_s0_t3__SELF__within_subject_permuted",
        "B0_s0_t4__CROSS__real",
        "B0_s0_t4__CROSS__within_subject_permuted",
        "B0_s0_t4__DIRECT__real",
        "B0_s0_t4__DIRECT__within_subject_permuted",
        "B0_s0_t4__SELF__real",
        "B0_s0_t4__SELF__within_subject_permuted",
        "B0_s0_t5__CROSS__real",
        "B0_s0_t5__CROSS__within_subject_permuted",
        "B0_s0_t5__DIRECT__real",
        "B0_s0_t5__SELF__real",
        "B0_s0_t5__SELF__within_subject_permuted",
        "B0_s0_t6__CROSS__real",
        "B0_s0_t6__CROSS__within_subject_permuted",
        "B0_s0_t6__SELF__real",
        "B0_s0_t6__SELF__within_subject_permuted",
        "B0_s0_t7__CROSS__real",
        "B0_s0_t7__CROSS__within_subject_permuted",
        "B0_s0_t7__SELF__real",
        "B0_s0_t7__SELF__within_subject_permuted",
        "B0_s0_t8__CROSS__real",
        "B0_s0_t8__CROSS__within_subject_permuted",
        "B0_s0_t8__SELF__real",
        "B0_s0_t8__SELF__within_subject_permuted",
        "B0_s1_t0__CROSS__real",
        "B0_s1_t0__CROSS__within_subject_permuted",
        "B0_s1_t0__SELF__real",
        "B0_s1_t0__SELF__within_subject_permuted",
        "B0_s1_t1__CROSS__real",
        "B0_s1_t1__CROSS__within_subject_permuted",
        "B0_s1_t1__SELF__real",
        "B0_s1_t1__SELF__within_subject_permuted",
        "B0_s1_t2__CROSS__real",
        "B0_s1_t2__CROSS__within_subject_permuted",
        "B0_s1_t2__SELF__real",
        "B0_s1_t2__SELF__within_subject_permuted",
        "B0_s1_t3__CROSS__real",
        "B0_s1_t3__CROSS__within_subject_permuted",
        "B0_s1_t3__SELF__real",
        "B0_s1_t3__SELF__within_subject_permuted",
        "B0_s1_t4__CROSS__real",
        "B0_s1_t4__CROSS__within_subject_permuted",
        "B0_s1_t4__SELF__real",
        "B0_s1_t4__SELF__within_subject_permuted",
        "B0_s1_t5__CROSS__real",
        "B0_s1_t5__CROSS__within_subject_permuted",
        "B0_s1_t5__SELF__real",
        "B0_s1_t5__SELF__within_subject_permuted",
        "B0_s1_t6__CROSS__real",
        "B0_s1_t6__CROSS__within_subject_permuted",
        "B0_s1_t6__SELF__real",
        "B0_s1_t6__SELF__within_subject_permuted",
        "B0_s1_t7__CROSS__real",
        "B0_s1_t7__CROSS__within_subject_permuted",
        "B0_s1_t7__SELF__real",
        "B0_s1_t7__SELF__within_subject_permuted",
        "B0_s1_t8__CROSS__real",
        "B0_s1_t8__CROSS__within_subject_permuted",
        "B0_s1_t8__SELF__real",
        "B0_s1_t8__SELF__within_subject_permuted",
        "C0_s0_t0__CROSS__real",
        "C0_s0_t0__CROSS__within_subject_permuted",
        "C0_s0_t0__DIRECT__real",
        "C0_s0_t0__DIRECT__within_subject_permuted",
        "C0_s0_t0__SELF__real",
        "C0_s0_t0__SELF__within_subject_permuted",
        "C0_s0_t1__CROSS__real",
        "C0_s0_t1__CROSS__within_subject_permuted",
        "C0_s0_t1__DIRECT__real",
        "C0_s0_t1__DIRECT__within_subject_permuted",
        "C0_s0_t1__SELF__real",
        "C0_s0_t1__SELF__within_subject_permuted",
        "C0_s0_t2__CROSS__real",
        "C0_s0_t2__CROSS__within_subject_permuted",
        "C0_s0_t2__DIRECT__real",
        "C0_s0_t2__DIRECT__within_subject_permuted",
        "C0_s0_t2__SELF__real",
        "C0_s0_t2__SELF__within_subject_permuted",
        "C0_s0_t3__CROSS__real",
        "C0_s0_t3__CROSS__within_subject_permuted",
        "C0_s0_t3__DIRECT__real",
        "C0_s0_t3__DIRECT__within_subject_permuted",
        "C0_s0_t3__SELF__real",
        "C0_s0_t3__SELF__within_subject_permuted",
        "C0_s0_t4__CROSS__real",
        "C0_s0_t4__CROSS__within_subject_permuted",
        "C0_s0_t4__DIRECT__real",
        "C0_s0_t4__DIRECT__within_subject_permuted",
        "C0_s0_t4__SELF__real",
        "C0_s0_t4__SELF__within_subject_permuted",
        "C0_s0_t5__CROSS__real",
        "C0_s0_t5__CROSS__within_subject_permuted",
        "C0_s0_t5__SELF__real",
        "C0_s0_t5__SELF__within_subject_permuted",
        "C0_s0_t6__CROSS__real",
        "C0_s0_t6__CROSS__within_subject_permuted",
        "C0_s0_t6__SELF__real",
        "C0_s0_t6__SELF__within_subject_permuted",
        "C0_s0_t7__CROSS__real",
        "C0_s0_t7__CROSS__within_subject_permuted",
        "C0_s0_t7__SELF__real",
        "C0_s0_t7__SELF__within_subject_permuted",
        "C0_s0_t8__CROSS__real",
        "C0_s0_t8__CROSS__within_subject_permuted",
        "C0_s0_t8__SELF__real",
        "C0_s0_t8__SELF__within_subject_permuted",
        "C0_s1_t0__CROSS__real",
        "C0_s1_t0__CROSS__within_subject_permuted",
        "C0_s1_t0__SELF__real",
        "C0_s1_t0__SELF__within_subject_permuted",
        "C0_s1_t1__CROSS__real",
        "C0_s1_t1__CROSS__within_subject_permuted",
        "C0_s1_t1__SELF__real",
        "C0_s1_t1__SELF__within_subject_permuted",
        "C0_s1_t2__CROSS__real",
        "C0_s1_t2__CROSS__within_subject_permuted",
        "C0_s1_t2__SELF__real",
        "C0_s1_t2__SELF__within_subject_permuted",
        "C0_s1_t3__CROSS__real",
        "C0_s1_t3__CROSS__within_subject_permuted",
        "C0_s1_t3__SELF__real",
        "C0_s1_t3__SELF__within_subject_permuted",
        "C0_s1_t4__CROSS__real",
        "C0_s1_t4__CROSS__within_subject_permuted",
        "C0_s1_t4__SELF__real",
        "C0_s1_t4__SELF__within_subject_permuted",
        "C0_s1_t5__CROSS__real",
        "C0_s1_t5__CROSS__within_subject_permuted",
        "C0_s1_t5__SELF__real",
        "C0_s1_t5__SELF__within_subject_permuted",
        "C0_s1_t6__CROSS__real",
        "C0_s1_t6__CROSS__within_subject_permuted",
        "C0_s1_t6__SELF__real",
        "C0_s1_t6__SELF__within_subject_permuted",
        "C0_s1_t7__CROSS__real",
        "C0_s1_t7__CROSS__within_subject_permuted",
        "C0_s1_t7__SELF__real",
        "C0_s1_t7__SELF__within_subject_permuted",
        "C0_s1_t8__CROSS__real",
        "C0_s1_t8__CROSS__within_subject_permuted",
        "C0_s1_t8__SELF__real",
        "C0_s1_t8__SELF__within_subject_permuted",
        "P0_s0_t0__CROSS__real",
        "P0_s0_t0__CROSS__within_subject_permuted",
        "P0_s0_t0__DIRECT__real",
        "P0_s0_t0__DIRECT__within_subject_permuted",
        "P0_s0_t0__SELF__real",
        "P0_s0_t0__SELF__within_subject_permuted",
        "P0_s0_t1__CROSS__real",
        "P0_s0_t1__CROSS__within_subject_permuted",
        "P0_s0_t1__DIRECT__real",
        "P0_s0_t1__DIRECT__within_subject_permuted",
        "P0_s0_t1__SELF__real",
        "P0_s0_t1__SELF__within_subject_permuted",
        "P0_s0_t2__CROSS__real",
        "P0_s0_t2__CROSS__within_subject_permuted",
        "P0_s0_t2__DIRECT__real",
        "P0_s0_t2__DIRECT__within_subject_permuted",
        "P0_s0_t2__SELF__real",
        "P0_s0_t2__SELF__within_subject_permuted",
        "P0_s0_t3__CROSS__real",
        "P0_s0_t3__CROSS__within_subject_permuted",
        "P0_s0_t3__DIRECT__real",
        "P0_s0_t3__DIRECT__within_subject_permuted",
        "P0_s0_t3__SELF__real",
        "P0_s0_t3__SELF__within_subject_permuted",
        "P0_s0_t4__CROSS__real",
        "P0_s0_t4__CROSS__within_subject_permuted",
        "P0_s0_t4__DIRECT__real",
        "P0_s0_t4__DIRECT__within_subject_permuted",
        "P0_s0_t4__SELF__real",
        "P0_s0_t4__SELF__within_subject_permuted",
        "P0_s0_t5__CROSS__real",
        "P0_s0_t5__CROSS__within_subject_permuted",
        "P0_s0_t5__SELF__real",
        "P0_s0_t5__SELF__within_subject_permuted",
        "P0_s0_t6__CROSS__real",
        "P0_s0_t6__CROSS__within_subject_permuted",
        "P0_s0_t6__SELF__real",
        "P0_s0_t6__SELF__within_subject_permuted",
        "P0_s0_t7__CROSS__real",
        "P0_s0_t7__CROSS__within_subject_permuted",
        "P0_s0_t7__SELF__real",
        "P0_s0_t7__SELF__within_subject_permuted",
        "P0_s0_t8__CROSS__real",
        "P0_s0_t8__CROSS__within_subject_permuted",
        "P0_s0_t8__SELF__real",
        "P0_s0_t8__SELF__within_subject_permuted",
        "P0_s1_t0__CROSS__real",
        "P0_s1_t0__CROSS__within_subject_permuted",
        "P0_s1_t0__SELF__real",
        "P0_s1_t0__SELF__within_subject_permuted",
        "P0_s1_t1__CROSS__real",
        "P0_s1_t1__CROSS__within_subject_permuted",
        "P0_s1_t1__SELF__real",
        "P0_s1_t1__SELF__within_subject_permuted",
        "P0_s1_t2__CROSS__real",
        "P0_s1_t2__CROSS__within_subject_permuted",
        "P0_s1_t2__SELF__real",
        "P0_s1_t2__SELF__within_subject_permuted",
        "P0_s1_t3__CROSS__real",
        "P0_s1_t3__CROSS__within_subject_permuted",
        "P0_s1_t3__SELF__real",
        "P0_s1_t3__SELF__within_subject_permuted",
        "P0_s1_t4__CROSS__real",
        "P0_s1_t4__CROSS__within_subject_permuted",
        "P0_s1_t4__SELF__real",
        "P0_s1_t4__SELF__within_subject_permuted",
        "P0_s1_t5__CROSS__real",
        "P0_s1_t5__CROSS__within_subject_permuted",
        "P0_s1_t5__SELF__real",
        "P0_s1_t5__SELF__within_subject_permuted",
        "P0_s1_t6__CROSS__real",
        "P0_s1_t6__CROSS__within_subject_permuted",
        "P0_s1_t6__DIRECT__within_subject_permuted",
        "P0_s1_t6__SELF__real",
        "P0_s1_t6__SELF__within_subject_permuted",
        "P0_s1_t7__CROSS__real",
        "P0_s1_t7__CROSS__within_subject_permuted",
        "P0_s1_t7__SELF__real",
        "P0_s1_t7__SELF__within_subject_permuted",
        "P0_s1_t8__CROSS__real",
        "P0_s1_t8__CROSS__within_subject_permuted",
        "P0_s1_t8__SELF__real",
        "P0_s1_t8__SELF__within_subject_permuted",
        "S0_s0_t0__CROSS__real",
        "S0_s0_t0__CROSS__within_subject_permuted",
        "S0_s0_t0__DIRECT__real",
        "S0_s0_t0__DIRECT__within_subject_permuted",
        "S0_s0_t0__SELF__real",
        "S0_s0_t0__SELF__within_subject_permuted",
        "S0_s0_t1__CROSS__real",
        "S0_s0_t1__CROSS__within_subject_permuted",
        "S0_s0_t1__DIRECT__real",
        "S0_s0_t1__DIRECT__within_subject_permuted",
        "S0_s0_t1__SELF__real",
        "S0_s0_t1__SELF__within_subject_permuted",
        "S0_s0_t2__CROSS__real",
        "S0_s0_t2__CROSS__within_subject_permuted",
        "S0_s0_t2__DIRECT__real",
        "S0_s0_t2__DIRECT__within_subject_permuted",
        "S0_s0_t2__SELF__real",
        "S0_s0_t2__SELF__within_subject_permuted",
        "S0_s0_t3__CROSS__real",
        "S0_s0_t3__CROSS__within_subject_permuted",
        "S0_s0_t3__DIRECT__real",
        "S0_s0_t3__DIRECT__within_subject_permuted",
        "S0_s0_t3__SELF__real",
        "S0_s0_t3__SELF__within_subject_permuted",
        "S0_s0_t4__CROSS__real",
        "S0_s0_t4__CROSS__within_subject_permuted",
        "S0_s0_t4__DIRECT__real",
        "S0_s0_t4__DIRECT__within_subject_permuted",
        "S0_s0_t4__SELF__real",
        "S0_s0_t4__SELF__within_subject_permuted",
        "S0_s0_t5__CROSS__real",
        "S0_s0_t5__CROSS__within_subject_permuted",
        "S0_s0_t5__DIRECT__real",
        "S0_s0_t5__DIRECT__within_subject_permuted",
        "S0_s0_t5__SELF__real",
        "S0_s0_t5__SELF__within_subject_permuted",
        "S0_s0_t6__CROSS__real",
        "S0_s0_t6__CROSS__within_subject_permuted",
        "S0_s0_t6__SELF__real",
        "S0_s0_t6__SELF__within_subject_permuted",
        "S0_s0_t7__CROSS__real",
        "S0_s0_t7__CROSS__within_subject_permuted",
        "S0_s0_t7__SELF__real",
        "S0_s0_t7__SELF__within_subject_permuted",
        "S0_s0_t8__CROSS__real",
        "S0_s0_t8__CROSS__within_subject_permuted",
        "S0_s0_t8__SELF__real",
        "S0_s0_t8__SELF__within_subject_permuted",
        "S0_s1_t0__CROSS__real",
        "S0_s1_t0__CROSS__within_subject_permuted",
        "S0_s1_t0__SELF__real",
        "S0_s1_t0__SELF__within_subject_permuted",
        "S0_s1_t1__CROSS__real",
        "S0_s1_t1__CROSS__within_subject_permuted",
        "S0_s1_t1__SELF__real",
        "S0_s1_t1__SELF__within_subject_permuted",
        "S0_s1_t2__CROSS__real",
        "S0_s1_t2__CROSS__within_subject_permuted",
        "S0_s1_t2__SELF__real",
        "S0_s1_t2__SELF__within_subject_permuted",
        "S0_s1_t3__CROSS__real",
        "S0_s1_t3__CROSS__within_subject_permuted",
        "S0_s1_t3__SELF__real",
        "S0_s1_t3__SELF__within_subject_permuted",
        "S0_s1_t4__CROSS__real",
        "S0_s1_t4__CROSS__within_subject_permuted",
        "S0_s1_t4__SELF__real",
        "S0_s1_t4__SELF__within_subject_permuted",
        "S0_s1_t5__CROSS__real",
        "S0_s1_t5__CROSS__within_subject_permuted",
        "S0_s1_t5__SELF__real",
        "S0_s1_t5__SELF__within_subject_permuted",
        "S0_s1_t6__CROSS__real",
        "S0_s1_t6__CROSS__within_subject_permuted",
        "S0_s1_t6__SELF__real",
        "S0_s1_t6__SELF__within_subject_permuted",
        "S0_s1_t7__CROSS__real",
        "S0_s1_t7__CROSS__within_subject_permuted",
        "S0_s1_t7__DIRECT__real",
        "S0_s1_t7__SELF__real",
        "S0_s1_t7__SELF__within_subject_permuted",
        "S0_s1_t8__CROSS__real",
        "S0_s1_t8__CROSS__within_subject_permuted",
        "S0_s1_t8__SELF__real",
        "S0_s1_t8__SELF__within_subject_permuted"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair3/SOURCE_REUSE_MANIFEST.json",
        "sha256": "64b6ba170687cedfd18a96d7ef4490a44f8e8477b120214475bfe683a6dc2e2d"
      }
    },
    {
      "attempt_class": "explicit_fut_capacity_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair4/AUTHORIZATION.md",
      "campaign_id": "dsainet-fut-v0.1-20260924",
      "failed_run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-24_dsainet_fut_v0_1_repair3-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.691,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 433,
        "recorded_at": "2026-09-24T13:52:31.445065+00:00",
        "round_id": "dsa-fut-v0.1-repair3",
        "run_prefix": "2026-09-24_dsainet_fut_v0_1_repair3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T13:53:38.266522+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T13:53:42.811145+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T13:54:55.458657+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "caae28a866833a762a1bc617fc95d08cd7e44e9f820a2cb761d04b4b6d3e7dd6",
                "execution_seconds": 68.8112382888794,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1",
                "transaction_id": "2026-09-24_dsainet_fut_v0_1_repair3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 68.8112382888794
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T18:42:19.809633+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "caae28a866833a762a1bc617fc95d08cd7e44e9f820a2cb761d04b4b6d3e7dd6",
                "execution_seconds": 3117.924150466919,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-24_dsainet_fut_v0_1_repair3-full-w1",
                "transaction_id": "2026-09-24_dsainet_fut_v0_1_repair3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3117.924150466919
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-24T18:49:46.927158+00:00",
      "rerun_task_ids": [
        "B0_s1_t1__DIRECT__real",
        "B0_s1_t1__DIRECT__within_subject_permuted",
        "B0_s1_t2__DIRECT__real",
        "B0_s1_t2__DIRECT__within_subject_permuted",
        "B0_s1_t3__DIRECT__real",
        "B0_s1_t3__DIRECT__within_subject_permuted",
        "B0_s1_t4__DIRECT__real",
        "B0_s1_t4__DIRECT__within_subject_permuted",
        "B0_s1_t5__DIRECT__real",
        "B0_s1_t5__DIRECT__within_subject_permuted",
        "B0_s1_t6__DIRECT__real",
        "B0_s1_t6__DIRECT__within_subject_permuted",
        "B0_s1_t7__DIRECT__real",
        "B0_s1_t7__DIRECT__within_subject_permuted",
        "B0_s1_t8__DIRECT__real",
        "B0_s1_t8__DIRECT__within_subject_permuted",
        "C0_s0_t5__DIRECT__real",
        "C0_s0_t5__DIRECT__within_subject_permuted",
        "C0_s1_t0__DIRECT__within_subject_permuted",
        "C0_s1_t1__DIRECT__real",
        "C0_s1_t1__DIRECT__within_subject_permuted",
        "C0_s1_t2__DIRECT__real",
        "C0_s1_t2__DIRECT__within_subject_permuted",
        "C0_s1_t3__DIRECT__real",
        "C0_s1_t3__DIRECT__within_subject_permuted",
        "C0_s1_t4__DIRECT__real",
        "C0_s1_t4__DIRECT__within_subject_permuted",
        "C0_s1_t5__DIRECT__real",
        "C0_s1_t5__DIRECT__within_subject_permuted",
        "C0_s1_t6__DIRECT__real",
        "C0_s1_t6__DIRECT__within_subject_permuted",
        "C0_s1_t7__DIRECT__real",
        "C0_s1_t7__DIRECT__within_subject_permuted",
        "C0_s1_t8__DIRECT__real",
        "C0_s1_t8__DIRECT__within_subject_permuted",
        "P0_s1_t0__DIRECT__within_subject_permuted",
        "P0_s1_t1__DIRECT__real",
        "P0_s1_t2__DIRECT__real",
        "P0_s1_t2__DIRECT__within_subject_permuted",
        "P0_s1_t3__DIRECT__real",
        "P0_s1_t3__DIRECT__within_subject_permuted",
        "P0_s1_t4__DIRECT__real",
        "P0_s1_t4__DIRECT__within_subject_permuted",
        "P0_s1_t5__DIRECT__real",
        "P0_s1_t5__DIRECT__within_subject_permuted",
        "P0_s1_t6__DIRECT__real",
        "P0_s1_t7__DIRECT__real",
        "P0_s1_t7__DIRECT__within_subject_permuted",
        "P0_s1_t8__DIRECT__real",
        "P0_s1_t8__DIRECT__within_subject_permuted",
        "S0_s1_t1__DIRECT__real",
        "S0_s1_t1__DIRECT__within_subject_permuted",
        "S0_s1_t2__DIRECT__real",
        "S0_s1_t2__DIRECT__within_subject_permuted",
        "S0_s1_t3__DIRECT__real",
        "S0_s1_t3__DIRECT__within_subject_permuted",
        "S0_s1_t4__DIRECT__real",
        "S0_s1_t4__DIRECT__within_subject_permuted",
        "S0_s1_t5__DIRECT__real",
        "S0_s1_t5__DIRECT__within_subject_permuted",
        "S0_s1_t6__DIRECT__real",
        "S0_s1_t6__DIRECT__within_subject_permuted",
        "S0_s1_t7__DIRECT__within_subject_permuted",
        "S0_s1_t8__DIRECT__real",
        "S0_s1_t8__DIRECT__within_subject_permuted"
      ],
      "reused_task_ids": [
        "B0_s0_t0__CROSS__real",
        "B0_s0_t0__CROSS__within_subject_permuted",
        "B0_s0_t0__DIRECT__real",
        "B0_s0_t0__DIRECT__within_subject_permuted",
        "B0_s0_t0__SELF__real",
        "B0_s0_t0__SELF__within_subject_permuted",
        "B0_s0_t1__CROSS__real",
        "B0_s0_t1__CROSS__within_subject_permuted",
        "B0_s0_t1__DIRECT__real",
        "B0_s0_t1__DIRECT__within_subject_permuted",
        "B0_s0_t1__SELF__real",
        "B0_s0_t1__SELF__within_subject_permuted",
        "B0_s0_t2__CROSS__real",
        "B0_s0_t2__CROSS__within_subject_permuted",
        "B0_s0_t2__DIRECT__real",
        "B0_s0_t2__DIRECT__within_subject_permuted",
        "B0_s0_t2__SELF__real",
        "B0_s0_t2__SELF__within_subject_permuted",
        "B0_s0_t3__CROSS__real",
        "B0_s0_t3__CROSS__within_subject_permuted",
        "B0_s0_t3__DIRECT__real",
        "B0_s0_t3__DIRECT__within_subject_permuted",
        "B0_s0_t3__SELF__real",
        "B0_s0_t3__SELF__within_subject_permuted",
        "B0_s0_t4__CROSS__real",
        "B0_s0_t4__CROSS__within_subject_permuted",
        "B0_s0_t4__DIRECT__real",
        "B0_s0_t4__DIRECT__within_subject_permuted",
        "B0_s0_t4__SELF__real",
        "B0_s0_t4__SELF__within_subject_permuted",
        "B0_s0_t5__CROSS__real",
        "B0_s0_t5__CROSS__within_subject_permuted",
        "B0_s0_t5__DIRECT__real",
        "B0_s0_t5__DIRECT__within_subject_permuted",
        "B0_s0_t5__SELF__real",
        "B0_s0_t5__SELF__within_subject_permuted",
        "B0_s0_t6__CROSS__real",
        "B0_s0_t6__CROSS__within_subject_permuted",
        "B0_s0_t6__DIRECT__real",
        "B0_s0_t6__DIRECT__within_subject_permuted",
        "B0_s0_t6__SELF__real",
        "B0_s0_t6__SELF__within_subject_permuted",
        "B0_s0_t7__CROSS__real",
        "B0_s0_t7__CROSS__within_subject_permuted",
        "B0_s0_t7__DIRECT__real",
        "B0_s0_t7__DIRECT__within_subject_permuted",
        "B0_s0_t7__SELF__real",
        "B0_s0_t7__SELF__within_subject_permuted",
        "B0_s0_t8__CROSS__real",
        "B0_s0_t8__CROSS__within_subject_permuted",
        "B0_s0_t8__DIRECT__real",
        "B0_s0_t8__DIRECT__within_subject_permuted",
        "B0_s0_t8__SELF__real",
        "B0_s0_t8__SELF__within_subject_permuted",
        "B0_s1_t0__CROSS__real",
        "B0_s1_t0__CROSS__within_subject_permuted",
        "B0_s1_t0__DIRECT__real",
        "B0_s1_t0__DIRECT__within_subject_permuted",
        "B0_s1_t0__SELF__real",
        "B0_s1_t0__SELF__within_subject_permuted",
        "B0_s1_t1__CROSS__real",
        "B0_s1_t1__CROSS__within_subject_permuted",
        "B0_s1_t1__SELF__real",
        "B0_s1_t1__SELF__within_subject_permuted",
        "B0_s1_t2__CROSS__real",
        "B0_s1_t2__CROSS__within_subject_permuted",
        "B0_s1_t2__SELF__real",
        "B0_s1_t2__SELF__within_subject_permuted",
        "B0_s1_t3__CROSS__real",
        "B0_s1_t3__CROSS__within_subject_permuted",
        "B0_s1_t3__SELF__real",
        "B0_s1_t3__SELF__within_subject_permuted",
        "B0_s1_t4__CROSS__real",
        "B0_s1_t4__CROSS__within_subject_permuted",
        "B0_s1_t4__SELF__real",
        "B0_s1_t4__SELF__within_subject_permuted",
        "B0_s1_t5__CROSS__real",
        "B0_s1_t5__CROSS__within_subject_permuted",
        "B0_s1_t5__SELF__real",
        "B0_s1_t5__SELF__within_subject_permuted",
        "B0_s1_t6__CROSS__real",
        "B0_s1_t6__CROSS__within_subject_permuted",
        "B0_s1_t6__SELF__real",
        "B0_s1_t6__SELF__within_subject_permuted",
        "B0_s1_t7__CROSS__real",
        "B0_s1_t7__CROSS__within_subject_permuted",
        "B0_s1_t7__SELF__real",
        "B0_s1_t7__SELF__within_subject_permuted",
        "B0_s1_t8__CROSS__real",
        "B0_s1_t8__CROSS__within_subject_permuted",
        "B0_s1_t8__SELF__real",
        "B0_s1_t8__SELF__within_subject_permuted",
        "C0_s0_t0__CROSS__real",
        "C0_s0_t0__CROSS__within_subject_permuted",
        "C0_s0_t0__DIRECT__real",
        "C0_s0_t0__DIRECT__within_subject_permuted",
        "C0_s0_t0__SELF__real",
        "C0_s0_t0__SELF__within_subject_permuted",
        "C0_s0_t1__CROSS__real",
        "C0_s0_t1__CROSS__within_subject_permuted",
        "C0_s0_t1__DIRECT__real",
        "C0_s0_t1__DIRECT__within_subject_permuted",
        "C0_s0_t1__SELF__real",
        "C0_s0_t1__SELF__within_subject_permuted",
        "C0_s0_t2__CROSS__real",
        "C0_s0_t2__CROSS__within_subject_permuted",
        "C0_s0_t2__DIRECT__real",
        "C0_s0_t2__DIRECT__within_subject_permuted",
        "C0_s0_t2__SELF__real",
        "C0_s0_t2__SELF__within_subject_permuted",
        "C0_s0_t3__CROSS__real",
        "C0_s0_t3__CROSS__within_subject_permuted",
        "C0_s0_t3__DIRECT__real",
        "C0_s0_t3__DIRECT__within_subject_permuted",
        "C0_s0_t3__SELF__real",
        "C0_s0_t3__SELF__within_subject_permuted",
        "C0_s0_t4__CROSS__real",
        "C0_s0_t4__CROSS__within_subject_permuted",
        "C0_s0_t4__DIRECT__real",
        "C0_s0_t4__DIRECT__within_subject_permuted",
        "C0_s0_t4__SELF__real",
        "C0_s0_t4__SELF__within_subject_permuted",
        "C0_s0_t5__CROSS__real",
        "C0_s0_t5__CROSS__within_subject_permuted",
        "C0_s0_t5__SELF__real",
        "C0_s0_t5__SELF__within_subject_permuted",
        "C0_s0_t6__CROSS__real",
        "C0_s0_t6__CROSS__within_subject_permuted",
        "C0_s0_t6__DIRECT__real",
        "C0_s0_t6__DIRECT__within_subject_permuted",
        "C0_s0_t6__SELF__real",
        "C0_s0_t6__SELF__within_subject_permuted",
        "C0_s0_t7__CROSS__real",
        "C0_s0_t7__CROSS__within_subject_permuted",
        "C0_s0_t7__DIRECT__real",
        "C0_s0_t7__DIRECT__within_subject_permuted",
        "C0_s0_t7__SELF__real",
        "C0_s0_t7__SELF__within_subject_permuted",
        "C0_s0_t8__CROSS__real",
        "C0_s0_t8__CROSS__within_subject_permuted",
        "C0_s0_t8__DIRECT__real",
        "C0_s0_t8__DIRECT__within_subject_permuted",
        "C0_s0_t8__SELF__real",
        "C0_s0_t8__SELF__within_subject_permuted",
        "C0_s1_t0__CROSS__real",
        "C0_s1_t0__CROSS__within_subject_permuted",
        "C0_s1_t0__DIRECT__real",
        "C0_s1_t0__SELF__real",
        "C0_s1_t0__SELF__within_subject_permuted",
        "C0_s1_t1__CROSS__real",
        "C0_s1_t1__CROSS__within_subject_permuted",
        "C0_s1_t1__SELF__real",
        "C0_s1_t1__SELF__within_subject_permuted",
        "C0_s1_t2__CROSS__real",
        "C0_s1_t2__CROSS__within_subject_permuted",
        "C0_s1_t2__SELF__real",
        "C0_s1_t2__SELF__within_subject_permuted",
        "C0_s1_t3__CROSS__real",
        "C0_s1_t3__CROSS__within_subject_permuted",
        "C0_s1_t3__SELF__real",
        "C0_s1_t3__SELF__within_subject_permuted",
        "C0_s1_t4__CROSS__real",
        "C0_s1_t4__CROSS__within_subject_permuted",
        "C0_s1_t4__SELF__real",
        "C0_s1_t4__SELF__within_subject_permuted",
        "C0_s1_t5__CROSS__real",
        "C0_s1_t5__CROSS__within_subject_permuted",
        "C0_s1_t5__SELF__real",
        "C0_s1_t5__SELF__within_subject_permuted",
        "C0_s1_t6__CROSS__real",
        "C0_s1_t6__CROSS__within_subject_permuted",
        "C0_s1_t6__SELF__real",
        "C0_s1_t6__SELF__within_subject_permuted",
        "C0_s1_t7__CROSS__real",
        "C0_s1_t7__CROSS__within_subject_permuted",
        "C0_s1_t7__SELF__real",
        "C0_s1_t7__SELF__within_subject_permuted",
        "C0_s1_t8__CROSS__real",
        "C0_s1_t8__CROSS__within_subject_permuted",
        "C0_s1_t8__SELF__real",
        "C0_s1_t8__SELF__within_subject_permuted",
        "P0_s0_t0__CROSS__real",
        "P0_s0_t0__CROSS__within_subject_permuted",
        "P0_s0_t0__DIRECT__real",
        "P0_s0_t0__DIRECT__within_subject_permuted",
        "P0_s0_t0__SELF__real",
        "P0_s0_t0__SELF__within_subject_permuted",
        "P0_s0_t1__CROSS__real",
        "P0_s0_t1__CROSS__within_subject_permuted",
        "P0_s0_t1__DIRECT__real",
        "P0_s0_t1__DIRECT__within_subject_permuted",
        "P0_s0_t1__SELF__real",
        "P0_s0_t1__SELF__within_subject_permuted",
        "P0_s0_t2__CROSS__real",
        "P0_s0_t2__CROSS__within_subject_permuted",
        "P0_s0_t2__DIRECT__real",
        "P0_s0_t2__DIRECT__within_subject_permuted",
        "P0_s0_t2__SELF__real",
        "P0_s0_t2__SELF__within_subject_permuted",
        "P0_s0_t3__CROSS__real",
        "P0_s0_t3__CROSS__within_subject_permuted",
        "P0_s0_t3__DIRECT__real",
        "P0_s0_t3__DIRECT__within_subject_permuted",
        "P0_s0_t3__SELF__real",
        "P0_s0_t3__SELF__within_subject_permuted",
        "P0_s0_t4__CROSS__real",
        "P0_s0_t4__CROSS__within_subject_permuted",
        "P0_s0_t4__DIRECT__real",
        "P0_s0_t4__DIRECT__within_subject_permuted",
        "P0_s0_t4__SELF__real",
        "P0_s0_t4__SELF__within_subject_permuted",
        "P0_s0_t5__CROSS__real",
        "P0_s0_t5__CROSS__within_subject_permuted",
        "P0_s0_t5__DIRECT__real",
        "P0_s0_t5__DIRECT__within_subject_permuted",
        "P0_s0_t5__SELF__real",
        "P0_s0_t5__SELF__within_subject_permuted",
        "P0_s0_t6__CROSS__real",
        "P0_s0_t6__CROSS__within_subject_permuted",
        "P0_s0_t6__DIRECT__real",
        "P0_s0_t6__DIRECT__within_subject_permuted",
        "P0_s0_t6__SELF__real",
        "P0_s0_t6__SELF__within_subject_permuted",
        "P0_s0_t7__CROSS__real",
        "P0_s0_t7__CROSS__within_subject_permuted",
        "P0_s0_t7__DIRECT__real",
        "P0_s0_t7__DIRECT__within_subject_permuted",
        "P0_s0_t7__SELF__real",
        "P0_s0_t7__SELF__within_subject_permuted",
        "P0_s0_t8__CROSS__real",
        "P0_s0_t8__CROSS__within_subject_permuted",
        "P0_s0_t8__DIRECT__real",
        "P0_s0_t8__DIRECT__within_subject_permuted",
        "P0_s0_t8__SELF__real",
        "P0_s0_t8__SELF__within_subject_permuted",
        "P0_s1_t0__CROSS__real",
        "P0_s1_t0__CROSS__within_subject_permuted",
        "P0_s1_t0__DIRECT__real",
        "P0_s1_t0__SELF__real",
        "P0_s1_t0__SELF__within_subject_permuted",
        "P0_s1_t1__CROSS__real",
        "P0_s1_t1__CROSS__within_subject_permuted",
        "P0_s1_t1__DIRECT__within_subject_permuted",
        "P0_s1_t1__SELF__real",
        "P0_s1_t1__SELF__within_subject_permuted",
        "P0_s1_t2__CROSS__real",
        "P0_s1_t2__CROSS__within_subject_permuted",
        "P0_s1_t2__SELF__real",
        "P0_s1_t2__SELF__within_subject_permuted",
        "P0_s1_t3__CROSS__real",
        "P0_s1_t3__CROSS__within_subject_permuted",
        "P0_s1_t3__SELF__real",
        "P0_s1_t3__SELF__within_subject_permuted",
        "P0_s1_t4__CROSS__real",
        "P0_s1_t4__CROSS__within_subject_permuted",
        "P0_s1_t4__SELF__real",
        "P0_s1_t4__SELF__within_subject_permuted",
        "P0_s1_t5__CROSS__real",
        "P0_s1_t5__CROSS__within_subject_permuted",
        "P0_s1_t5__SELF__real",
        "P0_s1_t5__SELF__within_subject_permuted",
        "P0_s1_t6__CROSS__real",
        "P0_s1_t6__CROSS__within_subject_permuted",
        "P0_s1_t6__DIRECT__within_subject_permuted",
        "P0_s1_t6__SELF__real",
        "P0_s1_t6__SELF__within_subject_permuted",
        "P0_s1_t7__CROSS__real",
        "P0_s1_t7__CROSS__within_subject_permuted",
        "P0_s1_t7__SELF__real",
        "P0_s1_t7__SELF__within_subject_permuted",
        "P0_s1_t8__CROSS__real",
        "P0_s1_t8__CROSS__within_subject_permuted",
        "P0_s1_t8__SELF__real",
        "P0_s1_t8__SELF__within_subject_permuted",
        "S0_s0_t0__CROSS__real",
        "S0_s0_t0__CROSS__within_subject_permuted",
        "S0_s0_t0__DIRECT__real",
        "S0_s0_t0__DIRECT__within_subject_permuted",
        "S0_s0_t0__SELF__real",
        "S0_s0_t0__SELF__within_subject_permuted",
        "S0_s0_t1__CROSS__real",
        "S0_s0_t1__CROSS__within_subject_permuted",
        "S0_s0_t1__DIRECT__real",
        "S0_s0_t1__DIRECT__within_subject_permuted",
        "S0_s0_t1__SELF__real",
        "S0_s0_t1__SELF__within_subject_permuted",
        "S0_s0_t2__CROSS__real",
        "S0_s0_t2__CROSS__within_subject_permuted",
        "S0_s0_t2__DIRECT__real",
        "S0_s0_t2__DIRECT__within_subject_permuted",
        "S0_s0_t2__SELF__real",
        "S0_s0_t2__SELF__within_subject_permuted",
        "S0_s0_t3__CROSS__real",
        "S0_s0_t3__CROSS__within_subject_permuted",
        "S0_s0_t3__DIRECT__real",
        "S0_s0_t3__DIRECT__within_subject_permuted",
        "S0_s0_t3__SELF__real",
        "S0_s0_t3__SELF__within_subject_permuted",
        "S0_s0_t4__CROSS__real",
        "S0_s0_t4__CROSS__within_subject_permuted",
        "S0_s0_t4__DIRECT__real",
        "S0_s0_t4__DIRECT__within_subject_permuted",
        "S0_s0_t4__SELF__real",
        "S0_s0_t4__SELF__within_subject_permuted",
        "S0_s0_t5__CROSS__real",
        "S0_s0_t5__CROSS__within_subject_permuted",
        "S0_s0_t5__DIRECT__real",
        "S0_s0_t5__DIRECT__within_subject_permuted",
        "S0_s0_t5__SELF__real",
        "S0_s0_t5__SELF__within_subject_permuted",
        "S0_s0_t6__CROSS__real",
        "S0_s0_t6__CROSS__within_subject_permuted",
        "S0_s0_t6__DIRECT__real",
        "S0_s0_t6__DIRECT__within_subject_permuted",
        "S0_s0_t6__SELF__real",
        "S0_s0_t6__SELF__within_subject_permuted",
        "S0_s0_t7__CROSS__real",
        "S0_s0_t7__CROSS__within_subject_permuted",
        "S0_s0_t7__DIRECT__real",
        "S0_s0_t7__DIRECT__within_subject_permuted",
        "S0_s0_t7__SELF__real",
        "S0_s0_t7__SELF__within_subject_permuted",
        "S0_s0_t8__CROSS__real",
        "S0_s0_t8__CROSS__within_subject_permuted",
        "S0_s0_t8__DIRECT__real",
        "S0_s0_t8__DIRECT__within_subject_permuted",
        "S0_s0_t8__SELF__real",
        "S0_s0_t8__SELF__within_subject_permuted",
        "S0_s1_t0__CROSS__real",
        "S0_s1_t0__CROSS__within_subject_permuted",
        "S0_s1_t0__DIRECT__real",
        "S0_s1_t0__DIRECT__within_subject_permuted",
        "S0_s1_t0__SELF__real",
        "S0_s1_t0__SELF__within_subject_permuted",
        "S0_s1_t1__CROSS__real",
        "S0_s1_t1__CROSS__within_subject_permuted",
        "S0_s1_t1__SELF__real",
        "S0_s1_t1__SELF__within_subject_permuted",
        "S0_s1_t2__CROSS__real",
        "S0_s1_t2__CROSS__within_subject_permuted",
        "S0_s1_t2__SELF__real",
        "S0_s1_t2__SELF__within_subject_permuted",
        "S0_s1_t3__CROSS__real",
        "S0_s1_t3__CROSS__within_subject_permuted",
        "S0_s1_t3__SELF__real",
        "S0_s1_t3__SELF__within_subject_permuted",
        "S0_s1_t4__CROSS__real",
        "S0_s1_t4__CROSS__within_subject_permuted",
        "S0_s1_t4__SELF__real",
        "S0_s1_t4__SELF__within_subject_permuted",
        "S0_s1_t5__CROSS__real",
        "S0_s1_t5__CROSS__within_subject_permuted",
        "S0_s1_t5__SELF__real",
        "S0_s1_t5__SELF__within_subject_permuted",
        "S0_s1_t6__CROSS__real",
        "S0_s1_t6__CROSS__within_subject_permuted",
        "S0_s1_t6__SELF__real",
        "S0_s1_t6__SELF__within_subject_permuted",
        "S0_s1_t7__CROSS__real",
        "S0_s1_t7__CROSS__within_subject_permuted",
        "S0_s1_t7__DIRECT__real",
        "S0_s1_t7__SELF__real",
        "S0_s1_t7__SELF__within_subject_permuted",
        "S0_s1_t8__CROSS__real",
        "S0_s1_t8__CROSS__within_subject_permuted",
        "S0_s1_t8__SELF__real",
        "S0_s1_t8__SELF__within_subject_permuted"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair4/SOURCE_REUSE_MANIFEST.json",
        "sha256": "32031cabc1c308ee2eed48353062eddf867a915eb437f7f2791cc434442309ef"
      }
    },
    {
      "attempt_class": "explicit_fut_capacity_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair5/AUTHORIZATION.md",
      "campaign_id": "dsainet-fut-v0.1-20260924",
      "failed_run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-25_dsainet_fut_v0_1_repair4-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 11.732,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 433,
        "recorded_at": "2026-09-24T18:50:12.224908+00:00",
        "round_id": "dsa-fut-v0.1-repair4",
        "run_prefix": "2026-09-25_dsainet_fut_v0_1_repair4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-24T18:52:40.485695+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-24T18:52:43.554427+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T18:52:59.928526+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b68a82811e4c678c8bbef8e63991d6e6fd1081638edf680524c7d7f223b82c4b",
                "execution_seconds": 12.491556167602539,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
                "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair4-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12.491556167602539
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-24T18:53:44.780402+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b68a82811e4c678c8bbef8e63991d6e6fd1081638edf680524c7d7f223b82c4b",
                "execution_seconds": 57.28926348686218,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
                "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair4-tx",
                "waiting_for_resources": false,
                "wall_seconds": 57.28926348686218
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T02:20:54.395662+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "b68a82811e4c678c8bbef8e63991d6e6fd1081638edf680524c7d7f223b82c4b",
                "execution_seconds": 11949.837693691254,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_fut_v0_1_repair4-full-w1",
                "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair4-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11949.837693691254
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-25T02:27:50.352141+00:00",
      "rerun_task_ids": [
        "B0_s1_t4__DIRECT__within_subject_permuted",
        "B0_s1_t5__DIRECT__real",
        "B0_s1_t5__DIRECT__within_subject_permuted",
        "B0_s1_t6__DIRECT__real",
        "B0_s1_t6__DIRECT__within_subject_permuted",
        "B0_s1_t7__DIRECT__real",
        "B0_s1_t7__DIRECT__within_subject_permuted",
        "B0_s1_t8__DIRECT__real",
        "B0_s1_t8__DIRECT__within_subject_permuted",
        "C0_s1_t3__DIRECT__real",
        "C0_s1_t3__DIRECT__within_subject_permuted",
        "C0_s1_t4__DIRECT__real",
        "C0_s1_t4__DIRECT__within_subject_permuted",
        "C0_s1_t6__DIRECT__real",
        "C0_s1_t6__DIRECT__within_subject_permuted",
        "C0_s1_t7__DIRECT__real",
        "C0_s1_t7__DIRECT__within_subject_permuted",
        "C0_s1_t8__DIRECT__real",
        "C0_s1_t8__DIRECT__within_subject_permuted",
        "P0_s1_t4__DIRECT__within_subject_permuted",
        "P0_s1_t5__DIRECT__real",
        "P0_s1_t5__DIRECT__within_subject_permuted",
        "P0_s1_t6__DIRECT__real",
        "P0_s1_t7__DIRECT__real",
        "S0_s1_t4__DIRECT__real",
        "S0_s1_t4__DIRECT__within_subject_permuted",
        "S0_s1_t5__DIRECT__real",
        "S0_s1_t5__DIRECT__within_subject_permuted",
        "S0_s1_t6__DIRECT__real",
        "S0_s1_t6__DIRECT__within_subject_permuted",
        "S0_s1_t8__DIRECT__real",
        "S0_s1_t8__DIRECT__within_subject_permuted"
      ],
      "reused_task_ids": [
        "B0_s0_t0__CROSS__real",
        "B0_s0_t0__CROSS__within_subject_permuted",
        "B0_s0_t0__DIRECT__real",
        "B0_s0_t0__DIRECT__within_subject_permuted",
        "B0_s0_t0__SELF__real",
        "B0_s0_t0__SELF__within_subject_permuted",
        "B0_s0_t1__CROSS__real",
        "B0_s0_t1__CROSS__within_subject_permuted",
        "B0_s0_t1__DIRECT__real",
        "B0_s0_t1__DIRECT__within_subject_permuted",
        "B0_s0_t1__SELF__real",
        "B0_s0_t1__SELF__within_subject_permuted",
        "B0_s0_t2__CROSS__real",
        "B0_s0_t2__CROSS__within_subject_permuted",
        "B0_s0_t2__DIRECT__real",
        "B0_s0_t2__DIRECT__within_subject_permuted",
        "B0_s0_t2__SELF__real",
        "B0_s0_t2__SELF__within_subject_permuted",
        "B0_s0_t3__CROSS__real",
        "B0_s0_t3__CROSS__within_subject_permuted",
        "B0_s0_t3__DIRECT__real",
        "B0_s0_t3__DIRECT__within_subject_permuted",
        "B0_s0_t3__SELF__real",
        "B0_s0_t3__SELF__within_subject_permuted",
        "B0_s0_t4__CROSS__real",
        "B0_s0_t4__CROSS__within_subject_permuted",
        "B0_s0_t4__DIRECT__real",
        "B0_s0_t4__DIRECT__within_subject_permuted",
        "B0_s0_t4__SELF__real",
        "B0_s0_t4__SELF__within_subject_permuted",
        "B0_s0_t5__CROSS__real",
        "B0_s0_t5__CROSS__within_subject_permuted",
        "B0_s0_t5__DIRECT__real",
        "B0_s0_t5__DIRECT__within_subject_permuted",
        "B0_s0_t5__SELF__real",
        "B0_s0_t5__SELF__within_subject_permuted",
        "B0_s0_t6__CROSS__real",
        "B0_s0_t6__CROSS__within_subject_permuted",
        "B0_s0_t6__DIRECT__real",
        "B0_s0_t6__DIRECT__within_subject_permuted",
        "B0_s0_t6__SELF__real",
        "B0_s0_t6__SELF__within_subject_permuted",
        "B0_s0_t7__CROSS__real",
        "B0_s0_t7__CROSS__within_subject_permuted",
        "B0_s0_t7__DIRECT__real",
        "B0_s0_t7__DIRECT__within_subject_permuted",
        "B0_s0_t7__SELF__real",
        "B0_s0_t7__SELF__within_subject_permuted",
        "B0_s0_t8__CROSS__real",
        "B0_s0_t8__CROSS__within_subject_permuted",
        "B0_s0_t8__DIRECT__real",
        "B0_s0_t8__DIRECT__within_subject_permuted",
        "B0_s0_t8__SELF__real",
        "B0_s0_t8__SELF__within_subject_permuted",
        "B0_s1_t0__CROSS__real",
        "B0_s1_t0__CROSS__within_subject_permuted",
        "B0_s1_t0__DIRECT__real",
        "B0_s1_t0__DIRECT__within_subject_permuted",
        "B0_s1_t0__SELF__real",
        "B0_s1_t0__SELF__within_subject_permuted",
        "B0_s1_t1__CROSS__real",
        "B0_s1_t1__CROSS__within_subject_permuted",
        "B0_s1_t1__DIRECT__real",
        "B0_s1_t1__DIRECT__within_subject_permuted",
        "B0_s1_t1__SELF__real",
        "B0_s1_t1__SELF__within_subject_permuted",
        "B0_s1_t2__CROSS__real",
        "B0_s1_t2__CROSS__within_subject_permuted",
        "B0_s1_t2__DIRECT__real",
        "B0_s1_t2__DIRECT__within_subject_permuted",
        "B0_s1_t2__SELF__real",
        "B0_s1_t2__SELF__within_subject_permuted",
        "B0_s1_t3__CROSS__real",
        "B0_s1_t3__CROSS__within_subject_permuted",
        "B0_s1_t3__DIRECT__real",
        "B0_s1_t3__DIRECT__within_subject_permuted",
        "B0_s1_t3__SELF__real",
        "B0_s1_t3__SELF__within_subject_permuted",
        "B0_s1_t4__CROSS__real",
        "B0_s1_t4__CROSS__within_subject_permuted",
        "B0_s1_t4__DIRECT__real",
        "B0_s1_t4__SELF__real",
        "B0_s1_t4__SELF__within_subject_permuted",
        "B0_s1_t5__CROSS__real",
        "B0_s1_t5__CROSS__within_subject_permuted",
        "B0_s1_t5__SELF__real",
        "B0_s1_t5__SELF__within_subject_permuted",
        "B0_s1_t6__CROSS__real",
        "B0_s1_t6__CROSS__within_subject_permuted",
        "B0_s1_t6__SELF__real",
        "B0_s1_t6__SELF__within_subject_permuted",
        "B0_s1_t7__CROSS__real",
        "B0_s1_t7__CROSS__within_subject_permuted",
        "B0_s1_t7__SELF__real",
        "B0_s1_t7__SELF__within_subject_permuted",
        "B0_s1_t8__CROSS__real",
        "B0_s1_t8__CROSS__within_subject_permuted",
        "B0_s1_t8__SELF__real",
        "B0_s1_t8__SELF__within_subject_permuted",
        "C0_s0_t0__CROSS__real",
        "C0_s0_t0__CROSS__within_subject_permuted",
        "C0_s0_t0__DIRECT__real",
        "C0_s0_t0__DIRECT__within_subject_permuted",
        "C0_s0_t0__SELF__real",
        "C0_s0_t0__SELF__within_subject_permuted",
        "C0_s0_t1__CROSS__real",
        "C0_s0_t1__CROSS__within_subject_permuted",
        "C0_s0_t1__DIRECT__real",
        "C0_s0_t1__DIRECT__within_subject_permuted",
        "C0_s0_t1__SELF__real",
        "C0_s0_t1__SELF__within_subject_permuted",
        "C0_s0_t2__CROSS__real",
        "C0_s0_t2__CROSS__within_subject_permuted",
        "C0_s0_t2__DIRECT__real",
        "C0_s0_t2__DIRECT__within_subject_permuted",
        "C0_s0_t2__SELF__real",
        "C0_s0_t2__SELF__within_subject_permuted",
        "C0_s0_t3__CROSS__real",
        "C0_s0_t3__CROSS__within_subject_permuted",
        "C0_s0_t3__DIRECT__real",
        "C0_s0_t3__DIRECT__within_subject_permuted",
        "C0_s0_t3__SELF__real",
        "C0_s0_t3__SELF__within_subject_permuted",
        "C0_s0_t4__CROSS__real",
        "C0_s0_t4__CROSS__within_subject_permuted",
        "C0_s0_t4__DIRECT__real",
        "C0_s0_t4__DIRECT__within_subject_permuted",
        "C0_s0_t4__SELF__real",
        "C0_s0_t4__SELF__within_subject_permuted",
        "C0_s0_t5__CROSS__real",
        "C0_s0_t5__CROSS__within_subject_permuted",
        "C0_s0_t5__DIRECT__real",
        "C0_s0_t5__DIRECT__within_subject_permuted",
        "C0_s0_t5__SELF__real",
        "C0_s0_t5__SELF__within_subject_permuted",
        "C0_s0_t6__CROSS__real",
        "C0_s0_t6__CROSS__within_subject_permuted",
        "C0_s0_t6__DIRECT__real",
        "C0_s0_t6__DIRECT__within_subject_permuted",
        "C0_s0_t6__SELF__real",
        "C0_s0_t6__SELF__within_subject_permuted",
        "C0_s0_t7__CROSS__real",
        "C0_s0_t7__CROSS__within_subject_permuted",
        "C0_s0_t7__DIRECT__real",
        "C0_s0_t7__DIRECT__within_subject_permuted",
        "C0_s0_t7__SELF__real",
        "C0_s0_t7__SELF__within_subject_permuted",
        "C0_s0_t8__CROSS__real",
        "C0_s0_t8__CROSS__within_subject_permuted",
        "C0_s0_t8__DIRECT__real",
        "C0_s0_t8__DIRECT__within_subject_permuted",
        "C0_s0_t8__SELF__real",
        "C0_s0_t8__SELF__within_subject_permuted",
        "C0_s1_t0__CROSS__real",
        "C0_s1_t0__CROSS__within_subject_permuted",
        "C0_s1_t0__DIRECT__real",
        "C0_s1_t0__DIRECT__within_subject_permuted",
        "C0_s1_t0__SELF__real",
        "C0_s1_t0__SELF__within_subject_permuted",
        "C0_s1_t1__CROSS__real",
        "C0_s1_t1__CROSS__within_subject_permuted",
        "C0_s1_t1__DIRECT__real",
        "C0_s1_t1__DIRECT__within_subject_permuted",
        "C0_s1_t1__SELF__real",
        "C0_s1_t1__SELF__within_subject_permuted",
        "C0_s1_t2__CROSS__real",
        "C0_s1_t2__CROSS__within_subject_permuted",
        "C0_s1_t2__DIRECT__real",
        "C0_s1_t2__DIRECT__within_subject_permuted",
        "C0_s1_t2__SELF__real",
        "C0_s1_t2__SELF__within_subject_permuted",
        "C0_s1_t3__CROSS__real",
        "C0_s1_t3__CROSS__within_subject_permuted",
        "C0_s1_t3__SELF__real",
        "C0_s1_t3__SELF__within_subject_permuted",
        "C0_s1_t4__CROSS__real",
        "C0_s1_t4__CROSS__within_subject_permuted",
        "C0_s1_t4__SELF__real",
        "C0_s1_t4__SELF__within_subject_permuted",
        "C0_s1_t5__CROSS__real",
        "C0_s1_t5__CROSS__within_subject_permuted",
        "C0_s1_t5__DIRECT__real",
        "C0_s1_t5__DIRECT__within_subject_permuted",
        "C0_s1_t5__SELF__real",
        "C0_s1_t5__SELF__within_subject_permuted",
        "C0_s1_t6__CROSS__real",
        "C0_s1_t6__CROSS__within_subject_permuted",
        "C0_s1_t6__SELF__real",
        "C0_s1_t6__SELF__within_subject_permuted",
        "C0_s1_t7__CROSS__real",
        "C0_s1_t7__CROSS__within_subject_permuted",
        "C0_s1_t7__SELF__real",
        "C0_s1_t7__SELF__within_subject_permuted",
        "C0_s1_t8__CROSS__real",
        "C0_s1_t8__CROSS__within_subject_permuted",
        "C0_s1_t8__SELF__real",
        "C0_s1_t8__SELF__within_subject_permuted",
        "P0_s0_t0__CROSS__real",
        "P0_s0_t0__CROSS__within_subject_permuted",
        "P0_s0_t0__DIRECT__real",
        "P0_s0_t0__DIRECT__within_subject_permuted",
        "P0_s0_t0__SELF__real",
        "P0_s0_t0__SELF__within_subject_permuted",
        "P0_s0_t1__CROSS__real",
        "P0_s0_t1__CROSS__within_subject_permuted",
        "P0_s0_t1__DIRECT__real",
        "P0_s0_t1__DIRECT__within_subject_permuted",
        "P0_s0_t1__SELF__real",
        "P0_s0_t1__SELF__within_subject_permuted",
        "P0_s0_t2__CROSS__real",
        "P0_s0_t2__CROSS__within_subject_permuted",
        "P0_s0_t2__DIRECT__real",
        "P0_s0_t2__DIRECT__within_subject_permuted",
        "P0_s0_t2__SELF__real",
        "P0_s0_t2__SELF__within_subject_permuted",
        "P0_s0_t3__CROSS__real",
        "P0_s0_t3__CROSS__within_subject_permuted",
        "P0_s0_t3__DIRECT__real",
        "P0_s0_t3__DIRECT__within_subject_permuted",
        "P0_s0_t3__SELF__real",
        "P0_s0_t3__SELF__within_subject_permuted",
        "P0_s0_t4__CROSS__real",
        "P0_s0_t4__CROSS__within_subject_permuted",
        "P0_s0_t4__DIRECT__real",
        "P0_s0_t4__DIRECT__within_subject_permuted",
        "P0_s0_t4__SELF__real",
        "P0_s0_t4__SELF__within_subject_permuted",
        "P0_s0_t5__CROSS__real",
        "P0_s0_t5__CROSS__within_subject_permuted",
        "P0_s0_t5__DIRECT__real",
        "P0_s0_t5__DIRECT__within_subject_permuted",
        "P0_s0_t5__SELF__real",
        "P0_s0_t5__SELF__within_subject_permuted",
        "P0_s0_t6__CROSS__real",
        "P0_s0_t6__CROSS__within_subject_permuted",
        "P0_s0_t6__DIRECT__real",
        "P0_s0_t6__DIRECT__within_subject_permuted",
        "P0_s0_t6__SELF__real",
        "P0_s0_t6__SELF__within_subject_permuted",
        "P0_s0_t7__CROSS__real",
        "P0_s0_t7__CROSS__within_subject_permuted",
        "P0_s0_t7__DIRECT__real",
        "P0_s0_t7__DIRECT__within_subject_permuted",
        "P0_s0_t7__SELF__real",
        "P0_s0_t7__SELF__within_subject_permuted",
        "P0_s0_t8__CROSS__real",
        "P0_s0_t8__CROSS__within_subject_permuted",
        "P0_s0_t8__DIRECT__real",
        "P0_s0_t8__DIRECT__within_subject_permuted",
        "P0_s0_t8__SELF__real",
        "P0_s0_t8__SELF__within_subject_permuted",
        "P0_s1_t0__CROSS__real",
        "P0_s1_t0__CROSS__within_subject_permuted",
        "P0_s1_t0__DIRECT__real",
        "P0_s1_t0__DIRECT__within_subject_permuted",
        "P0_s1_t0__SELF__real",
        "P0_s1_t0__SELF__within_subject_permuted",
        "P0_s1_t1__CROSS__real",
        "P0_s1_t1__CROSS__within_subject_permuted",
        "P0_s1_t1__DIRECT__real",
        "P0_s1_t1__DIRECT__within_subject_permuted",
        "P0_s1_t1__SELF__real",
        "P0_s1_t1__SELF__within_subject_permuted",
        "P0_s1_t2__CROSS__real",
        "P0_s1_t2__CROSS__within_subject_permuted",
        "P0_s1_t2__DIRECT__real",
        "P0_s1_t2__DIRECT__within_subject_permuted",
        "P0_s1_t2__SELF__real",
        "P0_s1_t2__SELF__within_subject_permuted",
        "P0_s1_t3__CROSS__real",
        "P0_s1_t3__CROSS__within_subject_permuted",
        "P0_s1_t3__DIRECT__real",
        "P0_s1_t3__DIRECT__within_subject_permuted",
        "P0_s1_t3__SELF__real",
        "P0_s1_t3__SELF__within_subject_permuted",
        "P0_s1_t4__CROSS__real",
        "P0_s1_t4__CROSS__within_subject_permuted",
        "P0_s1_t4__DIRECT__real",
        "P0_s1_t4__SELF__real",
        "P0_s1_t4__SELF__within_subject_permuted",
        "P0_s1_t5__CROSS__real",
        "P0_s1_t5__CROSS__within_subject_permuted",
        "P0_s1_t5__SELF__real",
        "P0_s1_t5__SELF__within_subject_permuted",
        "P0_s1_t6__CROSS__real",
        "P0_s1_t6__CROSS__within_subject_permuted",
        "P0_s1_t6__DIRECT__within_subject_permuted",
        "P0_s1_t6__SELF__real",
        "P0_s1_t6__SELF__within_subject_permuted",
        "P0_s1_t7__CROSS__real",
        "P0_s1_t7__CROSS__within_subject_permuted",
        "P0_s1_t7__DIRECT__within_subject_permuted",
        "P0_s1_t7__SELF__real",
        "P0_s1_t7__SELF__within_subject_permuted",
        "P0_s1_t8__CROSS__real",
        "P0_s1_t8__CROSS__within_subject_permuted",
        "P0_s1_t8__DIRECT__real",
        "P0_s1_t8__DIRECT__within_subject_permuted",
        "P0_s1_t8__SELF__real",
        "P0_s1_t8__SELF__within_subject_permuted",
        "S0_s0_t0__CROSS__real",
        "S0_s0_t0__CROSS__within_subject_permuted",
        "S0_s0_t0__DIRECT__real",
        "S0_s0_t0__DIRECT__within_subject_permuted",
        "S0_s0_t0__SELF__real",
        "S0_s0_t0__SELF__within_subject_permuted",
        "S0_s0_t1__CROSS__real",
        "S0_s0_t1__CROSS__within_subject_permuted",
        "S0_s0_t1__DIRECT__real",
        "S0_s0_t1__DIRECT__within_subject_permuted",
        "S0_s0_t1__SELF__real",
        "S0_s0_t1__SELF__within_subject_permuted",
        "S0_s0_t2__CROSS__real",
        "S0_s0_t2__CROSS__within_subject_permuted",
        "S0_s0_t2__DIRECT__real",
        "S0_s0_t2__DIRECT__within_subject_permuted",
        "S0_s0_t2__SELF__real",
        "S0_s0_t2__SELF__within_subject_permuted",
        "S0_s0_t3__CROSS__real",
        "S0_s0_t3__CROSS__within_subject_permuted",
        "S0_s0_t3__DIRECT__real",
        "S0_s0_t3__DIRECT__within_subject_permuted",
        "S0_s0_t3__SELF__real",
        "S0_s0_t3__SELF__within_subject_permuted",
        "S0_s0_t4__CROSS__real",
        "S0_s0_t4__CROSS__within_subject_permuted",
        "S0_s0_t4__DIRECT__real",
        "S0_s0_t4__DIRECT__within_subject_permuted",
        "S0_s0_t4__SELF__real",
        "S0_s0_t4__SELF__within_subject_permuted",
        "S0_s0_t5__CROSS__real",
        "S0_s0_t5__CROSS__within_subject_permuted",
        "S0_s0_t5__DIRECT__real",
        "S0_s0_t5__DIRECT__within_subject_permuted",
        "S0_s0_t5__SELF__real",
        "S0_s0_t5__SELF__within_subject_permuted",
        "S0_s0_t6__CROSS__real",
        "S0_s0_t6__CROSS__within_subject_permuted",
        "S0_s0_t6__DIRECT__real",
        "S0_s0_t6__DIRECT__within_subject_permuted",
        "S0_s0_t6__SELF__real",
        "S0_s0_t6__SELF__within_subject_permuted",
        "S0_s0_t7__CROSS__real",
        "S0_s0_t7__CROSS__within_subject_permuted",
        "S0_s0_t7__DIRECT__real",
        "S0_s0_t7__DIRECT__within_subject_permuted",
        "S0_s0_t7__SELF__real",
        "S0_s0_t7__SELF__within_subject_permuted",
        "S0_s0_t8__CROSS__real",
        "S0_s0_t8__CROSS__within_subject_permuted",
        "S0_s0_t8__DIRECT__real",
        "S0_s0_t8__DIRECT__within_subject_permuted",
        "S0_s0_t8__SELF__real",
        "S0_s0_t8__SELF__within_subject_permuted",
        "S0_s1_t0__CROSS__real",
        "S0_s1_t0__CROSS__within_subject_permuted",
        "S0_s1_t0__DIRECT__real",
        "S0_s1_t0__DIRECT__within_subject_permuted",
        "S0_s1_t0__SELF__real",
        "S0_s1_t0__SELF__within_subject_permuted",
        "S0_s1_t1__CROSS__real",
        "S0_s1_t1__CROSS__within_subject_permuted",
        "S0_s1_t1__DIRECT__real",
        "S0_s1_t1__DIRECT__within_subject_permuted",
        "S0_s1_t1__SELF__real",
        "S0_s1_t1__SELF__within_subject_permuted",
        "S0_s1_t2__CROSS__real",
        "S0_s1_t2__CROSS__within_subject_permuted",
        "S0_s1_t2__DIRECT__real",
        "S0_s1_t2__DIRECT__within_subject_permuted",
        "S0_s1_t2__SELF__real",
        "S0_s1_t2__SELF__within_subject_permuted",
        "S0_s1_t3__CROSS__real",
        "S0_s1_t3__CROSS__within_subject_permuted",
        "S0_s1_t3__DIRECT__real",
        "S0_s1_t3__DIRECT__within_subject_permuted",
        "S0_s1_t3__SELF__real",
        "S0_s1_t3__SELF__within_subject_permuted",
        "S0_s1_t4__CROSS__real",
        "S0_s1_t4__CROSS__within_subject_permuted",
        "S0_s1_t4__SELF__real",
        "S0_s1_t4__SELF__within_subject_permuted",
        "S0_s1_t5__CROSS__real",
        "S0_s1_t5__CROSS__within_subject_permuted",
        "S0_s1_t5__SELF__real",
        "S0_s1_t5__SELF__within_subject_permuted",
        "S0_s1_t6__CROSS__real",
        "S0_s1_t6__CROSS__within_subject_permuted",
        "S0_s1_t6__SELF__real",
        "S0_s1_t6__SELF__within_subject_permuted",
        "S0_s1_t7__CROSS__real",
        "S0_s1_t7__CROSS__within_subject_permuted",
        "S0_s1_t7__DIRECT__real",
        "S0_s1_t7__DIRECT__within_subject_permuted",
        "S0_s1_t7__SELF__real",
        "S0_s1_t7__SELF__within_subject_permuted",
        "S0_s1_t8__CROSS__real",
        "S0_s1_t8__CROSS__within_subject_permuted",
        "S0_s1_t8__SELF__real",
        "S0_s1_t8__SELF__within_subject_permuted"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-fut-v0.1/repair5/SOURCE_REUSE_MANIFEST.json",
        "sha256": "620a3d2a0f9bbea2598327ecbac6d6e0b972b7c89e89d52fbb5f9f644c1cae77"
      }
    },
    {
      "attempt_class": "explicit_ael_missing_only_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-ael-v0.1-repair2/AUTHORIZATION.md",
      "campaign_id": "dsainet-ael-v0.1-20260925",
      "failed_run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-25_dsainet_ael_v0_1_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.493,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-25T09:46:43.541115+00:00",
        "round_id": "dsa-ael-v0.1-repair1",
        "run_prefix": "2026-09-25_dsainet_ael_v0_1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-25T09:47:18.535794+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-25T09:47:21.388736+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T09:47:40.074735+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1293bfd97a697978fb201e3c55c9a376fc0dc7f439cc2762723c8e98eae9a5f4",
                "execution_seconds": 10.85989785194397,
                "queue_seconds": 6.591592788696289,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-25_dsainet_ael_v0_1_repair1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 17.45149064064026
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T13:26:00.789660+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "1293bfd97a697978fb201e3c55c9a376fc0dc7f439cc2762723c8e98eae9a5f4",
                "execution_seconds": 5044.404266119003,
                "queue_seconds": 1429.134648323059,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_ael_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-25_dsainet_ael_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6473.538914442062
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-25T13:49:07.120582+00:00",
      "rerun_task_ids": [
        "B0_s0_t7",
        "C0_s0_t7",
        "N0_s0_t7",
        "S0_s0_t7"
      ],
      "reused_task_ids": [
        "B0_s0_t0",
        "B0_s0_t1",
        "B0_s0_t2",
        "B0_s0_t3",
        "B0_s0_t4",
        "B0_s0_t5",
        "B0_s0_t6",
        "B0_s0_t8",
        "B0_s1_t0",
        "B0_s1_t1",
        "B0_s1_t2",
        "B0_s1_t3",
        "B0_s1_t4",
        "B0_s1_t5",
        "B0_s1_t6",
        "B0_s1_t7",
        "B0_s1_t8",
        "C0_s0_t0",
        "C0_s0_t1",
        "C0_s0_t2",
        "C0_s0_t3",
        "C0_s0_t4",
        "C0_s0_t5",
        "C0_s0_t6",
        "C0_s0_t8",
        "C0_s1_t0",
        "C0_s1_t1",
        "C0_s1_t2",
        "C0_s1_t3",
        "C0_s1_t4",
        "C0_s1_t5",
        "C0_s1_t6",
        "C0_s1_t7",
        "C0_s1_t8",
        "N0_s0_t0",
        "N0_s0_t1",
        "N0_s0_t2",
        "N0_s0_t3",
        "N0_s0_t4",
        "N0_s0_t5",
        "N0_s0_t6",
        "N0_s0_t8",
        "N0_s1_t0",
        "N0_s1_t1",
        "N0_s1_t2",
        "N0_s1_t3",
        "N0_s1_t4",
        "N0_s1_t5",
        "N0_s1_t6",
        "N0_s1_t7",
        "N0_s1_t8",
        "P0_s0_t0",
        "P0_s0_t1",
        "P0_s0_t2",
        "P0_s0_t3",
        "P0_s0_t4",
        "P0_s0_t5",
        "P0_s0_t6",
        "P0_s0_t7",
        "P0_s0_t8",
        "P0_s1_t0",
        "P0_s1_t1",
        "P0_s1_t2",
        "P0_s1_t3",
        "P0_s1_t4",
        "P0_s1_t5",
        "P0_s1_t6",
        "P0_s1_t7",
        "P0_s1_t8",
        "S0_s0_t0",
        "S0_s0_t1",
        "S0_s0_t2",
        "S0_s0_t3",
        "S0_s0_t4",
        "S0_s0_t5",
        "S0_s0_t6",
        "S0_s0_t8",
        "S0_s1_t0",
        "S0_s1_t1",
        "S0_s1_t2",
        "S0_s1_t3",
        "S0_s1_t4",
        "S0_s1_t5",
        "S0_s1_t6",
        "S0_s1_t7",
        "S0_s1_t8"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-ael-v0.1-repair2/SOURCE_REUSE_MANIFEST.json",
        "sha256": "5672a8f9290a86f1576680b994222fd1a3a61b6b673541afc2bb51ed06e64b78"
      }
    },
    {
      "attempt_class": "explicit_ael_missing_only_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair1/AUTHORIZATION.md",
      "campaign_id": "dsainet-bsu-v0.1-20260925",
      "failed_run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-25_dsainet_bsu_v0_1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 23.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 76,
        "recorded_at": "2026-09-25T15:43:00.608658+00:00",
        "round_id": "dsa-bsu-v0.1",
        "run_prefix": "2026-09-25_dsainet_bsu_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-25T15:43:30.914525+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-25T15:43:33.177841+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T15:43:55.997035+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8f7a9eb643631b2a1405fe59569172434e7e7e42a1e635e4b17be5ccbd73a84e",
                "execution_seconds": 8.53479290008545,
                "queue_seconds": 12.06078553199768,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1",
                "transaction_id": "2026-09-25_dsainet_bsu_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 20.59557843208313
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T03:18:35.653588+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "8f7a9eb643631b2a1405fe59569172434e7e7e42a1e635e4b17be5ccbd73a84e",
                "execution_seconds": 11493.862538576126,
                "queue_seconds": 621.4084074497223,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_bsu_v0_1-full-w1",
                "transaction_id": "2026-09-25_dsainet_bsu_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12115.270946025848
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-26T12:17:20.092097+00:00",
      "rerun_task_ids": [
        "CA_s0_t3",
        "CA_s0_t4",
        "CA_s0_t5",
        "CA_s0_t6",
        "CA_s0_t7",
        "CA_s0_t8",
        "CA_s1_t0",
        "CA_s1_t1",
        "CA_s1_t2",
        "CA_s1_t3",
        "CA_s1_t4",
        "CA_s1_t5",
        "CA_s1_t6",
        "CA_s1_t7",
        "CA_s1_t8",
        "FE_s1_t8"
      ],
      "reused_task_ids": [
        "CA_s0_t0",
        "CA_s0_t1",
        "CA_s0_t2",
        "CE_s0_t0",
        "CE_s0_t1",
        "CE_s0_t2",
        "CE_s0_t3",
        "CE_s0_t4",
        "CE_s0_t5",
        "CE_s0_t6",
        "CE_s0_t7",
        "CE_s0_t8",
        "CE_s1_t0",
        "CE_s1_t1",
        "CE_s1_t2",
        "CE_s1_t3",
        "CE_s1_t4",
        "CE_s1_t5",
        "CE_s1_t6",
        "CE_s1_t7",
        "CE_s1_t8",
        "FA_s0_t0",
        "FA_s0_t1",
        "FA_s0_t2",
        "FA_s0_t3",
        "FA_s0_t4",
        "FA_s0_t5",
        "FA_s0_t6",
        "FA_s0_t7",
        "FA_s0_t8",
        "FA_s1_t0",
        "FA_s1_t1",
        "FA_s1_t2",
        "FA_s1_t3",
        "FA_s1_t4",
        "FA_s1_t5",
        "FA_s1_t6",
        "FA_s1_t7",
        "FA_s1_t8",
        "FE_s0_t0",
        "FE_s0_t1",
        "FE_s0_t2",
        "FE_s0_t3",
        "FE_s0_t4",
        "FE_s0_t5",
        "FE_s0_t6",
        "FE_s0_t7",
        "FE_s0_t8",
        "FE_s1_t0",
        "FE_s1_t1",
        "FE_s1_t2",
        "FE_s1_t3",
        "FE_s1_t4",
        "FE_s1_t5",
        "FE_s1_t6",
        "FE_s1_t7"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair1/SOURCE_REUSE_MANIFEST.json",
        "sha256": "1beb9d484abe8d622371a6a1f8d64c7fed2269b9ca32967fc57cf78409b140fc"
      }
    },
    {
      "attempt_class": "explicit_ael_missing_only_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair2/AUTHORIZATION.md",
      "campaign_id": "dsainet-bsu-v0.1-20260925",
      "failed_run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-26_dsainet_bsu_v0_1_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.07,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 76,
        "recorded_at": "2026-09-26T12:17:39.162841+00:00",
        "round_id": "dsa-bsu-v0.1-repair1",
        "run_prefix": "2026-09-26_dsainet_bsu_v0_1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-26T12:18:27.568318+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-26T12:18:30.381486+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T12:18:44.697908+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0dc99a7d34126da5b37a8af026edbfe582e5be6952382fe06bcc66c21eddd7ca",
                "execution_seconds": 12.581054925918579,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-26_dsainet_bsu_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12.581054925918579
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T14:39:10.799714+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "0dc99a7d34126da5b37a8af026edbfe582e5be6952382fe06bcc66c21eddd7ca",
                "execution_seconds": 1299.3805923461914,
                "queue_seconds": 228.59621000289917,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_dsainet_bsu_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-26_dsainet_bsu_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1527.9768023490906
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-26T14:44:47.061970+00:00",
      "rerun_task_ids": [
        "CA_s1_t7"
      ],
      "reused_task_ids": [
        "CA_s0_t0",
        "CA_s0_t1",
        "CA_s0_t2",
        "CA_s0_t3",
        "CA_s0_t4",
        "CA_s0_t5",
        "CA_s0_t6",
        "CA_s0_t7",
        "CA_s0_t8",
        "CA_s1_t0",
        "CA_s1_t1",
        "CA_s1_t2",
        "CA_s1_t3",
        "CA_s1_t4",
        "CA_s1_t5",
        "CA_s1_t6",
        "CA_s1_t8",
        "CE_s0_t0",
        "CE_s0_t1",
        "CE_s0_t2",
        "CE_s0_t3",
        "CE_s0_t4",
        "CE_s0_t5",
        "CE_s0_t6",
        "CE_s0_t7",
        "CE_s0_t8",
        "CE_s1_t0",
        "CE_s1_t1",
        "CE_s1_t2",
        "CE_s1_t3",
        "CE_s1_t4",
        "CE_s1_t5",
        "CE_s1_t6",
        "CE_s1_t7",
        "CE_s1_t8",
        "FA_s0_t0",
        "FA_s0_t1",
        "FA_s0_t2",
        "FA_s0_t3",
        "FA_s0_t4",
        "FA_s0_t5",
        "FA_s0_t6",
        "FA_s0_t7",
        "FA_s0_t8",
        "FA_s1_t0",
        "FA_s1_t1",
        "FA_s1_t2",
        "FA_s1_t3",
        "FA_s1_t4",
        "FA_s1_t5",
        "FA_s1_t6",
        "FA_s1_t7",
        "FA_s1_t8",
        "FE_s0_t0",
        "FE_s0_t1",
        "FE_s0_t2",
        "FE_s0_t3",
        "FE_s0_t4",
        "FE_s0_t5",
        "FE_s0_t6",
        "FE_s0_t7",
        "FE_s0_t8",
        "FE_s1_t0",
        "FE_s1_t1",
        "FE_s1_t2",
        "FE_s1_t3",
        "FE_s1_t4",
        "FE_s1_t5",
        "FE_s1_t6",
        "FE_s1_t7",
        "FE_s1_t8"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair2/SOURCE_REUSE_MANIFEST.json",
        "sha256": "6b33cf4778b0becb136cebfccd04d7b892f0e07ac43443f33d649aa2f76a07ab"
      }
    },
    {
      "attempt_class": "explicit_bsu_audit_only_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair3/AUTHORIZATION.md",
      "campaign_id": "dsainet-bsu-v0.1-20260925",
      "failed_run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-26_dsainet_bsu_v0_1_repair2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.676,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 76,
        "recorded_at": "2026-09-26T14:44:50.027524+00:00",
        "round_id": "dsa-bsu-v0.1-repair2",
        "run_prefix": "2026-09-26_dsainet_bsu_v0_1_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-26T14:45:49.358622+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-26T14:45:51.637443+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T14:46:12.563470+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "708d5ddaafc290bc8bc51511ada0e09e2767f7f1a39f2a9cff5847b447a03399",
                "execution_seconds": 19.200015544891357,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-26_dsainet_bsu_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.200015544891357
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T15:25:43.358295+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "708d5ddaafc290bc8bc51511ada0e09e2767f7f1a39f2a9cff5847b447a03399",
                "execution_seconds": 1250.4396498203278,
                "queue_seconds": 1139.7656750679016,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-26_dsainet_bsu_v0_1_repair2-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2390.2053248882294
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-26T16:54:57.439942+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "708d5ddaafc290bc8bc51511ada0e09e2767f7f1a39f2a9cff5847b447a03399",
                "execution_seconds": 2374.6302008628845,
                "queue_seconds": 5369.927595376968,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-26_dsainet_bsu_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7744.557796239853
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T02:27:30.733060+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "708d5ddaafc290bc8bc51511ada0e09e2767f7f1a39f2a9cff5847b447a03399",
                "execution_seconds": 3314.370765209198,
                "queue_seconds": 6837.871200799942,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-26_dsainet_bsu_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-26_dsainet_bsu_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10152.24196600914
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-27T02:40:05.914548+00:00",
      "rerun_task_ids": [
        "CA_s0_t5",
        "CE_s0_t2",
        "FA_s0_t5",
        "FA_s1_t0",
        "FA_s1_t1",
        "FA_s1_t2",
        "FA_s1_t3",
        "FA_s1_t4",
        "FA_s1_t5",
        "FA_s1_t6",
        "FA_s1_t7",
        "FA_s1_t8",
        "FE_s0_t5",
        "FE_s0_t8",
        "FE_s1_t0"
      ],
      "reused_audit_task_ids": [
        "CA_s0_t0",
        "CA_s0_t1",
        "CA_s0_t2",
        "CA_s0_t3",
        "CA_s0_t4",
        "CA_s0_t6",
        "CA_s0_t7",
        "CA_s0_t8",
        "CA_s1_t0",
        "CA_s1_t1",
        "CA_s1_t2",
        "CA_s1_t3",
        "CA_s1_t4",
        "CA_s1_t5",
        "CA_s1_t6",
        "CA_s1_t7",
        "CA_s1_t8",
        "CE_s0_t0",
        "CE_s0_t1",
        "CE_s0_t3",
        "CE_s0_t4",
        "CE_s0_t5",
        "CE_s0_t6",
        "CE_s0_t7",
        "CE_s0_t8",
        "CE_s1_t0",
        "CE_s1_t1",
        "CE_s1_t2",
        "CE_s1_t3",
        "CE_s1_t4",
        "CE_s1_t5",
        "CE_s1_t6",
        "CE_s1_t7",
        "CE_s1_t8",
        "FA_s0_t0",
        "FA_s0_t1",
        "FA_s0_t2",
        "FA_s0_t3",
        "FA_s0_t4",
        "FA_s0_t6",
        "FA_s0_t7",
        "FA_s0_t8",
        "FE_s0_t0",
        "FE_s0_t1",
        "FE_s0_t2",
        "FE_s0_t3",
        "FE_s0_t4",
        "FE_s0_t6",
        "FE_s0_t7",
        "FE_s1_t1",
        "FE_s1_t2",
        "FE_s1_t3",
        "FE_s1_t4",
        "FE_s1_t5",
        "FE_s1_t6",
        "FE_s1_t7",
        "FE_s1_t8"
      ],
      "reused_task_ids": [
        "CA_s0_t0",
        "CA_s0_t1",
        "CA_s0_t2",
        "CA_s0_t3",
        "CA_s0_t4",
        "CA_s0_t5",
        "CA_s0_t6",
        "CA_s0_t7",
        "CA_s0_t8",
        "CA_s1_t0",
        "CA_s1_t1",
        "CA_s1_t2",
        "CA_s1_t3",
        "CA_s1_t4",
        "CA_s1_t5",
        "CA_s1_t6",
        "CA_s1_t7",
        "CA_s1_t8",
        "CE_s0_t0",
        "CE_s0_t1",
        "CE_s0_t2",
        "CE_s0_t3",
        "CE_s0_t4",
        "CE_s0_t5",
        "CE_s0_t6",
        "CE_s0_t7",
        "CE_s0_t8",
        "CE_s1_t0",
        "CE_s1_t1",
        "CE_s1_t2",
        "CE_s1_t3",
        "CE_s1_t4",
        "CE_s1_t5",
        "CE_s1_t6",
        "CE_s1_t7",
        "CE_s1_t8",
        "FA_s0_t0",
        "FA_s0_t1",
        "FA_s0_t2",
        "FA_s0_t3",
        "FA_s0_t4",
        "FA_s0_t5",
        "FA_s0_t6",
        "FA_s0_t7",
        "FA_s0_t8",
        "FA_s1_t0",
        "FA_s1_t1",
        "FA_s1_t2",
        "FA_s1_t3",
        "FA_s1_t4",
        "FA_s1_t5",
        "FA_s1_t6",
        "FA_s1_t7",
        "FA_s1_t8",
        "FE_s0_t0",
        "FE_s0_t1",
        "FE_s0_t2",
        "FE_s0_t3",
        "FE_s0_t4",
        "FE_s0_t5",
        "FE_s0_t6",
        "FE_s0_t7",
        "FE_s0_t8",
        "FE_s1_t0",
        "FE_s1_t1",
        "FE_s1_t2",
        "FE_s1_t3",
        "FE_s1_t4",
        "FE_s1_t5",
        "FE_s1_t6",
        "FE_s1_t7",
        "FE_s1_t8"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair3/SOURCE_REUSE_MANIFEST.json",
        "sha256": "708f6d4babdd71a42518277f5baf96364f5ba97b13283944af1f3e6cf3b6135b"
      }
    },
    {
      "attempt_class": "explicit_ces_technical_aggregation_repair",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair1/AUTHORIZATION.md",
      "campaign_id": "dsainet-ces-v0.1-20260927",
      "failed_run_id": "2026-09-27_dsainet_ces_v0_1-full-w1",
      "new_formal_tasks": 36,
      "previous_active_run": {
        "bundle_id": "2026-09-27_dsainet_ces_v0_1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 11.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-27T09:06:28.334808+00:00",
        "round_id": "dsa-ces-v0.1",
        "run_prefix": "2026-09-27_dsainet_ces_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-27T09:09:57.244430+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_dsainet_ces_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-27T09:10:11.032099+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_dsainet_ces_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T09:10:29.352520+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-27_dsainet_ces_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b62e197225754fe5c9497baed56227f256c23dc88acc56227e36bdd13c68abb4",
                "execution_seconds": 2.67767333984375,
                "queue_seconds": 14.910809993743896,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_dsainet_ces_v0_1-full-w1",
                "transaction_id": "2026-09-27_dsainet_ces_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 17.588483333587646
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T15:20:59.038941+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-27_dsainet_ces_v0_1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "b62e197225754fe5c9497baed56227f256c23dc88acc56227e36bdd13c68abb4",
                "execution_seconds": 52.49685525894165,
                "queue_seconds": 34.777644634246826,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_dsainet_ces_v0_1-full-w1",
                "transaction_id": "2026-09-27_dsainet_ces_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 87.27449989318848
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-27T15:30:26.208463+00:00",
      "reused_task_ids": [
        "smoke_CM",
        "smoke_FM"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair1/SOURCE_REUSE_MANIFEST.json",
        "sha256": "1ce4ad1bd69e3d70d17e0411f245508c8a4959de24b9da04a94aa8b1ec40aabd"
      }
    },
    {
      "attempt_class": "explicit_ces_two_missing_fit_recovery",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair2/AUTHORIZATION.md",
      "campaign_id": "dsainet-ces-v0.1-20260927",
      "failed_run_id": "2026-09-27_dsainet_ces_v0_1_repair1-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-27_dsainet_ces_v0_1_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.984,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-27T15:30:36.877022+00:00",
        "round_id": "dsa-ces-v0.1-repair1",
        "run_prefix": "2026-09-27_dsainet_ces_v0_1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-27T15:31:12.521443+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_dsainet_ces_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-27T15:31:14.141033+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_dsainet_ces_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T15:31:45.177504+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-27_dsainet_ces_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4460bdeb325992ebcc9f060336fa3015a1f7b91dc6416245f43ec90df16a87d9",
                "execution_seconds": 29.806356191635132,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_dsainet_ces_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-27_dsainet_ces_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 29.806356191635132
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-28T06:17:36.614163+00:00",
      "rerun_task_ids": [
        "CM_s0_t7",
        "CM_s1_t0"
      ],
      "reused_task_ids": [
        "CM_s0_t0",
        "CM_s0_t1",
        "CM_s0_t2",
        "CM_s0_t3",
        "CM_s0_t4",
        "CM_s0_t5",
        "CM_s0_t6",
        "CM_s0_t8",
        "CM_s1_t1",
        "CM_s1_t2",
        "CM_s1_t3",
        "CM_s1_t4",
        "CM_s1_t5",
        "CM_s1_t6",
        "CM_s1_t7",
        "CM_s1_t8",
        "FM_s0_t0",
        "FM_s0_t1",
        "FM_s0_t2",
        "FM_s0_t3",
        "FM_s0_t4",
        "FM_s0_t5",
        "FM_s0_t6",
        "FM_s0_t7",
        "FM_s0_t8",
        "FM_s1_t0",
        "FM_s1_t1",
        "FM_s1_t2",
        "FM_s1_t3",
        "FM_s1_t4",
        "FM_s1_t5",
        "FM_s1_t6",
        "FM_s1_t7",
        "FM_s1_t8"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair2/SOURCE_REUSE_MANIFEST.json",
        "sha256": "73725377214e1d5446b749f5d2875b600782fcdb9478b987b650f7be0163d6db"
      }
    },
    {
      "attempt_class": "explicit_ces_two_missing_fit_recovery",
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair3/AUTHORIZATION.md",
      "campaign_id": "dsainet-ces-v0.1-20260927",
      "failed_run_id": "2026-09-28_dsainet_ces_v0_1_repair2-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-28_dsainet_ces_v0_1_repair2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 5.393,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-28T06:20:02.731239+00:00",
        "round_id": "dsa-ces-v0.1-repair2",
        "run_prefix": "2026-09-28_dsainet_ces_v0_1_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-28T06:25:32.620610+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-28T06:25:49.079819+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T06:26:20.832130+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair2-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "f637488b99f0f47464a4fd11212f28f5ae4b2a60321df6b9f9b6447a050842cf",
                "execution_seconds": 8.672837018966675,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-28_dsainet_ces_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-28_dsainet_ces_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.672837018966675
              }
            }
          }
        ]
      },
      "recorded_at": "2026-09-28T07:16:43.701511+00:00",
      "rerun_task_ids": [
        "CM_s0_t7",
        "CM_s1_t0"
      ],
      "reused_task_ids": [
        "CM_s0_t0",
        "CM_s0_t1",
        "CM_s0_t2",
        "CM_s0_t3",
        "CM_s0_t4",
        "CM_s0_t5",
        "CM_s0_t6",
        "CM_s0_t8",
        "CM_s1_t1",
        "CM_s1_t2",
        "CM_s1_t3",
        "CM_s1_t4",
        "CM_s1_t5",
        "CM_s1_t6",
        "CM_s1_t7",
        "CM_s1_t8",
        "FM_s0_t0",
        "FM_s0_t1",
        "FM_s0_t2",
        "FM_s0_t3",
        "FM_s0_t4",
        "FM_s0_t5",
        "FM_s0_t6",
        "FM_s0_t7",
        "FM_s0_t8",
        "FM_s1_t0",
        "FM_s1_t1",
        "FM_s1_t2",
        "FM_s1_t3",
        "FM_s1_t4",
        "FM_s1_t5",
        "FM_s1_t6",
        "FM_s1_t7",
        "FM_s1_t8"
      ],
      "scientific_decision": false,
      "source_ledger_ref": {
        "path": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair2/LAUNCH_STATUS.json",
        "sha256": "f166160f6520523d9e2f733497a9b231a40a95d5471b5cc8ad7788f7d677ef1b"
      }
    },
    {
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair1/AUTHORIZATION.md",
      "failed_run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
      "new_fits": 1054,
      "previous_active_run": {
        "bundle_id": "2026-09-29_dsainet_pfc_xds_v0_1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 70.766,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 1184,
        "recorded_at": "2026-09-28T17:19:48.013513+00:00",
        "round_id": "dsa-pfc-xds-v0.1",
        "run_prefix": "2026-09-29_dsainet_pfc_xds_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-28T17:21:19.428626+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-28T17:22:33.193522+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T17:23:07.163068+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f22b2dfbb67aa7a2197166a3b403e508c7fa9726923ce20a599200e66d7a7575",
                "execution_seconds": 18.0113627910614,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.0113627910614
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T17:25:07.283051+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f22b2dfbb67aa7a2197166a3b403e508c7fa9726923ce20a599200e66d7a7575",
                "execution_seconds": 79.27274370193481,
                "queue_seconds": 58.8441367149353,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 138.11688041687012
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T02:24:25.836322+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "f22b2dfbb67aa7a2197166a3b403e508c7fa9726923ce20a599200e66d7a7575",
                "execution_seconds": 19129.54788541794,
                "queue_seconds": 549.629141330719,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19679.177026748657
              }
            }
          }
        ]
      },
      "reason": "user-authorized XDS startup and transport recovery",
      "recorded_at": "2026-09-29T02:40:09.542203+00:00",
      "replacement_round_id": "dsa-pfc-xds-v0.1-repair1",
      "reused_tasks": 126,
      "scientific_decision": false,
      "source_identity": {
        "contract_sha256": "f22b2dfbb67aa7a2197166a3b403e508c7fa9726923ce20a599200e66d7a7575",
        "run_id": "2026-09-29_dsainet_pfc_xds_v0_1-full-w1",
        "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1-tx"
      },
      "source_ledger": {
        "path": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair1/SOURCE_REUSE_MANIFEST.json",
        "sha256": "074e760a7b33c9eecc9fe971e949a8fb0b36527a2fe208b79842818157e5b1cb"
      }
    },
    {
      "failed_run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 61.569,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 1184,
        "recorded_at": "2026-09-29T02:40:30.387531+00:00",
        "round_id": "dsa-pfc-xds-v0.1-repair1",
        "run_prefix": "2026-09-29_dsainet_pfc_xds_v0_1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-29T02:42:18.607489+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-29T02:43:38.577880+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T02:44:08.667112+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f506484eebfad01b60eb98985c8f4bedea23fc3679e3984b509e92da3fe02a51",
                "execution_seconds": 13.28366732597351,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.28366732597351
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T05:38:09.867094+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f506484eebfad01b60eb98985c8f4bedea23fc3679e3984b509e92da3fe02a51",
                "execution_seconds": 10454.161110639572,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10454.161110639572
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T08:32:54.273663+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "observation_ref": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair2/LATEST_REMOTE_STATUS.json",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "f506484eebfad01b60eb98985c8f4bedea23fc3679e3984b509e92da3fe02a51",
                "execution_seconds": 20718.343574285507,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20718.343574285507
              },
              "transport_host": "[REDACTED_MACHINE]"
            }
          }
        ]
      },
      "reason": "Settlement repair and GPU2 containment; user-authorized dataset-separated recovery",
      "recorded_at": "2026-09-29T08:41:48.685354+00:00",
      "scientific_decision": false,
      "source_identity": {
        "contract_sha256": "f506484eebfad01b60eb98985c8f4bedea23fc3679e3984b509e92da3fe02a51",
        "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
        "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-tx"
      }
    },
    {
      "failed_run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 56.054,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 92,
        "recorded_at": "2026-09-29T08:42:37.243473+00:00",
        "round_id": "dsa-pfc-xds-v0.1-repair2-004",
        "run_prefix": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-29T08:43:55.125033+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-29T08:45:35.248283+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T08:51:53.930084+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d2265c46eccb3826e8c06657aa5fc5e5760a61da5070bac26f2238441f6842dd",
                "execution_seconds": 18.164737224578857,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair2_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.164737224578857
              }
            }
          }
        ]
      },
      "reason": "004 stopped before target: incomplete CUDA RNG in repair1 fits; preserve gate and retrain exact invalid units",
      "recorded_at": "2026-09-29T08:53:13.379093+00:00",
      "scientific_decision": false,
      "source_identity": {
        "contract_sha256": "f506484eebfad01b60eb98985c8f4bedea23fc3679e3984b509e92da3fe02a51",
        "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-full-w1",
        "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair1-tx"
      }
    },
    {
      "failed_run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
      "previous_active_run": {
        "bundle_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 55.855,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 92,
        "recorded_at": "2026-09-29T08:53:23.823154+00:00",
        "round_id": "dsa-pfc-xds-v0.1-repair3-004",
        "run_prefix": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-29T08:54:00.468631+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-29T08:57:02.584987+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T08:57:28.520272+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 19.79321265220642,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.79321265220642
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:20:49.254104+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1122.8735942840576,
                "queue_seconds": 297.70758867263794,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1420.5811829566956
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:21:46.769331+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1122.8733389377594,
                "queue_seconds": 355.2381932735443,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1478.1115322113037
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:22:38.558493+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1123.8445744514465,
                "queue_seconds": 406.0590169429779,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1529.9035913944244
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:25:23.850890+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1189.637226819992,
                "queue_seconds": 505.5571391582489,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1695.194365978241
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:26:25.180805+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1189.63432097435,
                "queue_seconds": 566.8812882900238,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1756.5156092643738
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:27:20.002082+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1190.0646805763245,
                "queue_seconds": 621.2819628715515,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1811.346643447876
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:28:12.852900+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1190.0666086673737,
                "queue_seconds": 674.1444864273071,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1864.2110950946808
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:29:05.708185+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1230.9652771949768,
                "queue_seconds": 686.1024312973022,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1917.067708492279
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:29:58.651578+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1251.0091021060944,
                "queue_seconds": 719.0036234855652,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 1970.0127255916595
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:30:51.387683+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1271.0255136489868,
                "queue_seconds": 751.7242362499237,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2022.7497498989105
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:31:44.651877+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1271.0251016616821,
                "queue_seconds": 804.9924559593201,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2076.017557621002
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:32:37.670945+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1271.023344039917,
                "queue_seconds": 858.0128331184387,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2129.0361771583557
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:33:31.318011+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1292.5274333953857,
                "queue_seconds": 890.1564702987671,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2182.683903694153
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:34:23.777670+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1306.3186490535736,
                "queue_seconds": 928.8340442180634,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2235.152693271637
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:35:17.133058+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1329.9341394901276,
                "queue_seconds": 958.5824456214905,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2288.516585111618
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:36:11.690631+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1329.9333906173706,
                "queue_seconds": 1013.1393814086914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2343.072772026062
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:37:04.499624+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1329.9321658611298,
                "queue_seconds": 1065.945232629776,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2395.8773984909058
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:37:56.691397+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1329.934163570404,
                "queue_seconds": 1118.1432795524597,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2448.0774431228638
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:38:48.758717+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1330.0692727565765,
                "queue_seconds": 1170.0776054859161,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2500.1468782424927
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:39:40.148848+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1330.0714137554169,
                "queue_seconds": 1221.472338438034,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2551.543752193451
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:40:33.114517+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1330.0658786296844,
                "queue_seconds": 1274.42902469635,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2604.4949033260345
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:41:26.109231+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1330.0676743984222,
                "queue_seconds": 1327.4276123046875,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2657.4952867031097
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:42:21.556584+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1330.888065814972,
                "queue_seconds": 1382.0638461112976,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2712.9519119262695
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:43:14.923846+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1330.95818734169,
                "queue_seconds": 1435.3662025928497,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2766.32438993454
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:44:08.306483+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1333.6416728496552,
                "queue_seconds": 1486.0720596313477,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2819.713732481003
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:45:01.852745+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1334.319331407547,
                "queue_seconds": 1538.9389989376068,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2873.258330345154
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:45:53.989640+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1336.7680914402008,
                "queue_seconds": 1588.6305425167084,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2925.398633956909
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:46:46.427130+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1336.8624830245972,
                "queue_seconds": 1640.9810254573822,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 2977.8435084819794
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:47:39.450000+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1337.5703353881836,
                "queue_seconds": 1693.2926888465881,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 3030.8630242347717
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:48:32.440553+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1337.569192647934,
                "queue_seconds": 1746.2864112854004,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 3083.8556039333344
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:49:25.138742+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1376.192167043686,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3136.558357000351
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:50:17.800449+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1428.8461689949036,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3189.2123589515686
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:51:10.529898+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1481.5901556015015,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3241.9563455581665
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:52:03.037912+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1534.1003603935242,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3294.466550350189
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:52:55.236636+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1586.3015613555908,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3346.667751312256
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:53:48.219014+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1639.27778506279,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3399.643975019455
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:54:40.121112+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1691.1878471374512,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3451.554037094116
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:55:32.444263+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1743.5152795314789,
                "queue_seconds": 1760.366189956665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3503.881469488144
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:56:24.403100+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1776.4573321342468,
                "queue_seconds": 1779.3855743408203,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 3555.842906475067
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:57:17.367953+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1808.3536028862,
                "queue_seconds": 1800.4534945487976,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3608.8070974349976
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:58:11.805002+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1838.647133588791,
                "queue_seconds": 1824.599074602127,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": true,
                "wall_seconds": 3663.246208190918
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:59:04.763739+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1875.6570613384247,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3716.207801103592
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T09:59:57.467471+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1928.3691651821136,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3768.919904947281
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:00:49.725210+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 1980.6228404045105,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3821.1735801696777
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:01:42.060310+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2032.9630951881409,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3873.513834953308
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:02:35.697571+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2086.603851556778,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3927.154591321945
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:03:29.916579+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2140.8236191272736,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3981.374358892441
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:04:23.477301+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2194.386885166168,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4034.9376249313354
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:05:16.410567+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:06:07.380301+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:07:00.599644+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:07:52.071141+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:08:43.755000+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:09:36.133527+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:10:28.756504+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:11:21.646078+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:12:14.235925+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:13:04.685448+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:13:54.739431+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:14:44.731065+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:15:34.850591+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:16:24.908845+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:17:15.418071+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:18:05.496917+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:18:55.608269+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:19:45.701960+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:20:35.931324+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:21:25.688848+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:22:15.585294+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:23:05.238780+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:23:55.038405+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:24:44.694744+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:25:34.472012+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:26:24.181900+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:27:13.938895+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:28:03.758335+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:28:53.519923+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:29:43.176925+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:30:32.964451+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:31:22.777037+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:32:12.606424+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:33:02.317742+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:33:52.051646+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:34:41.570209+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:35:31.257586+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:36:20.930239+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:37:10.838236+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:38:00.633835+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:38:50.411621+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:39:40.141131+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:40:30.337639+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:41:20.218350+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:42:10.033982+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:42:59.801232+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:43:49.605568+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:44:39.371736+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:45:29.191443+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:46:18.835285+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:47:08.655078+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:47:58.418257+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:48:48.239026+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:49:38.127918+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:50:28.019943+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:51:17.836302+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:52:07.585101+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:52:57.387065+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:53:47.206256+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:54:37.118685+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:55:26.969181+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:56:16.860032+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:57:06.671826+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:57:56.642158+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:58:46.419249+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T10:59:36.227058+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T11:00:26.055020+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-29T11:01:16.032493+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "full",
              "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d31ee7ce5dfcd8e8919641bf21287290bd05ddd2ca8ffb316242d4616256bab2",
                "execution_seconds": 2232.2230002880096,
                "queue_seconds": 1840.5507397651672,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-full-w1",
                "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair3_004-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4072.773740053177
              }
            }
    
```
