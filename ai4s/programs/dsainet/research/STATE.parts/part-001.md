# State 阅读分段 1

完整脱敏文件：`ai4s/programs/dsainet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`15741b6eaf0eeabee856b88d6540a45fa77b8f28eaea5e2498180068c490c64b`。UTF-8 字节范围：[0, 500000) / 1911423。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
{
  "active_local_experiment": null,
  "active_operation": null,
  "active_research": null,
  "active_round": "dsainet-coupled-reindexed-readout-r1",
  "active_run": {
    "bundle_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1_bundle",
    "dispatch_status": "REMOTE_ACCEPTED",
    "estimated_training_hours": 15.0,
    "execution_mode": "user_managed",
    "executor_id": "lab10",
    "planned_units": 230,
    "recorded_at": "2026-12-28T12:29:36.145843+00:00",
    "round_id": "dsainet-coupled-reindexed-readout-r1",
    "run_prefix": "2026-12-28_dsainet_coupled_reindexed_readout_r1",
    "transaction_operations": [
      {
        "operation": "upload",
        "recorded_at": "2026-12-28T12:30:34.376003+00:00",
        "result": {
          "action": "UPLOADED",
          "monitor_powershell": "[REDACTED_MACHINE]",
          "run_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-full-w1"
        }
      },
      {
        "operation": "launch",
        "recorded_at": "2026-12-28T12:30:40.982564+00:00",
        "result": {
          "action": "SUBMISSION_SENT_NOT_VERIFIED",
          "monitor_powershell": "[REDACTED_MACHINE]",
          "run_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-full-w1"
        }
      },
      {
        "operation": "probe",
        "recorded_at": "2026-12-28T12:30:57.296311+00:00",
        "result": {
          "action": "RECONCILE_SAME_NODE",
          "node_id": "smoke",
          "run_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-full-w1",
          "status": "RUNNING",
          "timing": {
            "contract_sha256": "82eba0363b59c3eb8ba473567914bd52e361864c50681a5a9214bed75195f4d5",
            "execution_seconds": 9.301759004592896,
            "queue_seconds": 3.704895257949829,
            "queue_time_policy": "exclude_resource_wait",
            "run_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-full-w1",
            "transaction_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-tx",
            "waiting_for_resources": false,
            "wall_seconds": 13.006654262542725
          }
        }
      }
    ]
  },
  "active_run_history": [
    {
      "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_bundle",
      "dispatch_status": "REMOTE_ACCEPTED",
      "estimated_training_hours": 1.5,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 19,
      "recorded_at": "2026-11-25T16:45:57.879233+00:00",
      "replaced_by": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-full-w1",
      "round_id": "dsainet-b0-masked-central-aux-r1",
      "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1",
      "terminal_ledger": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\PARENT_TERMINAL_LEDGER.json",
      "terminal_ledger_sha256": "94cb64991ba34a712f150b0cd15b7b11fcc39825367d54d2f14a5ecc011d8b5f",
      "terminal_status": "FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-25T16:46:38.185990+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1"
          }
        },
        {
          "operation": "launch",
          "recorded_at": "2026-11-25T16:46:42.033010+00:00",
          "result": {
            "action": "SUBMISSION_SENT_NOT_VERIFIED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1"
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-25T16:47:10.162320+00:00",
          "result": {
            "action": "WAIT_FOR_RESOURCES",
            "node_id": "smoke",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1",
            "status": "RUNNING",
            "timing": {
              "contract_sha256": "3a607d99d3beb83111e164e9cf6672843ccc097a69461cc91f411d7828523b84",
              "execution_seconds": 3.443485736846924,
              "queue_seconds": 22.871602535247803,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-tx",
              "waiting_for_resources": true,
              "wall_seconds": 26.315088272094727
            }
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-26T06:35:18.365822+00:00",
          "result": {
            "action": "RECONCILE_SAME_NODE",
            "node_id": "screen",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1",
            "status": "FAILED",
            "timing": {
              "contract_sha256": "3a607d99d3beb83111e164e9cf6672843ccc097a69461cc91f411d7828523b84",
              "execution_seconds": 5069.212052345276,
              "queue_seconds": 1519.3339467048645,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-tx",
              "waiting_for_resources": false,
              "wall_seconds": 6588.54599905014
            }
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1_bundle",
      "dispatch_status": "REMOTE_ACCEPTED",
      "estimated_training_hours": 0.75,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 4,
      "recorded_at": "2026-11-26T08:05:30.940536+00:00",
      "recovery_parent_contract_sha256": "3a607d99d3beb83111e164e9cf6672843ccc097a69461cc91f411d7828523b84",
      "recovery_parent_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1-full-w1",
      "recovery_tasks": [
        "B0_s1_t5",
        "C0_s1_t5",
        "P0_s1_t5"
      ],
      "replaced_by": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair2-full-w1",
      "round_id": "dsainet-b0-masked-central-aux-r1-repair1",
      "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1",
      "terminal_ledger": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\REPAIR1_TERMINAL_LEDGER.json",
      "terminal_ledger_sha256": "969d9d5d6b1c540bb8c5d01badd0a5b0a2da668085af8966ad079dc64d9dc45c",
      "terminal_status": "FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T08:12:37.977894+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-full-w1"
          }
        },
        {
          "operation": "launch",
          "recorded_at": "2026-11-26T08:13:03.335586+00:00",
          "result": {
            "action": "SUBMISSION_SENT_NOT_VERIFIED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-full-w1"
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-26T08:13:46.337494+00:00",
          "result": {
            "action": "RECONCILE_SAME_NODE",
            "node_id": "preflight",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-full-w1",
            "status": "FAILED",
            "timing": {
              "contract_sha256": "af536c569a51d1da97178b33d83e661f50b36fce255f5d6240d72e8050d53e3f",
              "execution_seconds": 3.9975078105926514,
              "queue_seconds": 0.8215837478637695,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-tx",
              "waiting_for_resources": false,
              "wall_seconds": 4.819091558456421
            }
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair2_bundle",
      "dispatch_status": "PENDING_UPLOAD",
      "estimated_training_hours": 0.749,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "launch_block_evidence": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\REPAIR2_LAUNCH_BLOCK.json",
      "launch_block_evidence_sha256": "c643bb57bbcee4df3ff9eaa9a1c466634e5df6783d5c14f67eeb09d4a7b28b2f",
      "launch_performed": false,
      "planned_units": 4,
      "preserved_campaign_queue_seconds": 1520.1555304527283,
      "recorded_at": "2026-11-26T08:29:13.003408+00:00",
      "recovery_parent_contract_sha256": "af536c569a51d1da97178b33d83e661f50b36fce255f5d6240d72e8050d53e3f",
      "recovery_parent_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair1-full-w1",
      "recovery_tasks": [
        "B0_s1_t5",
        "P0_s1_t5",
        "C0_s1_t5"
      ],
      "registration_receipt": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\REPAIR2_REGISTRATION_PREFLIGHT_RECEIPT.json",
      "registration_receipt_sha256": "15b960a6879c4b5b1a5af4607dc25ffb61726a447c026972b7d020207d953e31",
      "replaced_by": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-full-w1",
      "round_id": "dsainet-b0-masked-central-aux-r1-repair2",
      "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair2",
      "terminal_status": "UPLOADED_LAUNCH_BLOCKED_BUDGET",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T08:36:23.417261+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair2-full-w1"
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3_bundle",
      "dispatch_status": "REMOTE_ACCEPTED",
      "estimated_training_hours": 0.444,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 4,
      "predecessor_launch_block_sha256": "c643bb57bbcee4df3ff9eaa9a1c466634e5df6783d5c14f67eeb09d4a7b28b2f",
      "predecessor_launch_performed": false,
      "predecessor_upload_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair2-full-w1",
      "preserved_campaign_queue_seconds": 1520.1555304527283,
      "recorded_at": "2026-11-26T08:43:41.136152+00:00",
      "recovery_parent_contract_sha256": "312f7d8b85993a694c11e4de764431a9ad08786ec57648b1f9df03a3c7af422f",
      "recovery_parent_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair2-full-w1",
      "recovery_tasks": [
        "B0_s1_t5",
        "C0_s1_t5",
        "P0_s1_t5"
      ],
      "replaced_by": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair4-full-w1",
      "round_id": "dsainet-b0-masked-central-aux-r1-repair3",
      "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3",
      "terminal_ledger_ref": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\REPAIR3_TERMINAL_LEDGER.json",
      "terminal_ledger_sha256": "cbadf0926cbbe551dda43d3825a9c6af7fb90dfd279b6b8dc202782d52a3ba51",
      "terminal_status": "PREFLIGHT_FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T08:55:55.626689+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-full-w1"
          }
        },
        {
          "operation": "launch",
          "recorded_at": "2026-11-26T09:17:25.123294+00:00",
          "result": {
            "action": "SUBMISSION_SENT_NOT_VERIFIED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-full-w1"
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-26T09:18:09.894561+00:00",
          "result": {
            "action": "WAIT_FOR_RESOURCES",
            "node_id": "preflight",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-full-w1",
            "status": "RUNNING",
            "timing": {
              "contract_sha256": "fd00cd55389864135485b26931c2d675c7411742f0720bc0ae4ca62ea964366c",
              "execution_seconds": 2.063498020172119,
              "queue_seconds": 42.068156719207764,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-tx",
              "waiting_for_resources": true,
              "wall_seconds": 44.13165473937988
            }
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair4_bundle",
      "dispatch_status": "PENDING_UPLOAD",
      "estimated_training_hours": 0.443,
      "evidence_ref": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\REPAIR4_REMOTE_NOT_LAUNCHED.json",
      "evidence_sha256": "6c26ab187418fcd934e7e73fb4ba4e63d187efe6b45ddf5543a4ee8d8d1eaf09",
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "launch_performed": false,
      "planned_units": 4,
      "recorded_at": "2026-11-26T09:48:27.539906+00:00",
      "recovery_parent_contract_sha256": "fd00cd55389864135485b26931c2d675c7411742f0720bc0ae4ca62ea964366c",
      "recovery_parent_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair3-full-w1",
      "recovery_tasks": [
        "B0_s1_t5",
        "C0_s1_t5",
        "P0_s1_t5"
      ],
      "replaced_by": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-full-w1",
      "round_id": "dsainet-b0-masked-central-aux-r1-repair4",
      "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair4",
      "terminal_status": "UPLOADED_NOT_LAUNCHED_CPU_PREFLIGHT_FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T09:56:04.319138+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair4-full-w1"
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5_bundle",
      "dispatch_status": "REMOTE_ACCEPTED",
      "estimated_training_hours": 0.443,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 4,
      "recorded_at": "2026-11-26T12:14:39.586797+00:00",
      "recovery_parent_run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair4-full-w1",
      "recovery_tasks": [
        "B0_s1_t5",
        "C0_s1_t5",
        "P0_s1_t5"
      ],
      "replaced_by": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1",
      "round_id": "dsainet-b0-masked-central-aux-r1-repair5",
      "run_prefix": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5",
      "terminal_ledger_ref": "./ai4s\\programs\\dsainet\\research\\b0_masked_central_aux_20261126\\recovery_45m\\REPAIR5_TERMINAL_LEDGER.json",
      "terminal_ledger_sha256": "a470e8529f0a583c2b97ad8fe4c9c3bcee07dd6a397cb94fd27a5621c2240b3a",
      "terminal_status": "PREFLIGHT_FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T12:15:47.331356+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-full-w1"
          }
        },
        {
          "operation": "launch",
          "recorded_at": "2026-11-26T12:15:57.679964+00:00",
          "result": {
            "action": "SUBMISSION_SENT_NOT_VERIFIED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-full-w1"
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-26T12:16:04.177251+00:00",
          "result": {
            "action": "WAIT_FOR_RESOURCES",
            "node_id": "preflight",
            "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-full-w1",
            "status": "RUNNING",
            "timing": {
              "contract_sha256": "2245edea48bdb1b45e7f999caba049514e3a768afad645a86003f04d1424fc44",
              "execution_seconds": 3.6539390087127686,
              "queue_seconds": 1.2888820171356201,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair5-tx",
              "waiting_for_resources": true,
              "wall_seconds": 4.942821025848389
            }
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1_bundle",
      "dispatch_status": "REMOTE_ACCEPTED",
      "estimated_training_hours": 1.5,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 19,
      "recorded_at": "2026-11-26T13:54:58.314040+00:00",
      "replaced_by": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-full-w1",
      "round_id": "dsainet-b0-spatial-person-gradient-r1",
      "run_prefix": "2026-11-26_dsainet_b0_spatial_person_gradient_r1",
      "terminal_ledger_ref": "ai4s/programs/dsainet/research/serial_screen_20261126/ORIGINAL_COST_GATE_LEDGER.json",
      "terminal_ledger_sha256": "3a0a81325208b55c173366711012baf2cc64b61374a372f3025ae1f5814061d4",
      "terminal_status": "COST_GATE_FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T13:55:45.382529+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1-full-w1"
          }
        },
        {
          "operation": "launch",
          "recorded_at": "2026-11-26T13:55:49.685929+00:00",
          "result": {
            "action": "SUBMISSION_SENT_NOT_VERIFIED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1-full-w1"
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-26T13:55:56.456928+00:00",
          "result": {
            "action": "WAIT_FOR_RESOURCES",
            "node_id": "smoke",
            "run_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1-full-w1",
            "status": "RUNNING",
            "timing": {
              "contract_sha256": "6d07ce79eeafb095c9a6927d4cedcc6e7d6ac659d1e7c8b36a7afded848c1632",
              "execution_seconds": 4.001822233200073,
              "queue_seconds": 0.13460946083068848,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1-full-w1",
              "transaction_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1-tx",
              "waiting_for_resources": true,
              "wall_seconds": 4.136431694030762
            }
          }
        }
      ]
    },
    {
      "bundle_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1_bundle",
      "dispatch_status": "REMOTE_ACCEPTED",
      "estimated_training_hours": 1.75,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 19,
      "recorded_at": "2026-11-26T17:32:41.336029+00:00",
      "recovery_parent_contract_sha256": "6d07ce79eeafb095c9a6927d4cedcc6e7d6ac659d1e7c8b36a7afded848c1632",
      "recovery_parent_run_id": "2026-11-26_dsainet_b0_spatial_person_gradient_r1-full-w1",
      "replaced_by": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1",
      "round_id": "dsainet-b0-spatial-person-gradient-r1-budget1",
      "run_prefix": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1",
      "terminal_ledger_ref": "ai4s/programs/dsainet/research/serial_screen_20261126/BUDGET1_TERMINAL_LEDGER.json",
      "terminal_ledger_sha256": "1ae18c33b0316801da2c62b5ba117e63df6985ae352236c682a0a1369704907f",
      "terminal_status": "COST_GATE_FAILED",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-11-26T17:33:03.794621+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-full-w1"
          }
        },
        {
          "operation": "launch",
          "recorded_at": "2026-11-26T17:33:07.869687+00:00",
          "result": {
            "action": "SUBMISSION_SENT_NOT_VERIFIED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-full-w1"
          }
        },
        {
          "operation": "probe",
          "recorded_at": "2026-11-26T17:33:14.239302+00:00",
          "result": {
            "action": "WAIT_FOR_RESOURCES",
            "node_id": "smoke",
            "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-full-w1",
            "status": "RUNNING",
            "timing": {
              "contract_sha256": "d05e713363f6eb31316338a88a7c3c161fc64734955fd4e22fa7f1cd9926170e",
              "execution_seconds": 3.7795448303222656,
              "queue_seconds": 0.19938325881958008,
              "queue_time_policy": "exclude_resource_wait",
              "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-full-w1",
              "transaction_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget1-tx",
              "waiting_for_resources": true,
              "wall_seconds": 3.9789280891418457
            }
          }
        }
      ]
    }
  ],
  "archived_campaigns": [
    {
      "campaign_id": "pre-campaign-c1-exploration",
      "closed_at": "2026-08-29T18:05:16.406976+00:00",
      "closing_decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r03-c1-vs-native-stability-v0.1"
      },
      "closing_round": "dsainet-r03-c1-vs-native-stability-v0.1",
      "closing_run": {
        "bundle_id": "2026-08-29_dsainet_ai4s_c1_native_stability_r3",
        "estimated_training_hours": 1.759,
        "planned_units": 36,
        "recorded_at": "2026-08-29T15:04:02.464667+00:00",
        "round_id": "dsainet-r03-c1-vs-native-stability-v0.1",
        "run_prefix": "2026-08-29_dsainet_ai4s_c1_native_stability_r3"
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized four boundary-guided DSAINet AI4S rounds, recording decisions and continuing after any verified positive signal."
    },
    {
      "campaign_id": "dsainet-ai4s-boundary-guided-v2-2026-08-30",
      "closed_at": "2026-08-31T09:06:13.841375+00:00",
      "closing_decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r04-branch2-temporal-reversal-v0.1"
      },
      "closing_round": "dsainet-r04-branch2-temporal-reversal-v0.1",
      "closing_run": {
        "intake_path": "results/logs/remote/2026-08-30_dsainet_ai4s_branch2_temporal_reversal_r4-full-w1",
        "run_id": "2026-08-30_dsainet_ai4s_branch2_temporal_reversal_r4-full-w1",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-08-30T04:49:12.0383999+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized a continuous three-round DSAINet AI4S campaign after freezing O1/T1 topology permutations; record and continue through all verified rounds."
    },
    {
      "campaign_id": "dsainet-ai4s-spatial-anchor-v1-2026-08-31",
      "closed_at": "2026-09-05T16:59:45.851703+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r03-role-specific-token-pooling-v0.1"
      },
      "closing_round": "dsainet-r03-role-specific-token-pooling-v0.1",
      "closing_run": {
        "intake_path": "results/logs/remote/2026-09-05_dsainet_ai4s_role_specific_token_pooling_r3r4-full-w1",
        "run_id": "2026-09-05_dsainet_ai4s_role_specific_token_pooling_r3r4-full-w1",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-09-05T09:32:36.1918431+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized R03 independent seed confirmation as round one and autonomous evidence-driven later research, uploads and experiments within 10 hours; scope and original authorization: ai4s/programs/dsainet/research/role-pooling-confirmation-20260906/AUTHORIZATION.md. Conservative cap: 3 decision rounds; no exact-route rescue."
    },
    {
      "campaign_id": "dsainet-role-pooling-confirmation-v1-2026-09-06",
      "closed_at": "2026-09-07T03:14:52.821569+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r07-tapl-v0.1"
      },
      "closing_round": "dsainet-r07-tapl-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "8ac33c86128e8fc39ac7acf5e9c078ca0052cec71f40cbb9424a4d923733aaa2",
        "contract_sha256": "7b1c420c28ff04937cf81127ed19f3c51b0cbc67ed259df7f2205cf90ca837bf",
        "intake_path": "results/logs/remote/2026-09-07_dsainet_tapl_v0_1-full-w1",
        "run_id": "2026-09-07_dsainet_tapl_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-07_dsainet_tapl_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized upload and run of prepared Token Attention Utility Decomposition. One DIAGNOSE_ONCE round, 2h. Record: ai4s/programs/dsainet/research/tapl-attribution/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-taud-v1-2026-09-07",
      "closed_at": "2026-09-07T06:03:32.873737+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r01-taud-v0.1-r2"
      },
      "closing_round": "dsainet-r01-taud-v0.1-r2",
      "closing_run": {
        "artifact_manifest_sha256": "759f598aab894011a676e46562348c350fe0f3d7a05c41e23e531da27e83174c",
        "contract_sha256": "919baf33009df86ecf302378925f0f72e30a85c7aef62a303f316162b8e32303",
        "intake_path": "results/logs/remote/2026-09-07_dsainet_taud_v0_2-full-w1",
        "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-07_dsainet_taud_v0_2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized upload and run of prepared Source-estimated Frozen Template Audit v0.1. One DIAGNOSE_ONCE round, 2h. Record: ai4s/programs/dsainet/research/source-template-audit/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-sfta-v1-2026-09-07",
      "closed_at": "2026-09-07T07:57:34.345049+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r01-sfta-v0.1"
      },
      "closing_round": "dsainet-r01-sfta-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "dfe22019959d9fa9e8222801bb78bc2c1eaec093598c675f770733ffe3160deb",
        "contract_sha256": "2bb09ce1da93fc9d82a1fd55daa0d55aa443c2c76e51c295d9b36f5b555d22ca",
        "intake_path": "results/logs/remote/2026-09-07_dsainet_sfta_v0_1-full-w1",
        "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-07_dsainet_sfta_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized execution of Train-time Position Prior campaign design. SCREEN_NEW R1 only, 6h, ccmu GPU0. Record: ai4s/programs/dsainet/research/train-time-position-prior/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-ttpp-v1-2026-09-07",
      "closed_at": "2026-09-08T08:02:48.076204+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-ttpp-lab10-remaining-v0.2"
      },
      "closing_round": "dsainet-r01-ttpp-lab10-remaining-v0.2",
      "closing_run": {
        "artifact_manifest_sha256": "18330aea12e44c08f52b575c5b25ac7347840a6bf45b3616aae20bbf13c90521",
        "contract_sha256": "1ee0af4cc7d3a664b47f8100d0ce0d7b896eccd39668385076b9240f8b3da3d8",
        "intake_path": "results/logs/remote/2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
        "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized RORA-v0.1 on Lab10: 36 frozen D/U checkpoints and 72 fixed source-only probes; no backbone training; one diagnostic round only."
    },
    {
      "campaign_id": "dsainet-rora-v1-2026-09-08",
      "closed_at": "2026-09-08T10:13:29.146929+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-rora-v0.1"
      },
      "closing_round": "dsainet-r01-rora-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "ac5c5be0c7ab184a1b0ce8d593d9583b543888f360f7d5e5c227e4743428cdb6",
        "contract_sha256": "f890aec8bb4285880b8c720ccc123c61073b4575cb7b084f476bd5a6bf8dc09d",
        "intake_path": "results/logs/remote/2026-09-08_dsainet_rora_v0_1-full-w1",
        "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-08_dsainet_rora_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly requested AAST-v0.1 design and Lab10 experiment dispatch. One new three-arm screen, 54 matched trainings, Program default 10-hour budget; preserve closed readout routes."
    },
    {
      "campaign_id": "dsainet-aast-v1-2026-09-08",
      "closed_at": "2026-09-08T14:56:04.473618+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-aast-v0.1"
      },
      "closing_round": "dsainet-r01-aast-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "c778b3a35b00349ea93451939aef5ec410e1475de11d274f9f28efc8faf1a045",
        "contract_sha256": "50ea4c918e79c764be0f8872e93bd2ef400bd535cec99e324dd9d470008bfd4d",
        "intake_path": "results/logs/remote/2026-09-08_dsainet_aast_v0_1-full-w1",
        "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-08_dsainet_aast_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requests the next LVT-v0.1 research round in the existing Lab10 experiment workflow. One fresh three-arm 54-training SCREEN_NEW; 10-hour Program default budget; close AAST without filter rescue and preserve all readout/inter boundaries."
    },
    {
      "campaign_id": "dsainet-lvt-v1-2026-09-08",
      "closed_at": "2026-09-08T20:02:51.578735+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-lvt-v0.1"
      },
      "closing_round": "dsainet-r01-lvt-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "bd5bca1683efeaad4fb3a6eef9b71d3fe64b9596f3fda7aba3e38982717db7f7",
        "contract_sha256": "0443e9c9fc34bdf0c4db29df79dfe5522a1bfbf9155a04f591d218055e7fa1be",
        "intake_path": "results/logs/remote/2026-09-08_dsainet_lvt_v0_1-full-w1",
        "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-08_dsainet_lvt_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested independent NCA source-only frozen B0 normalization audit; no training or target evaluation; one DIAGNOSE_ONCE on Lab10"
    },
    {
      "campaign_id": "dsainet-nca-v1-2026-09-09",
      "closed_at": "2026-09-09T04:28:10.680113+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-nca-v0.1"
      },
      "closing_round": "dsainet-r01-nca-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "c5bb0ba452fd2a202aef55e6f5d2692e3e7f46a5b22e5af63a8234143aeb4a21",
        "contract_sha256": "410df6776c854f5063fe4702d3d2c804cd7fe45e469d70a6c427e671403ca0bb",
        "intake_path": "results/logs/remote/2026-09-09_dsainet_nca_v0_1-full-w1",
        "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-09_dsainet_nca_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested SDSA shared-trajectory source-disjoint selection audit, 36 fresh native trainings and 108 sealed final evaluations on Lab10; new independent profile and one round"
    },
    {
      "campaign_id": "dsainet-sdsa-v1-2026-09-09",
      "closed_at": "2026-09-09T07:04:44.679191+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-sdsa-v0.1-repair1"
      },
      "closing_round": "dsainet-r01-sdsa-v0.1-repair1",
      "closing_run": {
        "artifact_manifest_sha256": "b0bc854e8da0e8d8a32607698f44c2299187d95ad5a45c2641f4f4d9e8a9436b",
        "contract_sha256": "8da772dbabc1711c551479370dddf24bd6a599b3b828a680dec43468b23827dd",
        "intake_path": "results/logs/remote/2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
        "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requests next SCSR research: one native architecture augmentation source-consistency screen on Lab10, 54 fresh trajectories, matched pseudo-group control, no SDSA or prior candidate rescue; bounded implementation/transport repair only."
    },
    {
      "campaign_id": "dsainet-scsr-v1-2026-09-09",
      "closed_at": "2026-09-09T10:14:07.791647+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-scsr-v0.1"
      },
      "closing_round": "dsainet-r01-scsr-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "0e0463f9a831d0a6b68435e73e027dae6e0d6d509f6759e09acb0528308bffa9",
        "contract_sha256": "ac123dba3711984e2bb437887ce9139f8ae4a81fa16b9c0137f7e9a255f17a71",
        "intake_path": "results/logs/remote/2026-09-09_dsainet_scsr_v0_1-full-w1",
        "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-09_dsainet_scsr_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requests next CGX research round within authorized Lab10 workflow; exact SCSR boundary remains closed."
    },
    {
      "campaign_id": "dsainet-cgx-v1-2026-09-09",
      "closed_at": "2026-09-09T13:35:08.395640+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-cgx-v0.1"
      },
      "closing_round": "dsainet-r01-cgx-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "c18e72ec0fdcb1c6e920a614187b25135710f93e4446cc65585e42167f573334",
        "contract_sha256": "a1f0eecb2d031cf4d290a6cf6449a480a763b33d95350ed732695e35e7a2a7ec",
        "intake_path": "results/logs/remote/2026-09-09_dsainet_cgx_v0_1-full-w1",
        "run_id": "2026-09-09_dsainet_cgx_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-09_dsainet_cgx_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requests PECI next round in authorized Lab10 workflow; CGX exact boundary closed."
    },
    {
      "campaign_id": "dsainet-peci-v1-2026-09-09",
      "closed_at": "2026-09-09T19:04:15.519012+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-peci-v0.1"
      },
      "closing_round": "dsainet-r01-peci-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "d1056940f7bf26a2e7a512d2e5f288cd252d561c148e66bf79360c6d8bf8d776",
        "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
        "intake_path": "results/logs/remote/2026-09-09_dsainet_peci_v0_1-full-w1",
        "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested SBA-v0.1 native-versus-balanced scale-budget audit; one paired Lab10 training round, no automatic successor."
    },
    {
      "campaign_id": "dsainet-sba-v1-2026-09-10",
      "closed_at": "2026-09-10T05:13:30.743150+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-sba-v0.1"
      },
      "closing_round": "dsainet-r01-sba-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "20912219573d210d96c8737114b23aedc179922e79db098e4a1bef7716bbb8eb",
        "contract_sha256": "bdfecbb8c879cbe15fbd6a9f363cd15a3f2dbe31aed71abda3dceed726d679b2",
        "intake_path": "results/logs/remote/2026-09-10_dsainet_sba_v0_1-full-w1",
        "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-10_dsainet_sba_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User selected CTOA cross-spectrum-preserving input organization audit and confirmed transformation after native augmentation; one Lab10 paired training round."
    },
    {
      "campaign_id": "dsainet-ctoa-v1-2026-09-10",
      "closed_at": "2026-09-10T13:43:12.949910+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r01-ctoa-v0.1"
      },
      "closing_round": "dsainet-r01-ctoa-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "7dccb99b8ae5411c5ef4bd324d4f58877b23ebff062794e031e3521ade3487f7",
        "contract_sha256": "09bdd86c0ab6904a329a493e2c0b95aa5fd46753c91df32256b09b08953c6e39",
        "intake_path": "results/logs/remote/2026-09-10_dsainet_ctoa_v0_1-full-w1",
        "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-10_dsainet_ctoa_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User selected WOSA origin-shift audit after verified CTOA positive; one J training condition, reuse CTOA R/S, existing Lab10 environment, no automatic successor."
    },
    {
      "campaign_id": "dsainet-wosa-v1-2026-09-10",
      "closed_at": "2026-09-11T10:39:17.838560+00:00",
      "closing_decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r01-wosa-v0.1"
      },
      "closing_round": "dsainet-r01-wosa-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "212cde4ae3c283833b25be24217b8a65ddb5193d88ea12be4a6d9ed3aa9d7ea8",
        "contract_sha256": "d2c3eb518cfd8708483c2ce1683949c786908a2b9eaaff926c3f2a82804164ce",
        "intake_path": "results/logs/remote/2026-09-10_dsainet_wosa_v0_1-full-w1",
        "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-10_dsainet_wosa_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User explicitly authorized starting the reviewed 54-training spatial nonlinearity audit on Lab10; stop after one verified scientific decision."
    },
    {
      "campaign_id": "dsainet-sna-v1-2026-09-11",
      "closed_at": "2026-09-13T03:21:21.223857+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-sna-v0.1-repair2"
      },
      "closing_round": "dsainet-r01-sna-v0.1-repair2",
      "closing_run": {
        "artifact_manifest_sha256": "e8d31e0c1e8345d08912df91df7e08224a07cf31b5dfe9fed4351168626cd597",
        "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
        "intake_path": "results/logs/remote/2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
        "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户授权下一轮 TKS 研究自动上传启动；SNA已独立审阅并NO_SIGNAL关闭。单次54项原始输入结构筛选，不启动OpenBMI或追加变体。"
    },
    {
      "campaign_id": "dsainet-tks-v1-2026-09-13",
      "closed_at": "2026-09-14T07:27:01.548350+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-tks-v0.1"
      },
      "closing_round": "dsainet-r01-tks-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "46ba0b77f09303853c8416edf962eede679420693c75857cf00f8ee0ed49b810",
        "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
        "intake_path": "results/logs/remote/2026-09-13_dsainet_tks_v0_1-full-w1",
        "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户2026-09-14明确授权Grok审查后自动推进TCUA实现验收上传启动，并自行增加任务预算；TKS已NO_SIGNAL关闭。TCUA单轮18原生训练72探针，72小时含工程与收尾，纯资源等待扣除，不救援、不OpenBMI。授权记录ai4s/programs/dsainet/research/TCUA_AUTHORIZATION_2026-09-14.md"
    },
    {
      "campaign_id": "dsainet-tcua-v1-2026-09-14",
      "closed_at": "2026-09-14T15:41:57.168287+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-tcua-v0.1"
      },
      "closing_round": "dsainet-r01-tcua-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "32ba0651abad6f46895407aa05012f5d4347adec89de2bcd9d38865a08092a64",
        "contract_sha256": "0e01355a6990467b293e9cc3b0ac546a88eda3300c23791dbb37bf737d85ac0e",
        "intake_path": "results/logs/remote/2026-09-14_dsainet_tcua_v0_1-full-w1",
        "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-14_dsainet_tcua_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized GSF preparation upload and launch on Lab10; one frozen screen only."
    },
    {
      "campaign_id": "dsainet-gsf-v1-2026-09-14",
      "closed_at": "2026-09-15T13:36:53.649631+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-r01-gsf-v0.1-repair2"
      },
      "closing_round": "dsainet-r01-gsf-v0.1-repair2",
      "closing_run": {
        "artifact_manifest_sha256": "87e720539edb38dae66b734dad5ba82247b269b24868771fa0bda793f590b720",
        "contract_sha256": "b26777ae1d1f00e4065c04839b7e8fc774cd943e2ddf4b59dfbd8e36a22708bd",
        "intake_path": "results/logs/remote/2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
        "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-15_dsainet_gsf_v0_1_repair2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly authorized CMCR one 90-fit screen plus five source-only technical fits, Lab10 upload/launch/probe/fetch/intake, 24 actual hours excluding pure resource wait, one engineering repair preparation and zero automatic training retries; ai4s/programs/dsainet/research/cmcr-v0.1/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-cmcr-v0.1-2026-09-15",
      "closed_at": "2026-09-19T13:46:28.352780+00:00",
      "closing_decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r01-cmcr-v0.1-recovery5"
      },
      "closing_round": "dsainet-r01-cmcr-v0.1-recovery5",
      "closing_run": {
        "artifact_manifest_sha256": "d2c09e44c7cb51121eb66184d3dd0cdcb9a9a1444506d75debaaeff3f45da2ac",
        "contract_sha256": "8df3b225e96f5f4f758d4a3589251207adaf76da657688ac1bcb69af0c4d1b3c",
        "intake_path": "results/logs/remote/2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
        "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized DS-01 bounded source-audit campaign: 4 technical fits plus 54 formal fits on Lab10; one engineering repair preparation and zero automatic training retries; stop after one source decision."
    },
    {
      "campaign_id": "dsainet-ds01-v0.1-20260919",
      "closed_at": "2026-09-20T18:20:44.711175+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsa-ds01-v0.1-repair5"
      },
      "closing_round": "dsa-ds01-v0.1-repair5",
      "closing_run": {
        "artifact_manifest_sha256": "ab9e64f2e205aaee4a32836596af3ff278b20f3077745f3bd2758b8b5c34bd83",
        "contract_sha256": "51578ec200bd5fdc120032f523c49b815465be23fd2a600fa6e28edd57008e85",
        "intake_path": "results/logs/remote/2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1",
        "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User 2026-09-21 explicitly authorizes next evidence-grounded research, added budget and launch; PCR v0.2 new full-state source-only attribution; 19 tasks/76 fits, no target or automatic retries; DS01 remains closed."
    },
    {
      "campaign_id": "dsainet-pcr-v0.2-20260921",
      "closed_at": "2026-09-21T11:46:25.677351+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsa-pcr-v0.2-capacity1"
      },
      "closing_round": "dsa-pcr-v0.2-capacity1",
      "closing_run": {
        "artifact_manifest_sha256": "940e84cfc7ace315eaa1555277fa2f45775de5189a79712c5c3fa6731e4fd67e",
        "contract_sha256": "8899c7ab9258e0a5d951a2c7f271557a5b0ce78a841372eee2f16c2b9e407aca",
        "intake_path": "results/logs/remote/2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
        "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User stopped attribution branch and requested new KShape research; persistent automatic budget and launch authorization; 5 technical fits plus 90 fresh 100-epoch fits, global source-audit barrier, no target/probe, one wiring/transport repair preparation, zero automatic training retry."
    },
    {
      "campaign_id": "dsainet-kshape-v0.1-20260921",
      "closed_at": "2026-09-22T09:23:16.429862+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "leave_one_out_role": "descriptive_only",
        "reason": "at least one necessary frozen structural-utility gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-kshape-v0.1-repair5"
      },
      "closing_round": "dsa-kshape-v0.1-repair5",
      "closing_run": {
        "artifact_manifest_sha256": "823146ee33be8190a80a4de07574269957aa428498d2b57ab43cee7a7d4e8eb6",
        "contract_sha256": "bbdff55c974acd51e65938eba4589d13d0a704530a5e2de28ad9f5cd4c208a9d",
        "intake_path": "results/logs/remote/2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
        "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-22_dsainet_kshape_v0_1-repair5-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested next research and maintains automatic budget and launch authorization. Independent PMT source-only structural screen, 5 single-epoch technical fits plus 90 fresh 100-epoch fits and global-barrier audits, one wiring/transport repair preparation, zero automatic training retries; no target/probe, stop after one decision. See ai4s/programs/dsainet/research/dsa-pmt-v0.1/AUTHORIZATION.md."
    },
    {
      "campaign_id": "dsainet-pmt-v0.1-20260922",
      "closed_at": "2026-09-23T10:34:03.240445+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "leave_one_out_role": "descriptive_only",
        "reason": "at least one necessary frozen structural-utility gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-pmt-v0.1"
      },
      "closing_round": "dsa-pmt-v0.1",
      "closing_run": {
        "artifact_manifest_sha256": "8a0e589832bf0fc542f3c82dcc330a40a2b751d5c4d44fb69c5bb5ba96dc6493",
        "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
        "intake_path": "results/logs/remote/2026-09-22_dsainet_pmt_v0_1-full-w1",
        "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly requested launch after AEC plan delivery. Lab10 12h excluding pure resource wait, 72 frozen checkpoints, 864 fixed linear fits, 288 native tail replays, zero DSAINet training, one wiring/transport repair preparation, zero automatic fit retries; stop after one diagnostic decision. ai4s/programs/dsainet/research/dsa-aec-v0.1/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-aec-v0.1-20260923",
      "closed_at": "2026-09-23T18:02:21.701056+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "DIAGNOSTIC_SUPPORT",
        "native_complementarity_use": "not_identified",
        "original_PMT_decision": "NO_SIGNAL",
        "reason": "Frozen G1/G2, harm and null gates; G3 mismatch sensitivity is descriptive only.",
        "round_id": "dsa-aec-v0.1-repair1"
      },
      "closing_round": "dsa-aec-v0.1-repair1",
      "closing_run": {
        "artifact_manifest_sha256": "7ebf33f164910becff0d015122629e7d3cc2cb71b3b568080df17971ae11d0d2",
        "contract_sha256": "b52f4539273532e60293780fea8078c105541df022dd0ce5d56ecf030b8ed240",
        "intake_path": "results/logs/remote/2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
        "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-23_dsainet_aec_v0_1_repair1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User 2026-09-24 启动 approves FUT: 3 one-epoch technical tail fits then 432 fixed 30-epoch tail fits; zero encoder training; shared capacity; one wiring repair preparation; no fit retry; stop after one source-only diagnosis. Authorization ai4s/programs/dsainet/research/dsa-fut-v0.1/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-fut-v0.1-20260924",
      "closed_at": "2026-09-25T04:42:22.458311+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "native_tail_use": "not_identified",
        "original_PMT_decision": "NO_SIGNAL",
        "reason": "FUT G1/G2, harm and null gates under the frozen representation-tail protocol.",
        "round_id": "dsa-fut-v0.1-repair5"
      },
      "closing_round": "dsa-fut-v0.1-repair5",
      "closing_run": {
        "artifact_manifest_sha256": "5ec5bdeba4e9bad8dc3dc0bd218f4dbb5943b33e50b8b133378f6621d4d55592",
        "contract_sha256": "adcf3d2865f994d278ae8b43b51a64bf93b19bf5606684c9fc7ebcaa86824535",
        "intake_path": "results/logs/remote/2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
        "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair5-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requests v3 automatic next research and retains automatic budget/start authority; bounded AEL scope in ai4s/programs/dsainet/research/dsa-ael-v0.1/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-ael-v0.1-20260925",
      "closed_at": "2026-09-25T15:41:09.962182+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "failed_comparisons": [
          "C0-B0",
          "C0-S0",
          "C0-N0"
        ],
        "incomplete_reason": null,
        "leave_one_out_role": "required_gate_and_report",
        "namespace": "ael",
        "negative_objects_stopped": {
          "C0-B0": "stopped_negative_gate",
          "C0-N0": "stopped_negative_gate",
          "C0-S0": "stopped_negative_gate"
        },
        "reason": "H1 necessary gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-ael-v0.1-repair2"
      },
      "closing_round": "dsa-ael-v0.1-repair2",
      "closing_run": {
        "artifact_manifest_sha256": "98800ee77d9290b02396ee6e94ed816a13008dfad775cf72c4891149bdf820a1",
        "contract_sha256": "de788fc7475ddffe13ffc4f3e743f350f686d6bed23ff45fe0bcf59bfffa56b4",
        "intake_path": "results/logs/remote/2026-09-25_dsainet_ael_v0_1_repair2-full-w1",
        "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-25_dsainet_ael_v0_1_repair2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Current user requests next research; standing automatic budget/start authority bound in ai4s/programs/dsainet/research/dsa-bsu-v0.1/AUTHORIZATION.md; constituent deletion72newfits only"
    },
    {
      "campaign_id": "dsainet-bsu-v0.1-20260925",
      "closed_at": "2026-09-27T08:58:52.913644+00:00",
      "closing_decision": {
        "capacity_caveat": true,
        "claim_status": "no_paper_claim",
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "leave_one_out_role": "primary_required_gate",
        "namespace": "bsu",
        "reason": "both constituent-retention gates required; secondary descriptive only",
        "research_qualification": "INSUFFICIENT_DUAL_RETENTION_SUPPORT",
        "round_id": "dsa-bsu-v0.1-repair3"
      },
      "closing_round": "dsa-bsu-v0.1-repair3",
      "closing_run": {
        "artifact_manifest_sha256": "24b839c72149c48e879cc48f4a5ab1d3138fa52f0f75a8cfb1ba3a67174ae5fb",
        "contract_sha256": "91d73e6fa7bd01b64af1ea72ff67ae70d2aaef6370077e90dd122befe8b43016",
        "intake_path": "results/logs/remote/2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
        "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-27_dsainet_bsu_v0_1_repair3-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly requested CES launch; standing automatic budget authorization; 2 smoke plus 36 fits plus 36 audits, no target or P0 training"
    },
    {
      "campaign_id": "dsainet-ces-v0.1-20260927",
      "closed_at": "2026-09-28T11:17:40.955109+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "failed_comparisons": [
          "G_C",
          "I"
        ],
        "interpretation_boundary": "architecture-conditional, exposed-source diagnostic screen",
        "leave_one_out_role": "required_gate_and_report",
        "namespace": "ces",
        "negative_objects_stopped": {
          "G_C": "stopped_negative_gate",
          "I": "stopped_negative_gate"
        },
        "reason": "one or more necessary CES diagnostic gates failed",
        "research_qualification": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "round_id": "dsa-ces-v0.1-repair3"
      },
      "closing_round": "dsa-ces-v0.1-repair3",
      "closing_run": {
        "artifact_manifest_sha256": "80db8802967e0b1dc2f28ffe2082cd3f5860cc89d04a22feaddd104a4559b499",
        "contract_sha256": "212546ccd97a37119e1767a12aed09bb5ba24429bd5d112608319e16b099725d",
        "intake_path": "results/logs/remote/2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
        "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-28_dsainet_ces_v0_1_repair3-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly approved Lab10 24h, 2 technical fits, 54 new fits, 36 reused checkpoints, 90 target evaluations, 1 wiring/transport repair and 0 automatic fit retries; frozen P0 new-seed performance only."
    },
    {
      "campaign_id": "dsainet-pfc-v0.1-20260928",
      "closed_at": "2026-09-28T17:04:54.207331+00:00",
      "closing_decision": {
        "decision": "EVALUATION_COMPLETE",
        "evaluation_plan": {
          "path": "ai4s/programs/dsainet/research/dsa-pfc-v0.1/EVALUATION_PLAN.yaml",
          "scope_id": "bnci001-p0-b0-five-seed-frozen-replication",
          "sha256": "1e3d821c970a1f836c3f0d6eeeb63e8e28fe876e5ac593ba73e4a3f9dfed6e22"
        },
        "reason": "Complete90 target evaluations,54 new fits,36 reused checkpoints; independent predictions and frozen summary verified. Performance gate is reported separately from completion.",
        "round_id": "dsa-pfc-v0.1-r1"
      },
      "closing_round": "dsa-pfc-v0.1-r1",
      "closing_run": {
        "artifact_manifest_sha256": "c8cb637502c03e8b79666e8e0f165de640b122eecb82638afeeec19ef62f2e5e",
        "contract_sha256": "284b8751b7ed17024ae706cc2dc02de0ba7ab096692da405351fbfb3dabdf8b9",
        "intake_path": "results/logs/remote/2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
        "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-28_dsainet_pfc_v0_1_r1-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User confirmed launch of unchanged P0/native B0 five-seed full LOSO on BNCI004 and all109 PhysioNet subjects: 4 technical fits,1180 formal100epoch fits,1180 fixed target evaluations;72 active hours excluding pure resource wait;1 wiring/transport repair;0 automatic fit retries;one joint analysis then stop."
    },
    {
      "campaign_id": "dsainet-pfc-xds-v0.1-20260929",
      "closed_at": "2026-09-29T13:15:23.638658+00:00",
      "closing_decision": {
        "decision": "EVALUATION_COMPLETE",
        "evaluation_plan": {
          "path": "ai4s/programs/dsainet/research/dsa-pfc-v0.1/EVALUATION_PLAN.yaml",
          "scope_id": "bnci001-p0-b0-five-seed-frozen-replication",
          "sha256": "1e3d821c970a1f836c3f0d6eeeb63e8e28fe876e5ac593ba73e4a3f9dfed6e22"
        },
        "reason": "Complete90 target evaluations,54 new fits,36 reused checkpoints; independent predictions and frozen summary verified. Performance gate is reported separately from completion.",
        "round_id": "dsa-pfc-v0.1-r1"
      },
      "closing_round": "dsa-pfc-xds-v0.1-repair4-004",
      "closing_run": {
        "artifact_manifest_sha256": "980380a769bee64ba871c5e42c4311c3356676c35e68e5a2c1389d395f4e5a7a",
        "contract_sha256": "81d9426ef27c33099478873049bb2e01bd7071822ff85a49b4772a95970cfc37",
        "intake_path": "results/logs/remote/2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
        "run_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-09-29_dsainet_pfc_xds_v0_1_repair4_004-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User authorized SID 24h90fits+126forward; PhysioNet explicitly parked unfinished; no prior budget transferred"
    },
    {
      "campaign_id": "dsainet-pfc-xds-v0.1-20260929",
      "closed_at": "2026-10-09T17:54:23.881897+00:00",
      "closing_decision": {
        "decision": "EVALUATION_COMPLETE",
        "evaluation_plan": {
          "path": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair3/EVALUATION_PLAN_SPLIT.yaml",
          "scope_id": "physionet-all-subjects-five-seed-loso",
          "sha256": "f28af045ea76b1059713ecca3416386652d6ee1af2548d4b00d8c86de35634d1"
        },
        "reason": "Complete PhysioNet1090 target evaluations and545 paired cells; original-runtime frozen prediction replay passed.",
        "round_id": "dsa-pfc-xds-v0.1-physionet-target-resume16"
      },
      "closing_round": "dsa-pfc-xds-v0.1-physionet-target-resume16",
      "closing_run": {
        "artifact_manifest_sha256": "789da51665f075182966f5fa302ad5ed1ebd2165e2d9b50a933a30ce589ee358",
        "contract_sha256": "11552934fda76a12fb4c4aa281733914f6dd84de4b478ff4c19105f1461024ca",
        "intake_path": "results/logs/remote/2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16-full-w1",
        "run_id": "2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户2026-10-10授权新v3.1结构研究与设计后Lab10启动；保留旧P0及冻结关闭边界，仅运行已完成设计的一轮DSA-RNS source-only五臂筛查，90科学fits+5技术fits，不自动扩展。"
    },
    {
      "campaign_id": "dsainet-rns-v0.1-20261010",
      "closed_at": "2026-10-11T11:04:28.214944+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "failed_comparisons": [
          "P0-B0",
          "P0-S0",
          "P0-N0"
        ],
        "incomplete_reason": null,
        "leave_one_out_role": "descriptive_only",
        "namespace": "rns",
        "negative_objects_stopped": {
          "P0-B0": "stopped_negative_utility_gate",
          "P0-S0": "stopped_negative_utility_gate"
        },
        "reason": "native utility or risk gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-rns-v0.1-audit-resume2"
      },
      "closing_round": "dsa-rns-v0.1-audit-resume2",
      "closing_run": {
        "artifact_manifest_sha256": "f7bf368f6547f3c47593c41e6cf6d533dc8ce3a08854b7b3d309b8e7ac6fb7bd",
        "contract_sha256": "94e987737a5edf497afb693900f20b107d3da495af456ed7ee1ea843fffc0cfd",
        "intake_path": "results/logs/remote/2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
        "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User 2026-10-11 requests launch under new CRU deployment contract; one selected five-arm source-only screen, 90 fresh fits and 90 frozen audits plus five technical smokes. New bounded 24h deployment choice; old RNS state and accrued costs preserved in PREVIOUS_STATE and BUDGET_LINEAGE, no old budget transfer."
    },
    {
      "campaign_id": "dsainet-cru-v0.1-20261011",
      "closed_at": "2026-10-12T12:04:01.676668+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "failed_comparisons": [
          "P0-B0",
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "incomplete_reason": null,
        "leave_one_out_role": "descriptive_only",
        "namespace": "cru",
        "negative_objects_stopped": {
          "P0-B0": "stopped_negative_utility_gate"
        },
        "next_design": null,
        "reason": "native utility or subject risk gate failed",
        "research_qualification": "NO_SIGNAL",
        "risk_failed_comparisons": [],
        "round_id": "dsa-cru-v0.1-resume2",
        "stopped": true,
        "target_evaluation": false
      },
      "closing_round": "dsa-cru-v0.1-resume2",
      "closing_run": {
        "artifact_manifest_sha256": "bee25c53764d87c8234d9771f25c8489f680fce728a726a0ca85f22fa6f27798",
        "contract_sha256": "3d65adbe7cf3ec041667de1697643ad61e0db780ce5128fd99612efd606c2503",
        "intake_path": "results/logs/remote/2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
        "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-12_dsainet_cru_v0_1_resume2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User 2026-10-12 explicitly requests launching the reviewed RCD design. One four-arm source6-val1-audit1 screen, 72 fresh fits and 72 locked audits plus four technical fits and audits. Agent bounded execution ceiling 24h, smoke-based feasibility required before science. Preserve closed CRU Run and accrued budget, no old balance transfer, no future rounds."
    },
    {
      "campaign_id": "dsainet-rcd-v0.1-20261012",
      "closed_at": "2026-10-15T06:45:02.843120+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "failed_comparisons": [
          "P0-B0",
          "P0-S0",
          "P0-N0"
        ],
        "namespace": "rcd",
        "next_run_automatic": false,
        "primary_comparison": "P0-B0",
        "research_qualification": "NO_SIGNAL",
        "risk_failed_subjects": [
          2,
          4,
          5,
          7
        ],
        "round_id": "dsa-rcd-v0.1-resume3",
        "stopped": true,
        "target_evaluation": false
      },
      "closing_round": "dsa-rcd-v0.1-resume3",
      "closing_run": {
        "artifact_manifest_sha256": "8538e3fc4a273cf307b19377a58e139f4dfcf978bf51823d82d2fe2e3dbd6d4a",
        "contract_sha256": "155e3f431195919625e8c652193190fccde90fbd188d47c15a7a38bb49f47950",
        "intake_path": "results/logs/remote/2026-10-14_dsainet_rcd_v0_1_resume3-full-w1",
        "run_id": "2026-10-14_dsainet_rcd_v0_1_resume3-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-14_dsainet_rcd_v0_1_resume3-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized ORD Stage A only and new cumulative24h; keep RCD closed and Stage B unauthorized."
    },
    {
      "campaign_id": "dsainet-ord-v0.1-stageA-20261015",
      "closed_at": "2026-10-17T12:18:16.646217+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "classified by frozen DSA-ORD Stage-A analyzer gates",
        "round_id": "dsa-ord-v0.1-stageA-repair6"
      },
      "closing_round": "dsa-ord-v0.1-stageA-repair6",
      "closing_run": {
        "artifact_manifest_sha256": "f80e8ec665f31be48f04ad783f128eda3811e68c94cf1ebd24f52b997c2dd939",
        "contract_sha256": "f717c81959be42ded8d6364a397bb7257694de99c232807767c6fbf4b501bcac",
        "intake_path": "results/logs/remote/2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
        "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized D-only 72 fresh fits and audits, 72h new cumulative budget; F1 F2 and old Stage B prohibited. Technical qualification and measured remaining-budget admission required."
    },
    {
      "campaign_id": "dsainet-nfi-v0.1-D-20261017",
      "closed_at": "2026-10-18T05:27:42.574457+00:00",
      "closing_decision": {
        "F_auto_start": false,
        "analysis_input_sha256": "95698d2f7448e3ddcc0ff034a1acc56e2313847328f2ce6ddabeb9f43bbc0f4e",
        "analysis_repair": {
          "manifest": "ai4s/programs/dsainet/research/dsa-nfi-v0.1/analysis_repair/MANIFEST.json",
          "scope": "completion-interface-only; frozen science and raw artifacts unchanged",
          "sha256": "85626b6ce4ba399c34d5e8efa2618904abcd7c1e56648195bde55526553c210d"
        },
        "automatic_follow_up": false,
        "decision": "NFI_D_DIAGNOSTIC_RECORDED",
        "ordered_d_disposition": {
          "F_auto_start": false,
          "classification": "D_ATTRIBUTION_UNRESOLVED_METRIC_OR_SEED_CONFLICT",
          "stop_after_D": true,
          "trigger": {
            "contrast": "q",
            "nll_conflict": false,
            "seed_reversal": true
          }
        },
        "role": "diagnostic_observation",
        "round_id": "dsa-nfi-v0.1-D",
        "stop_after_D": true
      },
      "closing_round": "dsa-nfi-v0.1-D",
      "closing_run": {
        "artifact_manifest_sha256": "930bfd3fee5e705ec1f4c30a8fcd1ba31fab75ce450e6b4efedb12bb36d152d6",
        "contract_sha256": "e54ff5968bb342e2a9dc623150c2655d666da1452e166996f622ee9ae2afb9e9",
        "intake_path": "results/logs/remote/2026-10-17_dsainet_nfi_v0_1_D-full-w1",
        "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-17_dsainet_nfi_v0_1_D-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized Q 90 fits and audits after 8 technical checks; new 48h cumulative from preparation 2026-10-18T04:50:00Z; preserve D; no later stages."
    },
    {
      "campaign_id": "dsainet-nfi-v0.2-Q-20261018",
      "closed_at": "2026-10-18T11:18:36.432049+00:00",
      "closing_decision": {
        "K_auto_start": false,
        "analysis_input_sha256": "aef044dca837ac6c7d6a4ecac189efbf9203edc21f62bc88b1ebf1b03c89af3e",
        "automatic_follow_up": false,
        "decision": "NFI_Q_DIAGNOSTIC_RECORDED",
        "q_disposition": {
          "continue_worth_verifying": [
            "Q2-Q1"
          ],
          "contrasts": {
            "Q1-Q0": "SMALL_OR_UNSTABLE",
            "Q2-Q1": "CONTINUE_WORTH_VERIFYING",
            "Q3-Q2": "SMALL_OR_UNSTABLE",
            "Q4-Q3": "SMALL_OR_UNSTABLE"
          },
          "diagnostic_only": true,
          "small_or_unstable": [
            "Q1-Q0",
            "Q3-Q2",
            "Q4-Q3"
          ]
        },
        "role": "diagnostic_observation",
        "round_id": "dsa-nfi-v0.2-Q",
        "stop_after_Q": true
      },
      "closing_round": "dsa-nfi-v0.2-Q",
      "closing_run": {
        "artifact_manifest_sha256": "ddcd06d75490132cdc1435d1e6686746a1c0889938547d325a91349178222a99",
        "contract_sha256": "e3796326eaad981c97c7a24b95f936849cc42fc3d729cba4f69642db3a43068b",
        "intake_path": "results/logs/remote/2026-10-18_dsainet_nfi_v0_2_Q-full-w1",
        "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-18_dsainet_nfi_v0_2_Q-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized LC1 only: six technical fits/audits,135 formal fits/audits,48h including preparation from2026-10-18T10:50:00Z;preserveQ;noLC2/F1/F2/B;measured budget admission."
    },
    {
      "campaign_id": "dsainet-lcb-v0.1-LC1-20261018",
      "closed_at": "2026-10-19T07:28:13.475507+00:00",
      "closing_decision": {
        "analysis_input_sha256": "2d2ac38afc3f615e160997d5eec8b7c6c060d58f9255a1bde893c6de12959d70",
        "automatic_follow_up": false,
        "decision": "LC1_SCREEN_RECORDED",
        "lc1_disposition": {
          "automatic_follow_up": false,
          "diagnostic_only": true,
          "exposure_pass": true,
          "functional_direction_consistent": false,
          "lc2_authorized": false,
          "lc2_eligible_for_separate_authorization": false,
          "same_bias_pass": {
            "HH": false,
            "SS": false
          },
          "utility_pass": false
        },
        "lc2_authorized": false,
        "role": "diagnostic_observation",
        "round_id": "dsa-lcb-v0.1-LC1"
      },
      "closing_round": "dsa-lcb-v0.1-LC1",
      "closing_run": {
        "artifact_manifest_sha256": "4b65ba49e23d1971783027d728cac3ce13b2b816d6a21a2fbda9aa3d31d8aa86",
        "contract_sha256": "29024b327b5066e6d2e431132b85dec1de1592095bed0a3cf87222aa1e81d2c7",
        "intake_path": "results/logs/remote/2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
        "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-tx",
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户授权设计并启动NRC1，并确认48小时累计预算；保留原准备起点2026-10-19T05:18:30+00:00，只实施NRC1，TECH与实测预算通过后才派发正式任务，旧LC2/F1/F2/B不启动。"
    },
    {
      "campaign_id": "dsainet-dsa-nrc-v0.1-NRC1-20261019",
      "closed_at": "2026-10-23T13:54:50.817578+00:00",
      "closing_decision": {
        "decision": "LIFECYCLE_CLOSED_WITH_BUDGET_DEVIATION",
        "evidence_id": "dsainet-nrc1-repair3-complete-20261023",
        "formal_claim_created": false,
        "frozen_gate_pass": false,
        "role": "lifecycle_only_no_scientific_judgment",
        "round_id": "dsa-nrc-v0.1-NRC1",
        "scientific_decision": null
      },
      "closing_round": "dsa-nrc-v0.1-NRC1",
      "closing_run": {
        "artifact_manifest_sha256": "0e3956d5028517ae7f8fc33e91be70cfdb46b433e945d3bbc6a55282b0c2315f",
        "contract_sha256": "3666bec81ef4aab5bc6a437fb0fde27f9684f0c64f365b04be42ab29d40542ef",
        "evidence_id": "dsainet-nrc1-repair3-complete-20261023",
        "intake_path": "programs/dsainet/research/dsa-nrc-v0.1/intake/NRC1repair3_complete_20261023",
        "run_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-full-w1",
        "run_status": "complete_with_budget_deviation",
        "transaction_id": "2026-10-19_dsainet_dsa_nrc_v0_1_NRC1repair3-tx",
        "verified": true,
        "verified_at": "20261023T134933Z"
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "User explicitly requested launch and confirmed24h exact Lab10 destination/payload; P0-CUE-R1 only, preserve NRC1 lifecycle and budget deviation."
    },
    {
      "campaign": {
        "allowed_transitions": [
          "SCREEN_NEW"
        ],
        "authorization_reason": "User explicitly requested launch and confirmed24h exact Lab10 destination/payload; P0-CUE-R1 only, preserve NRC1 lifecycle and budget deviation.",
        "budget_authorization_history": [
          {
            "additional_hours": 4,
            "authorization_ref": "ai4s/programs/dsainet/research/p0-pf-r1/execution/BUDGET_APPROVAL.md",
            "authorization_sha256": "a2b65cb9dc07a37fae7d504c6702b90f1e5cb638bfcfe30b3945c0c93ce8d085",
            "authorized_total_hours": 144,
            "closeout_reserve_hours": 4,
            "gate_report": "ai4s/programs/dsainet/research/p0-pf-r1/FINAL_BUDGET_GATE.json",
            "gate_report_sha256": "dedeb5f2732816c1dd0bc9ba166556f0129a1d301b93dc9d706a4dec716aeb4e",
            "gate_status": "BLOCK_CUMULATIVE_BUDGET",
            "launched": false,
            "original_started_at_preserved": "2026-10-23T13:28:00+00:00",
            "previous_total_hours": 140,
            "recorded_at": "2026-10-29T06:18:18.594097+00:00",
            "research_id": "p0-pf-r1",
            "round_extension_applied": false,
            "run_registered": false,
            "science_node_ceiling_hours": 23,
            "transaction_ceiling_hours": 27,
            "uploaded": false
          },
          {
            "additional_hours": 1,
            "authorization_ref": "ai4s/programs/dsainet/research/p0-pf-r1/execution/BUDGET_APPROVAL_157.md",
            "authorization_sha256": "9f2f5914116e61c46895acb538d0614cabdd6d7d7055ff0fc3f71ce39fdf840c",
            "authorized_total_hours": 157,
            "logical_round_index_preserved": 3,
            "max_rounds_preserved": 4,
            "previous_total_hours": 156,
            "science_node_ceiling_hours": 23,
            "started_at_preserved": "2026-10-23T13:28:00+00:00",
            "transaction_ceiling_hours": 27
          },
          {
            "additional_hours": 1,
            "authority": "user: 批准新增额度",
            "authorized_at": "2026-10-30T07:29:30.204850+00:00",
            "authorized_total_hours": 158,
            "four_hour_envelope_balance_sufficient": true,
            "original_started_at": "2026-10-23T13:28:00+00:00",
            "planned_science_cap_hours": 3.25,
            "planned_transaction_cap_hours": 4,
            "preserved_queue_seconds": 31055.862429380417,
            "previous_total_hours": 157,
            "record_id": "DSAINET-P0-ORD-EC-BUDGET158-20261030",
            "remaining_as_of": "2026-10-30T07:29:30.204850+00:00",
            "remaining_hours_snapshot": 4.601571549827895,
            "scientific_execution_authorized": false,
            "scientific_fits_started": 0,
            "scope": "budget approval only; previous hold on 108 scientific fits remains"
          },
          {
            "additional_hours": 5,
            "approved_proposal": "Additional 5h, cumulative 163h; retain original start, SCI3.25h/Tx4h; exact planned Lab10 directory and payload, upload and start 108 fits/audits after review and final gate",
            "authorized_at": "2026-10-30T12:02:42.506984+00:00",
            "original_started_at": "2026-10-23T13:28:00+00:00",
            "previous_total_hours": 158,
            "remote_root": "[REDACTED_MACHINE]",
            "ssh_host": "[REDACTED_MACHINE]",
            "total_hours": 163,
            "user_answer": "允许"
          },
          {
            "additional_hours": 28,
            "allowed_operations": [
              "implementation",
              "freeze",
              "upload",
              "technical_launch",
              "probe",
              "fetch",
              "intake",
              "cost_analysis"
            ],
            "interpreted_scope": "Accept prior concrete question: add28h total191, same start; exact DS07 TECH-only payload/directory; 4 arms8batch+5epoch; no scientific training",
            "new_total_hours": 191,
            "original_start_preserved": "2026-10-23T13:28:00+00:00",
            "p0_cue_remains_closed": true,
            "payload_scope": "N/C/S/R source, native source, config, 9 frozen splits and necessary technical proof; no EEG/checkpoints/credentials",
            "previous_total_hours": 163,
            "recorded_at": "2026-10-31T19:07:14.691947+00:00",
            "scientific_audits_authorized": 0,
            "scientific_fits_authorized": 0,
            "state_before_sha256": "9cf0584d64848b732f2b328810afc4cf577d3d492a496ed0d7d59e401933ab49",
            "technical_ceiling_hours": 2,
            "transport_destination": "[REDACTED_MACHINE]",
            "user_message": "确认新增"
          },
          {
            "additional_hours": 3,
            "allowed_operations": [
              "implementation",
              "freeze",
              "upload",
              "technical_launch",
              "probe",
              "fetch",
              "intake",
              "cost_analysis"
            ],
            "interpreted_scope": "Accept prior concrete request: add3h total194, original timer unchanged, same authorized DS07 TECH destination and scope; scientific training remains prohibited",
            "new_total_hours": 194,
            "original_start_preserved": "2026-10-23T13:28:00+00:00",
            "p0_cue_remains_closed": true,
            "payload_scope": "N/C/S/R source, native source, config, 9 frozen splits and necessary technical proof; no EEG/checkpoints/credentials",
            "previous_total_hours": 191,
            "recorded_at": "2026-11-01T04:38:52.993979+00:00",
            "scientific_audits_authorized": 0,
            "scientific_fits_authorized": 0,
            "state_before_sha256": "8daca74508d8a818dc3a2bb23854a6d8fa5b0977b729316eb91b381e3829943b",
            "technical_ceiling_hours": 2,
            "transport_destination": "[REDACTED_MACHINE]",
            "user_message": "确认"
          },
          {
            "additional_hours": 8,
            "allowed_operations": [
              "implementation",
              "freeze",
              "upload",
              "technical_launch",
              "probe",
              "fetch",
              "intake",
              "cost_analysis"
            ],
            "interpreted_scope": "Explicit total202 plus only this closed manual approval interval; resume now; same authorized TECH payload/directory and zero science",
            "manual_approval_wait": {
              "authorization": "explicit_user_approved_single_interval",
              "end_boundary_basis": "conservative: 10 seconds before first tool receipt observation; registration/implementation processing is charged",
              "end_utc": "2026-11-01T04:43:45.932671+00:00",
              "first_receipt_observation_utc": "2026-11-01T04:43:55.932671+00:00",
              "no_remote_tasks_running": true,
              "resume_at_end": true,
              "seconds": 115.93227,
              "source_request": "ai4s/programs/dsainet/research/ds07-r1/preparation/PROPOSED_WAIT_BOUNDARY.json",
              "source_request_sha256": "b31f1f05e808d07bb0a54e3b63ed5df343281f9db5e473bd56b962d4c4e50758",
              "start_utc": "2026-11-01T04:41:50.000401+00:00"
            },
            "new_total_hours": 202,
            "original_start_preserved": "2026-10-23T13:28:00+00:00",
            "p0_cue_remains_closed": true,
            "payload_scope": "N/C/S/R source, native source, config, 9 frozen splits and necessary technical proof; no EEG/checkpoints/credentials",
            "previous_total_hours": 194,
            "recorded_at": "2026-11-01T04:44:33.082441+00:00",
            "scientific_audits_authorized": 0,
            "scientific_fits_authorized": 0,
            "state_before_sha256": "3f7df447e096552ebccf3f02ca84541b2d50630e44e562f22149f8ce8cb01081",
            "technical_ceiling_hours": 2,
            "transport_destination": "[REDACTED_MACHINE]",
            "user_message": "同意追加8小时，总预算提高到202小时，并仅将本次申请至确认期间无任务运行的人工等待暂停计时；保留原起点及此前耗时，确认后恢复计时。按已授权范围继续四臂资格与5epoch TECH，完成验收和72项训练成本核算，暂不启动科学训练。"
          }
        ],
        "campaign_id": "dsainet-p0-cue-r1-20261023",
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
          "authorization_ref": "ai4s/programs/dsainet/research/p0-pf-r1/execution/PACKFIX1_AUTHORIZATION.md",
          "campaign_id": "dsainet-p0-cue-r1-20261023",
          "executor_id": "lab10",
          "recorded_at": "2026-10-29T07:50:18.675039+00:00",
          "research_scope": {
            "allow_new_module": false,
            "allowed_module_ids": [
              "P0-PF-EQUAL-SHARED-BIAS-LS010"
            ],
            "allowed_stages": [
              "screen"
            ],
            "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
            "question_id": "p0-asymmetric-statistics-probability-fusion"
          },
          "source_sha256": "cfedbabf86581a2e0156f924036a5c506b5b8914b5703a29b7fd670a6cca6e2c"
        },
        "execution_authorization_history": [
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-23T13:55:58.802365+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R1-EA-DIRECT-CURRENT-SOURCE-PROTOCOL"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-nine-contexts",
              "question_id": "p0-current-source-protocol-net-utility"
            },
            "source_sha256": "636239881ff5d9016df9ee311601e6f54457a54ee9b374842e20307e6e33abd8"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r1-limit72-r1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-23T18:15:44.075473+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R1-EA-DIRECT-CURRENT-SOURCE-PROTOCOL"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-nine-contexts",
              "question_id": "p0-current-source-protocol-net-utility"
            },
            "source_sha256": "6312ecc33a78238b702cf345f65535e3cd331c67d18ac539919e56b544b8fd59"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r1-costcal-r1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-23T18:30:35.614284+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R1-EA-DIRECT-CURRENT-SOURCE-PROTOCOL"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-nine-contexts",
              "question_id": "p0-current-source-protocol-net-utility"
            },
            "source_sha256": "79814332c9a82e1a16ee6f6577b9fc4eff0780a9c0e3ce3aaa072271b43306f6"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-24T07:32:08.941649+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "9653f6cbba69104a07be33b8eabd073bce2f903745e643f1b1ebe4cd55e6ce48"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-packfix1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-24T07:41:34.656180+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "4a5b7e40de59ce0e561cc924dfb9fd189db46e4fa000348d2188164d76923c71"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-packfix2/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-24T15:15:24.548750+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "4f06daee59c64ee430458b955771b03f016403bb4cd44bf522ed9005b5612628"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-perffix1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-25T02:25:23.082415+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "75fc0750d744269940050a9b0856871d9667015ec1e8b2a48e54f3ef77ae4ebe"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-waitfix1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-25T14:43:06.163330+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "8c9f5ad30501cdb01ed2960064ad328205ee8372e28369eb2be8c74468527400"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-finitefix1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-25T17:21:50.498446+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "ddfecb01eb9b6f43849301ff780db95dbb66852c5159cdd28e3cb41b495a96c4"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-flatfix1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-26T03:17:18.788866+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "5c23bfcdc667102b58c95030e6738863e0460f353eba4b674a152b1aab82418f"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-typefix1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-26T15:06:02.434638+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "f062688ffa0fa96ea794ee4e8ab78437ec9f37d65e5ec351d4518543b48d8a8b"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-s0tech1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-27T05:30:19.841644+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "699da5d676462b0159da4748b651c1e95bb7b111b2f62fe3095d328882995571"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-science1/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-27T17:50:06.355689+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "f9b59b944b9ba1df3acc28877f154e1cca3a026c7e2e8e2e5ddafaeebd884ef6"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-science1-packfix1/TRANSPORT_PACKFIX1.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-27T17:59:03.524539+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "e6a69d5a532bb176b8d1c724afe13ff39940a2282ec308b56796c0ce62237204"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-science1-dispatchfix1/TRANSPORT_DISPATCHFIX1.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-27T18:14:25.896384+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "9e401e08bc7d1adb9e146097fe414ae5fb0c2c7bb2fed1131e9a5f1d21e2770b"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2-science1-dispatchfix2/TRANSPORT_DISPATCHFIX2.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "recorded_at": "2026-10-27T18:17:45.080427+00:00",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R2-LS010-TRAIN-ONLY"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-fixed-ls-net-utility-with-matched-controls"
            },
            "source_sha256": "e9bf5964fee8237be65d2837e27b85831b332e7608bda93696c6665206432d64"
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r3-cvar/execution/AUTHORIZATION.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-CUE-R3-LOCAL-CENTERED-VARIANCE"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-local-centering-net-utility"
            }
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-pf-r1/execution/BUDGET_APPROVAL_156.md",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-PF-EQUAL-SHARED-BIAS-LS010"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-asymmetric-statistics-probability-fusion"
            }
          },
          {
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
            "authorization_ref": "ai4s/programs/dsainet/research/p0-pf-r1/execution/PACKFIX1_AUTHORIZATION.md",
            "authorization_sha256": "cfedbabf86581a2e0156f924036a5c506b5b8914b5703a29b7fd670a6cca6e2c",
            "campaign_id": "dsainet-p0-cue-r1-20261023",
            "executor_id": "lab10",
            "research_scope": {
              "allow_new_module": false,
              "allowed_module_ids": [
                "P0-PF-EQUAL-SHARED-BIAS-LS010"
              ],
              "allowed_stages": [
                "screen"
              ],
              "data_scope_id": "bnci001-cue4-source6-select1-audit1-exposed-development",
              "question_id": "p0-asymmetric-statistics-probability-fusion"
            }
          }
        ],
        "extensions": [
          {
            "additional_hours": 48.0,
            "authorized_at": "2026-10-23T18:14:06.029396+00:00",
            "budget_argument_semantics": "night_budget_hours is the new cumulative campaign total, not an increment",
            "new_max_rounds": 1,
            "new_night_budget_hours": 72.0,
            "previous_max_rounds": 1,
            "previous_night_budget_hours": 24.0,
            "reason": "User explicitly authorized cumulative72h(+48h), science60h, original start retained and new Lab10 limit72 directory; original Run remains INVALID."
          },
          {
            "additional_hours": 0,
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r2/execution/AUTHORIZATION.md",
            "new_max_rounds": 2,
            "new_night_budget_hours": 72,
            "previous_max_rounds": 1,
            "previous_night_budget_hours": 72,
            "reason": "User explicitly authorized exactly R2 with original72h and clock; no third round"
          },
          {
            "additional_hours": 14.0,
            "authorized_at": "2026-10-27T04:53:27.350272+00:00",
            "budget_argument_semantics": "night_budget_hours is the new cumulative campaign total, not an increment",
            "new_max_rounds": 2,
            "new_night_budget_hours": 86.0,
            "previous_max_rounds": 2,
            "previous_night_budget_hours": 72.0,
            "reason": "User explicitly approved +14h cumulative86h, original start retained; Lab10 acceptance then S0-only qualification/5epochTECH/cost report, preserve B0/P0/oldRuns, no SCI. Authorization ai4s/programs/dsainet/research/p0-cue-r2-s0tech1/execution/AUTHORIZATION.md"
          },
          {
            "additional_hours": 54.0,
            "authorized_at": "2026-10-27T17:17:02.201679+00:00",
            "budget_argument_semantics": "night_budget_hours is the new cumulative campaign total, not an increment",
            "new_max_rounds": 2,
            "new_night_budget_hours": 140.0,
            "previous_max_rounds": 2,
            "previous_night_budget_hours": 86.0,
            "reason": "User explicitly authorizes recalculated complete original scientific matrix and then training; +54h from86 to140 total, original2026-10-23 clock, SCI40h Tx44h, preserve B0/P0/S0 verified successes and every oldRun; no TECH retraining."
          },
          {
            "additional_hours": 0,
            "authorization_ref": "ai4s/programs/dsainet/research/p0-cue-r3-cvar/execution/AUTHORIZATION.md",
            "new_max_rounds": 3,
            "new_night_budget_hours": 140.0,
            "previous_max_rounds": 2,
            "previous_night_budget_hours": 140.0,
            "reason": "One explicitly authorized bounded P0-CUE-R3-CVAR round; original campaign clock and 140h cumulative cap retained.",
            "round_id": "p0-cue-r3-cvar",
            "started_at_preserved": "2026-10-23T13:28:00+00:00"
          },
          {
            "additional_hours": 12.0,
            "authorization_ref": "ai4s/programs/dsainet/research/p0-pf-r1/execution/BUDGET_APPROVAL_156.md",
            "new_max_rounds": 4,
            "new_night_budget_hours": 156.0,
            "previous_max_rounds": 3,
            "previous_night_budget_hours": 144.0,
            "reason": "One frozen 90-fit/90-audit P0-PF-R1 screen; add exactly twelve campaign hours to the existing 144-hour cumulative budget while preserving the original clock and all prior Run records.",
            "round_id": "p0-pf-r1-science1",
            "started_at_preserved": "2026-10-23T13:28:00+00:00"
          }
        ],
        "governance_chain_id": "dsainet-transaction-v3.2",
        "invalid_behavior": "fail_closed_without_advancing",
        "positive_signal_behavior": "pause_for_human_review",
        "preparation_origin_ref": "ai4s/programs/dsainet/research/p0-cue-r1/execution/CAMPAIGN_BUDGET_ORIGIN.json",
        "purpose": "user-authorized bounded AI4S campaign",
        "queue_accounting": {
          "2026-10-23_dsainet_p0_cue_r1-full-w1": {
            "contract_sha256": "275470df3eb483b726e442a74ef34707797db6d9deccc0eaef5269b7ce963794",
            "queue_seconds": 0.0,
            "run_id": "2026-10-23_dsainet_p0_cue_r1-full-w1",
            "transaction_id": "2026-10-23_dsainet_p0_cue_r1-tx"
          },
          "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1": {
            "contract_sha256": "4c85683a4e5e4732d4f52a7d71fb3d89afbf6fdaa73106c2d2ada33371677a59",
            "queue_seconds": 0.0,
            "run_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-full-w1",
            "transaction_id": "2026-10-24_dsainet_p0_cue_r1_costcal_r1-tx"
          },
          "2026-10-24_dsainet_p0_cue_r1_limit72_r1-full-w1": {
            "contract_sha256": "7a7bcb79bed75d8411563583bd86c91a7ac944acd2cc826c16ea310b7cd7328a",
            "queue_seconds": 0.0,
            "run_id": "2026-10-24_dsainet_p0_cue_r1_limit72_r1-full-w1",
            "transaction_id": "2026-10-24_dsainet_p0_cue_r1_limit72_r1-tx"
          },
          "2026-10-24_dsainet_p0_cue_r2_ls010-full-w1": {
            "contract_sha256": "8791dd9d32fd96e3b45b30b33feb96a0b5ac3817142a96bd053b47b6e6f2a0a9",
            "queue_seconds": 0.0,
            "run_id": "2026-10-24_dsainet_p0_cue_r2_ls010-full-w1",
            "transaction_id": "2026-10-24_dsainet_p0_cue_r2_ls010-tx"
          },
          "2026-10-24_dsainet_p0_cue_r2_ls010_packfix1-full-w1": {
            "contract_sha256": "cab3aebb0540187ea3a767db1e077bf3bee5983a079a641cca0c1a519cff0ca9",
            "queue_seconds": 0.0,
            "run_id": "2026-10-24_dsainet_p0_cue_r2_ls010_packfix1-full-w1",
            "transaction_id": "2026-10-24_dsainet_p0_cue_r2_ls010_packfix1-tx"
          },
          "2026-10-24_dsainet_p0_cue_r2_ls010_packfix2-full-w1": {
            "contract_sha256": "9fb39fb4783e613384803dadb5f45cf9ad22356e364669c43144dbe1c899d8f9",
            "queue_seconds": 0.0,
            "run_id": "2026-10-24_dsainet_p0_cue_r2_ls010_packfix2-full-w1",
            "transaction_id": "2026-10-24_dsainet_p0_cue_r2_ls010_packfix2-tx"
          },
          "2026-10-25_dsainet_p0_cue_r2_perffix1-full-w1": {
            "contract_sha256": "7fed9b4f5f97ddd2492727aef33dd49d776136ef4b84847c942af93062b69f52",
            "queue_seconds": 2219.925709962845,
            "run_id": "2026-10-25_dsainet_p0_cue_r2_perffix1-full-w1",
            "transaction_id": "2026-10-25_dsainet_p0_cue_r2_perffix1-tx"
          },
          "2026-10-25_dsainet_p0_cue_r2_waitfix1-full-w1": {
            "contract_sha256": "b005a91e4b41922a9b1a1e3ba7c1a1018552b1880d63e2f62ed1cb5435d8fa28",
            "queue_seconds": 4605.769246339798,
            "run_id": "2026-10-25_dsainet_p0_cue_r2_waitfix1-full-w1",
            "transaction_id": "2026-10-25_dsainet_p0_cue_r2_waitfix1-tx"
          },
          "2026-10-26_dsainet_p0_cue_r2_finitefix1-full-w1": {
            "contract_sha256": "3411f3741b53ede8d3dadac8a2c924c2a940d59d444017ff844a83e907e61a6b",
            "queue_seconds": 13299.394689798355,
            "run_id": "2026-10-26_dsainet_p0_cue_r2_finitefix1-full-w1",
            "transaction_id": "2026-10-26_dsainet_p0_cue_r2_finitefix1-tx"
          },
          "2026-10-26_dsainet_p0_cue_r2_flatfix1-full-w1": {
            "contract_sha256": "b6cd843fae9512ad9be7ee16b370dee0b5269ef0fecd49a2414ee72c2236e8ca",
            "queue_seconds": 2759.614337682724,
            "run_id": "2026-10-26_dsainet_p0_cue_r2_flatfix1-full-w1",
            "transaction_id": "2026-10-26_dsainet_p0_cue_r2_flatfix1-tx"
          },
          "2026-10-26_dsainet_p0_cue_r2_typefix1-full-w1": {
            "contract_sha256": "f5926b44f470b69e7acdad47756e71583188c733760254266078ea71b3fae6ae",
            "queue_seconds": 4907.745910644531,
            "run_id": "2026-10-26_dsainet_p0_cue_r2_typefix1-full-w1",
            "transaction_id": "2026-10-26_dsainet_p0_cue_r2_typefix1-tx"
          },
          "2026-10-27_dsainet_p0_cue_r2_s0tech1-full-w1": {
            "contract_sha256": "6f134af566aed6182fdf84eb92f4f1539ce0f32342c1b2c25ac4af1450b309eb",
            "queue_seconds": 1363.6136393547058,
            "run_id": "2026-10-27_dsainet_p0_cue_r2_s0tech1-full-w1",
            "transaction_id": "2026-10-27_dsainet_p0_cue_r2_s0tech1-tx"
          },
          "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1": {
            "contract_sha256": "1b19048a796f2a4366cc216c5d31b5c0145fc50af62c11b3ac31143464709006",
            "queue_seconds": 0.0,
            "run_id": "2026-10-28_dsainet_p0_cue_r2_recover53-full-w1",
            "transaction_id": "2026-10-28_dsainet_p0_cue_r2_recover53-tx"
          },
          "2026-10-28_dsainet_p0_cue_r2_science1_dispatchfix2-full-w1": {
            "contract_sha256": "a1b78f460036d59ea71e8073b9b6116d6d7a25ccd03aee7a07ce10d990a0f7e4",
            "queue_seconds": 1893.6444840431213,
            "run_id": "2026-10-28_dsainet_p0_cue_r2_science1_dispatchfix2-full-w1",
            "transaction_id": "2026-10-28_dsainet_p0_cue_r2_science1_dispatchfix2-tx"
          },
          "2026-10-28_dsainet_p0_cue_r2_science1_packfix1-full-w1": {
            "contract_sha256": "2f35dd24f04dcc7db2088b9cc85be0328a53bd256dd0a5d85f0e9a63dbbdd23d",
            "queue_seconds": 0.0,
            "run_id": "2026-10-28_dsainet_p0_cue_r2_science1_packfix1-full-w1",
            "transaction_id": "2026-10-28_dsainet_p0_cue_r2_science1_packfix1-tx"
          },
          "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1": {
            "contract_sha256": "607b8efa174bb0c68cd2d4757710f47e9f41547e9ae1a331548da001b4e39b9c",
            "queue_seconds": 6.154411554336548,
            "run_id": "2026-10-28_dsainet_p0_cue_r3_cvar-full-w1",
            "transaction_id": "2026-10-28_dsainet_p0_cue_r3_cvar-tx"
          },
          "2026-10-29_dsainet_p0_pf_r1_science1-full-w1": {
            "contract_sha256": "6e557c1fc957d8aad90d8faea4d01fd25f96832e5cf13b2df011c93503edbdf8",
            "queue_seconds": 0.0,
            "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-full-w1",
            "transaction_id": "2026-10-29_dsainet_p0_pf_r1_science1-tx"
          },
          "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1": {
            "contract_sha256": "259f683fa93b9910e311be410bbe058d394cb563b06fe38a5186624f1af03ccd",
            "queue_seconds": 0.0,
            "run_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-full-w1",
            "transaction_id": "2026-10-29_dsainet_p0_pf_r1_science1-packfix1-tx"
          }
        },
        "round_decisions": [
          {
            "decision": "NO_SIGNAL",
            "decision_record": "ai4s/programs/dsainet/research/p0-cue-r1-costcal-r1_decision.yaml",
            "evidence_id": "AI4S-DSAINET-p0-cue-r1-costcal-r1",
            "recorded_at": "2026-10-24T04:12:58.925227+00:00",
            "round_id": "p0-cue-r1-costcal-r1"
          },
          {
            "decision": "NO_SIGNAL",
            "decision_record": "ai4s/programs/dsainet/research/p0-cue-r2-recover53_decision.yaml",
            "evidence_id": "AI4S-DSAINET-p0-cue-r2-recover53",
            "recorded_at": "2026-10-28T07:27:55.036483+00:00",
            "round_id": "p0-cue-r2-recover53"
          },
          {
            "decision": "NO_SIGNAL",
            "decision_record": "ai4s/programs/dsainet/research/p0-pf-r1-science1-packfix1_decision.yaml",
            "evidence_id": "DSAINET-P0-PF-R1-PACKFIX1-REVALIDATED-ANALYSIS-20261029",
            "recorded_at": "2026-10-29T11:56:23.546781+00:00",
            "role": "exposed_development_revalidated_analysis",
            "round_id": "p0-pf-r1-science1-packfix1",
            "standard_verified_intake": false
          }
        ],
        "started_at": "2026-10-23T13:54:50.817578+00:00"
      },
      "campaign_id": "dsainet-p0-cue-r1-20261023",
      "closed_at": "2026-11-02T11:43:00.395+00:00",
      "closing_round": null,
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "New explicitly authorized DS07-R1 screen; old P0 campaign preserved without a new scientific disposition.",
      "run_control": {
        "continuation_policy_version": "evidence_to_design_v1",
        "continue_after_positive": false,
        "max_rounds": 4,
        "monitor": "blocking",
        "night_budget_hours": 212,
        "queue_time_policy": "exclude_resource_wait",
        "round_index": 4,
        "started_at": "2026-10-23T13:28:00+00:00"
      },
      "scientific_disposition_added": false
    },
    {
      "campaign_id": "dsainet-ds07-r1",
      "closed_at": "2026-11-21T17:55:31.071803+00:00",
      "closing_decision": {
        "decision": "STOP_FIXED_DS07_R1_NO_AUTOMATIC_EXPANSION",
        "decision_record": "ai4s/programs/dsainet/research/ds07-r1/analysis_20261105/DECISION.json",
        "evidence_id": "DSAINET-DS07-R1-MERGED-VERIFIED-ANALYSIS-20261105",
        "new_experiment_authorized": false,
        "role": "exposed_development_four_arm_system_net_utility_screen",
        "round_id": "ds07-r1-audit18-r18fix1"
      },
      "closing_round": "ds07-r1-audit18-r18fix1",
      "closing_run": {
        "analysis_receipt_sha256": "50d281479aef6a12015c6c0c058c89b245db75e39326ab6107800b1c9c9d72d0",
        "artifact_manifest_sha256": "472328bb9c78bbf8b431cfaa8d1c6dd01fc061b6ff56f24d03c7f873e36bcc9c",
        "contract_sha256": "95372fc340bc257e5b42dd11c80ec909ab53e5f81defd1202693f750d6749caa",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
        "run_status": "complete",
        "transaction_id": "dsainet-ds07-r1-audit18-r18fix1",
        "transfer_bytes": 1101797,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one qualified bounded source-only training round and upload-launch-probe"
    },
    {
      "campaign_id": "dsainet-window-spatial-20261122",
      "closed_at": "2026-11-21T17:57:47.449996+00:00",
      "closing_decision": {
        "decision": "STOP_FIXED_DS07_R1_NO_AUTOMATIC_EXPANSION",
        "decision_record": "ai4s/programs/dsainet/research/ds07-r1/analysis_20261105/DECISION.json",
        "evidence_id": "DSAINET-DS07-R1-MERGED-VERIFIED-ANALYSIS-20261105",
        "new_experiment_authorized": false,
        "role": "exposed_development_four_arm_system_net_utility_screen",
        "round_id": "ds07-r1-audit18-r18fix1"
      },
      "closing_round": "ds07-r1-audit18-r18fix1",
      "closing_run": {
        "analysis_receipt_sha256": "50d281479aef6a12015c6c0c058c89b245db75e39326ab6107800b1c9c9d72d0",
        "artifact_manifest_sha256": "472328bb9c78bbf8b431cfaa8d1c6dd01fc061b6ff56f24d03c7f873e36bcc9c",
        "contract_sha256": "95372fc340bc257e5b42dd11c80ec909ab53e5f81defd1202693f750d6749caa",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-05_dsainet_ds07_r1_audit18-r18fix1-full-w1",
        "run_status": "complete",
        "transaction_id": "dsainet-ds07-r1-audit18-r18fix1",
        "transfer_bytes": 1101797,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Replace undispatched 2h accounting envelope with 90 minute Transaction, same science; preserve prior preparation and zero tasks dispatched"
    },
    {
      "campaign_id": "dsainet-window-spatial-20261122-dispatch1",
      "closed_at": "2026-11-22T03:37:50.194640+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-window-spatial-r1-dispatch1"
      },
      "closing_round": "dsainet-window-spatial-r1-dispatch1",
      "closing_run": {
        "analysis_receipt_sha256": "6ef705a0d5db07e61a6d3d522f3d2ff9d5152cb4350118351735aa8058466fad",
        "artifact_manifest_sha256": "49e8850e9c98391552a454ae732a25285710085bf8988883f6326692330f7d3f",
        "contract_sha256": "c73d6487de1a1a480b649bb6b3b4b0d9b2cf266eeeb1ee310336884992139d86",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_dsainet_window_spatial_r1-dispatch1-tx",
        "transfer_bytes": 19398886,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-directed bounded training of qualified native B0 simplification, one source screen, Lab10"
    },
    {
      "campaign_id": "dsainet-b0-convtime-decoupling-20261122",
      "closed_at": "2026-11-22T09:38:32.905408+00:00",
      "closing_decision": {
        "decision": "PROMISING_INCOMPLETE",
        "disposition": "BASELINE_INADEQUATE",
        "round_id": "dsainet-b0-convtime-decoupling-r1"
      },
      "closing_round": "dsainet-b0-convtime-decoupling-r1",
      "closing_run": {
        "analysis_receipt_sha256": "b79407a37e0b4c1af719676f4b1cd638ef83794f7c37fd04404540bfc7e225db",
        "artifact_manifest_sha256": "318a09191bd94d98cd9777e3eddeda1081267faf36f88c4627e148e51fab5be2",
        "contract_sha256": "ab0b6240fdc8da9b4ec310e2913bd9a089f24be481e5dd70697827641c5524e9",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_dsainet_b0_convtime_decoupling_r1-tx",
        "transfer_bytes": 304128,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-directed bounded training of qualified balanced native attention-grid compression, one source screen, Lab10"
    },
    {
      "campaign_id": "dsainet-b0-attention-token-grid-20261122",
      "closed_at": "2026-11-22T16:20:15.772316+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_UNIFORM_GRID_UTILITY_RISK",
        "round_id": "dsainet-b0-attention-token-grid-r1-py39fix1"
      },
      "closing_round": "dsainet-b0-attention-token-grid-r1-py39fix1",
      "closing_run": {
        "analysis_receipt_sha256": "70792e9896c18fb97ca3cfdf97b6f6d7921d564ce61caa16d83255fe4c41731a",
        "artifact_manifest_sha256": "dbdbcbf51506c6ff731e2691f7684f8caf9faacbbae3b29bb9a104e1b5b8a924",
        "contract_sha256": "12b63a825011fbc1762c5a029554b6ef5d3ffb4a77396f96365c5d5fbfde1988",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_dsainet_b0_attention_token_grid_r1_py39fix1-tx",
        "transfer_bytes": 404263,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized Lab10 screen of first qualifying DSAINet spatial-first tokenizer, same source and matched convolution budget"
    },
    {
      "campaign_id": "dsainet-b0-spatial-first-20261123",
      "closed_at": "2026-11-23T02:28:31.639559+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SPATIAL_FIRST_UTILITY_RISK",
        "round_id": "dsainet-b0-spatial-first-r1"
      },
      "closing_round": "dsainet-b0-spatial-first-r1",
      "closing_run": {
        "analysis_receipt_sha256": "05b1915867cc504e96977a036347555887a10a9b2056fb3f0824a82d0ad30bd0",
        "artifact_manifest_sha256": "226064469e6772ca2ac3ec747a582108f977da26307b79db0094298c50d17fe7",
        "contract_sha256": "bbbbeb684477a8f26cd3afc0c3acda4ae312a4db4fda8d2935e16bebf280c440",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_dsainet_b0_spatial_first_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_dsainet_b0_spatial_first_r1-tx",
        "transfer_bytes": 310668,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized Lab10 screen of first qualifying ConvTime pointwise sharing, three arms, 001 A04-A06 only"
    },
    {
      "campaign_id": "dsainet-b0-pointwise-tying-20261123",
      "closed_at": "2026-11-23T06:50:40.169073+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_POINTWISE_SHARING_UTILITY_RISK",
        "round_id": "dsainet-b0-convtime-pointwise-tying-r1"
      },
      "closing_round": "dsainet-b0-convtime-pointwise-tying-r1",
      "closing_run": {
        "analysis_receipt_sha256": "fa32040419c55dadcd395fb771d919c9ecf268967a7d376351f36c2d406e7858",
        "artifact_manifest_sha256": "8f09bf9811e8541218011d8fd9486a90bf887b0b429933b609f79a669a2e997c",
        "contract_sha256": "5047d967af17b3ca44800e1accb5d77f16bb560b804e769a05c3a7550a3b30c6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_dsainet_b0_convtime_pointwise_tying_r1-tx",
        "transfer_bytes": 320706,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified v4.1 candidate; one matching Lab10 source-only screen under the existing 1.75 h envelope."
    },
    {
      "campaign_id": "dsainet-b0-spatial-filter-radius-20261123",
      "closed_at": "2026-11-23T13:06:58.105951+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_FIXED_SPATIAL_RADIUS",
        "round_id": "dsainet-b0-spatial-filter-radius-r1-repair1-gpu1"
      },
      "closing_round": "dsainet-b0-spatial-filter-radius-r1-repair1-gpu1",
      "closing_run": {
        "analysis_receipt_sha256": "873130bf291b629ab0648948ef490d124a86d4498fdcc350c313d8ae4e707b00",
        "artifact_manifest_sha256": "0b701b105fef1b63dff5021fe6d2cdb6532c432356f3b051ab2dc60b73982acf",
        "contract_sha256": "64640ec460385163defd6d5549025e63ee5fe4875002df7cecb6b1edd8d9edb7",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_dsainet_b0_spatial_filter_radius_r1_repair1_gpu1-tx",
        "transfer_bytes": 249101,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized the first qualified v4.1 candidate for one source-only Lab10 screen within the previous 1.75h envelope."
    },
    {
      "campaign_id": "dsainet-b0-convtime-dc-split-20261123",
      "closed_at": "2026-11-23T16:15:50.875719+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_CONVTIME_DC_SPLIT",
        "round_id": "dsainet-b0-convtime-dc-split-r1"
      },
      "closing_round": "dsainet-b0-convtime-dc-split-r1",
      "closing_run": {
        "analysis_receipt_sha256": "7d2352337192a27108d04bd4c5097112f8dcfeffda1d2e672ac51ecc81aff80e",
        "artifact_manifest_sha256": "d8dcfd1fb0305c782758fcda1f97ee95e6d88d787932dee6284fe184f0064320",
        "contract_sha256": "04314e4ed9ae7a985c7ad0b4a773c980ccd2100cc67f978eb223af88170c3666",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_dsainet_b0_convtime_dc_split_r1-tx",
        "transfer_bytes": 320205,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualified candidate in the serial DSAINet v4.1 source screen under the user direction"
    },
    {
      "campaign_id": "dsainet-b0-spatial-graph-basis-20261124",
      "closed_at": "2026-11-24T01:30:36.417395+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SPATIAL_GRAPH_BASIS",
        "round_id": "dsainet-b0-spatial-graph-basis-r1"
      },
      "closing_round": "dsainet-b0-spatial-graph-basis-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f73b655427f8a57d338e2a412c78dc27f52bbed8964971aebfb75bca2e214c2c",
        "artifact_manifest_sha256": "3a38b4e6ff67913b005b7cac153b1e6d91690b4f7bc341ec502751f368a39db0",
        "contract_sha256": "18e785e969bb51545bcf7ff590cfe09fc21824a979e34dbde8449d968296fd5a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-24_dsainet_b0_spatial_graph_basis_r1-tx",
        "transfer_bytes": 319605,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualified serial candidate under the user-authorized DSAINet v4.1 Lab10 source screen"
    },
    {
      "campaign_id": "dsainet-b0-inter-ffn-center-20261124",
      "closed_at": "2026-11-24T07:02:03.044488+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_INTER_FFN_CENTER",
        "round_id": "dsainet-b0-inter-ffn-center-r1"
      },
      "closing_round": "dsainet-b0-inter-ffn-center-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f56036497ccdaa76970b437291022d69d6c508f74c8aa4a71319a1ef3c96a77a",
        "artifact_manifest_sha256": "7078dd962d983f81238cc28f0461da1fb2182451525a0adbdf9b7bdef1e4fdfd",
        "contract_sha256": "b9e4bbb6c51ba171ba94d56065895854acd601375b088120bb9c9bcf5df5d6a6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-24_dsainet_b0_inter_ffn_center_r1-tx",
        "transfer_bytes": 321498,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one source-only Lab10 screen for the first eligible serial candidate under DSAINet v4.1"
    },
    {
      "campaign_id": "dsainet-b0-intra-ffn-affine-quotient-20261124",
      "closed_at": "2026-11-24T14:25:30.387682+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_INTRA_FFN_AFFINE_QUOTIENT",
        "round_id": "dsainet-b0-intra-ffn-affine-quotient-r1"
      },
      "closing_round": "dsainet-b0-intra-ffn-affine-quotient-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e5c8f827f87e68a2d4449cdb985abf323a25f801bfafb93169b5c519454f5181",
        "artifact_manifest_sha256": "0120561cf5f13fb4fd7d82de304ea16d9b797c08ed79ff38b56fc7105dcdfbb5",
        "contract_sha256": "246b1d7f649255997325a9a8daff3b4bdbef75235f6ba46073487a804c064c48",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-24_dsainet_b0_intra_ffn_affine_quotient_r1-tx",
        "transfer_bytes": 324411,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualified source-only DSAINet v4.1 candidate for this user-authorized serial search"
    },
    {
      "campaign_id": "dsainet-b0-patch-preelu-polyphase-20261124",
      "closed_at": "2026-11-25T16:40:22.393383+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_PATCH_PREELU_POLYPHASE",
        "round_id": "dsainet-b0-patch-preelu-polyphase-r1"
      },
      "closing_round": "dsainet-b0-patch-preelu-polyphase-r1",
      "closing_run": {
        "analysis_receipt_sha256": "b50c01287420d2e3fdea90944bada6495edf05645abd13197ccc22bfdd6fefd8",
        "artifact_manifest_sha256": "4dc762972ecc9e0363a2fa66dbf1b6b43dd0704cbe8e335e1f03de1a64e804ea",
        "contract_sha256": "9c6bc4425954a9520c116e432f404043d3860a3155bee8c15ce881d9dafbe59c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-24_dsainet_b0_patch_preelu_polyphase_r1-tx",
        "transfer_bytes": 327586,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified source candidate only; 18 paired source fits plus one GPU smoke; stop after verified Lab10 dispatch."
    },
    {
      "campaign_id": "dsainet-b0-masked-central-aux-20261126",
      "closed_at": "2026-11-26T13:54:46.480499+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_MASKED_CENTRAL_AUX",
        "round_id": "dsainet-b0-masked-central-aux-r1"
      },
      "closing_round": "dsainet-b0-masked-central-aux-r1",
      "closing_run": {
        "analysis_receipt_sha256": "6d197ea0e5dd670ced0d1335981769f24e471da6bd6ce1841faba2afdf89ad16",
        "artifact_manifest_sha256": "3bd658c70ce616407c635aeaf2182cd754f10151de79fb0910fe0f74b7a5db1a",
        "contract_sha256": "c008db6ae84a449e832fd396362d43896cbfc879594a39f8336ecaf2a307af4f",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/b0_masked_central_aux_20261126/recovery_45m/closeout/repair6_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-26_dsainet_b0_masked_central_aux_r1_repair6-tx",
        "transfer_bytes": 70085,
        "verified": true,
        "verified_at": "2026-11-26T13:29:38.167694+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "programs/dsainet/research/serial_screen_20261126/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-b0-spatial-person-gradient-r1-20261126",
      "closed_at": "2026-11-27T08:39:01.737688+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SPATIAL_PERSON_GRADIENT",
        "round_id": "dsainet-b0-spatial-person-gradient-r1-budget2"
      },
      "closing_round": "dsainet-b0-spatial-person-gradient-r1-budget2",
      "closing_run": {
        "analysis_receipt_sha256": "3daa473411ea0daeda132162de9a6f49f455bba8854dc2777ffed236950c5b94",
        "artifact_manifest_sha256": "ce30046af333e58153f1d59ab986abb498914e1b20e54357eb709b1e65dda36e",
        "contract_sha256": "f92b4cedeb2a71499ce73ebdfcaa342bbb1bce7313532777fff89f7f2622704a",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261126/closeout/budget2_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_dsainet_b0_spatial_person_gradient_r1_budget2-tx",
        "transfer_bytes": 321966,
        "verified": true,
        "verified_at": "2026-11-27T08:16:06.375635+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "programs/dsainet/research/serial_screen_20261127/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-b0-inter-token-amplitude-r1-20261127",
      "closed_at": "2026-11-27T14:06:07.860538+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_INTER_TOKEN_AMPLITUDE",
        "round_id": "dsainet-b0-inter-token-amplitude-r1"
      },
      "closing_round": "dsainet-b0-inter-token-amplitude-r1",
      "closing_run": {
        "analysis_receipt_sha256": "cfb4db8a71be221090f56c42bce26daa6f463fbbce347127475510f8d1b0e4b8",
        "artifact_manifest_sha256": "6543950aa73adcf9c71575206f569e07f88edd0463cbe7169f65f14256549bc0",
        "contract_sha256": "e3a5f89ef867670c344f3da40e0fa90f75f4402858209717189e334872ca33fc",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261127/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_dsainet_b0_inter_token_amplitude_r1-tx",
        "transfer_bytes": 319599,
        "verified": true,
        "verified_at": "2026-11-27T13:06:27.142787+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户已授权候选 09 按原额度派发，5400 秒实际执行，6300 秒单轮累计。"
    },
    {
      "campaign_id": "dsainet-b0-central-waveform-completion-r1-20261127",
      "closed_at": "2026-11-27T17:07:59.642804+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_CENTRAL_WAVEFORM_COMPLETION",
        "round_id": "dsainet-b0-central-waveform-completion-r1"
      },
      "closing_round": "dsainet-b0-central-waveform-completion-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e778d26f716b994db6def32e73f432fa26e3682c5f85aa03e95edcef4576e3fc",
        "artifact_manifest_sha256": "f3a3b6a871ab656b7288134703d498f2b7dd1b61426b90d788a5781657b1cc59",
        "contract_sha256": "f750b909d54bbf5252845f35cfc50c7ee2a5bbcc6ea92cd723a142b57bd741e1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261127b/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_dsainet_b0_central_waveform_completion_r1-tx",
        "transfer_bytes": 323650,
        "verified": true,
        "verified_at": "2026-11-27T16:17:01.657226+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualified candidate authorized by current request, 90 min execution cap and 105 min campaign."
    },
    {
      "campaign_id": "dsainet-b0-matched-scale-init-r1-20261128",
      "closed_at": "2026-11-28T03:21:50.261848+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_MATCHED_SCALE_INIT",
        "round_id": "dsainet-b0-matched-scale-init-r1"
      },
      "closing_round": "dsainet-b0-matched-scale-init-r1",
      "closing_run": {
        "analysis_receipt_sha256": "52b6876ece33d03e17bfd206ce873c60628526cdd97ad0d0eafffed3152a1b83",
        "artifact_manifest_sha256": "3c2876a1671e95cae5ace8caa17b8ae017e1aee282f8cfc7512ada5e8e317d16",
        "contract_sha256": "3b787dee63459858360f72d3efb410386f56ee33cd304c468eb9b3d30013d547",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_dsainet_b0_matched_scale_init_r1-tx",
        "transfer_bytes": 321331,
        "verified": true,
        "verified_at": "2026-11-28T03:07:09.062249+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualified candidate from current serial mandate, 90 min execution and 105 min campaign."
    },
    {
      "campaign_id": "dsainet-b0-paired-lag-shape-r1-20261128",
      "closed_at": "2026-11-28T06:06:55.107968+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_PAIRED_LAG_SHAPE",
        "round_id": "dsainet-b0-paired-lag-shape-r1"
      },
      "closing_round": "dsainet-b0-paired-lag-shape-r1",
      "closing_run": {
        "analysis_receipt_sha256": "12572115142ac1f81c26192258a01014ef602adb3f5cace43da69d4f2f5952ac",
        "artifact_manifest_sha256": "4883cfea744802bbbf2e35a896ab7c39c8cc9ca8a395e175347d787cca718b58",
        "contract_sha256": "5d3e2201ad0ed133394d4102ce24d5121b902194db3484e3fbae5aa9a5da3402",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128b/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_dsainet_b0_paired_lag_shape_r1-tx",
        "transfer_bytes": 332946,
        "verified": true,
        "verified_at": "2026-11-28T05:53:37.902478+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First eligible candidate from current user request. Original 90 min execution and 105 min campaign budgets."
    },
    {
      "campaign_id": "dsainet-b0-phase-center-bank-r1-20261128",
      "closed_at": "2026-11-28T08:38:23.662030+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_PHASE_CENTER_BANK",
        "round_id": "dsainet-b0-phase-center-bank-r1"
      },
      "closing_round": "dsainet-b0-phase-center-bank-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e93433f314b7f7898d88db1570356648b618d68a30fb0b7c0c6e05cdf086553f",
        "artifact_manifest_sha256": "d739d626f0d968cb7fd699c7610ee3804759ef4754d6db99576cb216e499cfe8",
        "contract_sha256": "9fb01090b967a066884286e2cb289373167dfcfad98df5ff2c57c3871c744c19",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128c/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_dsainet_b0_phase_center_bank_r1-tx",
        "transfer_bytes": 814595,
        "verified": true,
        "verified_at": "2026-11-28T08:28:57.095484+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First v4.1 serial candidate qualified under current user-authorized Lab10 envelope"
    },
    {
      "campaign_id": "dsainet-b0-lateral-hand-readout-r1-20261128",
      "closed_at": "2026-11-28T17:20:38.657924+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_LATERAL_HAND_READOUT",
        "round_id": "dsainet-b0-lateral-hand-readout-r1"
      },
      "closing_round": "dsainet-b0-lateral-hand-readout-r1",
      "closing_run": {
        "analysis_receipt_sha256": "4503cdd61c1f4130e82fdbaa406bccf9b168bd78258e40918783309a0e656425",
        "artifact_manifest_sha256": "906b206b5070f51531984e71d8b8efce7e8fe48abe80f56e5d68247c94af1efe",
        "contract_sha256": "e41316d9cbd5e9c994c5c3d26d9909e88182b9674c68f97d883c8ae7e47986e4",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261128d/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_dsainet_b0_lateral_hand_readout_r1-tx",
        "transfer_bytes": 322145,
        "verified": true,
        "verified_at": "2026-11-28T11:05:58.563273+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualifying v4.1 candidate under current user-authorized Lab10 envelope"
    },
    {
      "campaign_id": "dsainet-b0-source-scale-shrinkage-r1-20261129",
      "closed_at": "2026-11-29T03:32:37.387477+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_SOURCE_SCALE_SHRINKAGE",
        "round_id": "dsainet-b0-source-scale-shrinkage-r1"
      },
      "closing_round": "dsainet-b0-source-scale-shrinkage-r1",
      "closing_run": {
        "analysis_receipt_sha256": "130716029ff8671d8ed00474ce5630bbe7f820af68a42dab699c7d242da463f9",
        "artifact_manifest_sha256": "6ae0746f2125fa2ab72e9740bee69da605577fd73632633dca77ca2aae5385bf",
        "contract_sha256": "5f182453b6038a2bc24615955058a646a235e3023d9829d0dc02d035744837bf",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261129a/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-29_dsainet_b0_source_scale_shrinkage_r1-tx",
        "transfer_bytes": 326434,
        "verified": true,
        "verified_at": "2026-11-29T02:41:54.496945+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "First qualifying v4.1 candidate under current user-authorized Lab10 envelope"
    },
    {
      "campaign_id": "dsainet-b0-convtime-boundary-support-r1-20261129",
      "closed_at": "2026-11-29T17:15:33.582964+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_CONVTIME_BOUNDARY_SUPPORT",
        "round_id": "dsainet-b0-convtime-boundary-support-r1"
      },
      "closing_round": "dsainet-b0-convtime-boundary-support-r1",
      "closing_run": {
        "analysis_receipt_sha256": "660849a6993b1fcc2dea724ae31c98772aa03686d6d8e7ae0c2580f8f92abc66",
        "artifact_manifest_sha256": "51e6bc8ca821a0e2c01e3e818308ad47b50979d382b8e0aca2858a108347e0ea",
        "contract_sha256": "cb2bf77ce1d84a1afaf4232aae367efefeac4eabb42a05b1ed0757dbe9a399f2",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261129b/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-29_dsainet_b0_convtime_boundary_support_r1-tx",
        "transfer_bytes": 327219,
        "verified": true,
        "verified_at": "2026-11-29T09:26:39.760259+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User approved candidate 04 nine contexts with 54 fits and 54 audits, 4.5h actual execution and 5h campaign, conditional on Lab10 GPU smoke/capacity/cost."
    },
    {
      "campaign_id": "dsainet-b0-band-limited-central-columns-r1-20261130",
      "closed_at": "2026-12-01T10:32:09.213559+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "STOP_BAND_LIMITED_CENTRAL_COLUMNS",
        "round_id": "dsainet-b0-band-limited-central-columns-r1"
      },
      "closing_round": "dsainet-b0-band-limited-central-columns-r1",
      "closing_run": {
        "analysis_receipt_sha256": "d095133b6b27531a294f4add20c83660744c798f91d2669b314523b4b875e7e5",
        "artifact_manifest_sha256": "fc22f73be4c0243f430fbaafb236433d764eb7bbea443ca9f059a5784e89e26d",
        "contract_sha256": "9efb4aac5c2e5f4ae117032f67281ba47789da6baf6f174cb2997e12919e0806",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/dsainet/research/serial_screen_20261130/closeout/intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_dsainet_b0_band_limited_central_columns_r1-tx",
        "transfer_bytes": 4996012,
        "verified": true,
        "verified_at": "2026-11-30T08:25:45.127405+00:00"
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "2026-12-01 用户委托：v4.2 首个过门者按原授权派发 Lab10，第03项已通过联合训练资格，单轮5小时。"
    },
    {
      "campaign_id": "dsainet-spatial-bank-tied-projection-r1-20261201",
      "closed_at": "2026-12-01T16:44:35.117345+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "round_id": "dsainet-spatial-bank-tied-projection-r1-repair-c0"
      },
      "closing_round": "dsainet-spatial-bank-tied-projection-r1-repair-c0",
      "closing_run": {
        "analysis_receipt_sha256": "626e686c59581f538a1c178714f8782d661fd685f23d66d2b428d34e9876caaf",
        "artifact_manifest_sha256": "b3900fc7472e265e3539f5d5339b08f6430bb6ae0967b2b8d5031bf318e9c7ee",
        "contract_sha256": "ae81200fe7451f173d047623c4c092253b30380191317ec7ae9941f172a11856",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-01_dsainet_spatial_bank_tied_projection_r1_repair_c0-tx",
        "transfer_bytes": 4686628,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized expanded P versus B0 existing-data replication and Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-spatial-projection-replication-r1-20261202",
      "closed_at": "2026-12-02T12:17:09.212377+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-spatial-projection-replication-r1"
      },
      "closing_round": "dsainet-spatial-projection-replication-r1",
      "closing_run": {
        "analysis_receipt_sha256": "b6df3cd9c49d83b1829e143a53e56223c8bba66cf2f8a0d3ddf1a2ddb92e0277",
        "artifact_manifest_sha256": "20b500c37e37ef7297a7d980eb71866dc2d7252850b75bc74ed356498cecc6eb",
        "contract_sha256": "09dc1a80a340a897fcb16d047102525df092a41b8bf7b9d492b50c3d4ddf8a79",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-02_dsainet_spatial_projection_replication_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_dsainet_spatial_projection_replication_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_dsainet_spatial_projection_replication_r1-tx",
        "transfer_bytes": 4989388,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified cross-mechanism candidate for Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-mid-cross-gate-r1-20261202",
      "closed_at": "2026-12-02T16:38:00.766051+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-mid-cross-gate-r1"
      },
      "closing_round": "dsainet-mid-cross-gate-r1",
      "closing_run": {
        "analysis_receipt_sha256": "2db9c2a3700a503735ae62f380bd053b113298644cc18b658ec88c6725851054",
        "artifact_manifest_sha256": "7ab03adc64fa2f342f0736ecfd580d66a0f748feed2234846a51bd4912f2aa5e",
        "contract_sha256": "78a8b566307ba3eb9e95ca5211c31da68785957eff8c0142382b48edccc87df0",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_dsainet_mid_cross_gate_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_dsainet_mid_cross_gate_r1-tx",
        "transfer_bytes": 4972260,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified cross-mechanism candidate for Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-cov-conditioned-spatial-r1-20261203",
      "closed_at": "2026-12-03T09:46:24.407034+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-cov-conditioned-spatial-r1"
      },
      "closing_round": "dsainet-cov-conditioned-spatial-r1",
      "closing_run": {
        "analysis_receipt_sha256": "8c04b4474d31ffee170ca2f3bf1b2657a4e7b4301a3336589b7c77c0efcc73f2",
        "artifact_manifest_sha256": "4b2a142980917941f1df09f652238e99f1e6463c81a4ecd9cdd44fa931f9332d",
        "contract_sha256": "8e0463f65477942f022286e8aa3209eb1f07ef55b20ba6b68b3b9a6fc68eaa7a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-03_dsainet_cov_conditioned_spatial_r1-tx",
        "transfer_bytes": 4987373,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified cross-mechanism candidate for Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-paired-spacetime-rank-r1-20261203",
      "closed_at": "2026-12-03T13:52:10.072457+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-paired-spacetime-rank-r1"
      },
      "closing_round": "dsainet-paired-spacetime-rank-r1",
      "closing_run": {
        "analysis_receipt_sha256": "5184f4ae6c6cd97e06de11725e49fa4471449180a2c46d93b2727f91cfc26d5a",
        "artifact_manifest_sha256": "8026abb84961e4c6f43d314b91302a0c1a4738606e2c818842adb2ae4ad532ca",
        "contract_sha256": "ebc89bb7a9a2061582731f1646ea8111f53f2ee568d3b7a18e525c125cecea23",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-03_dsainet_paired_spacetime_rank_r1-tx",
        "transfer_bytes": 4976312,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified cross-mechanism candidate for Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-cross-route-own-value-r1-20261203",
      "closed_at": "2026-12-03T16:32:29.794110+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-cross-route-own-value-r1"
      },
      "closing_round": "dsainet-cross-route-own-value-r1",
      "closing_run": {
        "analysis_receipt_sha256": "46b4e56b4a44d034535f581654ae95bc197a899a7668e99016a95f844fed4c36",
        "artifact_manifest_sha256": "b7158486630138d92172ebc706540a9e30bd0ff23123786441ee1486ed2217a4",
        "contract_sha256": "b07f2f23678152525a27456d58aea6713ea3b6c3102d38cd3a6006a2063aeba4",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-03_dsainet_cross_route_own_value_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-03_dsainet_cross_route_own_value_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-03_dsainet_cross_route_own_value_r1-tx",
        "transfer_bytes": 4979657,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified cross-mechanism candidate for Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-group-route-diversity-r1-20261204",
      "closed_at": "2026-12-04T06:18:26.455926+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-group-route-diversity-r1"
      },
      "closing_round": "dsainet-group-route-diversity-r1",
      "closing_run": {
        "analysis_receipt_sha256": "1004dda957a08e8e20d96de7dec3029a1354f2a466fee37c86ef6c3f02104d42",
        "artifact_manifest_sha256": "6674762459fdad290e4d0e937c779a8d43326823b352c2d7bd95e0060f76ad17",
        "contract_sha256": "f3718d4bda70cb5216322208a2141ad17f3df999c958919c05fa30cb7421c0cb",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-04_dsainet_group_route_diversity_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_dsainet_group_route_diversity_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_dsainet_group_route_diversity_r1-tx",
        "transfer_bytes": 4987143,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized separate fixed ninth-fold three-arm replication on seeds 2/3/4"
    },
    {
      "campaign_id": "dsainet-group-route-replication-r1-20261204",
      "closed_at": "2026-12-04T13:20:05.903620+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-group-route-replication-r1"
      },
      "closing_round": "dsainet-group-route-replication-r1",
      "closing_run": {
        "analysis_receipt_sha256": "3f7d8282204c5fd0ac6378e2257f2265921db97691a09c746f7b21d8349f94b6",
        "artifact_manifest_sha256": "d1347efb892a145a88053c63350b04efcc4a9e84bdae133ad96a611ae93e894d",
        "contract_sha256": "4dbbe731485ced45814a979e566433147f8d109da82506b5d0f6eb8a6eb71f8a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-04_dsainet_group_route_replication_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_dsainet_group_route_replication_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_dsainet_group_route_replication_r1-tx",
        "transfer_bytes": 7474288,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized first qualified cross-mechanism candidate for Lab10 dispatch"
    },
    {
      "campaign_id": "dsainet-intra-direct-readout-r1-20261204",
      "closed_at": "2026-12-04T15:22:54.915610+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-intra-direct-readout-r1"
      },
      "closing_round": "dsainet-intra-direct-readout-r1",
      "closing_run": {
        "analysis_receipt_sha256": "1e84db0f7ddb7e9383d6fbb1551b86f953804f30dd9553c3774811e949633f5f",
        "artifact_manifest_sha256": "f2a6d0ba1d1ff0ffa323526b78f2cc20ed072e573f1c54786f6ccf048e7d4e84",
        "contract_sha256": "ee9a33512eb3e7f7b0ea22d7949a40ebc6dbafcf4b4b275a243048a9517e33d6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-04_dsainet_intra_direct_readout_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_dsainet_intra_direct_readout_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_dsainet_intra_direct_readout_r1-tx",
        "transfer_bytes": 4990260,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized a separate three-arm replication on the original nine folds with seeds 2/3/4"
    },
    {
      "campaign_id": "dsainet-intra-direct-readout-replication-r1-20261204",
      "closed_at": "2026-12-04T18:42:52.382323+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-intra-direct-readout-replication-r1"
      },
      "closing_round": "dsainet-intra-direct-readout-replication-r1",
      "closing_run": {
        "analysis_receipt_sha256": "dd50a9aff3097b61b5fb0c18cc0ab1a0422fa18830f2d642d2b7ef290a0edb6a",
        "artifact_manifest_sha256": "037c6dddfc726353de723595f5a139a5bdd609c8cb9753d40fd50f136244c592",
        "contract_sha256": "29e0cfe62b427ae2f9c7e0251c2d19393400749049c699068292137513fa8570",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-04_dsainet_intra_direct_readout_replication_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_dsainet_intra_direct_readout_replication_r1-tx",
        "transfer_bytes": 7531596,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly authorized composed spatial trajectory B0/P/C on Lab10, 5h cumulative"
    },
    {
      "campaign_id": "dsainet-composed-spatial-trajectory-r1-20261205",
      "closed_at": "2026-12-05T05:12:57.225110+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-composed-spatial-trajectory-r1"
      },
      "closing_round": "dsainet-composed-spatial-trajectory-r1",
      "closing_run": {
        "analysis_receipt_sha256": "ba667d82d3566ed9e738210221ccdf2e4d7536d201bf76075e955cba668dd8cd",
        "artifact_manifest_sha256": "2549ec99b1b6b7afd84b059cf37293dd125ca28c6f12fb51265fe8bdf774ef3c",
        "contract_sha256": "88da078ac9b6afa031e9a2f438427ba27b38034de59025497f0071cdf28c987d",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-05_dsainet_composed_spatial_trajectory_r1-tx",
        "transfer_bytes": 4986296,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly authorized coarse joint activation B0/P/C on Lab10, 5h cumulative"
    },
    {
      "campaign_id": "dsainet-coarse-joint-activation-r1-20261205",
      "closed_at": "2026-12-05T07:44:13.861394+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-joint-activation-r1"
      },
      "closing_round": "dsainet-coarse-joint-activation-r1",
      "closing_run": {
        "analysis_receipt_sha256": "8ee510c069647062a1fe53db99d6d5e7de69c6d08c3fabb5b0a832a636b8ba7a",
        "artifact_manifest_sha256": "33b790d79aa6fe460c12cfed324fa526057ac8737a8548d4e8ae5e6163536ca7",
        "contract_sha256": "7b9c51124ba5809be58ad2ac25acae63cef14b064e32947101cd7e0eb8f9e00e",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-05_dsainet_coarse_joint_activation_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-05_dsainet_coarse_joint_activation_r1-tx",
        "transfer_bytes": 4984149,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly authorized coarse shared local gain B0/P/C on Lab10, 5h cumulative"
    },
    {
      "campaign_id": "dsainet-coarse-local-gain-r1-20261205",
      "closed_at": "2026-12-05T17:17:14.446869+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-local-gain-r1"
      },
      "closing_round": "dsainet-coarse-local-gain-r1",
      "closing_run": {
        "analysis_receipt_sha256": "87171ac6993c33bbd06f2d353e7818547a1e78b57d29d47aa22cb844c66b147d",
        "artifact_manifest_sha256": "fc0469cfc70f45de508a71a298f3ee176b087d31178d11b3e5538bd51ad4b5d9",
        "contract_sha256": "285383c9bfced285caf73ed0d6800ff42b0c78f1f5f8a507d32a332541f85520",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-05_dsainet_coarse_local_gain_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-05_dsainet_coarse_local_gain_r1-tx",
        "transfer_bytes": 4974578,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User directed dispatch of the first qualified screen on Lab10; bounded this campaign to 5h"
    },
    {
      "campaign_id": "dsainet-inter-temporal-tangent-r1-20261206",
      "closed_at": "2026-12-06T04:24:41.006123+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-temporal-tangent-r1"
      },
      "closing_round": "dsainet-inter-temporal-tangent-r1",
      "closing_run": {
        "analysis_receipt_sha256": "3d51533cde5ba384de6344224a0f4d9e321ad44921da752f3c7f572fc54f52a4",
        "artifact_manifest_sha256": "661684c8c3d60ea21b859f0e46ae91f10d5caaf7a0f4ec290121a0953f1367bf",
        "contract_sha256": "421ceb3744783e499529ce43af7ee36fb19475a0bcfd92bca83251d3a45c068a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-06_dsainet_inter_temporal_tangent_r1-tx",
        "transfer_bytes": 4982561,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User directed dispatch of the first qualified screen on Lab10; bounded this campaign to 5h"
    },
    {
      "campaign_id": "dsainet-coarse-local-span-r1-20261206",
      "closed_at": "2026-12-06T11:27:56.416190+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-local-span-r1"
      },
      "closing_round": "dsainet-coarse-local-span-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f74c3c3732a082fc63f5b446c04beb5c90c602516dd6d633b037f3e2f41732a6",
        "artifact_manifest_sha256": "ea559054a4c6378e7aeba3e5d1df3cf66efdd0b82326f94bbdefbeff85592f28",
        "contract_sha256": "058387e3d908a5ce48774fb8a0840c7df055561a3307bb84b24ef420ee2a97e7",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-06_dsainet_coarse_local_span_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-06_dsainet_coarse_local_span_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-06_dsainet_coarse_local_span_r1-tx",
        "transfer_bytes": 4975422,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one static-span Lab10 screen, 81 fits and 81 sealed audits; bounded to 5h"
    },
    {
      "campaign_id": "dsainet-coarse-static-span-r1-20261206",
      "closed_at": "2026-12-06T16:51:27.765887+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-static-span-r1"
      },
      "closing_round": "dsainet-coarse-static-span-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f333af9e0156cd296f0878e8c54b455ddd08329af5394874bb21f99026af76f5",
        "artifact_manifest_sha256": "326f0004923c240a006855e3e8f2b30638a0d9aabb4b68e2ca0fa8e8fa915f57",
        "contract_sha256": "882f063c12c9fbe8e9ada212cbce72bb7a0f21339ef13470779680ec19b59c9f",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-06_dsainet_coarse_static_span_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-06_dsainet_coarse_static_span_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-06_dsainet_coarse_static_span_r1-tx",
        "transfer_bytes": 7507980,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one inter-head-consensus Lab10 screen, 54 fits and 54 sealed audits; bounded to 5h"
    },
    {
      "campaign_id": "dsainet-inter-head-consensus-r1-20261207",
      "closed_at": "2026-12-07T11:38:34.993490+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-head-consensus-r1"
      },
      "closing_round": "dsainet-inter-head-consensus-r1",
      "closing_run": {
        "analysis_receipt_sha256": "cc5c686b23a1cf4b1e7abe6953a17c7111f82c4e7d1db98af9840525ab609c59",
        "artifact_manifest_sha256": "737f0248f0d32d8b720114bfb2bc4bb528f30e435dcc11be44d8b59e2595c10b",
        "contract_sha256": "99dcf8c8ac91794e6b827ae9df0b44056a2f46180714838749b82b383ee8e4d8",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-07_dsainet_inter_head_consensus_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-07_dsainet_inter_head_consensus_r1-tx",
        "transfer_bytes": 4989695,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one tokenizer-pair-coactivation Lab10 screen, 54 fits and 54 sealed audits; bounded to 5h"
    },
    {
      "campaign_id": "dsainet-tokenizer-pair-coactivation-r1-20261207",
      "closed_at": "2026-12-07T16:41:26.728813+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-tokenizer-pair-coactivation-r1"
      },
      "closing_round": "dsainet-tokenizer-pair-coactivation-r1",
      "closing_run": {
        "analysis_receipt_sha256": "a9344a22289832d373da1c1f1c2b7b9b4a6e7c661848197177c078a6a016fdb3",
        "artifact_manifest_sha256": "b7f370a456d1b60cc606a16c4e587025fdd3d6066b3c18a524c423f32d5c6d81",
        "contract_sha256": "c678b68d8a8ed4942407dfcd4da9e0dfa226cd78a4346943f535933d06f11c18",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-07_dsainet_tokenizer_pair_coactivation_r1_capacity2g-tx",
        "transfer_bytes": 5006498,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one exact selection-window recheck at Lab10 through upload/launch/probe; operator cap 5h within Program default, 4.5h execution."
    },
    {
      "campaign_id": "dsainet-inter-head-consensus-recheck-v1-20261208",
      "closed_at": "2026-12-08T09:12:00.867885+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-head-consensus-recheck-v1"
      },
      "closing_round": "dsainet-inter-head-consensus-recheck-v1",
      "closing_run": {
        "analysis_receipt_sha256": "f101bf8a21e5127bfdee776194a55d4cb50182a329e271d65ef956457352c182",
        "artifact_manifest_sha256": "fa8bc6a30e46f0d9dae06398b7a776708b20d40a73f56528ddfd67b46d3c132f",
        "contract_sha256": "a85c52f0379a8292e3a77df02f3b5311b1b2e7696436602c6efb69ca21e4720c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-08_dsainet_inter_head_consensus_recheck_v1_capacity_repair2-tx",
        "transfer_bytes": 5068215,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "2026-12-08 用户授权按活动链选择首个合格候选并派发核验。双尺度同刻共波动读出，单轮 54 拟合与 54 审计，远端执行上限 6 小时。"
    },
    {
      "campaign_id": "dsainet-coscale-readout-r1-20261208",
      "closed_at": "2026-12-08T10:45:12.320074+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coscale-readout-r1"
      },
      "closing_round": "dsainet-coscale-readout-r1",
      "closing_run": {
        "analysis_receipt_sha256": "40801164a0ba0786be4197d792dda4374b5a68711d7c697dc69071852cca8501",
        "artifact_manifest_sha256": "f9a71cbbbc6ced25e9f01e19340ced19d58483081e5d94dc10f8fffab29a05e3",
        "contract_sha256": "4cb9494e1d96aca37a4ff93886bb6e70d4d2b88ddeb27753e4002941f70d67c2",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-08_dsainet_coscale_readout_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-08_dsainet_coscale_readout_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-08_dsainet_coscale_readout_r1-tx",
        "transfer_bytes": 5007678,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户授权按活动链派发首个合格候选。粗支共享 token 跳连带宽，单轮 54 拟合加 54 审计，远端执行上限 4 小时。"
    },
    {
      "campaign_id": "dsainet-coarse-skip-bandwidth-r1-20261208",
      "closed_at": "2026-12-08T14:41:34.951662+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-skip-bandwidth-r1"
      },
      "closing_round": "dsainet-coarse-skip-bandwidth-r1",
      "closing_run": {
        "analysis_receipt_sha256": "70b9ac0c3b0182bd8bd4e9295c70f7f3cc24199328e95365246134013ead45c7",
        "artifact_manifest_sha256": "3da9902df7e4b311a785962201218dce6e16324e87c73b8c3f854e695bb88c80",
        "contract_sha256": "ea5f43fdc4bc6e13cd51259bf1874a1d216e46abc9798a04d365228456a6a0eb",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-08_dsainet_coarse_skip_bandwidth_r1-tx",
        "transfer_bytes": 5032593,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "用户授权首个合格候选。双向跨支消息以接收侧作同刻参照，单轮 54 拟合与 54 审计，远端上限 4 小时。"
    },
    {
      "campaign_id": "dsainet-inter-value-reference-r1-20261208",
      "closed_at": "2026-12-08T17:39:39.791501+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-value-reference-r1"
      },
      "closing_round": "dsainet-inter-value-reference-r1",
      "closing_run": {
        "analysis_receipt_sha256": "d64938a49b04059b542aff5358c71d05b8a6588a0a347138114dfa0f29a9a679",
        "artifact_manifest_sha256": "d10b45d2e4c49f3256b3a873643275f22d1efb7950df80a5fc51303e8aedc9fc",
        "contract_sha256": "45997a3ac59ffcdea4a86493fce34e8d58ef823f528d674ef89bb3c3c466021a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-08_dsainet_inter_value_reference_r1_torch113_repair1-tx",
        "transfer_bytes": 5086299,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "ai4s/programs/dsainet/research/inter_ffn_cross_gate_20261209/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-inter-ffn-cross-gate-r1-20261209",
      "closed_at": "2026-12-09T10:26:34.835242+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-inter-ffn-cross-gate-r1"
      },
      "closing_round": "dsainet-inter-ffn-cross-gate-r1",
      "closing_run": {
        "analysis_receipt_sha256": "2bc710f43e751f806ff5cad0ae78af8ec6e6e8d6d24cb10efcca583a6ce4a918",
        "artifact_manifest_sha256": "3fde81075c6edec9944e44bea6f76da193a600f0ce9e336ac0696aafe16449a9",
        "contract_sha256": "46f263d9c6298c7258dbd52e3eebaf12bb5b9ed19e915e7b121b6d2e4a338282",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-09_dsainet_inter_ffn_cross_gate_r1_contractfix1-tx",
        "transfer_bytes": 5070710,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "ai4s/programs/dsainet/research/tokenizer_pair_differential_20261209/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-tokenizer-pair-differential-r1-20261209",
      "closed_at": "2026-12-09T16:48:18.800385+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-tokenizer-pair-differential-r1"
      },
      "closing_round": "dsainet-tokenizer-pair-differential-r1",
      "closing_run": {
        "analysis_receipt_sha256": "85972cb904f7484bfe3d2100e744f51cc97368eb8211c26732db21bdbc0e706a",
        "artifact_manifest_sha256": "b169753aebf0c21c03c7e4a87a0ed18b8074cf545e5e522897efa7e0241572dd",
        "contract_sha256": "f0501bec74d06a8009a243977092525731f496f03e0c7c294462afef7956c2e5",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-09_dsainet_tokenizer_pair_differential_r1-tx",
        "transfer_bytes": 5063355,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "ai4s/programs/dsainet/research/token_pyramid_20261210/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-token-pyramid-r1-20261210",
      "closed_at": "2026-12-10T07:20:07.828411+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-token-pyramid-r1"
      },
      "closing_round": "dsainet-token-pyramid-r1",
      "closing_run": {
        "analysis_receipt_sha256": "4e508d7e23e8af3f8f01f2e4e34a94ab915e81a0d477baf8289935a055487c2b",
        "artifact_manifest_sha256": "94775e62c345c9d80bf9a7e9fe260869145472fe4077daa677a9acee255a6222",
        "contract_sha256": "fc58e57c201ba288928a75e9e80c70d2ab6131387848add999fa6c53238222ca",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-10_dsainet_token_pyramid_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-10_dsainet_token_pyramid_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-10_dsainet_token_pyramid_r1-tx",
        "transfer_bytes": 3528424,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "ai4s/programs/dsainet/research/persistent_spatial_slots_20261210/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-persistent-spatial-slots-r1-20261210",
      "closed_at": "2026-12-10T15:33:47.703536+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-persistent-spatial-slots-r1"
      },
      "closing_round": "dsainet-persistent-spatial-slots-r1",
      "closing_run": {
        "analysis_receipt_sha256": "24456019b749542ca662c5dc6f2cc2e2a7546284848c2a3c622b8c7b5c46e4f9",
        "artifact_manifest_sha256": "465721ac37a70cf58e8f482697d8b09d46b13a04de94b9d43132c4d068d35e4b",
        "contract_sha256": "6c1c01e621e7f4bcb329f1e80c2b1a394f7645e1e36a768a71d2be18e218008c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-10_dsainet_persistent_spatial_slots_r1-tx",
        "transfer_bytes": 3441545,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "ai4s/programs/dsainet/research/ordered_segment_evidence_20261210/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-ordered-segment-evidence-r1-20261210",
      "closed_at": "2026-12-11T16:52:46.427194+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-ordered-segment-evidence-r1"
      },
      "closing_round": "dsainet-ordered-segment-evidence-r1",
      "closing_run": {
        "analysis_receipt_sha256": "a304cb6efb0174f27e0452a7c92315f4d8fcc289dc26b6a434093a470f37e009",
        "artifact_manifest_sha256": "5571670ba0b5cefec9a5d23b90b6006e7595dd089628a9ffc375edd8632d036c",
        "contract_sha256": "47f4e20ec051b84607a4a9aecb7a5d398ede108f856438de3b95ceca5db20856",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-10_dsainet_ordered_segment_evidence_r1-tx",
        "transfer_bytes": 3531959,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one new DSAINet utility screen and Lab10 dispatch through verified remote status after ordered-segment closure."
    },
    {
      "campaign_id": "dsainet-trial-spatial-canceller-r1-20261212",
      "closed_at": "2026-12-12T12:57:39.770998+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-trial-spatial-canceller-r1"
      },
      "closing_round": "dsainet-trial-spatial-canceller-r1",
      "closing_run": {
        "analysis_receipt_sha256": "2b10a7b4a509e136beb8fe7c41fb89dec6fd66f79600d5ece2a0af35514be7d9",
        "artifact_manifest_sha256": "4726cef9e807c238b34affc0c24aeab795f17368e5eecf24af62e6557c27d9b6",
        "contract_sha256": "cfb05937f4a51e25350da8a36b1ce50b2d7f044005dddcceab0c681ce57bc418",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-12_dsainet_trial_spatial_canceller_r1-tx",
        "transfer_bytes": 3519699,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested one qualified DSAINet study on Lab10 through dispatch and remote verification after closing the spatial canceller. Coarse decay memory versus native B0 on exposed nine-fold development."
    },
    {
      "campaign_id": "dsainet-coarse-decay-memory-r1-20261212",
      "closed_at": "2026-12-13T05:45:47.342105+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-coarse-decay-memory-r1"
      },
      "closing_round": "dsainet-coarse-decay-memory-r1",
      "closing_run": {
        "analysis_receipt_sha256": "c344fd078f11d92d742a715901a229e9ce109bab5495427e903e03d2aa4a6912",
        "artifact_manifest_sha256": "8d871bb6d843c5d221c1b4c60402fc53827bc3ef0752cf6787939c756d1fa508",
        "contract_sha256": "d8ef42dbd648d7b492117e97f9425d7304fba459b84ad5e7ecd4cf18fb691d84",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-12_dsainet_coarse_decay_memory_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-12_dsainet_coarse_decay_memory_r1-tx",
        "transfer_bytes": 3393096,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested one new DSAINet candidate through Lab10 launch and verified handoff. Revised II-D passed local design checks."
    },
    {
      "campaign_id": "dsainet-ordered-cell-pooling-r1-20261213",
      "closed_at": "2026-12-13T12:07:27.187152+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-ordered-cell-pooling-r1"
      },
      "closing_round": "dsainet-ordered-cell-pooling-r1",
      "closing_run": {
        "analysis_receipt_sha256": "eb60f2054c9a5cffb6fc9121aaad66e11186cdf35320cb1a881eeedf2a2d7597",
        "artifact_manifest_sha256": "3b1d3583f10dfce731ad2dfe5f28fb67d2dfc950fcd11fbde02bb64b47b9b855",
        "contract_sha256": "041d84bc01f90cc19181e07c2bebdf98a2c3eefdcf24da9c072a926097d55c97",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-13_dsainet_ordered_cell_pooling_r1-tx",
        "transfer_bytes": 3397720,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested the first qualified DSAINet screen through a verified Lab10 dispatch. Shared dispersion-conditioned projection passed local design and immutable bundle qualification, single round only."
    },
    {
      "campaign_id": "dsainet-dispersion-conditioned-tokens-r1-20261213",
      "closed_at": "2026-12-13T16:54:57.743931+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "REVIEW",
        "round_id": "dsainet-dispersion-conditioned-tokens-r1",
        "scientific_release": "REVIEW"
      },
      "closing_round": "dsainet-dispersion-conditioned-tokens-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e3b930385abe9e4320e7922089ec4291e86cd717dd94b9ac5fdeba09239de0b2",
        "artifact_manifest_sha256": "a0882807ef5dfd63633d65d319153ed8e34e0267c1e5e2b8f7628a01187502ee",
        "contract_sha256": "30826fb46dc5c9afc7a2fbceaabe655bb9228fed99a3191f42b448788503024a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-13_dsainet_dispersion_conditioned_tokens_r1-tx",
        "transfer_bytes": 4899971,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one fresh DSAINet screen, Lab10 dispatch and remote verification only. Crossed-view utility over paired B0. 26 hours remote incl recovery, 1 hour preparation/transport and 2 hours contingency."
    },
    {
      "campaign_id": "dsainet-crossed-view-pairing-r1-20261214",
      "closed_at": "2026-12-14T06:49:13.680478+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-crossed-view-pairing-r1"
      },
      "closing_round": "dsainet-crossed-view-pairing-r1",
      "closing_run": {
        "analysis_receipt_sha256": "95f726219006bd543c9c1e2cfd0a5afd493174b7ad380b0f9a92ac44c3836858",
        "artifact_manifest_sha256": "6a7324d62f6676c016d1a0030bddebfaa28b5c820ed3f7f1577e674f67a254ca",
        "contract_sha256": "015219f8d817a1697624adb5649609baab3d6e2dcfee5b32ddd5c9eb006cd9bc",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-14_dsainet_crossed_view_pairing_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-14_dsainet_crossed_view_pairing_r1-tx",
        "transfer_bytes": 4895297,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one new DSAINet utility screen to verified Lab10 dispatch. Cumulative budget includes preparation, transfer and handoff. No follow-on round."
    },
    {
      "campaign_id": "dsainet-shell-path-contrast-r1-20261214",
      "closed_at": "2026-12-14T10:20:56.212649+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-shell-path-contrast-r1"
      },
      "closing_round": "dsainet-shell-path-contrast-r1",
      "closing_run": {
        "analysis_receipt_sha256": "aeca7910b7f6467169b835ad04f2a747a1e3a5f9a60293c90f1977eb8ea9d698",
        "artifact_manifest_sha256": "95294045df6451d313f17fdd6c1180575cda90618f2bcdcfdda770e86ec1567f",
        "contract_sha256": "ab637c72895afc205b6157d5493985e983f1a4d43ba4b0bc4ce3d9f1ba40e808",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-14_dsainet_shell_path_contrast_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-14_dsainet_shell_path_contrast_r1-tx",
        "transfer_bytes": 4613295,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one new DSAINet candidate to verified Lab10 dispatch. Cumulative budget includes preparation, transfer and handoff. No follow-on round."
    },
    {
      "campaign_id": "dsainet-nested-rate-attention-r1-20261214",
      "closed_at": "2026-12-14T18:04:25.561051+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-nested-rate-attention-r1"
      },
      "closing_round": "dsainet-nested-rate-attention-r1",
      "closing_run": {
        "analysis_receipt_sha256": "366111e295364dd53a7f491e898f8817beb0756fc6886bd45857ff722b7c202f",
        "artifact_manifest_sha256": "1bf7de2bb978f9e5fe48a7e9830e0b2ffebf3711818f99636d15ab0dc30f2fd5",
        "contract_sha256": "8487080baa77bf0d5aab0cfc87395217c04d33e219bd83405c11c2a86648e07c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-14_dsainet_nested_rate_attention_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-14_dsainet_nested_rate_attention_r1-tx",
        "transfer_bytes": 4879337,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly authorized a separate replication of the original nested model with a plain dual-grid control, only new seeds 2/3/4. Stop after Lab10 dispatch verification. Time includes preparation, transfer and handoff."
    },
    {
      "campaign_id": "dsainet-nested-rate-replication-r1-20261215",
      "closed_at": "2026-12-15T12:49:07.848772+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-nested-rate-replication-r1"
      },
      "closing_round": "dsainet-nested-rate-replication-r1",
      "closing_run": {
        "analysis_receipt_sha256": "67901aab1e6dbeb96f4d111fe7fadccda31132159a3fb5f47c421739bf28e8b4",
        "artifact_manifest_sha256": "d904739d810dcde54594f9dd5f1905b9af6ccb67d6967b0fece3dbac6cd8bc37",
        "contract_sha256": "6783f8eeba22c8a8b20e4be68952eb379c5b6a7a6912561bce23b30bc0c07dd3",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-15_dsainet_nested_rate_replication_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-15_dsainet_nested_rate_replication_r1-tx",
        "transfer_bytes": 10930285,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized a single new DSAINet candidate through verified dispatch on Lab10. Own budget includes preparation, transfer and handoff. No automatic successor."
    },
    {
      "campaign_id": "dsainet-spatial-axis-delay-r1-20261215",
      "closed_at": "2026-12-16T07:54:16.923121+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-spatial-axis-delay-r1"
      },
      "closing_round": "dsainet-spatial-axis-delay-r1",
      "closing_run": {
        "analysis_receipt_sha256": "08412d8a0a5bedeb64192901af479aa170c789af13784d9faa19295727b9e6df",
        "artifact_manifest_sha256": "d6865ced7f13c02474270c8ee8488fc00d52c1b8797d5facb01f3bf3eb6b885d",
        "contract_sha256": "e809ebb5015749b8f5e8e79dbc285d0d5e40008392a38ee11fede4777e69a91b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-15_dsainet_spatial_axis_delay_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-15_dsainet_spatial_axis_delay_r1-tx",
        "transfer_bytes": 4872295,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized persistent DSAINet research including up to three new candidates. One independently costed screen per campaign, no automatic positive continuation."
    },
    {
      "campaign_id": "dsainet-cross-half-spatial-r1-20261216",
      "closed_at": "2026-12-16T09:00:42.671489+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-cross-half-spatial-r1"
      },
      "closing_round": "dsainet-cross-half-spatial-r1",
      "closing_run": {
        "analysis_receipt_sha256": "a158a88720c4676fc4d9d8235134fc05dcdd3ce1546af2ac56b84a2876460063",
        "artifact_manifest_sha256": "d39b06e697d289631b82aafd9609b52ffbc534da810b8b1c2f2d624af0b231b7",
        "contract_sha256": "43f836a52a51ff57c74ca8349d874531ad3b205a4f324853d6f9bd4739784285",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-16_dsainet_cross_half_spatial_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-16_dsainet_cross_half_spatial_r1-tx",
        "transfer_bytes": 4859431,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized persistent DSAINet research including up to three new candidates. One independently costed screen per campaign, no automatic positive continuation."
    },
    {
      "campaign_id": "dsainet-time-mode-allocation-r1-20261216",
      "closed_at": "2026-12-16T10:44:19.863030+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-time-mode-allocation-r1"
      },
      "closing_round": "dsainet-time-mode-allocation-r1",
      "closing_run": {
        "analysis_receipt_sha256": "7e00311013393ceeda47041c26be670687bfe9b74b2e94358c94ee77d2b24cff",
        "artifact_manifest_sha256": "9ff5bef6c6a6fdd7a91f1b75fa855ebd64e2fa639d985ffa487fb28814c804de",
        "contract_sha256": "e79f8ed5a085f96bee3884d28517115d2e05b4c0b9434706ad35e8730509d6d9",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-16_dsainet_time_mode_allocation_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-16_dsainet_time_mode_allocation_r1-tx",
        "transfer_bytes": 4861928,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized persistent DSAINet research including up to three new candidates. One independently costed screen per campaign, no automatic positive continuation."
    },
    {
      "campaign_id": "dsainet-filter-covariance-contrast-r1-20261216",
      "closed_at": "2026-12-16T13:19:23.026942+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-filter-covariance-contrast-r1"
      },
      "closing_round": "dsainet-filter-covariance-contrast-r1",
      "closing_run": {
        "analysis_receipt_sha256": "5d9b743c9059d55df0b2061667ceaed582b39e5a6a73508c9fc38f22c5e003de",
        "artifact_manifest_sha256": "6224e7b1bd2c0df945babfb6eccb7992d7a4335095a2866d6ab4d10f9ee82b49",
        "contract_sha256": "ae7078bb11ceee75070634fa1f44476cdf1b1ed80495f6380913ca86ee7e3392",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-16_dsainet_filter_covariance_contrast_r1-tx",
        "transfer_bytes": 4865790,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "The user renewed persistent DSAINet work on 2026-12-16 with no cumulative candidate count limit. One independently reviewed and budgeted candidate for this campaign. Reassess after each verified decision and stop at credible signal."
    },
    {
      "campaign_id": "dsainet-gain-split-stem-r1-20261216",
      "closed_at": "2026-12-16T14:49:11.710372+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-gain-split-stem-r1"
      },
      "closing_round": "dsainet-gain-split-stem-r1",
      "closing_run": {
        "analysis_receipt_sha256": "c09bacf2d76b8cf5b831f50acd568d3f170353026d054d3b713baad16a55ce4a",
        "artifact_manifest_sha256": "23c4fba5d6a9413c423633876592808070a69d3f8a8a5bfa8b123f9eada2bfc8",
        "contract_sha256": "3ebd09548a07b5584ff0f9bff494607da4b94858275b7ce3cba45fff899521ee",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-16_dsainet_gain_split_stem_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-16_dsainet_gain_split_stem_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-16_dsainet_gain_split_stem_r1-tx",
        "transfer_bytes": 4858610,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "The user renewed persistent DSAINet work on 2026-12-16 with no cumulative candidate count limit. One independently reviewed and budgeted candidate for this campaign. Reassess after each verified decision and stop at credible signal."
    },
    {
      "campaign_id": "dsainet-sensor-power-wave-r1-20261216",
      "closed_at": "2026-12-16T16:05:29.018340+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-sensor-power-wave-r1"
      },
      "closing_round": "dsainet-sensor-power-wave-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f92bc0974eb507b86ad08ce7df03972de9dc6eec3f2541e8297c07ac4eacdd53",
        "artifact_manifest_sha256": "803ba34f0d244b64a3f99d226f73d0842bb5316edaf32d32ef2b904b13e075fa",
        "contract_sha256": "055ba5d336dd12e791250d704fd580cc1654736d973fe71df72fda73a83f1968",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-16_dsainet_sensor_power_wave_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-16_dsainet_sensor_power_wave_r1-tx",
        "transfer_bytes": 4829255,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "The user renewed persistent DSAINet work on 2026-12-16 with no cumulative candidate count limit. One independently reviewed and budgeted candidate for this campaign. Reassess after each verified decision and stop at credible signal."
    },
    {
      "campaign_id": "dsainet-lag-relation-split-r1-20261216",
      "closed_at": "2026-12-16T18:26:47.841497+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-lag-relation-split-r1"
      },
      "closing_round": "dsainet-lag-relation-split-r1",
      "closing_run": {
        "analysis_receipt_sha256": "4d2e66168bc7f984ce1c3d57e8e170a18bc801e7f4e882d2a24dd956611eaa06",
        "artifact_manifest_sha256": "4ab1acd526677294a5d902192258b695a116a1bb3cd06fe565f3bfb305fa4853",
        "contract_sha256": "aa0f3e1e909c7cd6f49fd7840bee3a4b34c45b9339be3e073d3177050aaa743f",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-16_dsainet_lag_relation_split_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-16_dsainet_lag_relation_split_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-16_dsainet_lag_relation_split_r1-tx",
        "transfer_bytes": 3258223,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-mirror-pair-encoding-r1-20261217",
      "closed_at": "2026-12-16T20:38:30.825142+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-mirror-pair-encoding-r1"
      },
      "closing_round": "dsainet-mirror-pair-encoding-r1",
      "closing_run": {
        "analysis_receipt_sha256": "d94938f898afcc71b913ba05eaf02795cefafa695f2970719338ebecdd522c4c",
        "artifact_manifest_sha256": "30578442d2ec1efc5d3777fc236010e8e5f8edf67ffd32bbaebd67af124a79b6",
        "contract_sha256": "10a658e47800064cd95a853a8c28fbfbe007f4f29f91b01e962cb96e4e8fba95",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_mirror_pair_encoding_r1-tx",
        "transfer_bytes": 3263467,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-harmonic-key-attention-r1-20261217",
      "closed_at": "2026-12-16T21:55:16.949781+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-harmonic-key-attention-r1"
      },
      "closing_round": "dsainet-harmonic-key-attention-r1",
      "closing_run": {
        "analysis_receipt_sha256": "154dfe20bd273820cd0dd7df8f7c4dfa28d0458e8f419a19b67cd5502e839e2a",
        "artifact_manifest_sha256": "713c5543a1b8fe16d262666b58d9c6e291b991fa609b1e7157e7d9577f3b87e9",
        "contract_sha256": "77f6056dd0d37d64012df4a1e70b1b4d7c939ba229b8ce5df65bf075a9524362",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_harmonic_key_attention_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_harmonic_key_attention_r1-tx",
        "transfer_bytes": 3253576,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-class-pair-exchange-r1-20261217",
      "closed_at": "2026-12-16T23:23:40.150986+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-class-pair-exchange-r1"
      },
      "closing_round": "dsainet-class-pair-exchange-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f23effb8e262a991cca438003e65ae04276de6fce6d567e07e918c2c5bc6ea50",
        "artifact_manifest_sha256": "532d5780d590d169d6345bf90ed1ae29ca596cc4c8a03474445dfb503533e4ca",
        "contract_sha256": "d46cf753c76fc815e84ecfbbd4eda97a779c65c89ee507d3a85989beb5b52274",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_class_pair_exchange_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_class_pair_exchange_r1-tx",
        "transfer_bytes": 3235613,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-trial-distribution-split-r1-20261217",
      "closed_at": "2026-12-17T00:25:06.936418+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-trial-distribution-split-r1"
      },
      "closing_round": "dsainet-trial-distribution-split-r1",
      "closing_run": {
        "analysis_receipt_sha256": "9969582552fd65cd4c71168928b61b2757b3c0730fab67f9a09ed4e1f5d5ee45",
        "artifact_manifest_sha256": "5b934439bfc0275992ebdbebf9ab527d43e9ecc9d74f4122bf08474553365e17",
        "contract_sha256": "3e32e5bb67d47034731f531fc01bb0baf704542d727202bf38f897e1bd7af69d",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_trial_distribution_split_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_trial_distribution_split_r1-tx",
        "transfer_bytes": 3252843,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-remote-context-memory-r1-20261217",
      "closed_at": "2026-12-17T01:34:01.467373+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-remote-context-memory-r1"
      },
      "closing_round": "dsainet-remote-context-memory-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e287b3467f9f6a977ae47e15aacb9bdaf96ccd047c7d61d6035d988514ad87f9",
        "artifact_manifest_sha256": "51da1dea14c00c52487f263ee2c7510dc209c29a6ee0ddd35d43098ef19d67c4",
        "contract_sha256": "4fc175e28c32d86067195375c96e7d648361dfe26bc5487db3bf22540f3e85be",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_remote_context_memory_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_remote_context_memory_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_remote_context_memory_r1-tx",
        "transfer_bytes": 3162568,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-level-tangent-network-r1-20261217",
      "closed_at": "2026-12-17T04:07:37.439222+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-level-tangent-network-r1"
      },
      "closing_round": "dsainet-level-tangent-network-r1",
      "closing_run": {
        "analysis_receipt_sha256": "28d18eb8e96e7196bd66a3afd33fea0e0070ffe966203ecaccf59add2b2dd72f",
        "artifact_manifest_sha256": "09e4e5eb882957693a50ad84ba57758e4fdb353660298fc8bab4bbdcfe7aea18",
        "contract_sha256": "040ae8eba680fabaa61098d9f5a21af7cc331530756b155d7da4228c95dd2f0d",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_level_tangent_network_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_level_tangent_network_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_level_tangent_network_r1-tx",
        "transfer_bytes": 3248839,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-filter-time-coupling-r1-20261217",
      "closed_at": "2026-12-17T09:06:34.708546+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-filter-time-coupling-r1"
      },
      "closing_round": "dsainet-filter-time-coupling-r1",
      "closing_run": {
        "analysis_receipt_sha256": "d3bb363e9c154173c5885462cd09b05c867a06c0393ef3366e69ed0fa9c07db9",
        "artifact_manifest_sha256": "f64101a5046fec16b57c7ef00d18e2a573a1409b8198f08b1ae1e188674fd089",
        "contract_sha256": "9b1470cefeef6cb1e3dc61b544dd6a1e4526e273f6497df1e4028ed069706948",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_filter_time_coupling_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_filter_time_coupling_r1-tx",
        "transfer_bytes": 3257287,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-set-time-assignment-r1-20261217",
      "closed_at": "2026-12-17T13:59:25.627465+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-set-time-assignment-r1"
      },
      "closing_round": "dsainet-set-time-assignment-r1",
      "closing_run": {
        "analysis_receipt_sha256": "8750eccd96dda6a4e9cdacfeeacc2490ec62b6d1fc67911cd8edd0230d1fe911",
        "artifact_manifest_sha256": "b8cfad7cd4d58f1bc22ccd460fac43c6b24f8224d494478e8809a71b3b1b059e",
        "contract_sha256": "f29cd7394c4c1a49602f26c1d8c0c4a66d0583fcac18f3cc3b9c743b3f67ed47",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_set_time_assignment_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_set_time_assignment_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_set_time_assignment_r1-tx",
        "transfer_bytes": 3166208,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-spatial-composition-anchor-r1-20261217",
      "closed_at": "2026-12-17T17:37:47.575338+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-spatial-composition-anchor-r1"
      },
      "closing_round": "dsainet-spatial-composition-anchor-r1",
      "closing_run": {
        "analysis_receipt_sha256": "6de5cf1c128be5e8278c1414b5fc772cca0f8a4e1d0d8f846019c8136f11e8ae",
        "artifact_manifest_sha256": "b7b7a454f73c8825467d1bb780dc6501341611d1116253f52859568767a60160",
        "contract_sha256": "8dba027e617b53493f849eaf5e5db3771bae8ea992332a013a834b35ce4c796a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-17_dsainet_spatial_composition_anchor_r1-tx",
        "transfer_bytes": 3225114,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-edge-envelope-split-r1-20261218",
      "closed_at": "2026-12-17T21:15:31.722529+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-edge-envelope-split-r1"
      },
      "closing_round": "dsainet-edge-envelope-split-r1",
      "closing_run": {
        "analysis_receipt_sha256": "19c9958e1f1b2c9ce6cba32636175183864608d053fb18623d49bb22daa2cedd",
        "artifact_manifest_sha256": "f506d8a5f8eedd653f254fea5684101f6ad8a4e38b1eba7b8fe879b92276d9c6",
        "contract_sha256": "c2064b577ff7500e617c7a407696117bdfb627e0dc2667f428372d1fcf4ec388",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-18_dsainet_edge_envelope_split_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-18_dsainet_edge_envelope_split_r1-tx",
        "transfer_bytes": 3260040,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-orthogonal-wave-steering-r1-20261218",
      "closed_at": "2026-12-18T01:39:26.645130+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-orthogonal-wave-steering-r1"
      },
      "closing_round": "dsainet-orthogonal-wave-steering-r1",
      "closing_run": {
        "analysis_receipt_sha256": "75d5b991410ae73cd13ca8e7a6ef58b2ab562ad45c3b5b1325cc08d60978d781",
        "artifact_manifest_sha256": "635c0d0496f5775579781d984d713640680e6cfe8fe45aae8abaf004cb881107",
        "contract_sha256": "ef567adce3a1814450bd95909a4da452f21f3e1b7933374b30d8bdc972bd00f6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-18_dsainet_orthogonal_wave_steering_r1-tx",
        "transfer_bytes": 3271346,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-cross-filter-prediction-r1-20261218",
      "closed_at": "2026-12-18T07:17:09.736190+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-cross-filter-prediction-r1"
      },
      "closing_round": "dsainet-cross-filter-prediction-r1",
      "closing_run": {
        "analysis_receipt_sha256": "825d3a348255474a256dc795f99706ca75a87451bf24c7a1d72445bea2fbce0d",
        "artifact_manifest_sha256": "db442c550d8bcd27f686995a23d7ff8908418bd039bc9939e34d8975552a294c",
        "contract_sha256": "f80a2595106bacbe787ce3679720e378a8e405bc07e6852f065a0fa2dd967274",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-18_dsainet_cross_filter_prediction_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-18_dsainet_cross_filter_prediction_r1-tx",
        "transfer_bytes": 3268668,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User renewed persistent DSAINet work without cumulative round limit. Independently selected, qualified and budgeted one ordinary utility candidate with verified partial B0 reuse, unchanged single selection, and no further candidate after a credible signal."
    },
    {
      "campaign_id": "dsainet-time-lag-bridge-r1-20261218",
      "closed_at": "2026-12-18T09:46:02.861256+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-time-lag-bridge-r1"
      },
      "closing_round": "dsainet-time-lag-bridge-r1",
      "closing_run": {
        "analysis_receipt_sha256": "6f77091d3fb3e2cdf2bb54e7e302bed1320d11a0783ae791eae0d952b0dd77ee",
        "artifact_manifest_sha256": "8541042a6e2476dd0cc6ac4eda6890b88092530037ec5a7585dcda1b663f3be0",
        "contract_sha256": "cc88129cf4dea50ad474e04a61b7a06af490087b884937a5893e21d27efb44ca",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-18_dsainet_time_lag_bridge_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-18_dsainet_time_lag_bridge_r1-tx",
        "transfer_bytes": 3268979,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly authorized one targeted cultivation question after Time-Lag Bridge NO_SIGNAL. Fresh full B0, L/M candidate, original L/R control, seeds 2 and 3, single raw NLL selector. REFINE_ONCE within the original family, no pooling. Lab10 only. Stop after remote launch and Run identity verification."
    },
    {
      "campaign_id": "dsainet-lag-relation-cultivation-r1-20261218",
      "closed_at": "2026-12-18T15:15:44.551188+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-lag-relation-cultivation-r1"
      },
      "closing_round": "dsainet-lag-relation-cultivation-r1",
      "closing_run": {
        "analysis_receipt_sha256": "4f7d0210c4f5e81e77a610c70c36ee8f3a05ac6829350a9e6b6eeebbcc80dbfd",
        "artifact_manifest_sha256": "19f2ebf438aafd040381541bc9c94e12dc021bc8d6729ca1994857ce722cf16a",
        "contract_sha256": "4b37a4176ed8b79184a5cbb3f98f4c15a1e697329e8378110500eaa47e3a245b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-18_dsainet_lag_relation_cultivation_r1-tx",
        "transfer_bytes": 7287362,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requests this L/R lag-geometry diagnostic and Lab10 launch only. Autonomous budget for one final paired seed with all seven arms. No follow-on. See ai4s/programs/dsainet/research/lag_geometry_20261218/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-lag-geometry-r1-20261218",
      "closed_at": "2026-12-19T11:09:01.383415+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-lag-geometry-r1"
      },
      "closing_round": "dsainet-lag-geometry-r1",
      "closing_run": {
        "analysis_receipt_sha256": "712bd196e087febf2a8f8c2ed4d0a9c8b0045e7ea4cbaa12015434212c283c47",
        "artifact_manifest_sha256": "7f381362cc9b9bf88a0eccffa9d9cb0c5564d948d383b78bf1d9c1fcfbfc3608",
        "contract_sha256": "b8e12056e640be2d4973b59d12a35ec183f462154dc7985dbeeb2fd1575b6e45",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-18_dsainet_lag_geometry_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-18_dsainet_lag_geometry_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-18_dsainet_lag_geometry_r1-tx",
        "transfer_bytes": 8624998,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User directed targeted cultivation of the original L/R and autonomous experiments. One matched shared-map ablation in exposed PhysioNet-MI development. Budget in ai4s/programs/dsainet/research/lag_physionet_20261219/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-lag-physionet-r1-20261219",
      "closed_at": "2026-12-19T14:22:56.088156+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-lag-physionet-r1"
      },
      "closing_round": "dsainet-lag-physionet-r1",
      "closing_run": {
        "analysis_receipt_sha256": "d56eba652190bb639152e3abbaeb4de35608966c1dec296566d82a5d3e388eca",
        "artifact_manifest_sha256": "cb8bf305521c00e9d301cb4f210f9c45b22c298ceb53e1c71a40fbcf53f28978",
        "contract_sha256": "f97ce0089042c20f90a67215f6c520658b92346412cca3be2d1879802d04c409",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-19_dsainet_lag_physionet_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-19_dsainet_lag_physionet_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-19_dsainet_lag_physionet_r1-tx",
        "transfer_bytes": 12161267,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User-authorized cultivation of branch-native estimates and orthogonal allocation of only the overlapping relation, one PhysioNet-MI four-arm study. ai4s/programs/dsainet/research/branch_relation_20261219/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-branch-relation-r1-20261219",
      "closed_at": "2026-12-20T05:23:29.110565+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-branch-relation-r1"
      },
      "closing_round": "dsainet-branch-relation-r1",
      "closing_run": {
        "analysis_receipt_sha256": "3d17cf649361afcbb603d356d5d8a958106da43e3f5c83f8364ca74060282f24",
        "artifact_manifest_sha256": "c03bd54fc1a36ec842163750f25dd4c7a0d44ff2780d9af7324a7abea54bf9a4",
        "contract_sha256": "2c1392c618f9c38d4e9d910044b3acb414cdfd332ae7f5ce52031dd33520733a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-19_dsainet_branch_relation_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-19_dsainet_branch_relation_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-19_dsainet_branch_relation_r1-tx",
        "transfer_bytes": 17437113,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly restored autonomous continuous screening, technical recovery and per-study budgeting. One independent DSAINet structural candidate for ordinary development, same single selector and vetted partial B0. Pause on credible positive, preserve closed family boundaries."
    },
    {
      "campaign_id": "dsainet-reciprocal-channel-mix-r1-20261220",
      "closed_at": "2026-12-20T07:21:05.054099+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-reciprocal-channel-mix-r1"
      },
      "closing_round": "dsainet-reciprocal-channel-mix-r1",
      "closing_run": {
        "analysis_receipt_sha256": "82aecab32fc6755e7f0ca3ff796a230c56a3865e11672280dcd6b3f8e5bc728c",
        "artifact_manifest_sha256": "f8e7cf9bb0ee97ad2ec7eaa323df025c82ddeb292ab6a021a52987acdb1f785e",
        "contract_sha256": "5b0ea6e97bb3d434ab5a9c25faa6359cd3fdd8c9eb6dff49c76743a58a0a842b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-20_dsainet_reciprocal_channel_mix_r1-tx",
        "transfer_bytes": 3247891,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly restored autonomous continuous screening, technical recovery and per-study budgeting. One independent DSAINet structural candidate for ordinary development, same single selector and vetted partial B0. Pause on credible positive, preserve closed family boundaries."
    },
    {
      "campaign_id": "dsainet-query-set-attention-r1-20261220",
      "closed_at": "2026-12-20T09:00:02.711029+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-query-set-attention-r1"
      },
      "closing_round": "dsainet-query-set-attention-r1",
      "closing_run": {
        "analysis_receipt_sha256": "5bb2235fcfba5b65449c3607f74b2471e8133f6dd2d85dc94569b60e637ed003",
        "artifact_manifest_sha256": "216ced75cb7accc84f2e103116c0dad325b735d642ec8815c1390f7be5929b2f",
        "contract_sha256": "a6c4ae9349df18f3a00ac5f564125b325309fad499a72c131e96d7d36b237a14",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-20_dsainet_query_set_attention_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-20_dsainet_query_set_attention_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-20_dsainet_query_set_attention_r1-tx",
        "transfer_bytes": 3246605,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly restored autonomous continuous screening, technical recovery and per-study budgeting. One independent DSAINet structural candidate for ordinary development, same single selector and vetted partial B0. Pause on credible positive, preserve closed family boundaries."
    },
    {
      "campaign_id": "dsainet-wave-axis-tokenizer-r1-20261220",
      "closed_at": "2026-12-20T11:12:30.832814+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-wave-axis-tokenizer-r1"
      },
      "closing_round": "dsainet-wave-axis-tokenizer-r1",
      "closing_run": {
        "analysis_receipt_sha256": "cafffc45d42785b5d67b1a5f2773547321f6c774316b4af68ecac039e61083cb",
        "artifact_manifest_sha256": "30ee51fd4f86e327ead277c509dc807c2e7036fb86f9195152d106c67fe5b963",
        "contract_sha256": "f5a506e8f669c6a1c5aa6fad8e30f0583c4de14c298cb6a9749f76f78985cb33",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-20_dsainet_wave_axis_tokenizer_r1-tx",
        "transfer_bytes": 3247500,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly restored autonomous continuous screening, technical recovery and per-study budgeting. One independent DSAINet structural candidate for the existing exposed PN 109 fixed ten-fold development protocol, full contemporaneous B0 P C, same single selector and protections. Pause on credible positive, preserve closed family boundaries."
    },
    {
      "campaign_id": "dsainet-spatial-response-split-r1-20261220",
      "closed_at": "2026-12-21T13:22:05.546922+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "round_id": "dsainet-spatial-response-split-r1"
      },
      "closing_round": "dsainet-spatial-response-split-r1",
      "closing_run": {
        "analysis_receipt_sha256": "b38d1c58175cbe46bbb95f714ffa169b5ad3682e7b65ec81f64a482d41fb6dc9",
        "artifact_manifest_sha256": "2f743228e1a6c246cb3ea6fb3873171fb6d06be416564a2ed6b775dec08653a5",
        "contract_sha256": "f8abc137efbf7aa69f62101de6789014be7f2958cfea18b2767e93aebf4b6436",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-20_dsainet_spatial_response_split_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-20_dsainet_spatial_response_split_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-20_dsainet_spatial_response_split_r1-tx",
        "transfer_bytes": 16708878,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User commissioned one paired comparison of fixed full versus marginal correction on 109 exposed PN participants. Single diagnostic with historical reuse and autonomous Lab10 budget. Stop after adjudication."
    },
    {
      "campaign_id": "dsainet-spatial-diagonal-r1-20261221",
      "closed_at": "2026-12-22T07:13:38.692484+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-spatial-diagonal-r1"
      },
      "closing_round": "dsainet-spatial-diagonal-r1",
      "closing_run": {
        "analysis_receipt_sha256": "fb9b8c5f2a48c8b9f65f6bef7e837b7393254c283fecb7941dc380212907995c",
        "artifact_manifest_sha256": "ceb8bd266195bb29066adae02bc00be12e95a88b5f74e32b342ac1883c176eb5",
        "contract_sha256": "2eb5a81229c7d769a5da99b35fe5fd2bb711332d1d7adae640ac0d72b7e3224a",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-21_dsainet_spatial_diagonal_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-21_dsainet_spatial_diagonal_r1-tx",
        "transfer_bytes": 20262449,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly requested a single BNCI2014001 cue4 nine-fold contemporaneous B0/F/D expansion on the original spatial correction formulas and native training, two paired seeds. Retain the closed PN verdict and family. One bounded DIAGNOSE_ONCE under continuing Lab10 engineering and budget authorization, independent utility and off-diagonal tests through verified closeout. No extra rounds."
    },
    {
      "campaign_id": "dsainet-spatial-001-r1-20261222",
      "closed_at": "2026-12-22T10:48:30.327747+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-spatial-001-r1"
      },
      "closing_round": "dsainet-spatial-001-r1",
      "closing_run": {
        "analysis_receipt_sha256": "a2f596b9e95b8ee87efb435a21876159a0a41cb78180e4cccbb9f635b47c45b7",
        "artifact_manifest_sha256": "3ef72a5b940d0e4ca59e4712085a910c248c9a7e2bd68c5b1c3eeb60188f3239",
        "contract_sha256": "6cb036cccc9b4d072ca86d4f92dcbce07a596564916f8db0abb7539894347026",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-22_dsainet_spatial_001_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-22_dsainet_spatial_001_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-22_dsainet_spatial_001_r1-tx",
        "transfer_bytes": 7881064,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-opponent-pool-r1-20261222",
      "closed_at": "2026-12-22T11:32:40.568850+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-opponent-pool-r1"
      },
      "closing_round": "dsainet-opponent-pool-r1",
      "closing_run": {
        "analysis_receipt_sha256": "5287b076224771d9399ebd25725dee83e243df4c2e66b23116938357abcd1ddf",
        "artifact_manifest_sha256": "e59631f375f60a2b226fe59a186b41f97849e85077525db8ee3927e4eab76f97",
        "contract_sha256": "c9f69669dbe0e547534104edd112932149045feb6ef2440e49830f1276700caf",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-22_dsainet_opponent_pool_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-22_dsainet_opponent_pool_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-22_dsainet_opponent_pool_r1-tx",
        "transfer_bytes": 3246770,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-context-transfer-r1-20261222",
      "closed_at": "2026-12-22T13:03:24.082918+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-context-transfer-r1"
      },
      "closing_round": "dsainet-context-transfer-r1",
      "closing_run": {
        "analysis_receipt_sha256": "f6997d589eea8f2cc0606fb13bb2d058c6b769b29d2f8ce7307bae1132bf925a",
        "artifact_manifest_sha256": "0c27bda6022d85239ccb1c46e18e94a747d29d2e0fe9e62de0b150d64299ec20",
        "contract_sha256": "c3167a168241d2a924ae454370b457e4ff11b9242b3539aa83f766e1b82e6a97",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-22_dsainet_context_transfer_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-22_dsainet_context_transfer_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-22_dsainet_context_transfer_r1-tx",
        "transfer_bytes": 3245208,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-electrode-support-r1-20261222",
      "closed_at": "2026-12-22T15:02:06.243485+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-electrode-support-r1"
      },
      "closing_round": "dsainet-electrode-support-r1",
      "closing_run": {
        "analysis_receipt_sha256": "ac34643cccce2d4942f11824d01ae2403f7d6079010a356a88000d70e09361aa",
        "artifact_manifest_sha256": "6c74c6f7be7bba946b5b1b15754351541fd965805b11bdd11405482cd94309e2",
        "contract_sha256": "654041e772085c4e861862260df2116fd448dae9034df50fc7628aea415d6f33",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-22_dsainet_electrode_support_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-22_dsainet_electrode_support_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-22_dsainet_electrode_support_r1-tx",
        "transfer_bytes": 3247016,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-joint-waveform-read-r1-20261222",
      "closed_at": "2026-12-22T16:41:22.755591+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-joint-waveform-read-r1"
      },
      "closing_round": "dsainet-joint-waveform-read-r1",
      "closing_run": {
        "analysis_receipt_sha256": "ec79462d8fda8bb6648be186c38cf8b0d5207e08b7aba48344dfe9cd8350bbe8",
        "artifact_manifest_sha256": "36c46349e1853539bf26c4055035d2a8faf8ad026ff5b90b9a6a8ce9eab85652",
        "contract_sha256": "302c70e95310b66a600cdf6aa9403966c9b6fe1fad56c8dfc0293061543a2c43",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-22_dsainet_joint_waveform_read_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-22_dsainet_joint_waveform_read_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-22_dsainet_joint_waveform_read_r1-tx",
        "transfer_bytes": 3671862,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-source-banks-r1-20261223",
      "closed_at": "2026-12-22T18:39:49.724787+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-source-banks-r1"
      },
      "closing_round": "dsainet-source-banks-r1",
      "closing_run": {
        "analysis_receipt_sha256": "219537765fda22211f5a99e8821f74c756f3fefdcf1de0c69797ca94c70eafe1",
        "artifact_manifest_sha256": "fb2801b0356fa0624af033ac407baadbd9091bcb1cd9adfa67890a8dffe43fd4",
        "contract_sha256": "7048356abaf7b7dbcd2ec0c07804dea6fe0b02eff4f2020da22a38c059ac0f6e",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-23_dsainet_source_banks_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-23_dsainet_source_banks_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-23_dsainet_source_banks_r1-tx",
        "transfer_bytes": 3998949,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-phase-tracks-r1-20261223",
      "closed_at": "2026-12-22T20:35:17.957958+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-phase-tracks-r1"
      },
      "closing_round": "dsainet-phase-tracks-r1",
      "closing_run": {
        "analysis_receipt_sha256": "02267b40948bf75b739346fce142e67d7aca242b8bb53bc479f319843a829fe9",
        "artifact_manifest_sha256": "ad35ad7db8ea7948d2a2a19615f359436a78cc7760389ee90dcb2b8aecd7a54a",
        "contract_sha256": "6f4b43314210b0f0c423b2bf32a2408ace942c8f255134d02709bf976a92f884",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-23_dsainet_phase_tracks_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-23_dsainet_phase_tracks_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-23_dsainet_phase_tracks_r1-tx",
        "transfer_bytes": 3527574,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One autonomous exposed nine-fold method comparison with native recipe, unchanged single selector, eligibility-bound B0 reuse, technical recovery, stop at credible positive."
    },
    {
      "campaign_id": "dsainet-angular-read-r1-20261223",
      "closed_at": "2026-12-22T23:44:59.662357+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-angular-read-r1"
      },
      "closing_round": "dsainet-angular-read-r1",
      "closing_run": {
        "analysis_receipt_sha256": "8c8812b84d4043371aa69690a0646fa26cd606c8415fe94b72e9c784043e11b2",
        "artifact_manifest_sha256": "be7d24b5bb26b1c77767ca71ff27bf1358879be4661b2052cffd01e156950d02",
        "contract_sha256": "5a13dc446900f506cf5c3ccdc8c22b6beb54884ba301041a43933d8ff388e7fb",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-23_dsainet_angular_read_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-23_dsainet_angular_read_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-23_dsainet_angular_read_r1-tx",
        "transfer_bytes": 3564343,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User restored continuous DSAINet AI4S after closing full spatial correction. One matched nine-fold comparison of delayed short access against native B0 and equal-head C, full concurrent B0, original single selector, bounded budget and technical recovery. Stop at credible positive."
    },
    {
      "campaign_id": "dsainet-delayed-contrast-r1-20261223",
      "closed_at": "2026-12-23T07:41:23.844653+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-delayed-contrast-r1"
      },
      "closing_round": "dsainet-delayed-contrast-r1",
      "closing_run": {
        "analysis_receipt_sha256": "b98b6857a8bb820f67e05c077dcc0cb8dc1870c54db5ff79be8a0f61c2a9a675",
        "artifact_manifest_sha256": "eeb6e3f37a99afa4ff7bdf2d0540020fb7307e541f0183b0dc15333d415ddd1e",
        "contract_sha256": "ab03f2ce1a0dd33ee02bfbca3a913d43a86f39d4e8c6aa1365ee991c44a01d70",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-23_dsainet_delayed_contrast_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-23_dsainet_delayed_contrast_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-23_dsainet_delayed_contrast_r1-tx",
        "transfer_bytes": 8069079,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested the paired four-arm expansion on both development datasets. First separate round BNCI001 with three fresh seeds 2/3/4 and all B0 P C D from scratch. Original single selector. Cumulative technical repair within authorized scope."
    },
    {
      "campaign_id": "dsainet-access-four-r1-20261223",
      "closed_at": "2026-12-23T11:34:10.165201+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "prediction_review_status": "NO_EXACT_ALERT",
        "round_id": "dsainet-access-four-r1"
      },
      "closing_round": "dsainet-access-four-r1",
      "closing_run": {
        "analysis_receipt_sha256": "ffead655b03ee3b8588e64bcfc440f6178b6960ca4a53be9517a5317d7da1895",
        "artifact_manifest_sha256": "10585326f95d0ab22a7bae5d942583e5eb6afb6268dfb92f90e2e7df7817dfe7",
        "contract_sha256": "6be39428ad81647d5f55b03b6d813cea6f3541296104c837891923a62d1212c6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-23_dsainet_access_four_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-23_dsainet_access_four_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-23_dsainet_access_four_r1-tx",
        "transfer_bytes": 15543271,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Second dataset of the user-requested four-arm paired expansion, pre-specified before either outcome. Exposed PhysioNet MI 109 people, ten folds with all B0 P C D trained from scratch, seeds 2 3 4. One original selection. Separate ledger and bounded technical recovery only."
    },
    {
      "campaign_id": "dsainet-access-pn-r1-20261223",
      "closed_at": "2026-12-23T18:15:03.182116+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "round_id": "dsainet-access-pn-r1"
      },
      "closing_round": "dsainet-access-pn-r1",
      "closing_run": {
        "analysis_receipt_sha256": "0894d49034778143a4ee10b19f07a691ec086b8fe1e2073b448a0e6f5f4c6061",
        "artifact_manifest_sha256": "b97814ce845ffb1abb33dc55634caf71a3279e53000d542340b7f8b42f3ef467",
        "contract_sha256": "89d99be0855a20e480defff998017d7fa364216b7116e55a82c66db39eb390d9",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-23_dsainet_access_pn_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-23_dsainet_access_pn_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-23_dsainet_access_pn_r1-tx",
        "transfer_bytes": 24937583,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one independent paired dual-checkpoint methodology round on Lab10. B0 D170 D158, all nine contexts, seeds 2 and 3. No historical B0 substitution, no follow-up. See ai4s/programs/dsainet/research/dual_selector_20261224/AUTHORIZATION.md."
    },
    {
      "campaign_id": "dsainet-dual-checkpoint-fairness-r1-20261224",
      "closed_at": "2026-12-25T18:53:23.609116+00:00",
      "closing_decision": {
        "claim_status": "no_paper_claim",
        "decision": "DIAGNOSTIC_COMPLETE",
        "disposition": "KEEP_R0",
        "next_training_authorized": false,
        "round_id": "dsainet-dual-checkpoint-fairness-r1",
        "run_action": "STOP",
        "scientific_release": "DEVELOPMENT_ONLY"
      },
      "closing_round": "dsainet-dual-checkpoint-fairness-r1",
      "closing_run": {
        "analysis_receipt_sha256": "a28aeda1a3b6bc21e0f507270c4d0af723dd7e708153aaa77eb56ad365135af8",
        "artifact_manifest_sha256": "b7d674d3a0ebe1020ecffa44e1ba4aad5933076c707ed2c38b1ec6996af9f62f",
        "contract_sha256": "91d8feca04c78d3bfaae45c9ef54a93028bd78e840435a5fc3a5d680a039684c",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-24_dsainet_dual_checkpoint_fairness_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-24_dsainet_dual_checkpoint_fairness_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-24_dsainet_dual_checkpoint_fairness_r1-tx",
        "transfer_bytes": 12244183,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User requested sustained sequential DSAINet V5 development on Lab10 through a compelling positive signal or a scope, scientific or budget stop. See ai4s/programs/dsainet/research/v5_signal_20261226/AUTHORIZATION.md, including the original start time."
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226",
      "closed_at": "2026-12-25T21:09:28.628191+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-dual-metric-event-r1"
      },
      "closing_round": "dsainet-dual-metric-event-r1",
      "closing_run": {
        "analysis_receipt_sha256": "2f73182f3f40581e0f8877ad0d68d02d790a0b1bdb9c65a22af3ba97ce4efb19",
        "artifact_manifest_sha256": "ec0dd89c5a4ce02e7844d18c087175faff27c2751191279c61a0b2ea8486342e",
        "contract_sha256": "53e70085f1848096a17ae5343e0e3296042775893242eb835b0f00a082f525ac",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_dual_metric_event_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_dual_metric_event_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_dual_metric_event_r1-tx",
        "transfer_bytes": 14246695,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-dual-metric-event-r1 remains closed. Independent question spectral-context-projection, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r02/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r02",
      "closed_at": "2026-12-26T00:02:13.278981+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-spectral-context-projection-r1"
      },
      "closing_round": "dsainet-spectral-context-projection-r1",
      "closing_run": {
        "analysis_receipt_sha256": "30164a53c2b794f3e363ed4150b46becbf732c720aaedf1a8803fa2c5573701c",
        "artifact_manifest_sha256": "4e06a78f89e9b34e8686a666a455a5d5be837b7ccd2efc398ddf9c52ae9c2ef6",
        "contract_sha256": "21f886785919488fd32237b10e9962a8dc0639101c0a32c990116d4baf612968",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_spectral_context_projection_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_spectral_context_projection_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_spectral_context_projection_r1-tx",
        "transfer_bytes": 14263265,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-spectral-context-projection-r1 remains closed. Independent question complementary-block-encoding, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r03/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r03",
      "closed_at": "2026-12-26T01:40:18.284408+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-complementary-block-encoding-r1"
      },
      "closing_round": "dsainet-complementary-block-encoding-r1",
      "closing_run": {
        "analysis_receipt_sha256": "6354b8c8a6ea67b2a7eeb396e032da37f178f6316e0092b196c66b87ef510368",
        "artifact_manifest_sha256": "1ecc8cbd3e8b0a1bfc951ef790ac4b3a1c799ace80e64bf316f9e0d463cf6ca6",
        "contract_sha256": "1a8ad005cedaccfaf8d771d351b53cf46cf22e16682c734ef4aadd0c47499cdc",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_complementary_block_encoding_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_complementary_block_encoding_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_complementary_block_encoding_r1-tx",
        "transfer_bytes": 13694584,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-complementary-block-encoding-r1 remains closed. Independent question contextual-time-values, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r04/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r04",
      "closed_at": "2026-12-26T04:12:07.210318+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-contextual-time-values-r1"
      },
      "closing_round": "dsainet-contextual-time-values-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e389fcd71051a848b4807cb15e383f65fb0a1bc731f0b7d242df6436062313d0",
        "artifact_manifest_sha256": "7ffe49f1d3754dab72e65008a1e5df971dd9ceb7aad05fc1c9821dd6c4ecc511",
        "contract_sha256": "92843d104a50932419389779eb524f7686699d42358cd3c16e4c80164623ccb6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_contextual_time_values_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_contextual_time_values_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_contextual_time_values_r1-tx",
        "transfer_bytes": 14266546,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-contextual-time-values-r1 remains closed. Independent question metric-normalized-projection, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r05/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r05",
      "closed_at": "2026-12-26T06:47:09.555510+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-metric-normalized-projection-r1"
      },
      "closing_round": "dsainet-metric-normalized-projection-r1",
      "closing_run": {
        "analysis_receipt_sha256": "2d0705ac48b4cc87b29efe7a85eea99ee4c9dfc2b94f7884cdb637295069ecbd",
        "artifact_manifest_sha256": "0bbfeee706d7df5f9ed27536cb13de79a2fb06329a254c3714fe45fa384309ef",
        "contract_sha256": "c54492fdd59356ceb619eddd6b5d5f948980a18891fadb9dda41fee4547ef409",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_metric_normalized_projection_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_metric_normalized_projection_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_metric_normalized_projection_r1-tx",
        "transfer_bytes": 14280331,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-metric-normalized-projection-r1 remains closed. Independent question long-context-readout, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r06/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r06",
      "closed_at": "2026-12-26T10:32:01.283506+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-long-context-readout-r1"
      },
      "closing_round": "dsainet-long-context-readout-r1",
      "closing_run": {
        "analysis_receipt_sha256": "1ef105f290ebd2e02b268d8508a436986f4b7730ce53cb37fcf548b2ca082470",
        "artifact_manifest_sha256": "24a1118c5a177e82acd82f81f403ff90bf272791e0b0957cb00a4f34136405f8",
        "contract_sha256": "a65093433e333bfe02e61d00568c133756be4cf5d9170d6100a1ce79300cb38b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_long_context_readout_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_long_context_readout_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_long_context_readout_r1-tx",
        "transfer_bytes": 14054708,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-long-context-readout-r1 remains closed. Independent question paired-correlation-response, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r07/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r07",
      "closed_at": "2026-12-26T15:19:38.924148+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-paired-correlation-response-r1-smoke1"
      },
      "closing_round": "dsainet-paired-correlation-response-r1-smoke1",
      "closing_run": {
        "analysis_receipt_sha256": "adca342fee80b318d686a28178e11e194848d60d5a10df74980fb9a8ee6534cb",
        "artifact_manifest_sha256": "76907c654bde1b93f619d833d4e77a025e01a503436071056a3e0b7675803aca",
        "contract_sha256": "1cb97549a04beb59f72b3074979177b46305cfc2f75d2fb0e9ec619e58e9d621",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_paired_correlation_response_r1_smoke1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_paired_correlation_response_r1_smoke1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_paired_correlation_response_r1_smoke1-tx",
        "transfer_bytes": 21457923,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-paired-correlation-response-r1-smoke1 remains closed. Independent question signed-time-contrast, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r08/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r08",
      "closed_at": "2026-12-27T04:52:25.249822+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-signed-time-contrast-r1"
      },
      "closing_round": "dsainet-signed-time-contrast-r1",
      "closing_run": {
        "analysis_receipt_sha256": "e01dafd6f84fe1b67be37aa1578f15dcd05d02d9479ee02f4b7ad98eab813801",
        "artifact_manifest_sha256": "7b7aa46963d4d429ebf25c101410be4b6a12f2cf544b896317cbb030a7060793",
        "contract_sha256": "77cb784dd7d1915ccf26ba9b72aedf776e8983ac30a4a13ddd863cc2c0b28891",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-26_dsainet_signed_time_contrast_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-26_dsainet_signed_time_contrast_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-26_dsainet_signed_time_contrast_r1-tx",
        "transfer_bytes": 21375298,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-signed-time-contrast-r1 remains closed. Independent question paired-temporal-spatial, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r09/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r09",
      "closed_at": "2026-12-27T07:17:55.657652+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-paired-temporal-spatial-r1"
      },
      "closing_round": "dsainet-paired-temporal-spatial-r1",
      "closing_run": {
        "analysis_receipt_sha256": "904f5b290732af2f79eeaa9a08397f01b38126e368d4459d1863644714e6c938",
        "artifact_manifest_sha256": "c3937523682c30af527d5620d91bcb12e66c76c2e2940c46c234e02fb0f2acff",
        "contract_sha256": "30de1d9c21ef5180924365d2d34f2d8e7a1066fc511f02341ed5d2437ebb43c6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-27_dsainet_paired_temporal_spatial_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-27_dsainet_paired_temporal_spatial_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-27_dsainet_paired_temporal_spatial_r1-tx",
        "transfer_bytes": 14251540,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-paired-temporal-spatial-r1 remains closed. Independent question response-rms-compression, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r10/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r10",
      "closed_at": "2026-12-27T09:25:24.890206+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-response-rms-compression-r1"
      },
      "closing_round": "dsainet-response-rms-compression-r1",
      "closing_run": {
        "analysis_receipt_sha256": "807cbfe7d18223785e7879c20a41bbcb75d9f325bae12502cf509b9dc8c89385",
        "artifact_manifest_sha256": "644d172021ed29e3d7f5d37c5a99f724dd1bee8fc92feae9d3d9e3580c07b1ec",
        "contract_sha256": "62c6aab4bc34d56bbce7c15600b6590125dee75e8115428d06e1ab9a2117224b",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-27_dsainet_response_rms_compression_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-27_dsainet_response_rms_compression_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-27_dsainet_response_rms_compression_r1-tx",
        "transfer_bytes": 14243370,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-response-rms-compression-r1 remains closed. Independent question level-conditioned-pooling, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r11/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r11",
      "closed_at": "2026-12-27T11:04:44.734853+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-level-conditioned-pooling-r1"
      },
      "closing_round": "dsainet-level-conditioned-pooling-r1",
      "closing_run": {
        "analysis_receipt_sha256": "3edcd0ad226d3abb69aa28ab1f52e0111bd8256152daa0b974285c7f4c1f8a73",
        "artifact_manifest_sha256": "813ff649ac279220c6f17a358efb4a510ab2ee27b26df0e5ace3bb7fa7e6ba2c",
        "contract_sha256": "8611e9b7948a4f09bdd3252ad72431f841f4d04b6f711817212bbdfc791af029",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-27_dsainet_level_conditioned_pooling_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-27_dsainet_level_conditioned_pooling_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-27_dsainet_level_conditioned_pooling_r1-tx",
        "transfer_bytes": 13706363,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "PAUSED_FOR_HUMAN",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-level-conditioned-pooling-r1 remains closed. Independent question orientation-retention, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r12/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-signal-20261226-r12",
      "closed_at": "2026-12-27T13:47:22.589161+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "LIMITED_SCOPE",
        "round_id": "dsainet-orientation-retention-r1"
      },
      "closing_round": "dsainet-orientation-retention-r1",
      "closing_run": {
        "analysis_receipt_sha256": "4d637ef989a1bcf898726c29d739b910372a031e6ce4026ca1d61af0a466e141",
        "artifact_manifest_sha256": "789354818f8f409163a8f50801805829e1760ccab7c32c9ba34bfacb7a7ce8e0",
        "contract_sha256": "f2b73c37a448c3860b8c031e72cf5c9a35ea5d8ba766ef3e7e64f461da27f741",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-27_dsainet_orientation_retention_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-27_dsainet_orientation_retention_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-27_dsainet_orientation_retention_r1-tx",
        "transfer_bytes": 21370388,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-orientation-retention-r1 remains closed. One new bounded REFINE_ONCE campaign, aggregate costs retained, new geometry symmetric-reference-retention, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r13/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-reflect-20261227-r13",
      "closed_at": "2026-12-27T16:06:52.997206+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-symmetric-reference-retention-r1"
      },
      "closing_round": "dsainet-symmetric-reference-retention-r1",
      "closing_run": {
        "analysis_receipt_sha256": "8b6651229b3c81d62cfda621c85fe67f68380032bbed31b3735070490c1532c7",
        "artifact_manifest_sha256": "fd660b14d8ad7a453edc906ba2ab7f067e5892dfdf69333330dda25b7abaeba0",
        "contract_sha256": "6bc0b57a056300bf2d5ef73e471f71644263fe142c7dae97b0758abe3aeb40e0",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-27_dsainet_symmetric_reference_retention_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-27_dsainet_symmetric_reference_retention_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-27_dsainet_symmetric_reference_retention_r1-tx",
        "transfer_bytes": 14283443,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "Continuous user-authorized DSAINet V5 Lab10 development. Prior precise negative dsainet-symmetric-reference-retention-r1 remains closed. One new bounded SCREEN_NEW campaign, aggregate costs retained, new geometry reflection-coupled-patch, reduced remaining budget. See ai4s/programs/dsainet/research/v5_signal_20261226/r14/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-patch-20261228-r14",
      "closed_at": "2026-12-28T04:26:16.507151+00:00",
      "closing_decision": {
        "decision": "SCREEN_POSITIVE",
        "disposition": "SCREEN_POSITIVE",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "PRIORITY_REPLICATION",
        "round_id": "dsainet-reflection-coupled-patch-r1"
      },
      "closing_round": "dsainet-reflection-coupled-patch-r1",
      "closing_run": {
        "analysis_receipt_sha256": "9cd0815f55a2e91516bfb246b62927f7471a57ec7ff924004d0a5526776c1057",
        "artifact_manifest_sha256": "6fc71e90fb0d6c12b6bc6544bf1dbfb54be55b775e0a76f932b34f3d1620cec4",
        "contract_sha256": "16736fa8bc04fe2e0ab2c44514fcad93ee79dff4a36db8a33a4f73020d643b3d",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-28_dsainet_reflection_coupled_patch_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-28_dsainet_reflection_coupled_patch_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-28_dsainet_reflection_coupled_patch_r1-tx",
        "transfer_bytes": 14261387,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User explicitly requests focused replication and expanded experimentation after the closed R14 SCREEN_POSITIVE. One new paired DSAINet V5 controlled development comparison, same P hypothesis, new seeds 2/3, one equal-parameter independent control and native comparator, prior seeds counted. See ai4s/programs/dsainet/research/v5_signal_20261226/replicate1/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-confirm-20261228-replicate1",
      "closed_at": "2026-12-28T08:09:20.408694+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "CONTROL_NOT_CLEARED",
        "round_id": "dsainet-reflection-coupled-patch-r2"
      },
      "closing_round": "dsainet-reflection-coupled-patch-r2",
      "closing_run": {
        "analysis_receipt_sha256": "0f0ac69c0813947d85e247b583e21a7c98d9018a5802b1a3c170d88e532879e7",
        "artifact_manifest_sha256": "6298a1e76f9406b36f0818ad529968471cbfd87af1db25b6154da58ada0ae03c",
        "contract_sha256": "8bcb2436401353af24050fbd13f526d033dfcb98e8c2d684116c03708bdb0ae6",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-28_dsainet_reflection_coupled_patch_r2-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-28_dsainet_reflection_coupled_patch_r2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-28_dsainet_reflection_coupled_patch_r2-tx",
        "transfer_bytes": 21393677,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User directed continued component isolation in the DSAINet V5 programme after the paired replication. One new controlled study dsainet-coupled-without-correction-r1. One 114-fit matched comparison and sealed audit, no seed expansion of the previous candidate. See ai4s/programs/dsainet/research/v5_spatial_roles_20261228/01_raw_real/AUTHORIZATION.md"
    },
    {
      "campaign_id": "dsainet-v5-spatial-20261228-direct",
      "closed_at": "2026-12-28T12:20:31.957172+00:00",
      "closing_decision": {
        "decision": "NO_SIGNAL",
        "disposition": "NO_SIGNAL",
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "recommendation": "STOP_INSTANCE",
        "round_id": "dsainet-coupled-without-correction-r1"
      },
      "closing_round": "dsainet-coupled-without-correction-r1",
      "closing_run": {
        "analysis_receipt_sha256": "21c5d4f3189fbfaa3a13cc10d571f1e8c45ca221cb88b51df546a38320ecb618",
        "artifact_manifest_sha256": "ec2825e70622e4a3ff16c70a6754eb55a7f8deda1df6c8e520efe4436f59d655",
        "contract_sha256": "d29034049519e74229085d5abfc36daf75113dfe5783f1a2418dc437aaed62d5",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-28_dsainet_coupled_without_correction_r1-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-28_dsainet_coupled_without_correction_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-28_dsainet_coupled_without_correction_r1-tx",
        "transfer_bytes": 21370043,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User directed continued component isolation in the DSAINet V5 programme after the paired replication. One new controlled study dsainet-coupled-reindexed-readout-r1. One 114-fit matched comparison and sealed audit, no seed expansion of the previous candidate. See ai4s/programs/dsainet/research/v5_spatial_roles_20261228/02_fixed_reference/AUTHORIZATION.md"
    }
  ],
  "automatic_follow_up": false,
  "budget_authorization_history": [
    {
      "additional": 10,
      "authorization": "ai4s/programs/dsainet/research/ds07-r1/preparation/AUTHORIZATION.json",
      "previous_total": 202,
      "recorded_at": "2026-11-01T15:36:09.131886+00:00",
      "total": 212
    },
    {
      "additional": 54,
      "authorization": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/proofs/USER_APPROVAL266.json",
      "authorization_sha256": "3da978a48b669541ea6fb4e831c1e90db762bc3a018a3303fb4887fff0589c69",
      "closeout_hours": 4,
      "original_start_preserved": "2026-10-23T13:28:00+00:00",
      "previous_total": 212,
      "record_id": "DS07-R1-SCIENCE1-266H-20261102",
      "recorded_at": "2026-11-02T11:43:00.395+00:00",
      "research_id": "ds07-r1",
      "science_ceiling_hours": 33,
      "technical_ceiling_hours": 2,
      "total": 266,
      "transaction_ceiling_hours": 39
    },
    {
      "additional": 10,
      "authorization": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/telemetryfix1/EXPLICIT_TARGET_REPLY.json",
      "authorization_sha256": "e5613e9df8044c3e259a58c32955ba30f8075cdf7eb70e170e7ac6f2a2868242",
      "closeout_hours": 4,
      "original_start_preserved": "2026-10-23T13:28:00+00:00",
      "previous_total": 266,
      "record_id": "DS07-R1-SCIENCE1-TELEMETRYFIX1-276H",
      "recorded_at": "2026-11-02T16:43:58.805000+00:00",
      "request_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/telemetryfix1/BUDGET_TRANSPORT_REQUEST.json",
      "request_sha256": "af57fa49bd338444d9a7e8f569e6f69018050e0da50b72cb0424849f33c07495",
      "research_id": "ds07-r1",
      "science_ceiling_hours": 41,
      "technical_ceiling_hours": 2,
      "total": 276,
      "transaction_ceiling_hours": 47
    },
    {
      "additional": 20,
      "authorization": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/summaryfix1/EXPLICIT_TARGET_REPLY.json",
      "authorization_sha256": "600cc78238ff5e94a4c35bcd6b1109f5966cc17e8554f5f79f88039d21c838ed",
      "closeout_hours": 4,
      "original_start_preserved": "2026-10-23T13:28:00+00:00",
      "previous_total": 276,
      "record_id": "DS07-R1-SCIENCE1-SUMMARYFIX1-296H",
      "recorded_at": "2026-11-03T14:08:00.226000+00:00",
      "request_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/summaryfix1/BUDGET_TRANSPORT_REQUEST.json",
      "request_sha256": "fcbd58420dbd3b8c25ac9a4baa0ee6a4d8e1e6321db9dbde8d4009e2afa3fa66",
      "research_id": "ds07-r1",
      "science_ceiling_hours": 41,
      "technical_ceiling_hours": 2,
      "total": 296,
      "transaction_ceiling_hours": 47
    },
    {
      "additional": 16,
      "authorization": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/devicefix1/EXPLICIT_TARGET_REPLY.json",
      "authorization_sha256": "181ee8c457ce45998cc06f3dabcad7c126a5ffeabde56d69974c5b7c64f25913",
      "closeout_hours": 4,
      "original_start_preserved": "2026-10-23T13:28:00+00:00",
      "previous_total": 296,
      "record_id": "DS07-R1-SCIENCE1-DEVICEFIX1-312H",
      "recorded_at": "2026-11-04T06:23:37.244000+00:00",
      "request_ref": "ai4s/programs/dsainet/research/ds07-r1/science_preparation/devicefix1/BUDGET_TRANSPORT_REQUEST.json",
      "request_sha256": "ce60ed7690718d2e675ef816570963d60acce2ef2f76e15569d09119121236f2",
      "research_id": "ds07-r1",
      "science_ceiling_hours": 41,
      "technical_ceiling_hours": 2,
      "total": 312,
      "transaction_ceiling_hours": 47
    }
  ],
  "budget_extension_pending": {
    "additional_execution_hours": 48,
    "authorization": "User explicitly approved48h and continuation2026-10-06",
    "automatic_training_retries": 0,
    "configuration_unchanged": true,
    "contract_sha256": "263cf15d16ffe8a3ded7bf10f773e65f93c3c72b8afe7dbd040274a9ba7bd4a5",
    "helper_pid": 2019390,
    "helper_receipt": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-resume9/HELPER_RECEIPT.json",
    "live_training_tasks": 16,
    "recorded_at": "2026-10-06T08:49:33.256791+00:00",
    "round_id": "dsa-pfc-xds-v0.1-physionet-resume9",
    "run_id": "2026-10-06_dsainet_pfc_xds_v0_1_physionet_resume9-full-w1",
    "source_run": "2026-10-06_dsainet_pfc_xds_v0_1_physionet_resume8-full-w1",
    "status": "ACTIVATED_REMOTE_RUNNING",
    "training_workers_interrupted": false,
    "verified_at": "2026-10-06T16:52:49.207183+08:00"
  },
  "campaign": {
    "allowed_transitions": [
      "SCREEN_NEW"
    ],
    "authorization_reason": "User directed continued component isolation in the DSAINet V5 programme after the paired replication. One new controlled study dsainet-coupled-reindexed-readout-r1. One 114-fit matched comparison and sealed audit, no seed expansion of the previous candidate. See ai4s/programs/dsainet/research/v5_spatial_roles_20261228/02_fixed_reference/AUTHORIZATION.md",
    "campaign_id": "dsainet-v5-spatial-20261228-pairing",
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
      "authorization_ref": "ai4s/programs/dsainet/research/v5_spatial_roles_20261228/02_fixed_reference/AUTHORIZATION.md",
      "campaign_id": "dsainet-v5-spatial-20261228-pairing",
      "executor_id": "lab10",
      "recorded_at": "2026-12-28T12:20:42.294568+00:00",
      "research_scope": {
        "allow_new_module": false,
        "allowed_module_ids": [
          "src.models.ai4s.dsainet.coupled_reindexed_readout",
          "src.models.ai4s.dsainet.reflection_coupled_patch"
        ],
        "allowed_stages": [
          "DSAINET_MULTIDATASET_V5"
        ],
        "data_scope_id": "exposed-001-cue4-9-and-pnmi-109-10-v5",
        "question_id": "dsainet-mi-information-learning-retention-and-use"
      },
      "source_sha256": "4cffeafe0869e770eb810efb2efb7b84eb2a60d21e9f623687223e13ecf142b9"
    },
    "governance_chain_id": "dsainet-transaction-v5.0",
    "invalid_behavior": "fail_closed_without_advancing",
    "positive_signal_behavior": "pause_for_human_review",
    "purpose": "user-authorized bounded AI4S campaign",
    "queue_accounting": {
      "2026-12-28_dsainet_coupled_reindexed_readout_r1-full-w1": {
        "contract_sha256": "82eba0363b59c3eb8ba473567914bd52e361864c50681a5a9214bed75195f4d5",
        "queue_seconds": 3.704895257949829,
        "run_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-full-w1",
        "transaction_id": "2026-12-28_dsainet_coupled_reindexed_readout_r1-tx"
      }
    },
    "round_decisions": [],
    "started_at": "2026-12-28T12:20:31.957172+00:00"
  },
  "capacity_calibration_recovery": {
    "added_budget_seconds": 0,
    "automatic_training_retries": 0,
    "contract_sha256": "aee609a64380758d4a035cee9c685b7012df890dbb9e655ce80f043d939fea28",
    "draining_tasks": [
      "physionet_B0_s2_t14",
      "physionet_P0_s4_t13"
    ],
    "engineering_failures_preserved": 2,
    "first_helper_failure": "OLD_PREFIX substitution collision before process or training mutation",
    "fit_commitment_mib": 2048,
    "gpu_ids": [
      1,
      3,
      4,
      6,
      7,
      9
    ],
    "helper_pid": 4115452,
    "new_run_started": true,
    "observed_at": "2026-10-04T01:51:41.324223+00:00",
    "old_run": "2026-10-02_dsainet_pfc_xds_v0_1_physionet_resume2-full-w1",
    "per_gpu_public_reserve_mib": 1024,
    "planned_run": "2026-10-04_dsainet_pfc_xds_v0_1_physionet_resume3-full-w1",
    "profile_counts": {
      "B0": 46,
      "P0": 46
    },
    "receipt": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-resume3/STATUS_CHECK_20261004.json",
    "run_id": "2026-10-04_dsainet_pfc_xds_v0_1_physionet_resume3-full-w1",
    "scientific_result": false,
    "script_sha256": "d7c3490c9f8573825e47c9858a79f0ab1db787527266a0f339a62002c9c4fda1",
    "status": "RUNNING_WITH_BLOCKED_B0_FAMILY"
  },
  "capacity_first_step_recovery": {
    "added_budget_seconds": 0,
    "automatic_training_retries": 0,
    "contract_sha256": "010305cae9048f2bc3080bc5bd77d666c3e278137409f4130971873f821199a2",
    "explicit_failed_tasks": [
      "physionet_B0_s4_t23",
      "physionet_B0_s1_t24"
    ],
    "first_real_step_guard": true,
    "fit_commitment_mib": 2048,
    "gpu_ids": [
      1,
      3,
      4,
      6,
      7,
      9
    ],
    "helper_pid": 1078432,
    "latest_observation": {
      "automatic_retry_performed": false,
      "contract_sha256": "010305cae9048f2bc3080bc5bd77d666c3e278137409f4130971873f821199a2",
      "failed": 1,
      "failure_error": "Unable to find a valid cuDNN algorithm to run convolution",
      "failure_stage": "initialization forward inside construct_and_check",
      "failure_task": "physionet_B0_s4_t37",
      "first_step_ready": 152,
      "new_completed": 147,
      "oom_flag": false,
      "pending": 549,
      "query_time": "2026-10-05T16:12:40.177626+08:00",
      "remaining_execution_hours": 20.8981469,
      "reused_fits": 388,
      "run_id": "2026-10-04_dsainet_pfc_xds_v0_1_physionet_resume4-full-w1",
      "running": 5,
      "scientific_intake": false,
      "status": "RUNNING_WITH_ONE_FAILURE",
      "target_complete": 0,
      "total_completed": 535
    },
    "local_validation": "PASS_parameters_Adam_RNG_identical_no_extra_step",
    "maintenance_pid": 1081868,
    "new_run_started": true,
    "old_run": "2026-10-04_dsainet_pfc_xds_v0_1_physionet_resume3-full-w1",
    "planned_run": "2026-10-04_dsainet_pfc_xds_v0_1_physionet_resume4-full-w1",
    "public_reserve_per_gpu_mib": 1024,
    "run_id": "2026-10-04_dsainet_pfc_xds_v0_1_physionet_resume4-full-w1",
    "scientific_result": false,
    "script_sha256": "24f46aa20dc4c26423435ca59e05e55c9e248e9fc750aef3b896e41c0b8186e1",
    "status": "RUNNING_WITH_ONE_FAILED_TASK"
  },
  "completed_local_experiments": [
    {
      "authorization_ref": "ai4s/programs/dsainet/research/dsa-pfc-zhou-v0.1/AUTHORIZATION.json",
      "closure_ref": "ai4s\\programs\\dsainet\\research\\dsa-pfc-zhou-v0.1\\CLOSURE_VERIFICATION.json",
      "contract_sha256": "5f8f7cd9bff67ffa6bb1432e46b74606c936dbe731a6a5c605fa8ee4fdd27340",
      "exp_id": "2026-10-10_dsainet_p0_zhou2016_loso_local_w2",
      "launcher_pid": 7920,
      "local_status_path": "output/local/2026-10-10_dsainet_p0_zhou2016_loso_local_w2/STATUS.json",
      "old_remote_campaign_unchanged": true,
      "scientific_results_pending": true,
      "status": "ARCHIVED_ANALYZED_VERIFIED"
    }
  ],
  "completed_rounds": [
    {
      "continuation_reason": "User authorized R02 causal decomposition of generic post-inter residual capacity versus the symmetric/shared-mean C1 structure.",
      "continued_at": "2026-08-29T13:13:44.202323+00:00",
      "decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r01-scale-contrast-residual-v0.1"
      },
      "round_id": "dsainet-r01-scale-contrast-residual-v0.1",
      "run": {
        "bundle_id": "2026-08-29_dsainet_ai4s_scale_contrast_r1",
        "estimated_training_hours": 2.638,
        "planned_units": 54,
        "recorded_at": "2026-08-29T09:25:22.539488+00:00",
        "round_id": "dsainet-r01-scale-contrast-residual-v0.1",
        "run_prefix": "2026-08-29_dsainet_ai4s_scale_contrast_r1"
      }
    },
    {
      "continuation_reason": "User authorized R03 independent C1-versus-native B0 stability confirmation on new seeds 2/3.",
      "continued_at": "2026-08-29T15:03:59.625799+00:00",
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r02-shared-mean-vs-generic-residual-v0.1"
      },
      "round_id": "dsainet-r02-shared-mean-vs-generic-residual-v0.1",
      "run": {
        "bundle_id": "2026-08-29_dsainet_ai4s_capacity_structure_r2b",
        "estimated_training_hours": 0.879,
        "planned_units": 18,
        "recorded_at": "2026-08-29T13:18:25.129656+00:00",
        "round_id": "dsainet-r02-shared-mean-vs-generic-residual-v0.1",
        "run_prefix": "2026-08-29_dsainet_ai4s_capacity_structure_r2b"
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsainet-confirm-role-pooling-seed23-repair2-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-confirm-role-pooling-seed23-repair2-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-confirm-role-pooling-seed23-repair2-v0.1",
      "round_id": "dsainet-confirm-role-pooling-seed23-repair2-v0.1",
      "run": {
        "bundle_id": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.056,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 37,
        "recorded_at": "2026-09-05T19:20:00.112988+00:00",
        "round_id": "dsainet-confirm-role-pooling-seed23-repair2-v0.1",
        "run_prefix": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-05T19:21:53.193977+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-05T19:22:03.583647+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-05T19:22:13.018254+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "confirm",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-05T20:22:08.960592+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "confirm",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-05T21:22:09.675522+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-05T21:24:07.847968+00:00",
            "result": {
              "artifact_manifest_sha256": "aff7ccce897c5e7564ac9417207bcd6dc771acbc5a6063c468fbeb585be1614d",
              "contract_sha256": "1709d79e32c7465765af859b71bbcbc9d4bb3414836ebdf2ec416da0c461ae25",
              "run_id": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4-full-w1",
              "transaction_id": "2026-09-06_dsainet_role_pooling_confirm_seed23_r4-tx",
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
        "round_id": "dsainet-r02-inter-attention-lesion-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r02-inter-attention-lesion-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r02-inter-attention-lesion-v0.1",
      "round_id": "dsainet-r02-inter-attention-lesion-v0.1",
      "run": {
        "bundle_id": "2026-09-06_dsainet_inter_attention_lesion_r1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.056,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 37,
        "recorded_at": "2026-09-06T09:21:16.563991+00:00",
        "round_id": "dsainet-r02-inter-attention-lesion-v0.1",
        "run_prefix": "2026-09-06_dsainet_inter_attention_lesion_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-06T09:21:34.450474+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-06_dsainet_inter_attention_lesion_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-06T09:21:40.532580+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-06_dsainet_inter_attention_lesion_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T09:21:46.745130+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T09:46:47.551058+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T11:21:48.277385+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-06T11:25:37.804876+00:00",
            "result": {
              "artifact_manifest_sha256": "9ee6cb55157f8647a5cc4933bee1df362a9ee247272e64a07b7e6ee65fd40558",
              "contract_sha256": "42b14baa2fa218f55b29503cb267bc63d6fa11114b08d10e4a254354ce775e66",
              "run_id": "2026-09-06_dsainet_inter_attention_lesion_r1-full-w1",
              "transaction_id": "2026-09-06_dsainet_inter_attention_lesion_r1-tx",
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
        "round_id": "dsainet-r03-ilud-v0.1-r4"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r03-ilud-v0.1-r4_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r03-ilud-v0.1-r4",
      "round_id": "dsainet-r03-ilud-v0.1-r4",
      "run": {
        "bundle_id": "2026-09-06_dsainet_ilud_v0_1_r4",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-06T16:29:08.800300+00:00",
        "round_id": "dsainet-r03-ilud-v0.1-r4",
        "run_prefix": "2026-09-06_dsainet_ilud_v0_1_r4",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-06T16:29:17.023774+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-06_dsainet_ilud_v0_1_r4-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-06T16:29:22.018943+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-06_dsainet_ilud_v0_1_r4-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T16:29:30.644606+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnose",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T16:39:22.678036+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-06T16:41:54.037505+00:00",
            "result": {
              "artifact_manifest_sha256": "a6f641b3c5c8c99f3186c811a9d4bb3c42b282a1f228d7e7fe8107d2915eec56",
              "contract_sha256": "f5d24288d1786405cde2a8dea5d19061200eb102cd95a268a67fb794dc31ed90",
              "run_id": "2026-09-06_dsainet_ilud_v0_1_r4-full-w1",
              "transaction_id": "2026-09-06_dsainet_ilud_v0_1_r4-tx",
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
        "round_id": "dsainet-r04-dnrua-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r04-dnrua-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r04-dnrua-v0.1",
      "round_id": "dsainet-r04-dnrua-v0.1",
      "run": {
        "bundle_id": "2026-09-07_dsainet_dnrua_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-06T17:38:02.528360+00:00",
        "round_id": "dsainet-r04-dnrua-v0.1",
        "run_prefix": "2026-09-07_dsainet_dnrua_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-06T17:42:23.020894+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_dnrua_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-06T17:43:14.428592+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_dnrua_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T17:43:34.674057+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-06T17:46:53.165903+00:00",
            "result": {
              "artifact_manifest_sha256": "071cc92a6363eadd5ed5452d9a19ff76c47eef10e4a642004bf150f02a2cbd59",
              "contract_sha256": "93aecdb23f5d3c4974d3b08291f395d8af39c97e842fd38b0be2bb8b20ea90ff",
              "run_id": "2026-09-07_dsainet_dnrua_v0_1-full-w1",
              "transaction_id": "2026-09-07_dsainet_dnrua_v0_1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r05-mroa-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r05-mroa-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r05-mroa-v0.1",
      "round_id": "dsainet-r05-mroa-v0.1",
      "run": {
        "bundle_id": "2026-09-07_dsainet_mroa_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-06T18:12:48.002038+00:00",
        "round_id": "dsainet-r05-mroa-v0.1",
        "run_prefix": "2026-09-07_dsainet_mroa_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-06T18:12:57.327811+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_mroa_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-06T18:13:02.231076+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_mroa_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T18:13:12.201206+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnose",
              "run_id": "2026-09-07_dsainet_mroa_v0_1-full-w1",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T18:23:44.360331+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-07_dsainet_mroa_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-06T18:24:05.943802+00:00",
            "result": {
              "artifact_manifest_sha256": "d4569665a7f4993cd3acadd4634d15f2e113db13d3a3085de5bad6b171ac273a",
              "contract_sha256": "4b16d8280cbcbf742cce74592ed6c31933c3990034ab02f1cf12d61465106376",
              "run_id": "2026-09-07_dsainet_mroa_v0_1-full-w1",
              "transaction_id": "2026-09-07_dsainet_mroa_v0_1-tx",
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
        "round_id": "dsainet-r06-cgmw-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r06-cgmw-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r06-cgmw-v0.1",
      "round_id": "dsainet-r06-cgmw-v0.1",
      "run": {
        "bundle_id": "2026-09-07_dsainet_cgmw_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-06T18:27:57.954122+00:00",
        "round_id": "dsainet-r06-cgmw-v0.1",
        "run_prefix": "2026-09-07_dsainet_cgmw_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-06T18:28:10.504083+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_cgmw_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-06T18:28:11.152576+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_cgmw_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T18:28:11.893539+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-07_dsainet_cgmw_v0_1-full-w1",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T18:38:29.182450+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-07_dsainet_cgmw_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-06T18:38:49.194943+00:00",
            "result": {
              "artifact_manifest_sha256": "c7f16c9c93f1dbfbee5b4849d40408afeac3284710053494027a978b64e6a206",
              "contract_sha256": "6af672b8ca71faf6c783ef0c00653358d8158816a129c34a83a5733dd4d5dc28",
              "run_id": "2026-09-07_dsainet_cgmw_v0_1-full-w1",
              "transaction_id": "2026-09-07_dsainet_cgmw_v0_1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r07-tapl-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r07-tapl-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r07-tapl-v0.1",
      "round_id": "dsainet-r07-tapl-v0.1",
      "run": {
        "bundle_id": "2026-09-07_dsainet_tapl_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-06T18:43:21.916487+00:00",
        "round_id": "dsainet-r07-tapl-v0.1",
        "run_prefix": "2026-09-07_dsainet_tapl_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-06T18:43:39.036737+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_tapl_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-06T18:43:39.640871+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_tapl_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T18:43:40.250990+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-07_dsainet_tapl_v0_1-full-w1",
              "status": "RUNNING"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-06T18:51:46.855754+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-07_dsainet_tapl_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION"
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-06T18:52:00.480276+00:00",
            "result": {
              "artifact_manifest_sha256": "8ac33c86128e8fc39ac7acf5e9c078ca0052cec71f40cbb9424a4d923733aaa2",
              "contract_sha256": "7b1c420c28ff04937cf81127ed19f3c51b0cbc67ed259df7f2205cf90ca837bf",
              "run_id": "2026-09-07_dsainet_tapl_v0_1-full-w1",
              "transaction_id": "2026-09-07_dsainet_tapl_v0_1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r01-taud-v0.1-r2"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-taud-v0.1-r2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-taud-v0.1-r2",
      "round_id": "dsainet-r01-taud-v0.1-r2",
      "run": {
        "bundle_id": "2026-09-07_dsainet_taud_v0_2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-07T03:32:09.330623+00:00",
        "round_id": "dsainet-r01-taud-v0.1-r2",
        "run_prefix": "2026-09-07_dsainet_taud_v0_2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T03:32:33.339898+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T03:32:34.020760+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T03:32:35.825924+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "919baf33009df86ecf302378925f0f72e30a85c7aef62a303f316162b8e32303",
                "execution_seconds": 1.6207036972045898,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1",
                "transaction_id": "2026-09-07_dsainet_taud_v0_2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1.6207036972045898
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T03:43:04.889237+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "919baf33009df86ecf302378925f0f72e30a85c7aef62a303f316162b8e32303",
                "execution_seconds": 22.262348413467407,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1",
                "transaction_id": "2026-09-07_dsainet_taud_v0_2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 22.262348413467407
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-07T03:44:57.780746+00:00",
            "result": {
              "artifact_manifest_sha256": "759f598aab894011a676e46562348c350fe0f3d7a05c41e23e531da27e83174c",
              "contract_sha256": "919baf33009df86ecf302378925f0f72e30a85c7aef62a303f316162b8e32303",
              "run_id": "2026-09-07_dsainet_taud_v0_2-full-w1",
              "transaction_id": "2026-09-07_dsainet_taud_v0_2-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r01-sfta-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-sfta-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-sfta-v0.1",
      "round_id": "dsainet-r01-sfta-v0.1",
      "run": {
        "bundle_id": "2026-09-07_dsainet_sfta_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 2,
        "recorded_at": "2026-09-07T06:04:27.566686+00:00",
        "round_id": "dsainet-r01-sfta-v0.1",
        "run_prefix": "2026-09-07_dsainet_sfta_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T06:04:54.157604+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T06:04:55.029101+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T06:04:56.237098+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2bb09ce1da93fc9d82a1fd55daa0d55aa443c2c76e51c295d9b36f5b555d22ca",
                "execution_seconds": 1.096132755279541,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_sfta_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1.096132755279541
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T06:15:20.372830+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2bb09ce1da93fc9d82a1fd55daa0d55aa443c2c76e51c295d9b36f5b555d22ca",
                "execution_seconds": 20.958243131637573,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1",
                "transaction_id": "2026-09-07_dsainet_sfta_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20.958243131637573
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-07T06:15:51.835050+00:00",
            "result": {
              "artifact_manifest_sha256": "dfe22019959d9fa9e8222801bb78bc2c1eaec093598c675f770733ffe3160deb",
              "contract_sha256": "2bb09ce1da93fc9d82a1fd55daa0d55aa443c2c76e51c295d9b36f5b555d22ca",
              "run_id": "2026-09-07_dsainet_sfta_v0_1-full-w1",
              "transaction_id": "2026-09-07_dsainet_sfta_v0_1-tx",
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
        "round_id": "dsainet-r01-ttpp-lab10-remaining-v0.2"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-ttpp-lab10-remaining-v0.2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-ttpp-lab10-remaining-v0.2",
      "round_id": "dsainet-r01-ttpp-lab10-remaining-v0.2",
      "run": {
        "bundle_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.056,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 55,
        "recorded_at": "2026-09-08T04:54:41.342118+00:00",
        "round_id": "dsainet-r01-ttpp-lab10-remaining-v0.2",
        "run_prefix": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T04:54:51.165256+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T04:57:08.267541+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T04:57:22.315261+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1ee0af4cc7d3a664b47f8100d0ce0d7b896eccd39668385076b9240f8b3da3d8",
                "execution_seconds": 13.350927829742432,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
                "transaction_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.350927829742432
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T05:22:56.150672+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1ee0af4cc7d3a664b47f8100d0ce0d7b896eccd39668385076b9240f8b3da3d8",
                "execution_seconds": 1428.8544292449951,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
                "transaction_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1428.8544292449951
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-08T05:23:40.016231+00:00",
            "result": {
              "artifact_manifest_sha256": "18330aea12e44c08f52b575c5b25ac7347840a6bf45b3616aae20bbf13c90521",
              "contract_sha256": "1ee0af4cc7d3a664b47f8100d0ce0d7b896eccd39668385076b9240f8b3da3d8",
              "run_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-full-w1",
              "transaction_id": "2026-09-08_dsainet_ttpp_lab10_remaining_v0_2-tx",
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
        "round_id": "dsainet-r01-rora-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-rora-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-rora-v0.1",
      "round_id": "dsainet-r01-rora-v0.1",
      "run": {
        "bundle_id": "2026-09-08_dsainet_rora_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 0.111,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 2,
        "recorded_at": "2026-09-08T08:40:46.165346+00:00",
        "round_id": "dsainet-r01-rora-v0.1",
        "run_prefix": "2026-09-08_dsainet_rora_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T08:41:42.028651+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T08:47:10.921317+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T08:48:01.394403+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnose",
              "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f890aec8bb4285880b8c720ccc123c61073b4575cb7b084f476bd5a6bf8dc09d",
                "execution_seconds": 49.593786001205444,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_rora_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 49.593786001205444
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T09:10:32.150817+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f890aec8bb4285880b8c720ccc123c61073b4575cb7b084f476bd5a6bf8dc09d",
                "execution_seconds": 1061.2594556808472,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_rora_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1061.2594556808472
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-08T09:28:58.507605+00:00",
            "result": {
              "artifact_manifest_sha256": "ac5c5be0c7ab184a1b0ce8d593d9583b543888f360f7d5e5c227e4743428cdb6",
              "contract_sha256": "f890aec8bb4285880b8c720ccc123c61073b4575cb7b084f476bd5a6bf8dc09d",
              "run_id": "2026-09-08_dsainet_rora_v0_1-full-w1",
              "transaction_id": "2026-09-08_dsainet_rora_v0_1-tx",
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
        "round_id": "dsainet-r01-aast-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-aast-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-aast-v0.1",
      "round_id": "dsainet-r01-aast-v0.1",
      "run": {
        "bundle_id": "2026-09-08_dsainet_aast_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.167,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-08T10:33:55.692786+00:00",
        "round_id": "dsainet-r01-aast-v0.1",
        "run_prefix": "2026-09-08_dsainet_aast_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T10:34:41.458126+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T10:35:23.374972+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T10:35:44.849514+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "50ea4c918e79c764be0f8872e93bd2ef400bd535cec99e324dd9d470008bfd4d",
                "execution_seconds": 20.12678289413452,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_aast_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20.12678289413452
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T10:37:11.541863+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "50ea4c918e79c764be0f8872e93bd2ef400bd535cec99e324dd9d470008bfd4d",
                "execution_seconds": 106.87666392326355,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_aast_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 106.87666392326355
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T14:19:34.379702+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "50ea4c918e79c764be0f8872e93bd2ef400bd535cec99e324dd9d470008bfd4d",
                "execution_seconds": 3149.8864464759827,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_aast_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3149.8864464759827
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-08T14:24:24.914675+00:00",
            "result": {
              "artifact_manifest_sha256": "c778b3a35b00349ea93451939aef5ec410e1475de11d274f9f28efc8faf1a045",
              "contract_sha256": "50ea4c918e79c764be0f8872e93bd2ef400bd535cec99e324dd9d470008bfd4d",
              "run_id": "2026-09-08_dsainet_aast_v0_1-full-w1",
              "transaction_id": "2026-09-08_dsainet_aast_v0_1-tx",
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
        "round_id": "dsainet-r01-lvt-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-lvt-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-lvt-v0.1",
      "round_id": "dsainet-r01-lvt-v0.1",
      "run": {
        "bundle_id": "2026-09-08_dsainet_lvt_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.167,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-08T15:07:39.881369+00:00",
        "round_id": "dsainet-r01-lvt-v0.1",
        "run_prefix": "2026-09-08_dsainet_lvt_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T15:08:27.622309+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T15:08:45.818919+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T15:09:02.458157+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0443e9c9fc34bdf0c4db29df79dfe5522a1bfbf9155a04f591d218055e7fa1be",
                "execution_seconds": 15.910409927368164,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_lvt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.910409927368164
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T15:09:53.123332+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0443e9c9fc34bdf0c4db29df79dfe5522a1bfbf9155a04f591d218055e7fa1be",
                "execution_seconds": 66.57968711853027,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_lvt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 66.57968711853027
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T19:31:46.748892+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "0443e9c9fc34bdf0c4db29df79dfe5522a1bfbf9155a04f591d218055e7fa1be",
                "execution_seconds": 3651.202419281006,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
                "transaction_id": "2026-09-08_dsainet_lvt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3651.202419281006
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-08T19:38:39.956949+00:00",
            "result": {
              "artifact_manifest_sha256": "bd5bca1683efeaad4fb3a6eef9b71d3fe64b9596f3fda7aba3e38982717db7f7",
              "contract_sha256": "0443e9c9fc34bdf0c4db29df79dfe5522a1bfbf9155a04f591d218055e7fa1be",
              "run_id": "2026-09-08_dsainet_lvt_v0_1-full-w1",
              "transaction_id": "2026-09-08_dsainet_lvt_v0_1-tx",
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
        "round_id": "dsainet-r01-nca-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-nca-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-nca-v0.1",
      "round_id": "dsainet-r01-nca-v0.1",
      "run": {
        "bundle_id": "2026-09-09_dsainet_nca_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.056,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-08T20:10:21.409254+00:00",
        "round_id": "dsainet-r01-nca-v0.1",
        "run_prefix": "2026-09-09_dsainet_nca_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-08T20:11:02.480162+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-08T20:11:25.282373+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T20:11:39.943984+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "410df6776c854f5063fe4702d3d2c804cd7fe45e469d70a6c427e671403ca0bb",
                "execution_seconds": 13.712819337844849,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_nca_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.712819337844849
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T20:12:56.642703+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnose",
              "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "410df6776c854f5063fe4702d3d2c804cd7fe45e469d70a6c427e671403ca0bb",
                "execution_seconds": 90.421635389328,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_nca_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 90.421635389328
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T02:21:35.880795+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "410df6776c854f5063fe4702d3d2c804cd7fe45e469d70a6c427e671403ca0bb",
                "execution_seconds": 423.8835349082947,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_nca_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 423.8835349082947
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T02:22:17.975069+00:00",
            "result": {
              "artifact_manifest_sha256": "c5bb0ba452fd2a202aef55e6f5d2692e3e7f46a5b22e5af63a8234143aeb4a21",
              "contract_sha256": "410df6776c854f5063fe4702d3d2c804cd7fe45e469d70a6c427e671403ca0bb",
              "run_id": "2026-09-09_dsainet_nca_v0_1-full-w1",
              "transaction_id": "2026-09-09_dsainet_nca_v0_1-tx",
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
        "round_id": "dsainet-r01-sdsa-v0.1-repair1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-sdsa-v0.1-repair1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-sdsa-v0.1-repair1",
      "round_id": "dsainet-r01-sdsa-v0.1-repair1",
      "run": {
        "bundle_id": "2026-09-09_dsainet_sdsa_v0_1_repair1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.111,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 74,
        "recorded_at": "2026-09-09T04:48:09.172602+00:00",
        "round_id": "dsainet-r01-sdsa-v0.1-repair1",
        "run_prefix": "2026-09-09_dsainet_sdsa_v0_1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-09T04:48:43.502117+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-09T04:49:00.049718+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T04:49:20.379782+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8da772dbabc1711c551479370dddf24bd6a599b3b828a680dec43468b23827dd",
                "execution_seconds": 19.485498428344727,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.485498428344727
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T06:35:32.563012+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8da772dbabc1711c551479370dddf24bd6a599b3b828a680dec43468b23827dd",
                "execution_seconds": 3312.4370324611664,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3312.4370324611664
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T06:41:44.464682+00:00",
            "result": {
              "artifact_manifest_sha256": "b0bc854e8da0e8d8a32607698f44c2299187d95ad5a45c2641f4f4d9e8a9436b",
              "contract_sha256": "8da772dbabc1711c551479370dddf24bd6a599b3b828a680dec43468b23827dd",
              "run_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-full-w1",
              "transaction_id": "2026-09-09_dsainet_sdsa_v0_1_repair1-tx",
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
        "round_id": "dsainet-r01-scsr-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-scsr-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-scsr-v0.1",
      "round_id": "dsainet-r01-scsr-v0.1",
      "run": {
        "bundle_id": "2026-09-09_dsainet_scsr_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.167,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-09T07:16:18.910235+00:00",
        "round_id": "dsainet-r01-scsr-v0.1",
        "run_prefix": "2026-09-09_dsainet_scsr_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-09T07:17:28.257545+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-09T07:17:52.542387+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T07:18:14.518447+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ac123dba3711984e2bb437887ce9139f8ae4a81fa16b9c0137f7e9a255f17a71",
                "execution_seconds": 21.26604390144348,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_scsr_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21.26604390144348
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T09:33:05.722113+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ac123dba3711984e2bb437887ce9139f8ae4a81fa16b9c0137f7e9a255f17a71",
                "execution_seconds": 4767.163182020187,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_scsr_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4767.163182020187
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T09:47:45.656099+00:00",
            "result": {
              "artifact_manifest_sha256": "0e0463f9a831d0a6b68435e73e027dae6e0d6d509f6759e09acb0528308bffa9",
              "contract_sha256": "ac123dba3711984e2bb437887ce9139f8ae4a81fa16b9c0137f7e9a255f17a71",
              "run_id": "2026-09-09_dsainet_scsr_v0_1-full-w1",
              "transaction_id": "2026-09-09_dsainet_scsr_v0_1-tx",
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
        "round_id": "dsainet-r01-cgx-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-cgx-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-cgx-v0.1",
      "round_id": "dsainet-r01-cgx-v0.1",
      "run": {
        "bundle_id": "2026-09-09_dsainet_cgx_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.111,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-09T10:29:35.391743+00:00",
        "round_id": "dsainet-r01-cgx-v0.1",
        "run_prefix": "2026-09-09_dsainet_cgx_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-09T10:34:09.765748+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-09_dsainet_cgx_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-09T10:34:45.296205+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-09_dsainet_cgx_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T10:35:24.769258+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_dsainet_cgx_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a1f0eecb2d031cf4d290a6cf6449a480a763b33d95350ed732695e35e7a2a7ec",
                "execution_seconds": 39.074461936950684,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_cgx_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_cgx_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 39.074461936950684
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T12:58:33.987120+00:00",
            "result": {
              "artifact_manifest_sha256": "c18e72ec0fdcb1c6e920a614187b25135710f93e4446cc65585e42167f573334",
              "contract_sha256": "a1f0eecb2d031cf4d290a6cf6449a480a763b33d95350ed732695e35e7a2a7ec",
              "run_id": "2026-09-09_dsainet_cgx_v0_1-full-w1",
              "transaction_id": "2026-09-09_dsainet_cgx_v0_1-tx",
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
        "round_id": "dsainet-r01-peci-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-peci-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-peci-v0.1",
      "round_id": "dsainet-r01-peci-v0.1",
      "run": {
        "bundle_id": "2026-09-09_dsainet_peci_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.111,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-09T14:12:03.841574+00:00",
        "round_id": "dsainet-r01-peci-v0.1",
        "run_prefix": "2026-09-09_dsainet_peci_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-09T14:15:40.572626+00:00",
            "result": {
              "action": "UPLOADED",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-09T14:15:57.236920+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T14:16:14.587508+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
                "execution_seconds": 16.06537437438965,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16.06537437438965
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T14:17:54.539193+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
                "execution_seconds": 116.00500249862671,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 116.00500249862671
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T15:48:34.033027+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
                "execution_seconds": 5555.624503135681,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5555.624503135681
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T16:50:18.011997+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
                "execution_seconds": 9259.715908527374,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9259.715908527374
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T18:33:43.246848+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
                "execution_seconds": 10487.686157464981,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
                "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10487.686157464981
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-09T18:34:21.947577+00:00",
            "result": {
              "artifact_manifest_sha256": "d1056940f7bf26a2e7a512d2e5f288cd252d561c148e66bf79360c6d8bf8d776",
              "contract_sha256": "289105965ac9fa776ee38df69e4665eb0f77fecdb050c5dcbf677e0d429b0855",
              "run_id": "2026-09-09_dsainet_peci_v0_1-full-w1",
              "transaction_id": "2026-09-09_dsainet_peci_v0_1-tx",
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
        "round_id": "dsainet-r01-sba-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-sba-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-sba-v0.1",
      "round_id": "dsainet-r01-sba-v0.1",
      "run": {
        "bundle_id": "2026-09-10_dsainet_sba_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.111,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-09T19:09:56.888474+00:00",
        "round_id": "dsainet-r01-sba-v0.1",
        "run_prefix": "2026-09-10_dsainet_sba_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-09T19:10:37.433583+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-09T19:10:59.673186+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T19:11:28.479023+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bdfecbb8c879cbe15fbd6a9f363cd15a3f2dbe31aed71abda3dceed726d679b2",
                "execution_seconds": 27.53006672859192,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_sba_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 27.53006672859192
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-09T19:13:23.850465+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bdfecbb8c879cbe15fbd6a9f363cd15a3f2dbe31aed71abda3dceed726d679b2",
                "execution_seconds": 142.90179300308228,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_sba_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 142.90179300308228
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T04:12:31.173701+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bdfecbb8c879cbe15fbd6a9f363cd15a3f2dbe31aed71abda3dceed726d679b2",
                "execution_seconds": 7802.5082585811615,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_sba_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7802.5082585811615
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-10T04:12:57.025504+00:00",
            "result": {
              "artifact_manifest_sha256": "20912219573d210d96c8737114b23aedc179922e79db098e4a1bef7716bbb8eb",
              "contract_sha256": "bdfecbb8c879cbe15fbd6a9f363cd15a3f2dbe31aed71abda3dceed726d679b2",
              "run_id": "2026-09-10_dsainet_sba_v0_1-full-w1",
              "transaction_id": "2026-09-10_dsainet_sba_v0_1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "SCREEN_POSITIVE",
        "reason": "complete frozen screen passed all stability gates",
        "round_id": "dsainet-r01-ctoa-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-ctoa-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-ctoa-v0.1",
      "round_id": "dsainet-r01-ctoa-v0.1",
      "run": {
        "bundle_id": "2026-09-10_dsainet_ctoa_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.111,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-10T05:24:12.010967+00:00",
        "round_id": "dsainet-r01-ctoa-v0.1",
        "run_prefix": "2026-09-10_dsainet_ctoa_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-10T05:24:30.833962+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-10T05:24:44.143605+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T05:25:00.989714+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "09bdd86c0ab6904a329a493e2c0b95aa5fd46753c91df32256b09b08953c6e39",
                "execution_seconds": 2.46659517288208,
                "queue_seconds": 13.567854166030884,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_ctoa_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 16.034449338912964
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T05:27:14.847224+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "09bdd86c0ab6904a329a493e2c0b95aa5fd46753c91df32256b09b08953c6e39",
                "execution_seconds": 2.466615915298462,
                "queue_seconds": 147.42717099189758,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_ctoa_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 149.89378690719604
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T13:06:20.988696+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "09bdd86c0ab6904a329a493e2c0b95aa5fd46753c91df32256b09b08953c6e39",
                "execution_seconds": 2706.3685026168823,
                "queue_seconds": 7173.1827030181885,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_ctoa_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9879.55120563507
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-10T13:06:56.854957+00:00",
            "result": {
              "artifact_manifest_sha256": "7dccb99b8ae5411c5ef4bd324d4f58877b23ebff062794e031e3521ade3487f7",
              "contract_sha256": "09bdd86c0ab6904a329a493e2c0b95aa5fd46753c91df32256b09b08953c6e39",
              "run_id": "2026-09-10_dsainet_ctoa_v0_1-full-w1",
              "transaction_id": "2026-09-10_dsainet_ctoa_v0_1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r01-wosa-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-wosa-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-wosa-v0.1",
      "round_id": "dsainet-r01-wosa-v0.1",
      "run": {
        "bundle_id": "2026-09-10_dsainet_wosa_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.056,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-10T13:55:17.403245+00:00",
        "round_id": "dsainet-r01-wosa-v0.1",
        "run_prefix": "2026-09-10_dsainet_wosa_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-10T13:55:44.589845+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-10T13:56:03.505088+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T13:56:43.382344+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d2c3eb518cfd8708483c2ce1683949c786908a2b9eaaff926c3f2a82804164ce",
                "execution_seconds": 38.517657995224,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_wosa_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 38.517657995224
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-10T16:41:42.921112+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d2c3eb518cfd8708483c2ce1683949c786908a2b9eaaff926c3f2a82804164ce",
                "execution_seconds": 9938.316789627075,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_wosa_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9938.316789627075
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T08:23:09.311675+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "d2c3eb518cfd8708483c2ce1683949c786908a2b9eaaff926c3f2a82804164ce",
                "execution_seconds": 19315.15173101425,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
                "transaction_id": "2026-09-10_dsainet_wosa_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19315.15173101425
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-11T08:23:45.645702+00:00",
            "result": {
              "artifact_manifest_sha256": "212cde4ae3c283833b25be24217b8a65ddb5193d88ea12be4a6d9ed3aa9d7ea8",
              "contract_sha256": "d2c3eb518cfd8708483c2ce1683949c786908a2b9eaaff926c3f2a82804164ce",
              "run_id": "2026-09-10_dsainet_wosa_v0_1-full-w1",
              "transaction_id": "2026-09-10_dsainet_wosa_v0_1-tx",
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
        "round_id": "dsainet-r01-sna-v0.1-repair2"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-sna-v0.1-repair2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-sna-v0.1-repair2",
      "round_id": "dsainet-r01-sna-v0.1-repair2",
      "run": {
        "bundle_id": "2026-09-12_dsainet_sna_v0_1_repair2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.167,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-11T18:05:29.472278+00:00",
        "round_id": "dsainet-r01-sna-v0.1-repair2",
        "run_prefix": "2026-09-12_dsainet_sna_v0_1_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-11T18:06:19.471478+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-11T18:06:46.555289+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-11T18:07:19.505450+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 11.732447624206543,
                "queue_seconds": 19.314449071884155,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": true,
                "wall_seconds": 31.0468966960907
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-12T05:33:10.131637+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 40962.27269625664,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 41182.77127814293
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-12T08:16:08.616242+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 50740.82188749313,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 50961.320469379425
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-12T10:14:58.889772+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 57870.06879281998,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 58090.56737470627
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-12T14:59:42.502180+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 74953.43134093285,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 75173.92992281914
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-12T17:28:03.385604+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 83853.94528102875,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 84074.44386291504
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T00:53:55.030140+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 110606.94429135323,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 110827.44287323952
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T02:26:30.377465+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
                "execution_seconds": 112650.61952829361,
                "queue_seconds": 220.4985818862915,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 112871.1181101799
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-13T02:31:21.761347+00:00",
            "result": {
              "artifact_manifest_sha256": "e8d31e0c1e8345d08912df91df7e08224a07cf31b5dfe9fed4351168626cd597",
              "contract_sha256": "ce81ac269b645b9b0369d83e8faae9040b9fe906e2be19deb8103ce4b4123a85",
              "run_id": "2026-09-12_dsainet_sna_v0_1_repair2-full-w1",
              "transaction_id": "2026-09-12_dsainet_sna_v0_1_repair2-tx",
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
        "round_id": "dsainet-r01-tks-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-tks-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-tks-v0.1",
      "round_id": "dsainet-r01-tks-v0.1",
      "run": {
        "bundle_id": "2026-09-13_dsainet_tks_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.167,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-13T03:28:18.409289+00:00",
        "round_id": "dsainet-r01-tks-v0.1",
        "run_prefix": "2026-09-13_dsainet_tks_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-13T03:28:57.664899+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-13T03:29:11.485606+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T03:29:33.409619+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
                "execution_seconds": 20.398096323013306,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
                "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20.398096323013306
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T03:30:47.920805+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
                "execution_seconds": 94.942556142807,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
                "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 94.942556142807
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T09:24:23.693545+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
                "execution_seconds": 21309.195843219757,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
                "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21309.195843219757
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T12:32:21.195313+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
                "execution_seconds": 32586.875647306442,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
                "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 32586.875647306442
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-13T16:48:48.881235+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
                "execution_seconds": 47975.18222999573,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
                "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 47975.18222999573
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T04:13:05.533651+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
                "execution_seconds": 79084.2498691082,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
                "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 79084.2498691082
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-14T04:17:10.973718+00:00",
            "result": {
              "artifact_manifest_sha256": "46ba0b77f09303853c8416edf962eede679420693c75857cf00f8ee0ed49b810",
              "contract_sha256": "95dc8473f0a34a09aa45a2b16c1799ff2e1546cec0f089c694e131416d2313e9",
              "run_id": "2026-09-13_dsainet_tks_v0_1-full-w1",
              "transaction_id": "2026-09-13_dsainet_tks_v0_1-tx",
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
        "round_id": "dsainet-r01-tcua-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-tcua-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-tcua-v0.1",
      "round_id": "dsainet-r01-tcua-v0.1",
      "run": {
        "bundle_id": "2026-09-14_dsainet_tcua_v0_1",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.056,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 19,
        "recorded_at": "2026-09-14T07:49:03.093540+00:00",
        "round_id": "dsainet-r01-tcua-v0.1",
        "run_prefix": "2026-09-14_dsainet_tcua_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-14T07:49:48.574525+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-14T07:50:06.597833+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T07:50:33.002059+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0e01355a6990467b293e9cc3b0ac546a88eda3300c23791dbb37bf737d85ac0e",
                "execution_seconds": 25.355542182922363,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
                "transaction_id": "2026-09-14_dsainet_tcua_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 25.355542182922363
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T07:51:45.233024+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "0e01355a6990467b293e9cc3b0ac546a88eda3300c23791dbb37bf737d85ac0e",
                "execution_seconds": 97.49622964859009,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
                "transaction_id": "2026-09-14_dsainet_tcua_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 97.49622964859009
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-14T12:51:23.184542+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "0e01355a6990467b293e9cc3b0ac546a88eda3300c23791dbb37bf737d85ac0e",
                "execution_seconds": 10115.957702636719,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
                "transaction_id": "2026-09-14_dsainet_tcua_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 10115.957702636719
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-14T12:53:54.709898+00:00",
            "result": {
              "artifact_manifest_sha256": "32ba0651abad6f46895407aa05012f5d4347adec89de2bcd9d38865a08092a64",
              "contract_sha256": "0e01355a6990467b293e9cc3b0ac546a88eda3300c23791dbb37bf737d85ac0e",
              "run_id": "2026-09-14_dsainet_tcua_v0_1-full-w1",
              "transaction_id": "2026-09-14_dsainet_tcua_v0_1-tx",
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
        "round_id": "dsainet-r01-gsf-v0.1-repair2"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-gsf-v0.1-repair2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-gsf-v0.1-repair2",
      "round_id": "dsainet-r01-gsf-v0.1-repair2",
      "run": {
        "bundle_id": "2026-09-15_dsainet_gsf_v0_1_repair2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.167,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 57,
        "recorded_at": "2026-09-15T09:04:33.189162+00:00",
        "round_id": "dsainet-r01-gsf-v0.1-repair2",
        "run_prefix": "2026-09-15_dsainet_gsf_v0_1_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-15T09:05:02.549275+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-15T09:05:27.781937+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-15T09:05:50.784631+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b26777ae1d1f00e4065c04839b7e8fc774cd943e2ddf4b59dfbd8e36a22708bd",
                "execution_seconds": 21.262587308883667,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-15_dsainet_gsf_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21.262587308883667
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-15T11:27:16.526901+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "b26777ae1d1f00e4065c04839b7e8fc774cd943e2ddf4b59dfbd8e36a22708bd",
                "execution_seconds": 2419.265323638916,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-15_dsainet_gsf_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2419.265323638916
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-15T11:28:00.021050+00:00",
            "result": {
              "artifact_manifest_sha256": "87e720539edb38dae66b734dad5ba82247b269b24868771fa0bda793f590b720",
              "contract_sha256": "b26777ae1d1f00e4065c04839b7e8fc774cd943e2ddf4b59dfbd8e36a22708bd",
              "run_id": "2026-09-15_dsainet_gsf_v0_1_repair2-full-w1",
              "transaction_id": "2026-09-15_dsainet_gsf_v0_1_repair2-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "PROMISING_INCOMPLETE",
        "reason": "positive average exists but complete formal stability/control gates do not all pass",
        "round_id": "dsainet-r01-cmcr-v0.1-recovery5"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsainet-r01-cmcr-v0.1-recovery5_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsainet-r01-cmcr-v0.1-recovery5",
      "round_id": "dsainet-r01-cmcr-v0.1-recovery5",
      "run": {
        "bundle_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 8,
        "estimated_training_hours": 3.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 90,
        "recorded_at": "2026-09-16T16:46:12.750352+00:00",
        "recovery_of": "2026-09-16_dsainet_cmcr_v0_1_recovery4-full-w1",
        "round_id": "dsainet-r01-cmcr-v0.1-recovery5",
        "run_prefix": "2026-09-17_dsainet_cmcr_v0_1_recovery5",
        "runtime_estimate_basis": "recovery4 measured40-63 epochs in41min; shared throughput uncertainty",
        "source_results_from": "2026-09-16_dsainet_cmcr_v0_1_repair3-full-w1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-16T16:57:50.401663+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-16T16:57:51.346655+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T16:58:03.152753+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8df3b225e96f5f4f758d4a3589251207adaf76da657688ac1bcb69af0c4d1b3c",
                "execution_seconds": 9.894960641860962,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
                "transaction_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9.894960641860962
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T18:02:23.251172+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8df3b225e96f5f4f758d4a3589251207adaf76da657688ac1bcb69af0c4d1b3c",
                "execution_seconds": 3870.0863337516785,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
                "transaction_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3870.0863337516785
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-16T18:35:18.003825+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8df3b225e96f5f4f758d4a3589251207adaf76da657688ac1bcb69af0c4d1b3c",
                "execution_seconds": 5302.678716421127,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
                "transaction_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5302.678716421127
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-16T18:40:53.716749+00:00",
            "result": {
              "artifact_manifest_sha256": "d2c09e44c7cb51121eb66184d3dd0cdcb9a9a1444506d75debaaeff3f45da2ac",
              "contract_sha256": "8df3b225e96f5f4f758d4a3589251207adaf76da657688ac1bcb69af0c4d1b3c",
              "run_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-full-w1",
              "transaction_id": "2026-09-17_dsainet_cmcr_v0_1_recovery5-tx",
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
        "round_id": "dsa-ds01-v0.1-repair5"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-ds01-v0.1-repair5_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-ds01-v0.1-repair5",
      "round_id": "dsa-ds01-v0.1-repair5",
      "run": {
        "bundle_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.222,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 58,
        "recorded_at": "2026-09-19T17:08:57.789130+00:00",
        "round_id": "dsa-ds01-v0.1-repair5",
        "run_prefix": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-19T17:09:43.124737+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-19T17:09:44.509831+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T17:09:54.199887+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "51578ec200bd5fdc120032f523c49b815465be23fd2a600fa6e28edd57008e85",
                "execution_seconds": 2.4519453048706055,
                "queue_seconds": 5.67011570930481,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1",
                "transaction_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-tx",
                "waiting_for_resources": true,
                "wall_seconds": 8.122061014175415
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-19T17:45:42.899602+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "51578ec200bd5fdc120032f523c49b815465be23fd2a600fa6e28edd57008e85",
                "execution_seconds": 1527.550166130066,
                "queue_seconds": 629.1784009933472,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-full-w1",
                "transaction_id": "2026-09-19_dsainet_dsa_ds01_v0_1_repair5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2156.728567123413
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "overall paired delta is below the frozen minimum meaningful effect",
        "round_id": "dsa-pcr-v0.2-capacity1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-pcr-v0.2-capacity1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-pcr-v0.2-capacity1",
      "round_id": "dsa-pcr-v0.2-capacity1",
      "run": {
        "bundle_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 18,
        "recorded_at": "2026-09-21T07:40:20.905087+00:00",
        "round_id": "dsa-pcr-v0.2-capacity1",
        "run_prefix": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-21T07:40:53.851880+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-21T07:40:54.800759+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-21T07:41:40.414333+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8899c7ab9258e0a5d951a2c7f271557a5b0ce78a841372eee2f16c2b9e407aca",
                "execution_seconds": 5.047812223434448,
                "queue_seconds": 39.6263632774353,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
                "transaction_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 44.67417550086975
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-21T09:48:02.641798+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8899c7ab9258e0a5d951a2c7f271557a5b0ce78a841372eee2f16c2b9e407aca",
                "execution_seconds": 6625.253738641739,
                "queue_seconds": 130.72524428367615,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
                "transaction_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6755.978982925415
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-21T09:49:52.016944+00:00",
            "result": {
              "artifact_manifest_sha256": "940e84cfc7ace315eaa1555277fa2f45775de5189a79712c5c3fa6731e4fd67e",
              "contract_sha256": "8899c7ab9258e0a5d951a2c7f271557a5b0ce78a841372eee2f16c2b9e407aca",
              "run_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-full-w1",
              "transaction_id": "2026-09-21_dsainet_dsa_pcr_v0_2_capacity1-tx",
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
        "leave_one_out_role": "descriptive_only",
        "reason": "at least one necessary frozen structural-utility gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-kshape-v0.1-repair5"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-kshape-v0.1-repair5_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-kshape-v0.1-repair5",
      "round_id": "dsa-kshape-v0.1-repair5",
      "run": {
        "bundle_id": "2026-09-22_dsainet_kshape_v0_1-repair5-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 5.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 90,
        "recorded_at": "2026-09-22T06:36:23.250015+00:00",
        "round_id": "dsa-kshape-v0.1-repair5",
        "run_prefix": "2026-09-22_dsainet_kshape_v0_1-repair5",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-22T06:36:40.872059+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-22T06:36:41.868988+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T06:36:55.312256+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bbdff55c974acd51e65938eba4589d13d0a704530a5e2de28ad9f5cd4c208a9d",
                "execution_seconds": 11.51266622543335,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
                "transaction_id": "2026-09-22_dsainet_kshape_v0_1-repair5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11.51266622543335
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T06:38:21.315852+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bbdff55c974acd51e65938eba4589d13d0a704530a5e2de28ad9f5cd4c208a9d",
                "execution_seconds": 50.99413013458252,
                "queue_seconds": 46.518431663513184,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
                "transaction_id": "2026-09-22_dsainet_kshape_v0_1-repair5-tx",
                "waiting_for_resources": true,
                "wall_seconds": 97.5125617980957
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T08:27:16.395781+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bbdff55c974acd51e65938eba4589d13d0a704530a5e2de28ad9f5cd4c208a9d",
                "execution_seconds": 3429.890813589096,
                "queue_seconds": 3200.3340656757355,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
                "transaction_id": "2026-09-22_dsainet_kshape_v0_1-repair5-tx",
                "waiting_for_resources": true,
                "wall_seconds": 6630.2248792648315
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T08:39:40.584670+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bbdff55c974acd51e65938eba4589d13d0a704530a5e2de28ad9f5cd4c208a9d",
                "execution_seconds": 3633.9160237312317,
                "queue_seconds": 3687.4751822948456,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
                "transaction_id": "2026-09-22_dsainet_kshape_v0_1-repair5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 7321.391206026077
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-22T08:41:45.869087+00:00",
            "result": {
              "artifact_manifest_sha256": "823146ee33be8190a80a4de07574269957aa428498d2b57ab43cee7a7d4e8eb6",
              "contract_sha256": "bbdff55c974acd51e65938eba4589d13d0a704530a5e2de28ad9f5cd4c208a9d",
              "run_id": "2026-09-22_dsainet_kshape_v0_1-repair5-full-w1",
              "transaction_id": "2026-09-22_dsainet_kshape_v0_1-repair5-tx",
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
        "leave_one_out_role": "descriptive_only",
        "reason": "at least one necessary frozen structural-utility gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-pmt-v0.1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-pmt-v0.1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-pmt-v0.1",
      "round_id": "dsa-pmt-v0.1",
      "run": {
        "bundle_id": "2026-09-22_dsainet_pmt_v0_1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 5.278,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-22T09:45:42.602388+00:00",
        "round_id": "dsa-pmt-v0.1",
        "run_prefix": "2026-09-22_dsainet_pmt_v0_1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-22T09:46:24.667020+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-22T09:46:25.622753+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T09:46:46.718051+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 4.268972396850586,
                "queue_seconds": 15.503418207168579,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 19.772390604019165
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T14:07:02.532487+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 15222.809131622314,
                "queue_seconds": 413.15417098999023,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15635.963302612305
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T15:18:05.880705+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 19486.357476234436,
                "queue_seconds": 413.15417098999023,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19899.511647224426
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T16:04:11.700784+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 20256.631934404373,
                "queue_seconds": 413.15417098999023,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20669.786105394363
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T16:21:14.518852+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 23275.087996006012,
                "queue_seconds": 413.15417098999023,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 23688.242166996002
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-22T17:12:14.874187+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 25291.457270383835,
                "queue_seconds": 1457.215149641037,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 26748.672420024872
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T06:18:15.519378+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 29833.432159423828,
                "queue_seconds": 4573.529294252396,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 34406.961453676224
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T06:29:20.375697+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "screen",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 69958.36546278,
                "queue_seconds": 4617.012099981308,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 74575.3775627613
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T07:59:41.239674+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
                "execution_seconds": 70174.897772789,
                "queue_seconds": 4748.012846469879,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
                "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 74922.91061925888
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-23T08:07:25.266426+00:00",
            "result": {
              "artifact_manifest_sha256": "8a0e589832bf0fc542f3c82dcc330a40a2b751d5c4d44fb69c5bb5ba96dc6493",
              "contract_sha256": "13b79ee18ee0f9e7da8cb136253b1942f1af2cb7d8b0fb1c61176de6ecc91f56",
              "run_id": "2026-09-22_dsainet_pmt_v0_1-full-w1",
              "transaction_id": "2026-09-22_dsainet_pmt_v0_1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "DIAGNOSTIC_SUPPORT",
        "native_complementarity_use": "not_identified",
        "original_PMT_decision": "NO_SIGNAL",
        "reason": "Frozen G1/G2, harm and null gates; G3 mismatch sensitivity is descriptive only.",
        "round_id": "dsa-aec-v0.1-repair1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-aec-v0.1-repair1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-aec-v0.1-repair1",
      "round_id": "dsa-aec-v0.1-repair1",
      "run": {
        "bundle_id": "2026-09-23_dsainet_aec_v0_1_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.278,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 77,
        "recorded_at": "2026-09-23T13:53:44.621659+00:00",
        "round_id": "dsa-aec-v0.1-repair1",
        "run_prefix": "2026-09-23_dsainet_aec_v0_1_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-23T13:54:13.329693+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-23T13:54:14.643830+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T13:54:43.431022+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b52f4539273532e60293780fea8078c105541df022dd0ce5d56ecf030b8ed240",
                "execution_seconds": 26.98558235168457,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-23_dsainet_aec_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 26.98558235168457
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T15:41:16.780861+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b52f4539273532e60293780fea8078c105541df022dd0ce5d56ecf030b8ed240",
                "execution_seconds": 6420.553535461426,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-23_dsainet_aec_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6420.553535461426
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T16:17:08.634687+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b52f4539273532e60293780fea8078c105541df022dd0ce5d56ecf030b8ed240",
                "execution_seconds": 8572.487836837769,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-23_dsainet_aec_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8572.487836837769
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-23T16:42:24.487895+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "b52f4539273532e60293780fea8078c105541df022dd0ce5d56ecf030b8ed240",
                "execution_seconds": 8693.781769514084,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
                "transaction_id": "2026-09-23_dsainet_aec_v0_1_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8693.781769514084
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-23T16:50:53.168181+00:00",
            "result": {
              "artifact_manifest_sha256": "7ebf33f164910becff0d015122629e7d3cc2cb71b3b568080df17971ae11d0d2",
              "contract_sha256": "b52f4539273532e60293780fea8078c105541df022dd0ce5d56ecf030b8ed240",
              "run_id": "2026-09-23_dsainet_aec_v0_1_repair1-full-w1",
              "transaction_id": "2026-09-23_dsainet_aec_v0_1_repair1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "native_tail_use": "not_identified",
        "original_PMT_decision": "NO_SIGNAL",
        "reason": "FUT G1/G2, harm and null gates under the frozen representation-tail protocol.",
        "round_id": "dsa-fut-v0.1-repair5"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-fut-v0.1-repair5_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-fut-v0.1-repair5",
      "round_id": "dsa-fut-v0.1-repair5",
      "run": {
        "bundle_id": "2026-09-25_dsainet_fut_v0_1_repair5-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.097,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 433,
        "recorded_at": "2026-09-25T02:28:04.035241+00:00",
        "round_id": "dsa-fut-v0.1-repair5",
        "run_prefix": "2026-09-25_dsainet_fut_v0_1_repair5",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-25T02:28:44.490371+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-25T02:28:46.893556+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T02:29:03.771093+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "adcf3d2865f994d278ae8b43b51a64bf93b19bf5606684c9fc7ebcaa86824535",
                "execution_seconds": 11.175865173339844,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
                "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11.175865173339844
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T02:30:28.950014+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "precheck",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "adcf3d2865f994d278ae8b43b51a64bf93b19bf5606684c9fc7ebcaa86824535",
                "execution_seconds": 96.35666918754578,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
                "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 96.35666918754578
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T04:11:11.490815+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "adcf3d2865f994d278ae8b43b51a64bf93b19bf5606684c9fc7ebcaa86824535",
                "execution_seconds": 1428.861643075943,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
                "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1428.861643075943
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-25T04:16:41.306277+00:00",
            "result": {
              "artifact_manifest_sha256": "5ec5bdeba4e9bad8dc3dc0bd218f4dbb5943b33e50b8b133378f6621d4d55592",
              "contract_sha256": "adcf3d2865f994d278ae8b43b51a64bf93b19bf5606684c9fc7ebcaa86824535",
              "run_id": "2026-09-25_dsainet_fut_v0_1_repair5-full-w1",
              "transaction_id": "2026-09-25_dsainet_fut_v0_1_repair5-tx",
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
        "failed_comparisons": [
          "C0-B0",
          "C0-S0",
          "C0-N0"
        ],
        "incomplete_reason": null,
        "leave_one_out_role": "required_gate_and_report",
        "namespace": "ael",
        "negative_objects_stopped": {
          "C0-B0": "stopped_negative_gate",
          "C0-N0": "stopped_negative_gate",
          "C0-S0": "stopped_negative_gate"
        },
        "reason": "H1 necessary gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-ael-v0.1-repair2"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-ael-v0.1-repair2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-ael-v0.1-repair2",
      "round_id": "dsa-ael-v0.1-repair2",
      "run": {
        "bundle_id": "2026-09-25_dsainet_ael_v0_1_repair2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 14.846,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-25T13:49:23.389700+00:00",
        "round_id": "dsa-ael-v0.1-repair2",
        "run_prefix": "2026-09-25_dsainet_ael_v0_1_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-25T13:52:22.825365+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-25T13:52:25.364379+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T13:53:03.843675+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de788fc7475ddffe13ffc4f3e743f350f686d6bed23ff45fe0bcf59bfffa56b4",
                "execution_seconds": 37.03207540512085,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-25_dsainet_ael_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 37.03207540512085
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-25T14:53:27.444185+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "de788fc7475ddffe13ffc4f3e743f350f686d6bed23ff45fe0bcf59bfffa56b4",
                "execution_seconds": 1647.8014013767242,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-25_dsainet_ael_v0_1_repair2-full-w1",
                "transaction_id": "2026-09-25_dsainet_ael_v0_1_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1647.8014013767242
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "capacity_caveat": true,
        "claim_status": "no_paper_claim",
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "leave_one_out_role": "primary_required_gate",
        "namespace": "bsu",
        "reason": "both constituent-retention gates required; secondary descriptive only",
        "research_qualification": "INSUFFICIENT_DUAL_RETENTION_SUPPORT",
        "round_id": "dsa-bsu-v0.1-repair3"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-bsu-v0.1-repair3_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-bsu-v0.1-repair3",
      "round_id": "dsa-bsu-v0.1-repair3",
      "run": {
        "bundle_id": "2026-09-27_dsainet_bsu_v0_1_repair3-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.654,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 76,
        "recorded_at": "2026-09-27T02:40:18.526477+00:00",
        "round_id": "dsa-bsu-v0.1-repair3",
        "run_prefix": "2026-09-27_dsainet_bsu_v0_1_repair3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-27T02:41:16.644690+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-27T02:41:19.790665+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T02:41:35.315532+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "91d73e6fa7bd01b64af1ea72ff67ae70d2aaef6370077e90dd122befe8b43016",
                "execution_seconds": 13.82350468635559,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
                "transaction_id": "2026-09-27_dsainet_bsu_v0_1_repair3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.82350468635559
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-27T07:55:46.546087+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "91d73e6fa7bd01b64af1ea72ff67ae70d2aaef6370077e90dd122befe8b43016",
                "execution_seconds": 228.4847333431244,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
                "transaction_id": "2026-09-27_dsainet_bsu_v0_1_repair3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 228.4847333431244
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-27T08:13:20.061798+00:00",
            "result": {
              "artifact_manifest_sha256": "24b839c72149c48e879cc48f4a5ab1d3138fa52f0f75a8cfb1ba3a67174ae5fb",
              "contract_sha256": "91d73e6fa7bd01b64af1ea72ff67ae70d2aaef6370077e90dd122befe8b43016",
              "run_id": "2026-09-27_dsainet_bsu_v0_1_repair3-full-w1",
              "transaction_id": "2026-09-27_dsainet_bsu_v0_1_repair3-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "failed_comparisons": [
          "G_C",
          "I"
        ],
        "interpretation_boundary": "architecture-conditional, exposed-source diagnostic screen",
        "leave_one_out_role": "required_gate_and_report",
        "namespace": "ces",
        "negative_objects_stopped": {
          "G_C": "stopped_negative_gate",
          "I": "stopped_negative_gate"
        },
        "reason": "one or more necessary CES diagnostic gates failed",
        "research_qualification": "INSUFFICIENT_DIAGNOSTIC_SUPPORT",
        "round_id": "dsa-ces-v0.1-repair3"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-ces-v0.1-repair3_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-ces-v0.1-repair3",
      "round_id": "dsa-ces-v0.1-repair3",
      "run": {
        "bundle_id": "2026-09-28_dsainet_ces_v0_1_repair3-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.408,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 38,
        "recorded_at": "2026-09-28T07:16:55.507330+00:00",
        "round_id": "dsa-ces-v0.1-repair3",
        "run_prefix": "2026-09-28_dsainet_ces_v0_1_repair3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-28T07:18:25.897071+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-28T07:18:27.847472+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T07:19:11.088179+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "212546ccd97a37119e1767a12aed09bb5ba24429bd5d112608319e16b099725d",
                "execution_seconds": 41.25083613395691,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
                "transaction_id": "2026-09-28_dsainet_ces_v0_1_repair3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 41.25083613395691
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T08:39:16.672472+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "212546ccd97a37119e1767a12aed09bb5ba24429bd5d112608319e16b099725d",
                "execution_seconds": 825.9835786819458,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
                "transaction_id": "2026-09-28_dsainet_ces_v0_1_repair3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 825.9835786819458
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-28T08:57:56.073435+00:00",
            "result": {
              "artifact_manifest_sha256": "80db8802967e0b1dc2f28ffe2082cd3f5860cc89d04a22feaddd104a4559b499",
              "contract_sha256": "212546ccd97a37119e1767a12aed09bb5ba24429bd5d112608319e16b099725d",
              "run_id": "2026-09-28_dsainet_ces_v0_1_repair3-full-w1",
              "transaction_id": "2026-09-28_dsainet_ces_v0_1_repair3-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "EVALUATION_COMPLETE",
        "evaluation_plan": {
          "path": "ai4s/programs/dsainet/research/dsa-pfc-v0.1/EVALUATION_PLAN.yaml",
          "scope_id": "bnci001-p0-b0-five-seed-frozen-replication",
          "sha256": "1e3d821c970a1f836c3f0d6eeeb63e8e28fe876e5ac593ba73e4a3f9dfed6e22"
        },
        "reason": "Complete90 target evaluations,54 new fits,36 reused checkpoints; independent predictions and frozen summary verified. Performance gate is reported separately from completion.",
        "round_id": "dsa-pfc-v0.1-r1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-pfc-v0.1-r1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-pfc-v0.1-r1",
      "round_id": "dsa-pfc-v0.1-r1",
      "run": {
        "bundle_id": "2026-09-28_dsainet_pfc_v0_1_r1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.972,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 92,
        "recorded_at": "2026-09-28T11:21:04.167133+00:00",
        "round_id": "dsa-pfc-v0.1-r1",
        "run_prefix": "2026-09-28_dsainet_pfc_v0_1_r1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-28T11:21:29.189919+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-28T11:22:39.570988+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T11:22:59.650199+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "284b8751b7ed17024ae706cc2dc02de0ba7ab096692da405351fbfb3dabdf8b9",
                "execution_seconds": 7.94434928894043,
                "queue_seconds": 9.6464204788208,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
                "transaction_id": "2026-09-28_dsainet_pfc_v0_1_r1-tx",
                "waiting_for_resources": true,
                "wall_seconds": 17.59076976776123
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-28T16:06:55.522926+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "284b8751b7ed17024ae706cc2dc02de0ba7ab096692da405351fbfb3dabdf8b9",
                "execution_seconds": 8506.143109560013,
                "queue_seconds": 4232.593663692474,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
                "transaction_id": "2026-09-28_dsainet_pfc_v0_1_r1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 12738.736773252487
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-28T16:08:30.602557+00:00",
            "result": {
              "artifact_manifest_sha256": "c8cb637502c03e8b79666e8e0f165de640b122eecb82638afeeec19ef62f2e5e",
              "contract_sha256": "284b8751b7ed17024ae706cc2dc02de0ba7ab096692da405351fbfb3dabdf8b9",
              "run_id": "2026-09-28_dsainet_pfc_v0_1_r1-full-w1",
              "transaction_id": "2026-09-28_dsainet_pfc_v0_1_r1-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_release": false,
        "decision": "MIXED_UNCONFIRMED",
        "reason": "Complete verified factorial analysis; no stable attribution or positive replacement interaction under all applicable frozen gates; retain historical P0 candidate.",
        "recorded_at": "2026-09-30T04:36:39.133007+00:00",
        "round_id": "dsa-sid-v0.1-repair1b",
        "scientific_completion": true
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-sid-v0.1-repair1/DECISION.json",
      "evidence_id": "AI4S-DSAINET-dsa-sid-v0.1-repair1b",
      "round_id": "dsa-sid-v0.1-repair1b",
      "run": {
        "bundle_id": "2026-09-30_dsainet_sid_v0_1_repair1b-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 253,
        "recorded_at": "2026-09-30T04:19:36.159334+00:00",
        "round_id": "dsa-sid-v0.1-repair1b",
        "run_prefix": "2026-09-30_dsainet_sid_v0_1_repair1b",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-30T04:19:52.589431+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-30T04:20:42.194796+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-30T04:21:00.034838+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "preflight",
              "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "eebd3c51465bdd1d21ebabbd693128a001b10483ece7202286f611f9e775dedf",
                "execution_seconds": 15.860194206237793,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1",
                "transaction_id": "2026-09-30_dsainet_sid_v0_1_repair1b-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.860194206237793
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-30T04:23:11.315287+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "eebd3c51465bdd1d21ebabbd693128a001b10483ece7202286f611f9e775dedf",
                "execution_seconds": 129.94760656356812,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1",
                "transaction_id": "2026-09-30_dsainet_sid_v0_1_repair1b-tx",
                "waiting_for_resources": false,
                "wall_seconds": 129.94760656356812
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-09-30T04:25:29.200495+00:00",
            "result": {
              "artifact_manifest_sha256": "ba38b7fdeff45217ccf77177684fae5d5292be724f570144727baf4d254a7a00",
              "contract_sha256": "eebd3c51465bdd1d21ebabbd693128a001b10483ece7202286f611f9e775dedf",
              "run_id": "2026-09-30_dsainet_sid_v0_1_repair1b-full-w1",
              "transaction_id": "2026-09-30_dsainet_sid_v0_1_repair1b-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "EVALUATION_COMPLETE",
        "evaluation_plan": {
          "path": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-repair3/EVALUATION_PLAN_SPLIT.yaml",
          "scope_id": "physionet-all-subjects-five-seed-loso",
          "sha256": "f28af045ea76b1059713ecca3416386652d6ee1af2548d4b00d8c86de35634d1"
        },
        "reason": "Complete PhysioNet1090 target evaluations and545 paired cells; original-runtime frozen prediction replay passed.",
        "round_id": "dsa-pfc-xds-v0.1-physionet-target-resume16"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-target-resume16_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-pfc-xds-v0.1-physionet-target-resume16",
      "round_id": "dsa-pfc-xds-v0.1-physionet-target-resume16",
      "run": {
        "bundle_id": "2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16-bundle",
        "contract_metadata": "ai4s/programs/dsainet/research/dsa-pfc-xds-v0.1-physionet-target-resume16/REMOTE_CONTRACT.json",
        "contract_sha256": "11552934fda76a12fb4c4aa281733914f6dd84de4b478ff4c19105f1461024ca",
        "dispatch_status": "REMOTE_EVALUATIONS_COMPLETE_CLOSURE_PENDING",
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "latest_observation": {
          "closure_files": [
            "performance_summary.json"
          ],
          "dispatch": {
            "added_budget_seconds": 0,
            "automatic_training_retries": 0,
            "contract_sha256": "11552934fda76a12fb4c4aa281733914f6dd84de4b478ff4c19105f1461024ca",
            "fit_commitment_mib": 2048,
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
            "new_technical_fits": 0,
            "pid": "[REDACTED_MACHINE]",
            "public_reserve_mib": 0,
            "remaining_execution_seconds": 12641,
            "remaining_formal_fits": 0,
            "remaining_target_evaluations": 3,
            "reused_formal_fits": 1090,
            "reused_target_evaluations": 1087,
            "run_id": "2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16-full-w1",
            "status": "SUBMITTED_NOT_YET_VERIFIED"
          },
          "fit_complete": 1090,
          "nodes": {
            "full": {
              "status": "RUNNING"
            },
            "smoke": {
              "status": "PASS"
            }
          },
          "query_time": "2026-10-08T21:03:03.497699+08:00",
          "remaining_execution_hours": 3.395971520675553,
          "scheduler": {
            "completed": 3,
            "failed": 0,
            "pending": 0,
            "running": 0,
            "updated_at": "2026-10-08T13:01:52.493887+00:00"
          },
          "scientific_intake": false,
          "tail_callback_reports": [
            {
              "callback_completed_under_lock": true,
              "commitment_mib": 2048,
              "gpu": 4,
              "peer_pending_mib": 881,
              "required_mib": 2778,
              "status": "READY",
              "task_id": "physionet_P0_s1_t86",
              "wait_seconds": 12.68988761678338
            },
            {
              "callback_completed_under_lock": true,
              "commitment_mib": 2048,
              "gpu": 4,
              "peer_pending_mib": 0,
              "required_mib": 1897,
              "status": "READY",
              "task_id": "physionet_P0_s2_t86",
              "wait_seconds": 0.23641838133335114
            },
            {
              "callback_completed_under_lock": true,
              "commitment_mib": 2048,
              "gpu": 4,
              "peer_pending_mib": 791,
              "required_mib": 2688,
              "status": "READY",
              "task_id": "physionet_P0_s3_t86",
              "wait_seconds": 6.4072143994271755
            }
          ],
          "target_closed_total": 1090,
          "target_receipts": 1090
        },
        "planned_units": 1090,
        "remaining_formal_fits_at_launch": 0,
        "remaining_target_evaluations_at_launch": 3,
        "reused_formal_fits": 1090,
        "reused_target_evaluations": 1087,
        "round_id": "dsa-pfc-xds-v0.1-physionet-target-resume16",
        "run_id": "2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16-full-w1",
        "run_prefix": "2026-10-08_dsainet_pfc_xds_v0_1_physionet_target_resume16",
        "scientific_intake": false
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "failed_comparisons": [
          "P0-B0",
          "P0-S0",
          "P0-N0"
        ],
        "incomplete_reason": null,
        "leave_one_out_role": "descriptive_only",
        "namespace": "rns",
        "negative_objects_stopped": {
          "P0-B0": "stopped_negative_utility_gate",
          "P0-S0": "stopped_negative_utility_gate"
        },
        "reason": "native utility or risk gate failed",
        "research_qualification": "NO_SIGNAL",
        "round_id": "dsa-rns-v0.1-audit-resume2"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-rns-v0.1-audit-resume2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-rns-v0.1-audit-resume2",
      "round_id": "dsa-rns-v0.1-audit-resume2",
      "run": {
        "bundle_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.523,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-10-11T05:26:51.512570+00:00",
        "round_id": "dsa-rns-v0.1-audit-resume2",
        "run_prefix": "2026-10-11_dsainet_rns_v0_1_audit_resume2",
        "transaction_operations": [
          {
            "operation": "launch",
            "recorded_at": "2026-10-11T05:29:14.756270+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-11T05:29:25.579656+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "94e987737a5edf497afb693900f20b107d3da495af456ed7ee1ea843fffc0cfd",
                "execution_seconds": 8.285282135009766,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
                "transaction_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.285282135009766
              }
            }
          },
          {
            "observation_host": "[REDACTED_MACHINE]",
            "operation": "probe",
            "recorded_at": "2026-10-11T05:29:28.732052+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "contract_sha256": "94e987737a5edf497afb693900f20b107d3da495af456ed7ee1ea843fffc0cfd",
              "node_id": "screen",
              "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
              "status": "RUNNING",
              "transaction_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-tx"
            },
            "source": "ai4s/programs/dsainet/research/dsa-rns-v0.1-audit-resume2/LATEST_STATUS_SNAPSHOT.json"
          },
          {
            "observation_host": "[REDACTED_MACHINE]",
            "operation": "probe",
            "recorded_at": "2026-10-11T05:30:14.310565+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "contract_sha256": "94e987737a5edf497afb693900f20b107d3da495af456ed7ee1ea843fffc0cfd",
              "node_id": "screen",
              "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
              "status": "RUNNING",
              "transaction_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-tx"
            },
            "source": "ai4s/programs/dsainet/research/dsa-rns-v0.1-audit-resume2/LATEST_STATUS_SNAPSHOT.json"
          },
          {
            "observation_host": "[REDACTED_MACHINE]",
            "operation": "probe",
            "recorded_at": "2026-10-11T09:44:01.293447+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "contract_sha256": "94e987737a5edf497afb693900f20b107d3da495af456ed7ee1ea843fffc0cfd",
              "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "transaction_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-tx"
            },
            "source": "ai4s/programs/dsainet/research/dsa-rns-v0.1-audit-resume2/LATEST_STATUS_SNAPSHOT.json"
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-11T09:48:27.481820+00:00",
            "result": {
              "artifact_manifest_sha256": "f7bf368f6547f3c47593c41e6cf6d533dc8ce3a08854b7b3d309b8e7ac6fb7bd",
              "contract_sha256": "94e987737a5edf497afb693900f20b107d3da495af456ed7ee1ea843fffc0cfd",
              "run_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-full-w1",
              "transaction_id": "2026-10-11_dsainet_rns_v0_1_audit_resume2-tx",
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
        "failed_comparisons": [
          "P0-B0",
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "incomplete_reason": null,
        "leave_one_out_role": "descriptive_only",
        "namespace": "cru",
        "negative_objects_stopped": {
          "P0-B0": "stopped_negative_utility_gate"
        },
        "next_design": null,
        "reason": "native utility or subject risk gate failed",
        "research_qualification": "NO_SIGNAL",
        "risk_failed_comparisons": [],
        "round_id": "dsa-cru-v0.1-resume2",
        "stopped": true,
        "target_evaluation": false
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-cru-v0.1-resume2_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-cru-v0.1-resume2",
      "round_id": "dsa-cru-v0.1-resume2",
      "run": {
        "bundle_id": "2026-10-12_dsainet_cru_v0_1_resume2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 5.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-10-12T05:01:17.502754+00:00",
        "round_id": "dsa-cru-v0.1-resume2",
        "run_prefix": "2026-10-12_dsainet_cru_v0_1_resume2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-12T05:02:06.971294+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-12T05:02:09.392758+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-12T05:02:23.221375+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3d65adbe7cf3ec041667de1697643ad61e0db780ce5128fd99612efd606c2503",
                "execution_seconds": 8.212976217269897,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
                "transaction_id": "2026-10-12_dsainet_cru_v0_1_resume2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.212976217269897
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-12T05:03:32.927005+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3d65adbe7cf3ec041667de1697643ad61e0db780ce5128fd99612efd606c2503",
                "execution_seconds": 52.327181577682495,
                "queue_seconds": 25.58627438545227,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
                "transaction_id": "2026-10-12_dsainet_cru_v0_1_resume2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 77.91345596313477
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-12T06:49:29.647959+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3d65adbe7cf3ec041667de1697643ad61e0db780ce5128fd99612efd606c2503",
                "execution_seconds": 3127.4310269355774,
                "queue_seconds": 493.1737926006317,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
                "transaction_id": "2026-10-12_dsainet_cru_v0_1_resume2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3620.604819536209
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-12T06:53:53.607653+00:00",
            "result": {
              "artifact_manifest_sha256": "bee25c53764d87c8234d9771f25c8489f680fce728a726a0ca85f22fa6f27798",
              "contract_sha256": "3d65adbe7cf3ec041667de1697643ad61e0db780ce5128fd99612efd606c2503",
              "run_id": "2026-10-12_dsainet_cru_v0_1_resume2-full-w1",
              "transaction_id": "2026-10-12_dsainet_cru_v0_1_resume2-tx",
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
        "failed_comparisons": [
          "P0-B0",
          "P0-S0",
          "P0-N0"
        ],
        "namespace": "rcd",
        "next_run_automatic": false,
        "primary_comparison": "P0-B0",
        "research_qualification": "NO_SIGNAL",
        "risk_failed_subjects": [
          2,
          4,
          5,
          7
        ],
        "round_id": "dsa-rcd-v0.1-resume3",
        "stopped": true,
        "target_evaluation": false
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-rcd-v0.1-resume3_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-rcd-v0.1-resume3",
      "round_id": "dsa-rcd-v0.1-resume3",
      "run": {
        "bundle_id": "2026-10-14_dsainet_rcd_v0_1_resume3-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 76,
        "recorded_at": "2026-10-14T13:59:46.876332+00:00",
        "round_id": "dsa-rcd-v0.1-resume3",
        "run_prefix": "2026-10-14_dsainet_rcd_v0_1_resume3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-14T14:00:30.497874+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-14_dsainet_rcd_v0_1_resume3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-14T14:00:33.548502+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-14_dsainet_rcd_v0_1_resume3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-14T14:01:05.096336+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-14_dsainet_rcd_v0_1_resume3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "155e3f431195919625e8c652193190fccde90fbd188d47c15a7a38bb49f47950",
                "execution_seconds": 24.976973056793213,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-14_dsainet_rcd_v0_1_resume3-full-w1",
                "transaction_id": "2026-10-14_dsainet_rcd_v0_1_resume3-tx",
                "waiting_for_resources": false,
                "wall_seconds": 24.976973056793213
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-15T04:46:46.962790+00:00",
            "result": {
              "artifact_manifest_sha256": "8538e3fc4a273cf307b19377a58e139f4dfcf978bf51823d82d2fe2e3dbd6d4a",
              "contract_sha256": "155e3f431195919625e8c652193190fccde90fbd188d47c15a7a38bb49f47950",
              "run_id": "2026-10-14_dsainet_rcd_v0_1_resume3-full-w1",
              "transaction_id": "2026-10-14_dsainet_rcd_v0_1_resume3-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "decision": "NO_SIGNAL",
        "reason": "classified by frozen DSA-ORD Stage-A analyzer gates",
        "round_id": "dsa-ord-v0.1-stageA-repair6"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-ord-v0.1-stageA-repair6_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-ord-v0.1-stageA-repair6",
      "round_id": "dsa-ord-v0.1-stageA-repair6",
      "run": {
        "bundle_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "formal_audits_to_run": 1,
        "formal_fits_to_run": 0,
        "planned_units": 57,
        "recorded_at": "2026-10-17T11:30:12.478685+00:00",
        "repair_kind": "completed_audit_recovery",
        "replaces_failed_run": "2026-10-17_dsainet_ord_v0_1_stageA_repair5-full-w1",
        "reused_formal_audits": 53,
        "reused_formal_fits": 54,
        "round_id": "dsa-ord-v0.1-stageA-repair6",
        "run_prefix": "2026-10-17_dsainet_ord_v0_1_stageA_repair6",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-17T11:30:49.825115+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "remote_verified_files": 2187,
              "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
              "transport": "exclusive_verified_source_copy_and_delta"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-17T11:31:07.278414+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-17T11:32:22.634271+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f717c81959be42ded8d6364a397bb7257694de99c232807767c6fbf4b501bcac",
                "execution_seconds": 59.43681073188782,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
                "transaction_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.43681073188782
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-17T11:33:45.724349+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f717c81959be42ded8d6364a397bb7257694de99c232807767c6fbf4b501bcac",
                "execution_seconds": 73.49517369270325,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
                "transaction_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-tx",
                "waiting_for_resources": false,
                "wall_seconds": 73.49517369270325
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-10-17T11:35:00.843180+00:00",
            "result": {
              "artifact_manifest_sha256": "f80e8ec665f31be48f04ad783f128eda3811e68c94cf1ebd24f52b997c2dd939",
              "contract_sha256": "f717c81959be42ded8d6364a397bb7257694de99c232807767c6fbf4b501bcac",
              "run_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-full-w1",
              "transaction_id": "2026-10-17_dsainet_ord_v0_1_stageA_repair6-tx",
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "F_auto_start": false,
        "analysis_input_sha256": "95698d2f7448e3ddcc0ff034a1acc56e2313847328f2ce6ddabeb9f43bbc0f4e",
        "analysis_repair": {
          "manifest": "ai4s/programs/dsainet/research/dsa-nfi-v0.1/analysis_repair/MANIFEST.json",
          "scope": "completion-interface-only; frozen science and raw artifacts unchanged",
          "sha256": "85626b6ce4ba399c34d5e8efa2618904abcd7c1e56648195bde55526553c210d"
        },
        "automatic_follow_up": false,
        "decision": "NFI_D_DIAGNOSTIC_RECORDED",
        "ordered_d_disposition": {
          "F_auto_start": false,
          "classification": "D_ATTRIBUTION_UNRESOLVED_METRIC_OR_SEED_CONFLICT",
          "stop_after_D": true,
          "trigger": {
            "contrast": "q",
            "nll_conflict": false,
            "seed_reversal": true
          }
        },
        "role": "diagnostic_observation",
        "round_id": "dsa-nfi-v0.1-D",
        "stop_after_D": true
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-nfi-v0.1-D_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-nfi-v0.1-D",
      "round_id": "dsa-nfi-v0.1-D",
      "run": {
        "bundle_id": "2026-10-17_dsainet_nfi_v0_1_D-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 70.551,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 76,
        "recorded_at": "2026-10-17T12:51:51.301653+00:00",
        "round_id": "dsa-nfi-v0.1-D",
        "run_prefix": "2026-10-17_dsainet_nfi_v0_1_D",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-17T12:52:37.860235+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-17T12:52:40.863270+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-17T12:52:57.019734+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e54ff5968bb342e2a9dc623150c2655d666da1452e166996f622ee9ae2afb9e9",
                "execution_seconds": 13.334602355957031,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
                "transaction_id": "2026-10-17_dsainet_nfi_v0_1_D-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.334602355957031
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-17T12:55:11.941974+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e54ff5968bb342e2a9dc623150c2655d666da1452e166996f622ee9ae2afb9e9",
                "execution_seconds": 148.45320415496826,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
                "transaction_id": "2026-10-17_dsainet_nfi_v0_1_D-tx",
                "waiting_for_resources": false,
                "wall_seconds": 148.45320415496826
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T03:03:44.185210+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "e54ff5968bb342e2a9dc623150c2655d666da1452e166996f622ee9ae2afb9e9",
                "execution_seconds": 8792.122475862503,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-17_dsainet_nfi_v0_1_D-full-w1",
                "transaction_id": "2026-10-17_dsainet_nfi_v0_1_D-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8792.122475862503
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "K_auto_start": false,
        "analysis_input_sha256": "aef044dca837ac6c7d6a4ecac189efbf9203edc21f62bc88b1ebf1b03c89af3e",
        "automatic_follow_up": false,
        "decision": "NFI_Q_DIAGNOSTIC_RECORDED",
        "q_disposition": {
          "continue_worth_verifying": [
            "Q2-Q1"
          ],
          "contrasts": {
            "Q1-Q0": "SMALL_OR_UNSTABLE",
            "Q2-Q1": "CONTINUE_WORTH_VERIFYING",
            "Q3-Q2": "SMALL_OR_UNSTABLE",
            "Q4-Q3": "SMALL_OR_UNSTABLE"
          },
          "diagnostic_only": true,
          "small_or_unstable": [
            "Q1-Q0",
            "Q3-Q2",
            "Q4-Q3"
          ]
        },
        "role": "diagnostic_observation",
        "round_id": "dsa-nfi-v0.2-Q",
        "stop_after_Q": true
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-nfi-v0.2-Q_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-nfi-v0.2-Q",
      "round_id": "dsa-nfi-v0.2-Q",
      "run": {
        "bundle_id": "2026-10-18_dsainet_nfi_v0_2_Q-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 46.427,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 98,
        "recorded_at": "2026-10-18T05:27:59.871279+00:00",
        "round_id": "dsa-nfi-v0.2-Q",
        "run_prefix": "2026-10-18_dsainet_nfi_v0_2_Q",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-18T05:29:06.188952+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-18T05:29:09.445178+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T05:29:30.966161+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e3796326eaad981c97c7a24b95f936849cc42fc3d729cba4f69642db3a43068b",
                "execution_seconds": 18.697433710098267,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1",
                "transaction_id": "2026-10-18_dsainet_nfi_v0_2_Q-tx",
                "waiting_for_resources": false,
                "wall_seconds": 18.697433710098267
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T08:34:53.058788+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "e3796326eaad981c97c7a24b95f936849cc42fc3d729cba4f69642db3a43068b",
                "execution_seconds": 6121.984403133392,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-18_dsainet_nfi_v0_2_Q-full-w1",
                "transaction_id": "2026-10-18_dsainet_nfi_v0_2_Q-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6121.984403133392
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "analysis_input_sha256": "2d2ac38afc3f615e160997d5eec8b7c6c060d58f9255a1bde893c6de12959d70",
        "automatic_follow_up": false,
        "decision": "LC1_SCREEN_RECORDED",
        "lc1_disposition": {
          "automatic_follow_up": false,
          "diagnostic_only": true,
          "exposure_pass": true,
          "functional_direction_consistent": false,
          "lc2_authorized": false,
          "lc2_eligible_for_separate_authorization": false,
          "same_bias_pass": {
            "HH": false,
            "SS": false
          },
          "utility_pass": false
        },
        "lc2_authorized": false,
        "role": "diagnostic_observation",
        "round_id": "dsa-lcb-v0.1-LC1"
      },
      "decision_record": "ai4s/programs/dsainet/research/dsa-lcb-v0.1-LC1_decision.yaml",
      "evidence_id": "AI4S-DSAINET-dsa-lcb-v0.1-LC1",
      "round_id": "dsa-lcb-v0.1-LC1",
      "run": {
        "bundle_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 46.254,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 141,
        "recorded_at": "2026-10-18T11:36:46.316556+00:00",
        "round_id": "dsa-lcb-v0.1-LC1",
        "run_prefix": "2026-10-18_dsainet_lcb_v0_1_LC1r2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-18T11:38:16.606545+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-18T11:38:22.015498+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-18T11:38:43.792449+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-10-18_dsainet_lcb_v0_1_LC1r2-full-w1",
              "status": "RUNNING",
              "timin
```
