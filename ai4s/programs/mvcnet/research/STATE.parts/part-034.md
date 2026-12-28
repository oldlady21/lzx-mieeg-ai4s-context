# State 阅读分段 34

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`183c062a8c9c5a6b4a6bc7554c4adc8e66066216f7a682d968aceb93a354d70a`。UTF-8 字节范围：[16500000, 17000000) / 32496320。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
ction": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
                "execution_seconds": 13764.577672243118,
                "queue_seconds": 237.4659628868103,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
                "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14002.043635129929
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-29T02:41:31.690995+00:00",
            "result": {
              "analysis_receipt_sha256": "dcd5ec6b08fdf0f67825ecaee9da38b52f6c989883c90038ce5047f5a36045da",
              "artifact_manifest_sha256": "f962b33fd393a117a26703c2904c615e07038d6674dd05a2c4d340560b2aa263",
              "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
              "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-tx",
              "transfer_bytes": 1006729,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "DIAGNOSTIC_COMPLETE",
        "next_training_authorized": false,
        "reason": "FROZEN_PAIRED_CE_DIAGNOSTIC_RECOMPUTED_FROM_VERIFIED_INTAKE",
        "round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
        "run_action": "STOP",
        "verified_analysis": {
          "analysis_status": "VERIFIED",
          "binding": {
            "campaign_id": "mvcnet-source-pseudotarget-001-004-20261130",
            "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
            "fresh_repair_tasks": [
              "diag-001-seed4-pseudo6"
            ],
            "independent_recomputation": "all 32 task summaries recomputed from trial labels/logits; 31 reused result files hash-matched the sealed original",
            "n_tasks": 32,
            "outer_subject_scores": 0,
            "protocol_sha256": "fd3fba8d1375d62d2d5ea3603d3b424e4946f7e19733dbf7d5c195398c535bac",
            "reused_source_tasks": 31,
            "round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
            "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
            "schema": "mvcnet-source-pseudotarget-repair2-analysis-v1",
            "source_capture_sha256": "40a4dd5beffd919c04d0c3f8f23d2e7013ec01f72833efecb6aa1cdd57b835f7",
            "source_contract_sha256": "6ded71a5a30a0eba32d3b3c86bd9b59c909c254c311c48ffb7318bc1ba21577b",
            "source_preservation_manifest_sha256": "2145342291a118fbf2814504c9f66d9b2bc6116d16d7278354bfddedc0f7afa0",
            "source_run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_r1-full-w1",
            "source_technical_seal_sha256": "c5d7b7d3572b3283b63854d1a7f2501855ad4a679275a8ba13a9014a612caf1b",
            "task_evidence_hashes": {
              "diag-001-seed0-pseudo1": "2d253e00d402be28edf7b5c22fa3c11364d5f1fa325262be227c7322220a6e1d",
              "diag-001-seed0-pseudo2": "cfb1875bacdbc3c5f6816b4f1ea73866be6fe1bb7a731a67fa536e96a63b98de",
              "diag-001-seed0-pseudo3": "32a3aaf8a62700076c7e99bb598ddc0136a3c7b3bd72a77beaca1ed25f6fb337",
              "diag-001-seed0-pseudo4": "0d92fd2813ec78651aa190f9f8357ed9ecf0ab30f91c70edfd3cc6df71dafd1a",
              "diag-001-seed0-pseudo5": "094d720fc573ca25cdef017b81d9e4eca8f87644b050f19ff2ca45681610e18a",
              "diag-001-seed0-pseudo6": "a0904bfa9a7dbb6ffcb0788a6829b39696eb26e8802ad0445219f45c211f41cf",
              "diag-001-seed0-pseudo7": "930f424a186a1524abade16c74f447077c4312f8b9d23ab610902a7199df4979",
              "diag-001-seed0-pseudo8": "833c1485b430a529cfc4875695773cb1fcebda89ea45217022ed1f0bee6afc21",
              "diag-001-seed4-pseudo1": "4d09b150f52a4d3e48f768f1f6e975e8ef91a020d8f7e49f88cba2eb76208555",
              "diag-001-seed4-pseudo2": "93a96a9bfea7c71ce6bbc9ee0dc202b2bfc5f2741ded6460606ca9e2ab001666",
              "diag-001-seed4-pseudo3": "42ad83ba1162a0b6f6938d53f57789f3c16b8275bcb2a42d756723c87c96be4e",
              "diag-001-seed4-pseudo4": "cb1eef17595bfd51bece80d36bea4806524601c0b53239f5cf756757df73310e",
              "diag-001-seed4-pseudo5": "37fd54a1640572301abb630bf815ca5d813de021811d3ec9c98ff2b315307b7c",
              "diag-001-seed4-pseudo6": "4a899d119aafea80908ee37535f9729636a2ad436a3388c1ec0ced19ba34469e",
              "diag-001-seed4-pseudo7": "1afce3fe6cb54606a99009efff2ee92a1eac94b3daaf53b3eabec10afd2c1092",
              "diag-001-seed4-pseudo8": "32ba18bb41223c7e73c2fbfd4080bd1d2d6a2917e82824edeab612956b650141",
              "diag-004-seed0-pseudo1": "cfdb19e263e4821c345113357f9e38528b60b060289558cef0e3bed36b422072",
              "diag-004-seed0-pseudo2": "114e6babbbd0786ca2875e6f9bf4afc3b30396474e17dd8b5ed7972e7e5789c6",
              "diag-004-seed0-pseudo3": "13c1b1a52acb4733426f4d9f37c5ef098fee27f17c39d6fe19346072017a6fae",
              "diag-004-seed0-pseudo4": "977338374c53bab73c5bd3e755de16c260484b34fcaf532ae652452958ae6ec5",
              "diag-004-seed0-pseudo5": "1b4ee58af11ea5814c91c20e09b21a0ec488982be9268e9a4790bc9f15bbf211",
              "diag-004-seed0-pseudo6": "d90b1c124dda84f34eb9f408e0b3e1a53bb15656f9aa2b8e377c07ba2d2f90b5",
              "diag-004-seed0-pseudo7": "3b15004c23fc164be8840cfa9b7e581bf940d9a15d6b24c1b3c6aa40114d4c1a",
              "diag-004-seed0-pseudo8": "5cc51a41d46a4f1a1c51bddcf6fbba0f2d004c649804e07f273afd6d12193c47",
              "diag-004-seed4-pseudo1": "b3a9fcb4840283168665313243204b5ca1b64eabb76e5a71b6fbbb15b02ac1bb",
              "diag-004-seed4-pseudo2": "1676db47402eb90f5148702a7476445209c587999f9246fd201a58cbdfca33f2",
              "diag-004-seed4-pseudo3": "55b4588c53635f14b99b44f93cf4eb1b74e595ab422ae765e5c955c9c1204dff",
              "diag-004-seed4-pseudo4": "d49d38042d47b64e7be3d3ae0dd28eaae39dd5f7380bc4664a0c3530905da788",
              "diag-004-seed4-pseudo5": "9ba8c336b93f181600030a36c23ab945bc4167100e4f82e12c7fa403c2ff31cb",
              "diag-004-seed4-pseudo6": "beb8e4b55c98dd51b029224100d045c86ec07ef760008f5aa36656d617d18cba",
              "diag-004-seed4-pseudo7": "3bba4e1cb2ec69eab2f605298d8e072d87f028e18539e2c1b46b37b28424031e",
              "diag-004-seed4-pseudo8": "14d7ee8b4eb4f4f780a465c5573d6e55b38723368b5f1c7cf951af4d453860f2"
            },
            "task_roster_sha256": "0acf4ba96a1273c9ec757d3a063f2b31d5a6b2103a5a5a148375980c7a010b13",
            "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-tx",
            "verified_prediction_sets": 320
          },
          "limitations": [
            "The original failed Run and its INVALID record remain preserved.",
            "Thirty-one original task result/NPZ pairs were reused byte-identically; only the one failed coordinate was newly executed.",
            "Outer subject 0 was excluded.",
            "Source-train/source-valid rows are historically exposed development evidence.",
            "No deployment decision, independent confirmation, synergy, or paper Claim is supported."
          ],
          "metrics": {
            "contrast_definition": {
              "ratio_F0_vs_P0": {
                "accuracy_change": "candidate accuracy minus reference accuracy",
                "candidate": "F0",
                "ce_improvement": "reference CE minus candidate CE",
                "reference": "P0"
              },
              "ratio_G0_vs_S0": {
                "accuracy_change": "candidate accuracy minus reference accuracy",
                "candidate": "G0",
                "ce_improvement": "reference CE minus candidate CE",
                "reference": "S0"
              },
              "retain_CMC_G0_vs_F0": {
                "accuracy_change": "candidate accuracy minus reference accuracy",
                "candidate": "G0",
                "ce_improvement": "reference CE minus candidate CE",
                "reference": "F0"
              },
              "retain_CMC_S0_vs_P0": {
                "accuracy_change": "candidate accuracy minus reference accuracy",
                "candidate": "S0",
                "ce_improvement": "reference CE minus candidate CE",
                "reference": "P0"
              }
            },
            "datasets": {
              "001": {
                "contrasts": {
                  "ratio_F0_vs_P0": {
                    "mean_accuracy_change": 0.0003797743055555542,
                    "mean_ce_improvement": 4.375913070793491e-06,
                    "mean_relative_to_pre_ce": 3.16699618223487e-06,
                    "negative_subjects": 2,
                    "per_seed_mean_ce_improvement": {
                      "0": 9.548601744596708e-06,
                      "4": -7.967756030097251e-07
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": 7.299752226769263e-06,
                      "8": 1.4520739148177197e-06
                    },
                    "positive_subjects": 6,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.9384115369502908e-06,
                        "mean_relative_to_pre_ce": 1.402190931180485e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -4.4213924388358805e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -3.189376329762158e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.5478433630432562e-05,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.8413775370792784e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.0914141196648472e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.5082141241008254e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.7073506826781326e-05,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.2335252600684547e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.001736111111111105,
                        "mean_ce_improvement": -7.66455234685326e-06,
                        "mean_relative_to_pre_ce": -5.54371569773396e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.8699208209914673e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 2.0704004673342448e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.00694444444444442,
                            "ce_improvement": 5.898798969061758e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 4.265961555010529e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.5672435226553603e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.8517198767776678e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.427675691591858e-05,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -2.4796144515902125e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.0008680555555555525,
                        "mean_ce_improvement": 9.801701181977318e-06,
                        "mean_relative_to_pre_ce": 7.0935689792629524e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.6807716149157557e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 1.933890754515161e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": 3.296769494665064e-05,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.387442639532098e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.84279381501662e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.05012724569205e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.005208333333333315,
                            "ce_improvement": 7.155443513262583e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 5.15831521523618e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.00043402777777777624,
                        "mean_ce_improvement": 4.606880738056152e-06,
                        "mean_relative_to_pre_ce": 3.331052197558479e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.915438555100124e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.3816326904057108e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.911675720644439e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 5.007525610285105e-08,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.327506846671156e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 9.573647144213775e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001736111111111105,
                            "ce_improvement": 1.5115460793246882e-05,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.0935136129303977e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.00043402777777777624,
                        "mean_ce_improvement": 8.3357485797797e-06,
                        "mean_relative_to_pre_ce": 6.0346245719663164e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.2527519392957487e-05,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 9.03872804842463e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.137396326126975e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 3.7208839562146383e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.067499939029105e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.491239822782298e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001736111111111105,
                            "ce_improvement": 2.2369235232577722e-05,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.6218921666601467e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -4.018822300111413e-06,
                        "mean_relative_to_pre_ce": -2.9099239830278193e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 3.850497813262521e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 2.7774972246652387e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": -1.3914158170758029e-05,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -1.0076827578620316e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.2522944570214634e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -9.030391925583684e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001736111111111105,
                            "ce_improvement": -4.759334385928682e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -3.437326385597831e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.00043402777777777624,
                        "mean_ce_improvement": 1.011802967237907e-05,
                        "mean_relative_to_pre_ce": 7.338162548112415e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.856779406869904e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 3.5044770772958197e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.0213547101688434e-05,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 1.4760593594635558e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.7901953214559683e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -2.0118498155879636e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": 1.819198750241391e-05,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 1.3099429336106246e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.1889907504170072e-05,
                        "mean_relative_to_pre_ce": 8.590009910560093e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.982272711309463e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.4300972319787429e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.3892322714022e-05,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 3.8960512694871515e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.9112429489330793e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 2.099166827166391e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -8.606089703544484e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -6.240486967326518e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  },
                  "ratio_G0_vs_S0": {
                    "mean_accuracy_change": 0.0003255208333333322,
                    "mean_ce_improvement": 4.386603617644036e-06,
                    "mean_relative_to_pre_ce": 3.1747388216597035e-06,
                    "negative_subjects": 2,
                    "per_seed_mean_ce_improvement": {
                      "0": 9.561231295029948e-06,
                      "4": -7.880240597418764e-07
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": 7.316192610060113e-06,
                      "8": 1.4570146252279592e-06
                    },
                    "positive_subjects": 6,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.9280767367679807e-06,
                        "mean_relative_to_pre_ce": 1.3947227838837757e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -4.4034527890701725e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -3.1764355435463936e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.5449461570570264e-05,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.8392836681622493e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.1148481432753385e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.5251134674979708e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.708532453026379e-05,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.2343790644982951e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.001736111111111105,
                        "mean_ce_improvement": -7.670770395595827e-06,
                        "mean_relative_to_pre_ce": -5.548210933568352e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.9742613461003486e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 2.1456731613985702e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.00694444444444442,
                            "ce_improvement": 5.900679837411715e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 4.267321783103237e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.5828304284214454e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.8629625123008718e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.4298357125983614e-05,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -2.481177032121563e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.00043402777777777624,
                        "mean_ce_improvement": 9.814790052631306e-06,
                        "mean_relative_to_pre_ce": 7.1030196090285856e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.676783531940785e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 1.931013778069043e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": 3.298575019328176e-05,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.38875015786919e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.851962559669019e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.056739435827467e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.00347222222222221,
                            "ce_improvement": 7.446639256336596e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 5.368236435259311e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.00043402777777777624,
                        "mean_ce_improvement": 4.626703542509603e-06,
                        "mean_relative_to_pre_ce": 3.345394712545972e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.9120678660389245e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.3792013651179608e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 7.111375399659892e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 5.1522085059320596e-08,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.3282592408181415e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 9.57907322250081e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001736111111111105,
                            "ce_improvement": 1.5195373309184745e-05,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.0992948077756526e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.00043402777777777624,
                        "mean_ce_improvement": 8.386431490814417e-06,
                        "mean_relative_to_pre_ce": 6.071350438212403e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.2584666085446727e-05,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 9.07995994726069e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.719002540427454e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 4.142126370513024e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.1098224574078728e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.5217660751005895e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001736111111111105,
                            "ce_improvement": 2.2498982081176067e-05,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.631299524363821e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -4.0154563659133835e-06,
                        "mean_relative_to_pre_ce": -2.9074936946746972e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 3.869489993535424e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 2.791196941054283e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": -1.3904563910260848e-05,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -1.0069879281239476e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.247998556497265e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -8.99941385553848e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001736111111111105,
                            "ce_improvement": -4.778752990430846e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -3.4513510529597468e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.00043402777777777624,
                        "mean_ce_improvement": 1.013543619243773e-05,
                        "mean_relative_to_pre_ce": 7.350777950240737e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.883611242956221e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 3.523837963724643e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.0240258033377145e-05,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 1.4780098791086616e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.7753697497967522e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -2.0011599461801776e-06,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": 1.8193245243214307e-05,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 1.3100334992331865e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.1887617687500462e-05,
                        "mean_relative_to_pre_ce": 8.588349707609203e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.9921835756608886e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.43724735799048e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.38892178367778e-05,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 3.895826807813955e-05,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.836350583290681e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 2.0451652984990038e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -8.61456572076591e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -6.246633135543119e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  },
                  "retain_CMC_G0_vs_F0": {
                    "mean_accuracy_change": -5.425347222222203e-05,
                    "mean_ce_improvement": 7.162296271831514e-07,
                    "mean_relative_to_pre_ce": 5.19503878203078e-07,
                    "negative_subjects": 2,
                    "per_seed_mean_ce_improvement": {
                      "0": 1.4491878554678816e-06,
                      "4": -1.672860110157881e-08
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": 1.4855130793245408e-06,
                      "8": -5.305382495823796e-08
                    },
                    "positive_subjects": 6,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 9.334241038994051e-07,
                        "mean_relative_to_pre_ce": 6.7440165801242e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 8.211378799138913e-08,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 5.923287185875741e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.6289664472868282e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.1772867469792242e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.5822224330719337e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.1410127714977255e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.8643939370122098e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.3469857360619258e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.3449895349681995e-06,
                        "mean_relative_to_pre_ce": 9.730163455940159e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.4563131851305116e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 3.214845801179474e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.573968848589402e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.1382809673770864e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -4.737764012219259e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -3.417288510220559e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.565500107440613e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 4.02613775001788e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.00043402777777777624,
                        "mean_ce_improvement": 1.5740082806581235e-06,
                        "mean_relative_to_pre_ce": 1.1383788666659095e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.951817185767538e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 4.293601202011384e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.42734543826262e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 3.2061790478075165e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.167620323818454e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -2.2843811941493622e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001736111111111105,
                            "ce_improvement": 1.5902679981749657e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 1.1464144180699198e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -1.8637842991164888e-07,
                        "mean_relative_to_pre_ce": -1.343081141389631e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.876524131868791e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -7.124075356965713e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.644515598142604e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.191455488806497e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -6.44356272783142e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -4.64693617683064e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.2268284491921975e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.6109778300243858e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 7.465634282999289e-07,
                        "mean_relative_to_pre_ce": 5.40348580725845e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -5.2937327410518265e-08,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -3.819480066764669e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.816848789834793e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 3.48871962446395e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.119527840020567e-08,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 4.413873702917262e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.838853027624765e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.3332692379220963e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -1.2098443491481703e-07,
                        "mean_relative_to_pre_ce": -8.658083606604058e-08,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.1763930363173358e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 8.485729772998952e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.243082695667752e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 9.002578407176514e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -7.380762949704689e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -5.322325094705588e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.106583443988285e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -7.992059732412443e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.1039094087172963e-06,
                        "mean_relative_to_pre_ce": 8.092660813250818e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.381944923639082e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 4.60498157726122e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.6417753291349015e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 4.119808975963725e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -8.198700447437091e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -5.911612658941076e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.0444621418859157e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -7.52081542495413e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 3.3430512574872395e-07,
                        "mean_relative_to_pre_ce": 2.4150844350635583e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.2360112933151868e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -8.917119825035834e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.3384113509994364e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.6905136119275264e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.5881524345905405e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -1.8662007361266373e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -6.187744752139679e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -4.486885660390808e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  },
                  "retain_CMC_S0_vs_P0": {
                    "mean_accuracy_change": 0.0,
                    "mean_ce_improvement": 7.055390803326067e-07,
                    "mean_relative_to_pre_ce": 5.117612387782449e-07,
                    "negative_subjects": 2,
                    "per_seed_mean_ce_improvement": {
                      "0": 1.4365583050346409e-06,
                      "4": -2.548014436942747e-08
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": 1.4690726960336908e-06,
                      "8": -5.799453536847743e-08
                    },
                    "positive_subjects": 6,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 9.437589040817151e-07,
                        "mean_relative_to_pre_ce": 6.818698053091285e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 8.031982301481833e-08,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 5.793879323718097e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.657938507149126e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.198225436149515e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.605656456682425e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.1579121148948711e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.8762116404946738e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 1.355523780360331e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.3512075837107673e-06,
                        "mean_relative_to_pre_ce": 9.77511581428407e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.35197266002163e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 3.139573107115149e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.5927775320889737e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.151883248304164e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -4.5818949545584076e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -3.30486215498852e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.587100317505644e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 4.041763555331381e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.5609194100041357e-06,
                        "mean_relative_to_pre_ce": 1.1289282369002762e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.991698015517244e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 4.322370966472566e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.409290191631499e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 3.1931038644365947e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.2593077703424456e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -2.3505030955035303e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.5611484238675644e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 1.1254222960676066e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -2.0620123436509985e-07,
                        "mean_relative_to_pre_ce": -1.48650629126456e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -9.539455225748839e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -6.880942828190716e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.6425186013524495e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.1900086598500274e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -6.518802142529978e-08,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -4.701196959700982e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.3067409651300608e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": -1.6687897784769344e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 6.958805172652127e-07,
                        "mean_relative_to_pre_ce": 5.036227144797573e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.100840198997588e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -7.942669950370611e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 4.7586881684047455e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 3.4465953830341118e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.0351779677897355e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 7.466498934746394e-08,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.9685998762231094e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.4273428149588404e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -1.243503691128467e-07,
                        "mean_relative_to_pre_ce": -8.901112441916254e-08,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 9.864712335883041e-08,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 7.115758134094557e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.233488435170571e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 8.93309543336812e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -7.423721954946672e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -5.353303164750791e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.087164839486121e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -7.851813058793287e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 1.0865028886586359e-06,
                        "mean_relative_to_pre_ce": 7.966506791967601e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.11362656277592e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 4.4113727129729913e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.61506439744619e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 4.100303779512667e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -8.346956164029251e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -6.018511353018937e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.0457198826863134e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -7.529871987210322e-07,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 3.3659494241833343e-07,
                        "mean_relative_to_pre_ce": 2.4316864645724886e-07,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.335119936829443e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -9.632132426209552e-08,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.341516228243634e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 1.6927582286594956e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -2.513260068948142e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -1.81219920745925e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -6.102984579925419e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -4.425423978224796e-07,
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
              },
              "004": {
                "contrasts": {
                  "ratio_F0_vs_P0": {
                    "mean_accuracy_change": -0.0002629080318708784,
                    "mean_ce_improvement": 8.792167476706636e-07,
                    "mean_relative_to_pre_ce": 1.272582424866727e-06,
                    "negative_subjects": 2,
                    "per_seed_mean_ce_improvement": {
                      "0": 1.0596469972104505e-06,
                      "4": 6.987864981308767e-07
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": 1.571325994063899e-06,
                      "8": 1.8710750127742815e-07
                    },
                    "positive_subjects": 6,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.0003676470588235281,
                        "mean_ce_improvement": 2.187791572211273e-06,
                        "mean_relative_to_pre_ce": 3.1581337493978643e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.4928672795733178e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 2.153677579564649e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0014705882352941124,
                            "ce_improvement": 5.218077065105575e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 7.534379574273607e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": -0.0014705882352941124,
                            "ce_improvement": -1.1703619795522258e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.6884151245347558e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.0014705882352941124,
                            "ce_improvement": 2.157258142121421e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 3.1133193562066763e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -2.7179583592384926e-06,
                        "mean_relative_to_pre_ce": -3.9000183014021155e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.650185829151553e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -5.265514104640178e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.3226107216389735e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 3.344404862553572e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.637593432667899e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 9.572595570304261e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.3493184918944578e-05,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.937518621472844e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.0006756756756756688,
                        "mean_ce_improvement": 1.2446294185286533e-06,
                        "mean_relative_to_pre_ce": 1.7971089380013567e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.843887665886612e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.660054454098875e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.6166074955359377e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -2.3327196628365315e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.9433502440602268e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.803342345573275e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002702702702702675,
                            "ce_improvement": 6.216401378655867e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 8.974815734874743e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 3.2379133702575835e-06,
                        "mean_relative_to_pre_ce": 4.67385919408975e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.1239263828510815e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.6213008186738791e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.638183448564149e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 8.141801457948182e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.2232100838071034e-07,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 3.207220759950741e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.967222641234393e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 8.611612423741866e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.001041666666666663,
                        "mean_ce_improvement": 2.8234171695062926e-06,
                        "mean_relative_to_pre_ce": 4.080766756464622e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.001388888888888884,
                            "ce_improvement": 7.129577067610526e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.0286801747050987e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002777777777777768,
                            "ce_improvement": 6.192379388703095e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 8.949212631125842e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.0053736709814132e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.4504764260062054e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002777777777777768,
                            "ce_improvement": 4.488868949659164e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 6.490221862628169e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.000347222222222221,
                        "mean_ce_improvement": -7.184543897309492e-07,
                        "mean_relative_to_pre_ce": -1.0371176486657154e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.001388888888888884,
                            "ce_improvement": -5.751966236644535e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -8.29865992915294e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.001388888888888884,
                            "ce_improvement": 1.3152452760234468e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": 1.9004798303549203e-07,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.5281896026397845e-07,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -2.204675776462822e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.001388888888888884,
                            "ce_improvement": -2.2773265025977096e-06,
                            "pseudo_subject": 6,
                            "relative_to_pre_ce": -3.2881850071367772e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "7": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.00032894736842105365,
                        "mean_ce_improvement": 3.758291999833574e-08,
                        "mean_relative_to_pre_ce": 5.402620112215941e-08,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.4110345486771934e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 3.477971332872764e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -6.278523575931061e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": -9.058823661176753e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.9787529259573944e-07,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 2.8544911566753774e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0013157894736842146,
                            "ce_improvement": 5.989876508460945e-06,
                            "pseudo_subject": 7,
                            "relative_to_pre_ce": 8.641682216710576e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "8": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.000694444444444442,
                        "mean_ce_improvement": 9.388122798326126e-07,
                        "mean_relative_to_pre_ce": 1.3539005099258946e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.3402674193272475e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -4.818809993545611e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002777777777777768,
                            "ce_improvement": 2.8657062330905703e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 4.133398841880624e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.951797650225686e-07,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": -5.701041696051188e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.6187493931951735e-06,
                            "pseudo_subject": 8,
                            "relative_to_pre_ce": 2.334188366782634e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      }
                    }
                  },
                  "ratio_G0_vs_S0": {
                    "mean_accuracy_change": -0.0002591818792476667,
                    "mean_ce_improvement": 8.858520319267316e-07,
                    "mean_relative_to_pre_ce": 1.28217571086268e-06,
                    "negative_subjects": 2,
                    "per_seed_mean_ce_improvement": {
                      "0": 1.0625404371078506e-06,
                      "4": 7.091636267456125e-07
                    },
                    "per_snapshot_mean_ce_improvement": {
                      "32": 1.5855636068401457e-06,
                      "8": 1.8614045701331738e-07
                    },
                    "positive_subjects": 6,
                    "subjects": {
                      "1": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 2.189741302310866e-06,
                        "mean_relative_to_pre_ce": 3.1609476044161303e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.4970279937909226e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 2.1596800133027593e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0014705882352941124,
                            "ce_improvement": 5.221284997913855e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 7.5390115072873945e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.1720266568371329e-07,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": -1.69081666043084e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.0014705882352941124,
                            "ce_improvement": 2.1578548832223987e-06,
                            "pseudo_subject": 1,
                            "relative_to_pre_ce": 3.11418056311745e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "2": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": -2.723168574247925e-06,
                        "mean_relative_to_pre_ce": -3.907476761479151e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -3.640998472720369e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -5.252261038320538e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.349302558823929e-06,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 3.3828393316792727e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.603943375482757e-07,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": 9.524066176086529e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.3538271346091868e-05,
                            "pseudo_subject": 2,
                            "relative_to_pre_ce": -1.9439926891372474e-05,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "3": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.0010135135135135032,
                        "mean_ce_improvement": 1.2497533495858804e-06,
                        "mean_relative_to_pre_ce": 1.8045086268667432e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.798880207015685e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.59512517795465e-07,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.620288200832043e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": -2.3380308182289446e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.9375948290267786e-07,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 2.7950399828216666e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.004054054054054013,
                            "ce_improvement": 6.245654095571318e-06,
                            "pseudo_subject": 3,
                            "relative_to_pre_ce": 9.017048809618286e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "4": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": true,
                        "mean_accuracy_change": 0.0,
                        "mean_ce_improvement": 3.2606552996528038e-06,
                        "mean_relative_to_pre_ce": 4.706678741801529e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 1.121482081090086e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 1.6177748328916652e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 5.636610395542974e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 8.139529895573868e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 2.2637635532785083e-07,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 3.2657235213964757e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": 6.0581523666503045e-06,
                            "pseudo_subject": 4,
                            "relative_to_pre_ce": 8.742837886600934e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "5": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": -0.001041666666666663,
                        "mean_ce_improvement": 2.847406752326531e-06,
                        "mean_relative_to_pre_ce": 4.115456201352218e-06,
                        "per_seed_snapshot": [
                          {
                            "accuracy_change": 0.001388888888888884,
                            "ce_improvement": 7.010692215647651e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 1.0115270548037037e-06,
                            "seed": 0,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002777777777777768,
                            "ce_improvement": 6.2307653568849375e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 9.004687945176793e-06,
                            "seed": 0,
                            "snapshot": 32
                          },
                          {
                            "accuracy_change": 0.0,
                            "ce_improvement": -1.0238164294129604e-07,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": -1.4770842307534426e-07,
                            "seed": 4,
                            "snapshot": 8
                          },
                          {
                            "accuracy_change": -0.002777777777777768,
                            "ce_improvement": 4.560174073797718e-06,
                            "pseudo_subject": 5,
                            "relative_to_pre_ce": 6.59331822850372e-06,
                            "seed": 4,
                            "snapshot": 32
                          }
                        ]
                      },
                      "6": {
                        "all_four_ce_directions_negative": false,
                        "all_four_ce_directions_positive": false,
                        "mean_accuracy_change": 0.000347222222222221,
                        "mean_ce_improvement": -7.159496909492358e-07,
                        "mean_relative_to_pre_ce": -1.0334981379901634e-06,
                        "per_seed_snapshot": [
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-pseudotarget-001-004-diagnostic-v1_repair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-source-pseudotarget-001-004-diagnostic-v1-repair2",
      "round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
      "run": {
        "bundle_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-bundle",
        "contract": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/runtime/repair2/transaction_contract.yaml",
        "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 32,
        "recorded_at": "2026-11-29T17:32:21.152445+00:00",
        "round_id": "mvcnet-source-pseudotarget-001-004-diagnostic-v1",
        "run_prefix": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-29T17:39:49.686068+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-bundle",
              "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
              "source_manifest_sha256": "3a7cc4cbdb0a038bf8b7c233b288e0c14404f39285ac1bad23648e4debb5d569",
              "verified_files": 72
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-29T17:39:56.383576+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T17:40:06.074996+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
                "execution_seconds": 5.687539577484131,
                "queue_seconds": 2.582030773162842,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
                "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.269570350646973
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T17:41:10.486587+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
                "execution_seconds": 70.09598660469055,
                "queue_seconds": 2.582030773162842,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
                "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 72.6780173778534
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T17:42:06.540362+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
                "execution_seconds": 84.442302942276,
                "queue_seconds": 2.582030773162842,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
                "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 87.02433371543884
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-29T17:42:28.437935+00:00",
            "result": {
              "analysis_receipt_sha256": "cc6c149dde4db1efa17ee93dfebd79a9824c12332a31c50b5e03e9352b8f6f68",
              "artifact_manifest_sha256": "393cc06a410044721d3cf1659b00284a0150de6f04d1bc5f290180cec30adc41",
              "contract_sha256": "76e4ac262aa2d8da87b393022e27e5bbd9fce39fc677997e8025965a0c752bab",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-full-w1",
              "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_repair2-tx",
              "transfer_bytes": 2763217,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-session-covariance-augmentation-001-development-v1_recovery1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-session-covariance-augmentation-001-development-v1-recovery1",
      "round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
      "run": {
        "bundle_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-bundle",
        "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_recovery1/transaction_contract.yaml",
        "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 8.615,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-30T15:54:33.025515+00:00",
        "round_id": "mvcnet-session-covariance-augmentation-001-development-v1",
        "run_prefix": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-30T15:54:54.955065+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-bundle",
              "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
              "source_manifest_sha256": "50a40e13dd78824a9762c777b0a17f8fa76fbcf2a4c2ddd15115ea4569035e2a",
              "verified_files": 80
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-30T15:54:57.965792+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-30T15:55:23.471235+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
                "execution_seconds": 24.321566343307495,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
                "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 24.321566343307495
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-01T02:43:27.064088+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
                "execution_seconds": 4634.604066371918,
                "queue_seconds": 1.7812473773956299,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
                "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4636.385313749313
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-01T02:47:23.708660+00:00",
            "result": {
              "analysis_receipt_sha256": "511c4f58bd0090179dc5241428eebe509187d9ac8be87702af044dff6fc6e0b9",
              "artifact_manifest_sha256": "678532a47e305a51f851d1223839060b828d1302b3ca9be1ea380b4cbb9a40f1",
              "contract_sha256": "c828e8bf48a1cff6bb298f7f4c51f48e16f26e00e7b1228e1e958f26137a2df6",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-full-w1",
              "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_recovery1-tx",
              "transfer_bytes": 1937650,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-temporal-binding-001-development-v1_repair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-paired-temporal-binding-001-development-v1",
      "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
      "run": {
        "budget_admission": {
          "billable_elapsed_hours": 25.8339935001742,
          "campaign_cap_hours": 36.0,
          "check_count": 54,
          "completed_fit_count": 18,
          "expected_training_hours": 6.37363551875,
          "fresh_fit_count": 36,
          "parent_manifest_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/PARENT_RECOVERY_MANIFEST.json",
          "parent_manifest_sha256": "78ca61fa76a5d9c991ba8bc96a4160f66e7c9721d677565d6cdf8386fe3ea04f",
          "projected_total_hours": 35.207629018924194,
          "qualification_cost_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/COST_SIZING_RECOVERY5.json",
          "qualification_cost_sha256": "ddb666df16ec8a2d03b60d326e648d927b0130653fb6c75d04030ec3bf48bca7",
          "recovery_cost_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/RECOVERY_COST.json",
          "recovery_cost_sha256": "b4050fd435d20e573b9c4624264db6c72c145289b9041d4a1ea0365666b20de2",
          "reserve_hours": 3.0,
          "within_cap": true
        },
        "budget_reserved_hours": 9.37363551875,
        "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-bundle",
        "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/SCIENCE_RECOVERY5_REPAIR2_CONTRACT.yaml",
        "contract_sha256": "8111c55ef169ba86c41f291e45a24eb120112c2c3353abd8ff4b9d0809b2d28b",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.37363551875,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 90,
        "recorded_at": "2026-12-02T15:55:14.406331+00:00",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
        "reused_parent_fit_task_ids": [
          "fit-C-001-seed0-outer0",
          "fit-C-001-seed0-outer1",
          "fit-C-001-seed0-outer2",
          "fit-C-001-seed0-outer3",
          "fit-C-001-seed0-outer4",
          "fit-C-001-seed0-outer5",
          "fit-C-001-seed0-outer6",
          "fit-C-001-seed0-outer7",
          "fit-C-001-seed0-outer8",
          "fit-C-001-seed4-outer0",
          "fit-C-001-seed4-outer1",
          "fit-C-001-seed4-outer2",
          "fit-C-001-seed4-outer3",
          "fit-C-001-seed4-outer4",
          "fit-C-001-seed4-outer5",
          "fit-C-001-seed4-outer6",
          "fit-C-001-seed4-outer7",
          "fit-C-001-seed4-outer8"
        ],
        "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
        "run_prefix": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2",
        "source_check_count": 0,
        "source_completed_fit_count": 18,
        "source_oom_fit_count": 2,
        "source_oom_task_ids": [
          "fit-G0-001-seed0-outer0",
          "fit-P-001-seed0-outer0"
        ],
        "source_task_attempts": 20,
        "source_unstarted_fit_count": 34,
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T15:55:59.212879+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T15:58:08.811737+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T15:58:25.548023+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8111c55ef169ba86c41f291e45a24eb120112c2c3353abd8ff4b9d0809b2d28b",
                "execution_seconds": 13.922448873519897,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.922448873519897
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-03T03:42:30.944114+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8111c55ef169ba86c41f291e45a24eb120112c2c3353abd8ff4b9d0809b2d28b",
                "execution_seconds": 16288.743411779404,
                "queue_seconds": 32.880462646484375,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16321.623874425888
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-03T03:45:20.769952+00:00",
            "result": {
              "analysis_receipt_sha256": "73e0188dd7b5dce0bc5f4c332f479e9b1f85bb43b2c59059e3063948e69a2fd5",
              "artifact_manifest_sha256": "081c9240bd12fa1512f5751bc5d82068f8c428921962800d12e546c8dd8f283d",
              "contract_sha256": "8111c55ef169ba86c41f291e45a24eb120112c2c3353abd8ff4b9d0809b2d28b",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-full-w1",
              "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair2-tx",
              "transfer_bytes": 3361567,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-trial-difference-001-development-v1_repair2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-paired-trial-difference-001-development-v1-repair2",
      "round_id": "mvcnet-paired-trial-difference-001-development-v1",
      "run": {
        "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-bundle",
        "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/REPAIR2_CONTRACT.yaml",
        "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-12-04T06:25:44.357576+00:00",
        "repair_of": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair1-full-w1",
        "round_id": "mvcnet-paired-trial-difference-001-development-v1",
        "run_prefix": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-04T06:28:57.726923+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-04T06:29:03.420823+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T06:29:13.084620+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
                "execution_seconds": 8.40529465675354,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
                "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8.40529465675354
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-04T06:59:45.346777+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
                "execution_seconds": 1812.6498930454254,
                "queue_seconds": 4.374231338500977,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
                "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1817.0241243839264
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-04T07:01:10.398704+00:00",
            "result": {
              "analysis_receipt_sha256": "5833d58261940b439539a219bd2efccbc597e7a2bab9e5af1d9514ff4d3f9997",
              "artifact_manifest_sha256": "a9da168f6c0a8c988f258d148f507485491165fb46c19d060f61f3d7fd5fc644",
              "contract_sha256": "1ffad564539d00d6e868d756b620d64a48971342f8fdd75ce91731ba3bcf85e3",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-full-w1",
              "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2-tx",
              "transfer_bytes": 1471743,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-person-neighbor-mix-002-development-v1-repair1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
      "round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
      "run": {
        "bundle_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.269,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-05T05:08:48.117486+00:00",
        "round_id": "mvcnet-cross-person-neighbor-mix-002-development-v1-repair1",
        "run_prefix": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-05T05:09:39.512954+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-05T05:09:44.268625+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T05:10:06.750807+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "2151463d6f5b5aad330f73eeb02702c813880815bd7e35935b5dc1ff55fdc690",
                "execution_seconds": 20.300885438919067,
                "queue_seconds": 0.9962062835693359,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
                "transaction_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21.297091722488403
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-05T16:32:59.460094+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "2151463d6f5b5aad330f73eeb02702c813880815bd7e35935b5dc1ff55fdc690",
                "execution_seconds": 8131.206369400024,
                "queue_seconds": 2.9885241985321045,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
                "transaction_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8134.1948935985565
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-05T16:40:23.413693+00:00",
            "result": {
              "analysis_receipt_sha256": "c7370cec031a5c326cd1c050ba5a0cba228e8f0819493cf91a5aba3278dd4918",
              "artifact_manifest_sha256": "293439433cdcfd087272c1955b17de9ee9a39d9bc794d77be69b014b52dd3419",
              "contract_sha256": "2151463d6f5b5aad330f73eeb02702c813880815bd7e35935b5dc1ff55fdc690",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-full-w1",
              "transaction_id": "2026-12-05_mvcnet_cross_person_neighbor_mix_002_lab10_repair1-tx",
              "transfer_bytes": 2556904,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-temporal-slot-risk-002-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-temporal-slot-risk-002-development-v1",
      "round_id": "mvcnet-temporal-slot-risk-002-development-v1",
      "run": {
        "bundle_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.472,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-06T04:16:58.838115+00:00",
        "round_id": "mvcnet-temporal-slot-risk-002-development-v1",
        "run_prefix": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-06T04:17:43.834545+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-06T04:17:48.727287+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T04:18:07.303588+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "28371f3a424ba38e29bb5927c88aaa2ba2007d354442be0ac63ad8e3a1bb352f",
                "execution_seconds": 16.291630506515503,
                "queue_seconds": 0.9810214042663574,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
                "transaction_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.27265191078186
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T07:59:41.043208+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "28371f3a424ba38e29bb5927c88aaa2ba2007d354442be0ac63ad8e3a1bb352f",
                "execution_seconds": 9397.45145368576,
                "queue_seconds": 19.811477422714233,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
                "transaction_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9417.262931108475
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-06T08:03:18.532998+00:00",
            "result": {
              "analysis_receipt_sha256": "c42985575d6724a6673ee9696324380cd05366f3cfa3ab0d4ffdd15f8564091a",
              "artifact_manifest_sha256": "2b52f48ca2198e76c239567f99bbe8e4d418900cbc3325d2af86757d543058cb",
              "contract_sha256": "28371f3a424ba38e29bb5927c88aaa2ba2007d354442be0ac63ad8e3a1bb352f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-full-w1",
              "transaction_id": "2026-12-06_mvcnet_temporal_slot_risk_002_lab10-tx",
              "transfer_bytes": 2508791,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-trial-group-difficulty-002-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cross-trial-group-difficulty-002-development-v1",
      "round_id": "mvcnet-cross-trial-group-difficulty-002-development-v1",
      "run": {
        "bundle_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.432,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-06T09:23:20.521661+00:00",
        "round_id": "mvcnet-cross-trial-group-difficulty-002-development-v1",
        "run_prefix": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-06T09:24:18.493717+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-06T09:24:24.840281+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T09:24:43.754854+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "75873a0d588578665f8ca450c7f60501289402c71b4777e1996299051c69904a",
                "execution_seconds": 16.64476752281189,
                "queue_seconds": 0.9907114505767822,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
                "transaction_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.635478973388672
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T11:52:23.060827+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "75873a0d588578665f8ca450c7f60501289402c71b4777e1996299051c69904a",
                "execution_seconds": 6313.750444173813,
                "queue_seconds": 8.193369150161743,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
                "transaction_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6321.943813323975
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-06T11:56:06.045243+00:00",
            "result": {
              "analysis_receipt_sha256": "4b4be09e9a328d8cb4aa8774c1a8b8ed4067cd7ce3816b2943beb4a0f56fdeb9",
              "artifact_manifest_sha256": "328bf363209179e2c9b6d04d5e41e30346e61dd60e5b9df094035d61767ccf54",
              "contract_sha256": "75873a0d588578665f8ca450c7f60501289402c71b4777e1996299051c69904a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-full-w1",
              "transaction_id": "2026-12-06_mvcnet_cross_trial_group_difficulty_002_lab10-tx",
              "transfer_bytes": 2554362,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-paired-frequency-jitter-002-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-paired-frequency-jitter-002-development-v1",
      "round_id": "mvcnet-paired-frequency-jitter-002-development-v1",
      "run": {
        "bundle_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.461,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-06T15:42:23.851784+00:00",
        "round_id": "mvcnet-paired-frequency-jitter-002-development-v1",
        "run_prefix": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-06T15:43:22.361364+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-06T15:43:28.377992+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-06T15:44:16.212205+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c4ea62bf4b7e9ad2adcd8f53829d32717d11df6b4d3fa65b665ad2c4b90ec43e",
                "execution_seconds": 45.43089270591736,
                "queue_seconds": 1.1560022830963135,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
                "transaction_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 46.58689498901367
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T05:42:54.387057+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "c4ea62bf4b7e9ad2adcd8f53829d32717d11df6b4d3fa65b665ad2c4b90ec43e",
                "execution_seconds": 7789.09860253334,
                "queue_seconds": 1538.1220762729645,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
                "transaction_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9327.220678806305
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-07T05:48:25.708546+00:00",
            "result": {
              "analysis_receipt_sha256": "51eecadf08d8cdda75d0641fbbccb35f7dbdc8de528ff0e5d38dfab3ef29e77e",
              "artifact_manifest_sha256": "082ac752d70b60dbd3f09865e5ce3b770109bac07861dc0d9704dbaa7245c5cc",
              "contract_sha256": "c4ea62bf4b7e9ad2adcd8f53829d32717d11df6b4d3fa65b665ad2c4b90ec43e",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-full-w1",
              "transaction_id": "2026-12-06_mvcnet_paired_frequency_jitter_002_lab10-tx",
              "transfer_bytes": 2539280,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-relative-gain-pattern-002-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-relative-gain-pattern-002-development-v1",
      "round_id": "mvcnet-relative-gain-pattern-002-development-v1",
      "run": {
        "bundle_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.449,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-07T09:13:01.625891+00:00",
        "round_id": "mvcnet-relative-gain-pattern-002-development-v1",
        "run_prefix": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-07T09:13:41.079427+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-07T09:13:46.763935+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T09:14:05.196492+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "dcfcbe69bd79638fad8c75787ff4cbed7095a4a620fee311a1dbd1e959d4cea0",
                "execution_seconds": 16.241519451141357,
                "queue_seconds": 0.9950904846191406,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
                "transaction_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.236609935760498
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T10:53:50.320512+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "dcfcbe69bd79638fad8c75787ff4cbed7095a4a620fee311a1dbd1e959d4cea0",
                "execution_seconds": 5568.845665216446,
                "queue_seconds": 3.0033717155456543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
                "transaction_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5571.849036931992
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-07T10:54:56.168191+00:00",
            "result": {
              "analysis_receipt_sha256": "2c7d777aa430bc04334e1ce0f7801cdc67c763a7dcd220795eb00a2768a7bd5a",
              "artifact_manifest_sha256": "99a580987b6506be328ac5eb5ac4eeacba888b03b39f7ef6b860b8fc996d27c6",
              "contract_sha256": "dcfcbe69bd79638fad8c75787ff4cbed7095a4a620fee311a1dbd1e959d4cea0",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-full-w1",
              "transaction_id": "2026-12-07_mvcnet_relative_gain_pattern_002_lab10-tx",
              "transfer_bytes": 2525185,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-within-person-stage-class-direction-002-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-within-person-stage-class-direction-002-development-v1",
      "round_id": "mvcnet-within-person-stage-class-direction-002-development-v1",
      "run": {
        "bundle_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 22.449,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-07T15:38:50.081837+00:00",
        "round_id": "mvcnet-within-person-stage-class-direction-002-development-v1",
        "run_prefix": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-07T15:40:17.470930+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-07T15:40:24.622132+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-07T15:40:52.731860+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1bcb2f3c4a6467c0486c9a3be64ada2a1e73cbbfccd450400c3067bacd73f76d",
                "execution_seconds": 6.015441656112671,
                "queue_seconds": 19.396729707717896,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
                "transaction_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 25.412171363830566
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T10:28:45.739721+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1bcb2f3c4a6467c0486c9a3be64ada2a1e73cbbfccd450400c3067bacd73f76d",
                "execution_seconds": 7854.029634714127,
                "queue_seconds": 29137.58776664734,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-full-w1",
                "transaction_id": "2026-12-07_mvcnet_within_person_stage_class_direction_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 36991.617401361465
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-cross-band-conditional-readout-002-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-cross-band-conditional-readout-002-development-v1",
      "round_id": "mvcnet-cross-band-conditional-readout-002-development-v1",
      "run": {
        "bundle_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 8.729,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-08T10:52:59.056551+00:00",
        "round_id": "mvcnet-cross-band-conditional-readout-002-development-v1",
        "run_prefix": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10",
        "transaction_operations": [
          {
            "operation": "launch",
            "recorded_at": "2026-12-08T11:03:16.206379+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-08T16:46:40.400722+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "93b94c0a3eb0fa57164e3706c9e0a1ba889e7b901169b8806304cd327eed2597",
                "execution_seconds": 11761.013659715652,
                "queue_seconds": 7694.246783733368,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-full-w1",
                "transaction_id": "2026-12-08_mvcnet_cross_band_conditional_readout_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19455.26044344902
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "raw_ce_radius_analysis": {
          "P_C_E_auc_gain_pp_descriptive": {
            "by_seed": {
              "0": -0.5555555555555556,
              "4": 0.07936507936507936
            },
            "mean": -0.23809523809523808
          },
          "P_S0_individual_accuracy_pp": {
            "0": 3.4375,
            "1": 7.5,
            "10": 5.9375,
            "11": 2.1875,
            "12": 0.9375,
            "13": 2.8125,
            "2": -9.0625,
            "3": -11.25,
            "4": -4.0625,
            "5": -4.6875,
            "6": -5.9375,
            "7": -0.9375,
            "8": 1.5625,
            "9": 0.3125
          },
          "P_S0_phase_class_recall_gain_pp": {
            "E_foot": {
              "by_seed": {
                "0": 4.0476190476190474,
                "4": 6.190476190476191
              },
              "mean": 5.119047619047619
            },
            "E_hand": {
              "by_seed": {
                "0": -5.9523809523809526,
                "4": -5.476190476190476
              },
              "mean": -5.714285714285714
            },
            "T_foot": {
              "by_seed": {
                "0": 3.7142857142857144,
                "4": 6.285714285714286
              },
              "mean": 5.0
            },
            "T_hand": {
              "by_seed": {
                "0": -7.571428571428571,
                "4": -6.857142857142857
              },
              "mean": -7.214285714285714
            }
          },
          "P_accuracy_gain_pp": {
            "C": {
              "by_seed": {
                "0": -3.169642857142857,
                "4": -1.1607142857142858
              },
              "mean": -2.1651785714285716
            },
            "S0": {
              "by_seed": {
                "0": -1.5625,
                "4": -0.044642857142857144
              },
              "mean": -0.8035714285714286
            }
          },
          "arm_accuracy_pct": {
            "C": 70.24553571428571,
            "P": 68.08035714285714,
            "S0": 68.88392857142857
          },
          "check_count": 84,
          "contract_sha256": "09c02d4991d641632bae036359d68687cb2e89faf8d3f402aa66e6b199a35e26",
          "fit_count": 84,
          "fit_seal_sha256": "ccef4ab6157cbcbacaf7f776fafb2893d397a74e0ccb7b89da3a2a0c3d8746cd",
          "fold_metrics": {
            "seed0-outer0": {
              "arms": {
                "C": {
                  "E_auc": 49.111111111111114,
                  "E_foot": 10.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 10.0,
                  "T_hand": 96.0,
                  "clean": 53.125
                },
                "P": {
                  "E_auc": 48.55555555555556,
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
                  "E_auc": 92.88888888888889,
                  "E_foot": 70.0,
                  "E_hand": 100.0,
                  "T_foot": 72.0,
                  "T_hand": 88.0,
                  "clean": 81.875
                },
                "P": {
                  "E_auc": 92.44444444444444,
                  "E_foot": 63.333333333333336,
                  "E_hand": 100.0,
                  "T_foot": 68.0,
                  "T_hand": 96.0,
                  "clean": 81.875
                },
                "S0": {
                  "E_auc": 61.111111111111114,
                  "E_foot": 26.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 42.0,
                  "T_hand": 94.0,
                  "clean": 65.625
                }
              }
            },
            "seed0-outer10": {
              "arms": {
                "C": {
                  "E_auc": 79.0,
                  "E_foot": 20.0,
                  "E_hand": 100.0,
                  "T_foot": 70.0,
                  "T_hand": 90.0,
                  "clean": 72.5
                },
                "P": {
                  "E_auc": 79.0,
                  "E_foot": 30.0,
                  "E_hand": 100.0,
                  "T_foot": 82.0,
                  "T_hand": 82.0,
                  "clean": 75.625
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
                  "E_auc": 75.44444444444444,
                  "E_foot": 63.333333333333336,
                  "E_hand": 76.66666666666667,
                  "T_foot": 60.0,
                  "T_hand": 76.0,
                  "clean": 68.75
                },
                "P": {
                  "E_auc": 79.22222222222223,
                  "E_foot": 80.0,
                  "E_hand": 63.333333333333336,
                  "T_foot": 82.0,
                  "T_hand": 38.0,
                  "clean": 64.375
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
                  "E_auc": 61.44444444444444,
                  "E_foot": 60.0,
                  "E_hand": 50.0,
                  "T_foot": 54.0,
                  "T_hand": 58.0,
                  "clean": 55.625
                },
                "P": {
                  "E_auc": 64.55555555555556,
                  "E_foot": 80.0,
                  "E_hand": 50.0,
                  "T_foot": 54.0,
                  "T_hand": 58.0,
                  "clean": 59.375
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
                  "E_auc": 49.77777777777778,
                  "E_foot": 13.333333333333334,
                  "E_hand": 93.33333333333333,
                  "T_foot": 16.0,
                  "T_hand": 76.0,
                  "clean": 48.75
                },
                "P": {
                  "E_auc": 54.44444444444444,
                  "E_foot": 16.666666666666668,
                  "E_hand": 90.0,
                  "T_foot": 24.0,
                  "T_hand": 68.0,
                  "clean": 48.75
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
                  "E_auc": 98.77777777777777,
                  "E_foot": 96.66666666666667,
                  "E_hand": 66.66666666666667,
                  "T_foot": 94.0,
                  "T_hand": 84.0,
                  "clean": 86.25
                },
                "P": {
                  "E_auc": 96.77777777777777,
                  "E_foot": 96.66666666666667,
                  "E_hand": 46.666666666666664,
                  "T_foot": 90.0,
                  "T_hand": 70.0,
                  "clean": 76.875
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
                  "E_auc": 97.66666666666667,
                  "E_foot": 76.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 80.0,
                  "clean": 86.25
                },
                "P": {
                  "E_auc": 97.33333333333333,
                  "E_foot": 66.66666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 62.0,
                  "T_hand": 86.0,
                  "clean": 76.875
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
                  "E_auc": 82.33333333333333,
                  "E_foot": 86.66666666666667,
                  "E_hand": 53.333333333333336,
                  "T_foot": 96.0,
                  "T_hand": 20.0,
                  "clean": 62.5
                },
                "P": {
                  "E_auc": 76.88888888888889,
                  "E_foot": 93.33333333333333,
                  "E_hand": 30.0,
                  "T_foot": 98.0,
                  "T_hand": 6.0,
                  "clean": 55.625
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
                  "E_auc": 88.0,
                  "E_foot": 76.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 70.0,
                  "T_hand": 76.0,
                  "clean": 76.25
                },
                "P": {
                  "E_auc": 91.55555555555556,
                  "E_foot": 83.33333333333333,
                  "E_hand": 80.0,
                  "T_foot": 86.0,
                  "T_hand": 52.0,
                  "clean": 73.75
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
                  "E_auc": 98.77777777777777,
                  "E_foot": 96.66666666666667,
                  "E_hand": 86.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 66.0,
                  "clean": 86.25
                },
                "P": {
                  "E_auc": 99.44444444444444,
                  "E_foot": 100.0,
                  "E_hand": 76.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 48.0,
                  "clean": 79.375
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
                  "E_auc": 84.88888888888889,
                  "E_foot": 60.0,
                  "E_hand": 90.0,
                  "T_foot": 100.0,
                  "T_hand": 0.0,
                  "clean": 59.375
                },
                "P": {
                  "E_auc": 79.0,
                  "E_foot": 16.666666666666668,
                  "E_hand": 96.66666666666667,
                  "T_foot": 100.0,
                  "T_hand": 2.0,
                  "clean": 53.125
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
                  "E_auc": 99.88888888888889,
                  "E_foot": 100.0,
                  "E_hand": 66.66666666666667,
                  "T_foot": 92.0,
                  "T_hand": 92.0,
                  "clean": 88.75
                },
                "P": {
                  "E_auc": 99.88888888888889,
                  "E_foot": 100.0,
                  "E_hand": 50.0,
                  "T_foot": 96.0,
                  "T_hand": 84.0,
                  "clean": 84.375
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
                  "E_auc": 61.55555555555556,
                  "E_foot": 6.666666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 50.0,
                  "T_hand": 88.0,
                  "clean": 62.5
                },
                "P": {
                  "E_auc": 52.666666666666664,
                  "E_foot": 23.333333333333332,
                  "E_hand": 76.66666666666667,
                  "T_foot": 62.0,
                  "T_hand": 86.0,
                  "clean": 65.0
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
                  "E_auc": 49.77777777777778,
                  "E_foot": 6.666666666666667,
                  "E_hand": 96.66666666666667,
                  "T_foot": 4.0,
                  "T_hand": 98.0,
                  "clean": 51.25
                },
                "P": {
                  "E_auc": 51.44444444444444,
                  "E_foot": 13.333333333333334,
                  "E_hand": 93.33333333333333,
                  "T_foot": 22.0,
                  "T_hand": 92.0,
                  "clean": 55.625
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
                  "E_auc": 90.33333333333333,
                  "E_foot": 60.0,
                  "E_hand": 93.33333333333333,
                  "T_foot": 66.0,
                  "T_hand": 94.0,
                  "clean": 78.75
                },
                "P": {
                  "E_auc": 92.22222222222223,
                  "E_foot": 76.66666666666667,
                  "E_hand": 90.0,
                  "T_foot": 72.0,
                  "T_hand": 86.0,
                  "clean": 80.625
                },
                "S0": {
                  "E_auc": 93.66666666666667,
                  "E_foot": 70.0,
                  "E_hand": 96.66666666666667,
                  "T_foot": 70.0,
                  "T_hand": 92.0,
                  "clean": 81.875
                }
              }
            },
            "seed4-outer10": {
              "arms": {
                "C": {
                  "E_auc": 82.77777777777777,
                  "E_foot": 56.666666666666664,
                  "E_hand": 96.66666666666667,
                  "T_foot": 84.0,
                  "T_hand": 84.0,
            
```
