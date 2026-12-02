# State 阅读分段 4

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`9a35947775617acba4cb48b62522b338d27a738099b0dac3fe5fafddee3b4b04`。UTF-8 字节范围：[1500000, 1507752) / 1507752。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
eused_fit_count": 6,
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
  "updated_at": "2026-12-02T15:58:25.548255+00:00",
  "v3_follow_up": {
    "decision_record": "ai4s/programs/mvcnet/research/mvcnet-session-covariance-augmentation-001-development-v1_recovery1_decision.yaml",
    "evidence_id": "AI4S-MVCNET-mvcnet-session-covariance-augmentation-001-development-v1-recovery1",
    "next_design": null,
    "reason": "mvcnet_session_covariance_augmentation_001_single_development_round"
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
