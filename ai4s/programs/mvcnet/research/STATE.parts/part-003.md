# State 阅读分段 3

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`9a35947775617acba4cb48b62522b338d27a738099b0dac3fe5fafddee3b4b04`。UTF-8 字节范围：[1000000, 1500000) / 1507752。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
t_cvcdropout_001_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
                "execution_seconds": 10502.589548110962,
                "queue_seconds": 65181.27285146713,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
                "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-tx",
                "waiting_for_resources": true,
                "wall_seconds": 75683.8623995781
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-25T14:52:51.578232+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
                "execution_seconds": 10759.294158220291,
                "queue_seconds": 84217.80614876747,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
                "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-tx",
                "waiting_for_resources": true,
                "wall_seconds": 94977.10030698776
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-25T15:34:32.186361+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
                "execution_seconds": 10770.947411298752,
                "queue_seconds": 86706.79974651337,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
                "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-tx",
                "waiting_for_resources": true,
                "wall_seconds": 97477.74715781212
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-25T17:52:40.092698+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
                "execution_seconds": 10816.046522140503,
                "queue_seconds": 94949.81195187569,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
                "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-tx",
                "waiting_for_resources": true,
                "wall_seconds": 105765.85847401619
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-26T06:27:08.262882+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
                "execution_seconds": 11125.731113672256,
                "queue_seconds": 105377.76346206665,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
                "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-tx",
                "waiting_for_resources": false,
                "wall_seconds": 116503.4945757389
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-26T06:29:56.188371+00:00",
            "result": {
              "analysis_receipt_sha256": "55c2492b55087166d9e8f997adc1e0d657761d77130b70811c4481e6d8799796",
              "artifact_manifest_sha256": "2bdf2655fa887c696444fd5924d941dbf48ad50fe364ac4e6e41b9992109ce85",
              "contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
              "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-tx",
              "transfer_bytes": 1416234,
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
        "envr_analysis": {
          "contrasts": {
            "G0_minus_J0": {
              "ci95_pp": [
                -0.4340277777777778,
                0.9066358024691357
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.23148148148148148,
              "per_seed_pp": [
                -0.23148148148148148,
                0.6944444444444444
              ],
              "per_subject_pp": [
                -0.2604166666666667,
                1.6493055555555556,
                -0.9548611111111112,
                -0.2604166666666667,
                -1.3020833333333333,
                0.1736111111111111,
                0.08680555555555555,
                1.3020833333333333,
                1.6493055555555556
              ]
            },
            "G0_minus_S0": {
              "ci95_pp": [
                -0.45331790123456783,
                0.5979938271604938
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.08680555555555555,
              "per_seed_pp": [
                0.0,
                0.1736111111111111
              ],
              "per_subject_pp": [
                0.08680555555555555,
                -0.3472222222222222,
                0.6944444444444444,
                0.6076388888888888,
                0.0,
                -1.4756944444444444,
                1.3888888888888888,
                0.5208333333333334,
                -0.6944444444444444
              ]
            },
            "J0_minus_S0": {
              "ci95_pp": [
                -1.128472222222222,
                0.80054012345679
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.14467592592592593,
              "per_seed_pp": [
                0.23148148148148148,
                -0.5208333333333334
              ],
              "per_subject_pp": [
                0.3472222222222222,
                -1.9965277777777777,
                1.6493055555555556,
                0.8680555555555556,
                1.3020833333333333,
                -1.6493055555555556,
                1.3020833333333333,
                -0.78125,
                -2.34375
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.75,
              "arm": "J0",
              "correct": 396,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 66.84027777777777,
              "arm": "G0",
              "correct": 385,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 42.53472222222222,
              "arm": "J0",
              "correct": 245,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "G0",
              "correct": 248,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 81.07638888888889,
              "arm": "J0",
              "correct": 467,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 79.86111111111111,
              "arm": "G0",
              "correct": 460,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 53.99305555555556,
              "arm": "J0",
              "correct": 311,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.90972222222222,
              "arm": "G0",
              "correct": 299,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "J0",
              "correct": 248,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 39.583333333333336,
              "arm": "G0",
              "correct": 228,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 42.53472222222222,
              "arm": "J0",
              "correct": 245,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 42.361111111111114,
              "arm": "G0",
              "correct": 244,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 59.548611111111114,
              "arm": "J0",
              "correct": 343,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 60.9375,
              "arm": "G0",
              "correct": 351,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 70.83333333333333,
              "arm": "J0",
              "correct": 408,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 74.13194444444444,
              "arm": "G0",
              "correct": 427,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.49305555555556,
              "arm": "J0",
              "correct": 383,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 68.05555555555556,
              "arm": "G0",
              "correct": 392,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 65.625,
              "arm": "J0",
              "correct": 378,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "G0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 41.666666666666664,
              "arm": "J0",
              "correct": 240,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 44.44444444444444,
              "arm": "G0",
              "correct": 256,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 80.38194444444444,
              "arm": "J0",
              "correct": 463,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 79.6875,
              "arm": "G0",
              "correct": 459,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 48.958333333333336,
              "arm": "J0",
              "correct": 282,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 50.520833333333336,
              "arm": "G0",
              "correct": 291,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.708333333333336,
              "arm": "J0",
              "correct": 246,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 43.576388888888886,
              "arm": "G0",
              "correct": 251,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 41.145833333333336,
              "arm": "J0",
              "correct": 237,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 41.666666666666664,
              "arm": "G0",
              "correct": 240,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 62.5,
              "arm": "J0",
              "correct": 360,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "G0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "J0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 71.52777777777777,
              "arm": "G0",
              "correct": 412,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 65.79861111111111,
              "arm": "J0",
              "correct": 379,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "G0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "g0_vs_j0_both_seeds_positive": false,
            "g0_vs_j0_mean_at_least_0_5pp": false,
            "g0_vs_s0_both_seeds_positive": false,
            "g0_vs_s0_mean_at_least_1pp": false,
            "g0_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-centralrow-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-centralrow-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-centralrow-001-development-v1",
      "round_id": "mvcnet-centralrow-001-development-v1",
      "run": {
        "bundle_id": "2026-11-26_mvcnet_centralrow_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.99,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-26T09:04:44.041139+00:00",
        "round_id": "mvcnet-centralrow-001-development-v1",
        "run_prefix": "2026-11-26_mvcnet_centralrow_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-26T09:07:26.426116+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-26_mvcnet_centralrow_001_lab10-bundle",
              "contract_sha256": "83e76e54b73dc2ab298cecc85342c600359e31daa4724646fa87d3bc1670528f",
              "existing_files": 54,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1",
              "source_manifest_sha256": "258aa944b576b30417a80a7c81219ae06ddffbe177b3360f86105641017accfa",
              "verified_files": 54
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-26T09:07:51.566159+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-26T09:08:38.365865+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "83e76e54b73dc2ab298cecc85342c600359e31daa4724646fa87d3bc1670528f",
                "execution_seconds": 45.47701835632324,
                "queue_seconds": 0.8194389343261719,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1",
                "transaction_id": "2026-11-26_mvcnet_centralrow_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 46.296457290649414
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T06:19:03.044658+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "83e76e54b73dc2ab298cecc85342c600359e31daa4724646fa87d3bc1670528f",
                "execution_seconds": 9246.339370965958,
                "queue_seconds": 33713.5954079628,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1",
                "transaction_id": "2026-11-26_mvcnet_centralrow_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 42959.93477892876
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-27T06:21:27.850677+00:00",
            "result": {
              "analysis_receipt_sha256": "c85dbadd5157178e81f729685241e84fd38e360a9ccce287a8d72290b57b79c1",
              "artifact_manifest_sha256": "f50edaf790c666635eb4276d6968f91393488a73365351cb9ef4de3d9cc21158",
              "contract_sha256": "83e76e54b73dc2ab298cecc85342c600359e31daa4724646fa87d3bc1670528f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-26_mvcnet_centralrow_001_lab10-full-w1",
              "transaction_id": "2026-11-26_mvcnet_centralrow_001_lab10-tx",
              "transfer_bytes": 1507428,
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
        "pool_antialias_analysis": {
          "contrasts": {
            "G0_minus_J0": {
              "ci95_pp": [
                -1.4467592592592593,
                1.2538580246913582
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.19290123456790123,
              "per_seed_pp": [
                -0.19290123456790123,
                -0.19290123456790123
              ],
              "per_subject_pp": [
                3.90625,
                -1.3020833333333333,
                -0.1736111111111111,
                2.517361111111111,
                0.6944444444444444,
                -2.6041666666666665,
                -1.2152777777777777,
                -2.2569444444444446,
                -1.3020833333333333
              ]
            },
            "G0_minus_S0": {
              "ci95_pp": [
                -1.552854938271605,
                0.6269290123456791
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.5111882716049383,
              "per_seed_pp": [
                -0.07716049382716049,
                -0.9452160493827161
              ],
              "per_subject_pp": [
                2.7777777777777777,
                -1.8229166666666667,
                0.3472222222222222,
                1.0416666666666667,
                0.5208333333333334,
                -2.6041666666666665,
                -1.7361111111111112,
                -1.6493055555555556,
                -1.4756944444444444
              ]
            },
            "J0_minus_S0": {
              "ci95_pp": [
                -0.7523148148148149,
                0.09645061728395062
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.31828703703703703,
              "per_seed_pp": [
                0.11574074074074074,
                -0.7523148148148148
              ],
              "per_subject_pp": [
                -1.1284722222222223,
                -0.5208333333333334,
                0.5208333333333334,
                -1.4756944444444444,
                -0.1736111111111111,
                0.0,
                -0.5208333333333334,
                0.6076388888888888,
                -0.1736111111111111
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "J0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 70.13888888888889,
              "arm": "G0",
              "correct": 404,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.75,
              "arm": "J0",
              "correct": 252,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.229166666666664,
              "arm": "G0",
              "correct": 249,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 79.34027777777777,
              "arm": "J0",
              "correct": 457,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 79.6875,
              "arm": "G0",
              "correct": 459,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 48.958333333333336,
              "arm": "J0",
              "correct": 282,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.388888888888886,
              "arm": "G0",
              "correct": 296,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 40.27777777777778,
              "arm": "J0",
              "correct": 232,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "G0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 46.354166666666664,
              "arm": "J0",
              "correct": 267,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 41.145833333333336,
              "arm": "G0",
              "correct": 237,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 59.201388888888886,
              "arm": "J0",
              "correct": 341,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 58.50694444444444,
              "arm": "G0",
              "correct": 337,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 74.13194444444444,
              "arm": "J0",
              "correct": 427,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "G0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 68.75,
              "arm": "J0",
              "correct": 396,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 68.40277777777777,
              "arm": "G0",
              "correct": 394,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 64.40972222222223,
              "arm": "J0",
              "correct": 371,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 69.09722222222223,
              "arm": "G0",
              "correct": 398,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 43.40277777777778,
              "arm": "J0",
              "correct": 250,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "G0",
              "correct": 238,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 79.86111111111111,
              "arm": "J0",
              "correct": 460,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 79.16666666666667,
              "arm": "G0",
              "correct": 456,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.30555555555556,
              "arm": "J0",
              "correct": 284,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 51.90972222222222,
              "arm": "G0",
              "correct": 299,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.53472222222222,
              "arm": "J0",
              "correct": 245,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "G0",
              "correct": 247,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 40.625,
              "arm": "J0",
              "correct": 234,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 40.625,
              "arm": "G0",
              "correct": 234,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 59.201388888888886,
              "arm": "J0",
              "correct": 341,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 57.46527777777778,
              "arm": "G0",
              "correct": 331,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 71.70138888888889,
              "arm": "J0",
              "correct": 413,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 69.09722222222223,
              "arm": "G0",
              "correct": 398,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "J0",
              "correct": 391,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 65.625,
              "arm": "G0",
              "correct": 378,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "g0_vs_j0_both_seeds_positive": false,
            "g0_vs_j0_mean_at_least_0_5pp": false,
            "g0_vs_s0_both_seeds_positive": false,
            "g0_vs_s0_mean_at_least_1pp": false,
            "g0_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        },
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-pool-antialias-001-development-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-pool-antialias-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-pool-antialias-001-development-v1",
      "round_id": "mvcnet-pool-antialias-001-development-v1",
      "run": {
        "bundle_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.254,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-27T07:08:23.526175+00:00",
        "round_id": "mvcnet-pool-antialias-001-development-v1",
        "run_prefix": "2026-11-27_mvcnet_pool_antialias_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T07:08:43.352325+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-bundle",
              "contract_sha256": "1fc9a9961bbd63ed7d9ba32d3b383c78fe252593007c606b2bd2765deda64f6f",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1",
              "source_manifest_sha256": "effb8347c3e5fadaa5666ef427024fc03ed395fd4e34756dbe7cb23658db3afc",
              "verified_files": 54
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T07:08:46.669484+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T07:08:51.335833+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1fc9a9961bbd63ed7d9ba32d3b383c78fe252593007c606b2bd2765deda64f6f",
                "execution_seconds": 2.621110677719116,
                "queue_seconds": 1.1528501510620117,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1",
                "transaction_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3.773960828781128
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T13:04:34.914182+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1fc9a9961bbd63ed7d9ba32d3b383c78fe252593007c606b2bd2765deda64f6f",
                "execution_seconds": 9717.336873292923,
                "queue_seconds": 1.9639127254486084,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1",
                "transaction_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 9719.300786018372
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-11-27T13:06:39.860810+00:00",
            "result": {
              "analysis_receipt_sha256": "38a1085f9cdf32fddce8fc3cd98384c3e652bf6855cda2f287d62f7e9088dcd1",
              "artifact_manifest_sha256": "b78a11588d1687d5399306792dd9ba04344052f39e2790a7e41a7c90b80e6830",
              "contract_sha256": "1fc9a9961bbd63ed7d9ba32d3b383c78fe252593007c606b2bd2765deda64f6f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-full-w1",
              "transaction_id": "2026-11-27_mvcnet_pool_antialias_001_lab10-tx",
              "transfer_bytes": 1512328,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "SCREEN_POSITIVE",
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATES_PASS",
        "round_id": "mvcnet-view-ce-balance-001-development-v1",
        "run_action": "STOP",
        "view_ce_balance_analysis": {
          "contrasts": {
            "G0_minus_J0": {
              "ci95_pp": [
                0.16396604938271608,
                2.3823302469135803
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 1.253858024691358,
              "per_seed_pp": [
                1.5046296296296295,
                1.0030864197530864
              ],
              "per_subject_pp": [
                0.1736111111111111,
                2.6041666666666665,
                -1.2152777777777777,
                2.6041666666666665,
                1.4756944444444444,
                1.5625,
                4.427083333333333,
                0.5208333333333334,
                -0.8680555555555556
              ]
            },
            "G0_minus_S0": {
              "ci95_pp": [
                0.29899691358024694,
                2.26658950617284
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 1.2345679012345678,
              "per_seed_pp": [
                1.4467592592592593,
                1.0223765432098766
              ],
              "per_subject_pp": [
                1.4756944444444444,
                -0.3472222222222222,
                0.2604166666666667,
                2.6041666666666665,
                2.517361111111111,
                -0.3472222222222222,
                4.253472222222222,
                -0.2604166666666667,
                0.9548611111111112
              ]
            },
            "J0_minus_S0": {
              "ci95_pp": [
                -1.0706018518518519,
                0.925925925925926
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.019290123456790122,
              "per_seed_pp": [
                -0.05787037037037037,
                0.019290123456790122
              ],
              "per_subject_pp": [
                1.3020833333333333,
                -2.951388888888889,
                1.4756944444444444,
                0.0,
                1.0416666666666667,
                -1.9097222222222223,
                -0.1736111111111111,
                -0.78125,
                1.8229166666666667
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.40277777777777,
              "arm": "J0",
              "correct": 394,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 70.3125,
              "arm": "G0",
              "correct": 405,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 40.625,
              "arm": "J0",
              "correct": 234,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 43.576388888888886,
              "arm": "G0",
              "correct": 251,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 78.81944444444444,
              "arm": "J0",
              "correct": 454,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 79.6875,
              "arm": "G0",
              "correct": 459,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.90972222222222,
              "arm": "J0",
              "correct": 299,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 51.5625,
              "arm": "G0",
              "correct": 297,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 40.97222222222222,
              "arm": "J0",
              "correct": 236,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 43.05555555555556,
              "arm": "G0",
              "correct": 248,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 43.229166666666664,
              "arm": "J0",
              "correct": 249,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "G0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 58.68055555555556,
              "arm": "J0",
              "correct": 338,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 64.23611111111111,
              "arm": "G0",
              "correct": 370,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.56944444444444,
              "arm": "J0",
              "correct": 418,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.56944444444444,
              "arm": "G0",
              "correct": 418,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 71.00694444444444,
              "arm": "J0",
              "correct": 409,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 70.65972222222223,
              "arm": "G0",
              "correct": 407,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 67.88194444444444,
              "arm": "J0",
              "correct": 391,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.31944444444444,
              "arm": "G0",
              "correct": 382,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 41.666666666666664,
              "arm": "J0",
              "correct": 240,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "G0",
              "correct": 253,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 82.29166666666667,
              "arm": "J0",
              "correct": 474,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 78.99305555555556,
              "arm": "G0",
              "correct": 455,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.30555555555556,
              "arm": "J0",
              "correct": 284,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 54.861111111111114,
              "arm": "G0",
              "correct": 316,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.270833333333336,
              "arm": "J0",
              "correct": 255,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 45.138888888888886,
              "arm": "G0",
              "correct": 260,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 39.93055555555556,
              "arm": "J0",
              "correct": 230,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "G0",
              "correct": 243,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 60.416666666666664,
              "arm": "J0",
              "correct": 348,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 63.71527777777778,
              "arm": "G0",
              "correct": 367,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 70.48611111111111,
              "arm": "J0",
              "correct": 406,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 71.52777777777777,
              "arm": "G0",
              "correct": 412,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 69.61805555555556,
              "arm": "J0",
              "correct": 401,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 68.22916666666667,
              "arm": "G0",
              "correct": 393,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "g0_vs_j0_both_seeds_positive": true,
            "g0_vs_j0_mean_at_least_0_5pp": true,
            "g0_vs_s0_both_seeds_positive": true,
            "g0_vs_s0_mean_at_least_1pp": true,
            "g0_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-view-ce-balance-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-view-ce-balance-001-development-v1",
      "round_id": "mvcnet-view-ce-balance-001-development-v1",
      "run": {
        "bundle_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.027,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-27T14:43:45.736801+00:00",
        "round_id": "mvcnet-view-ce-balance-001-development-v1",
        "run_prefix": "2026-11-27_mvcnet_view_ce_balance_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T14:44:25.306454+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-bundle",
              "contract_sha256": "c770189c413e9aabb8b23fd745995d01fa197979f8af666caf0fc6efa98d0088",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-full-w1",
              "source_manifest_sha256": "4fab0e4f90c313c3bb7d458e6f6ab80b7d2faf2294874520a97e99eb3035a405",
              "verified_files": 54
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T14:44:30.221008+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T14:44:36.436539+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c770189c413e9aabb8b23fd745995d01fa197979f8af666caf0fc6efa98d0088",
                "execution_seconds": 4.410159349441528,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-full-w1",
                "transaction_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.410159349441528
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "dataset_dispositions": {
          "BNCI2014002": "NO_SIGNAL",
          "BNCI2014004": "NO_SIGNAL",
          "Zhou2016": "NO_SIGNAL"
        },
        "decision": "NO_SIGNAL",
        "next_training_authorized": false,
        "reason": "NO_NEW_DATASET_PASSED_FROZEN_GATES",
        "round_id": "mvcnet-view-ce-balance-xdataset-development-v1",
        "run_action": "STOP",
        "view_ce_balance_xdataset_analysis": {
          "cross_dataset_aggregate": null,
          "datasets": {
            "BNCI2014002": {
              "allowed_g0_vs_s0_harmed_subjects": 1,
              "contrasts": {
                "G0_minus_J0": {
                  "ci95_pp": [
                    -0.26785714285714285,
                    2.3660714285714284
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 1.0491071428571428,
                  "per_seed_pp": [
                    1.4732142857142858,
                    0.625
                  ],
                  "per_subject_pp": [
                    0.0,
                    -1.25,
                    5.3125,
                    2.1875,
                    1.875,
                    -1.5625,
                    3.75,
                    -2.8125,
                    -2.8125,
                    2.1875,
                    0.0,
                    3.4375,
                    0.3125,
                    4.0625
                  ]
                },
                "G0_minus_S0": {
                  "ci95_pp": [
                    -0.8705357142857143,
                    1.1160714285714286
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 0.17857142857142858,
                  "per_seed_pp": [
                    -0.35714285714285715,
                    0.7142857142857143
                  ],
                  "per_subject_pp": [
                    0.3125,
                    -0.625,
                    0.0,
                    -0.9375,
                    0.9375,
                    -4.375,
                    1.875,
                    1.25,
                    -2.5,
                    1.25,
                    2.1875,
                    2.5,
                    -1.5625,
                    2.1875
                  ]
                },
                "J0_minus_S0": {
                  "ci95_pp": [
                    -2.03125,
                    0.33482142857142855
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 1,
                  "mean_pp": -0.8705357142857143,
                  "per_seed_pp": [
                    -1.8303571428571428,
                    0.08928571428571429
                  ],
                  "per_subject_pp": [
                    0.3125,
                    0.625,
                    -5.3125,
                    -3.125,
                    -0.9375,
                    -2.8125,
                    -1.875,
                    4.0625,
                    0.3125,
                    -0.9375,
                    2.1875,
                    -0.9375,
                    -1.875,
                    -1.875
                  ]
                }
              },
              "coordinate_schema": [
                "seed",
                "outer",
                "arm"
              ],
              "coordinates": [
                {
                  "accuracy_pp": 48.75,
                  "arm": "S0",
                  "correct": 78,
                  "count": 160,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 49.375,
                  "arm": "J0",
                  "correct": 79,
                  "count": 160,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 49.375,
                  "arm": "G0",
                  "correct": 79,
                  "count": 160,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 81.875,
                  "arm": "S0",
                  "correct": 131,
                  "count": 160,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 82.5,
                  "arm": "J0",
                  "correct": 132,
                  "count": 160,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 83.75,
                  "arm": "G0",
                  "correct": 134,
                  "count": 160,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 88.75,
                  "arm": "S0",
                  "correct": 142,
                  "count": 160,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 81.25,
                  "arm": "J0",
                  "correct": 130,
                  "count": 160,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 91.25,
                  "arm": "G0",
                  "correct": 146,
                  "count": 160,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 86.25,
                  "arm": "S0",
                  "correct": 138,
                  "count": 160,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 83.125,
                  "arm": "J0",
                  "correct": 133,
                  "count": 160,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 83.75,
                  "arm": "G0",
                  "correct": 134,
                  "count": 160,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 63.75,
                  "arm": "S0",
                  "correct": 102,
                  "count": 160,
                  "outer": 4,
                  "seed": 0
                },
                {
                  "accuracy_pp": 60.625,
                  "arm": "J0",
                  "correct": 97,
                  "count": 160,
                  "outer": 4,
                  "seed": 0
                },
                {
                  "accuracy_pp": 60.625,
                  "arm": "G0",
                  "correct": 97,
                  "count": 160,
                  "outer": 4,
                  "seed": 0
                },
                {
                  "accuracy_pp": 77.5,
                  "arm": "S0",
                  "correct": 124,
                  "count": 160,
                  "outer": 5,
                  "seed": 0
                },
                {
                  "accuracy_pp": 76.25,
                  "arm": "J0",
                  "correct": 122,
                  "count": 160,
                  "outer": 5,
                  "seed": 0
                },
                {
                  "accuracy_pp": 74.375,
                  "arm": "G0",
                  "correct": 119,
                  "count": 160,
                  "outer": 5,
                  "seed": 0
                },
                {
                  "accuracy_pp": 91.875,
                  "arm": "S0",
                  "correct": 147,
                  "count": 160,
                  "outer": 6,
                  "seed": 0
                },
                {
                  "accuracy_pp": 91.25,
                  "arm": "J0",
                  "correct": 146,
                  "count": 160,
                  "outer": 6,
                  "seed": 0
                },
                {
                  "accuracy_pp": 93.125,
                  "arm": "G0",
                  "correct": 149,
                  "count": 160,
                  "outer": 6,
                  "seed": 0
                },
                {
                  "accuracy_pp": 54.375,
                  "arm": "S0",
                  "correct": 87,
                  "count": 160,
                  "outer": 7,
                  "seed": 0
                },
                {
                  "accuracy_pp": 59.375,
                  "arm": "J0",
                  "correct": 95,
                  "count": 160,
                  "outer": 7,
                  "seed": 0
                },
                {
                  "accuracy_pp": 56.875,
                  "arm": "G0",
                  "correct": 91,
                  "count": 160,
                  "outer": 7,
                  "seed": 0
                },
                {
                  "accuracy_pp": 86.875,
                  "arm": "S0",
                  "correct": 139,
                  "count": 160,
                  "outer": 8,
                  "seed": 0
                },
                {
                  "accuracy_pp": 83.125,
                  "arm": "J0",
                  "correct": 133,
                  "count": 160,
                  "outer": 8,
                  "seed": 0
                },
                {
                  "accuracy_pp": 82.5,
                  "arm": "G0",
                  "correct": 132,
                  "count": 160,
                  "outer": 8,
                  "seed": 0
                },
                {
                  "accuracy_pp": 61.25,
                  "arm": "S0",
                  "correct": 98,
                  "count": 160,
                  "outer": 9,
                  "seed": 0
                },
                {
                  "accuracy_pp": 59.375,
                  "arm": "J0",
                  "correct": 95,
                  "count": 160,
                  "outer": 9,
                  "seed": 0
                },
                {
                  "accuracy_pp": 60.625,
                  "arm": "G0",
                  "correct": 97,
                  "count": 160,
                  "outer": 9,
                  "seed": 0
                },
                {
                  "accuracy_pp": 74.375,
                  "arm": "S0",
                  "correct": 119,
                  "count": 160,
                  "outer": 10,
                  "seed": 0
                },
                {
                  "accuracy_pp": 71.875,
                  "arm": "J0",
                  "correct": 115,
                  "count": 160,
                  "outer": 10,
                  "seed": 0
                },
                {
                  "accuracy_pp": 71.25,
                  "arm": "G0",
                  "correct": 114,
                  "count": 160,
                  "outer": 10,
                  "seed": 0
                },
                {
                  "accuracy_pp": 65.0,
                  "arm": "S0",
                  "correct": 104,
                  "count": 160,
                  "outer": 11,
                  "seed": 0
                },
                {
                  "accuracy_pp": 60.0,
                  "arm": "J0",
                  "correct": 96,
                  "count": 160,
                  "outer": 11,
                  "seed": 0
                },
                {
                  "accuracy_pp": 66.25,
                  "arm": "G0",
                  "correct": 106,
                  "count": 160,
                  "outer": 11,
                  "seed": 0
                },
                {
                  "accuracy_pp": 56.875,
                  "arm": "S0",
                  "correct": 91,
                  "count": 160,
                  "outer": 12,
                  "seed": 0
                },
                {
                  "accuracy_pp": 55.0,
                  "arm": "J0",
                  "correct": 88,
                  "count": 160,
                  "outer": 12,
                  "seed": 0
                },
                {
                  "accuracy_pp": 54.375,
                  "arm": "G0",
                  "correct": 87,
                  "count": 160,
                  "outer": 12,
                  "seed": 0
                },
                {
                  "accuracy_pp": 45.0,
                  "arm": "S0",
                  "correct": 72,
                  "count": 160,
                  "outer": 13,
                  "seed": 0
                },
                {
                  "accuracy_pp": 43.75,
                  "arm": "J0",
                  "correct": 70,
                  "count": 160,
                  "outer": 13,
                  "seed": 0
                },
                {
                  "accuracy_pp": 49.375,
                  "arm": "G0",
                  "correct": 79,
                  "count": 160,
                  "outer": 13,
                  "seed": 0
                },
                {
                  "accuracy_pp": 49.375,
                  "arm": "S0",
                  "correct": 79,
                  "count": 160,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 49.375,
                  "arm": "J0",
                  "correct": 79,
                  "count": 160,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 49.375,
                  "arm": "G0",
                  "correct": 79,
                  "count": 160,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 82.5,
                  "arm": "S0",
                  "correct": 132,
                  "count": 160,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 83.125,
                  "arm": "J0",
                  "correct": 133,
                  "count": 160,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 79.375,
                  "arm": "G0",
                  "correct": 127,
                  "count": 160,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 83.125,
                  "arm": "S0",
                  "correct": 133,
                  "count": 160,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 80.0,
                  "arm": "J0",
                  "correct": 128,
                  "count": 160,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 80.625,
                  "arm": "G0",
                  "correct": 129,
                  "count": 160,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 90.625,
                  "arm": "S0",
                  "correct": 145,
                  "count": 160,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 87.5,
                  "arm": "J0",
                  "correct": 140,
                  "count": 160,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 91.25,
                  "arm": "G0",
                  "correct": 146,
                  "count": 160,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 65.0,
                  "arm": "S0",
                  "correct": 104,
                  "count": 160,
                  "outer": 4,
                  "seed": 4
                },
                {
                  "accuracy_pp": 66.25,
                  "arm": "J0",
                  "correct": 106,
                  "count": 160,
                  "outer": 4,
                  "seed": 4
                },
                {
                  "accuracy_pp": 70.0,
                  "arm": "G0",
                  "correct": 112,
                  "count": 160,
                  "outer": 4,
                  "seed": 4
                },
                {
                  "accuracy_pp": 76.875,
                  "arm": "S0",
                  "correct": 123,
                  "count": 160,
                  "outer": 5,
                  "seed": 4
                },
                {
                  "accuracy_pp": 72.5,
                  "arm": "J0",
                  "correct": 116,
                  "count": 160,
                  "outer": 5,
                  "seed": 4
                },
                {
                  "accuracy_pp": 71.25,
                  "arm": "G0",
                  "correct": 114,
                  "count": 160,
                  "outer": 5,
                  "seed": 4
                },
                {
                  "accuracy_pp": 89.375,
                  "arm": "S0",
                  "correct": 143,
                  "count": 160,
                  "outer": 6,
                  "seed": 4
                },
                {
                  "accuracy_pp": 86.25,
                  "arm": "J0",
                  "correct": 138,
                  "count": 160,
                  "outer": 6,
                  "seed": 4
                },
                {
                  "accuracy_pp": 91.875,
                  "arm": "G0",
                  "correct": 147,
                  "count": 160,
                  "outer": 6,
                  "seed": 4
                },
                {
                  "accuracy_pp": 57.5,
                  "arm": "S0",
                  "correct": 92,
                  "count": 160,
                  "outer": 7,
                  "seed": 4
                },
                {
                  "accuracy_pp": 60.625,
                  "arm": "J0",
                  "correct": 97,
                  "count": 160,
                  "outer": 7,
                  "seed": 4
                },
                {
                  "accuracy_pp": 57.5,
                  "arm": "G0",
                  "correct": 92,
                  "count": 160,
                  "outer": 7,
                  "seed": 4
                },
                {
                  "accuracy_pp": 74.375,
                  "arm": "S0",
                  "correct": 119,
                  "count": 160,
                  "outer": 8,
                  "seed": 4
                },
                {
                  "accuracy_pp": 78.75,
                  "arm": "J0",
                  "correct": 126,
                  "count": 160,
                  "outer": 8,
                  "seed": 4
                },
                {
                  "accuracy_pp": 73.75,
                  "arm": "G0",
                  "correct": 118,
                  "count": 160,
                  "outer": 8,
                  "seed": 4
                },
                {
                  "accuracy_pp": 61.25,
                  "arm": "S0",
                  "correct": 98,
                  "count": 160,
                  "outer": 9,
                  "seed": 4
                },
                {
                  "accuracy_pp": 61.25,
                  "arm": "J0",
                  "correct": 98,
                  "count": 160,
                  "outer": 9,
                  "seed": 4
                },
                {
                  "accuracy_pp": 64.375,
                  "arm": "G0",
                  "correct": 103,
                  "count": 160,
                  "outer": 9,
                  "seed": 4
                },
                {
                  "accuracy_pp": 69.375,
                  "arm": "S0",
                  "correct": 111,
                  "count": 160,
                  "outer": 10,
                  "seed": 4
                },
                {
                  "accuracy_pp": 76.25,
                  "arm": "J0",
                  "correct": 122,
                  "count": 160,
                  "outer": 10,
                  "seed": 4
                },
                {
                  "accuracy_pp": 76.875,
                  "arm": "G0",
                  "correct": 123,
                  "count": 160,
                  "outer": 10,
                  "seed": 4
                },
                {
                  "accuracy_pp": 58.75,
                  "arm": "S0",
                  "correct": 94,
                  "count": 160,
                  "outer": 11,
                  "seed": 4
                },
                {
                  "accuracy_pp": 61.875,
                  "arm": "J0",
                  "correct": 99,
                  "count": 160,
                  "outer": 11,
                  "seed": 4
                },
                {
                  "accuracy_pp": 62.5,
                  "arm": "G0",
                  "correct": 100,
                  "count": 160,
                  "outer": 11,
                  "seed": 4
                },
                {
                  "accuracy_pp": 58.75,
                  "arm": "S0",
                  "correct": 94,
                  "count": 160,
                  "outer": 12,
                  "seed": 4
                },
                {
                  "accuracy_pp": 56.875,
                  "arm": "J0",
                  "correct": 91,
                  "count": 160,
                  "outer": 12,
                  "seed": 4
                },
                {
                  "accuracy_pp": 58.125,
                  "arm": "G0",
                  "correct": 93,
                  "count": 160,
                  "outer": 12,
                  "seed": 4
                },
                {
                  "accuracy_pp": 46.25,
                  "arm": "S0",
                  "correct": 74,
                  "count": 160,
                  "outer": 13,
                  "seed": 4
                },
                {
                  "accuracy_pp": 43.75,
                  "arm": "J0",
                  "correct": 70,
                  "count": 160,
                  "outer": 13,
                  "seed": 4
                },
                {
                  "accuracy_pp": 46.25,
                  "arm": "G0",
                  "correct": 74,
                  "count": 160,
                  "outer": 13,
                  "seed": 4
                }
              ],
              "disposition": "NO_SIGNAL",
              "gates": {
                "g0_vs_j0_both_seeds_positive": true,
                "g0_vs_j0_mean_at_least_0_5pp": true,
                "g0_vs_s0_both_seeds_positive": false,
                "g0_vs_s0_mean_at_least_1pp": false,
                "g0_vs_s0_subject_risk": true
              },
              "paired_seed_count": 2,
              "subject_count": 14
            },
            "BNCI2014004": {
              "allowed_g0_vs_s0_harmed_subjects": 1,
              "contrasts": {
                "G0_minus_J0": {
                  "ci95_pp": [
                    -0.43989164603199693,
                    0.7626348613835712
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 0.19870037736394805,
                  "per_seed_pp": [
                    -0.07466961285330738,
                    0.4720703675812035
                  ],
                  "per_subject_pp": [
                    0.06944444444444445,
                    1.3235294117647058,
                    -0.9722222222222222,
                    -1.6216216216216217,
                    0.8108108108108109,
                    -0.06944444444444445,
                    1.1805555555555556,
                    0.7894736842105263,
                    0.2777777777777778
                  ]
                },
                "G0_minus_S0": {
                  "ci95_pp": [
                    -0.23005724700448643,
                    0.7501151661207119
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 0.29230856243240144,
                  "per_seed_pp": [
                    0.4578430339524251,
                    0.12677409091237782
                  ],
                  "per_subject_pp": [
                    -0.06944444444444445,
                    0.8088235294117647,
                    0.20833333333333334,
                    -1.2837837837837838,
                    1.3513513513513513,
                    0.4166666666666667,
                    0.6944444444444444,
                    0.9210526315789473,
                    -0.4166666666666667
                  ]
                },
                "J0_minus_S0": {
                  "ci95_pp": [
                    -0.2705549977221804,
                    0.4794106542042559
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 0.09360818506845339,
                  "per_seed_pp": [
                    0.5325126468057325,
                    -0.3452962766688257
                  ],
                  "per_subject_pp": [
                    -0.1388888888888889,
                    -0.5147058823529411,
                    1.1805555555555556,
                    0.33783783783783783,
                    0.5405405405405406,
                    0.4861111111111111,
                    -0.4861111111111111,
                    0.13157894736842105,
                    -0.6944444444444444
                  ]
                }
              },
              "coordinate_schema": [
                "seed",
                "outer",
                "arm"
              ],
              "coordinates": [
                {
                  "accuracy_pp": 62.77777777777778,
                  "arm": "S0",
                  "correct": 452,
                  "count": 720,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 62.22222222222222,
                  "arm": "J0",
                  "correct": 448,
                  "count": 720,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 62.916666666666664,
                  "arm": "G0",
                  "correct": 453,
                  "count": 720,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 66.61764705882354,
                  "arm": "S0",
                  "correct": 453,
                  "count": 680,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 66.32352941176471,
                  "arm": "J0",
                  "correct": 451,
                  "count": 680,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 67.3529411764706,
                  "arm": "G0",
                  "correct": 458,
                  "count": 680,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 57.5,
                  "arm": "S0",
                  "correct": 414,
                  "count": 720,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 59.583333333333336,
                  "arm": "J0",
                  "correct": 429,
                  "count": 720,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 59.44444444444444,
                  "arm": "G0",
                  "correct": 428,
                  "count": 720,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 76.35135135135135,
                  "arm": "S0",
                  "correct": 565,
                  "count": 740,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 77.83783783783784,
                  "arm": "J0",
                  "correct": 576,
                  "count": 740,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 74.72972972972973,
                  "arm": "G0",
                  "correct": 553,
                  "count": 740,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 82.43243243243244,
                  "arm": "S0",
                  "correct": 610,
                  "count": 740,
                  "outer": 4,
                  "seed": 0
                },
                {
                  "accuracy_pp": 82.29729729729729,
                  "arm": "J0",
                  "correct": 609,
                  "count": 740,
                  "outer": 4,
                  "seed": 0
                },
                {
                  "accuracy_pp": 82.97297297297297,
                  "arm": "G0",
                  "correct": 614,
                  "count": 740,
                  "outer": 4,
                  "seed": 0
                },
                {
                  "accuracy_pp": 68.88888888888889,
                  "arm": "S0",
                  "correct": 496,
                  "count": 720,
                  "outer": 5,
                  "seed": 0
                },
                {
                  "accuracy_pp": 70.41666666666667,
                  "arm": "J0",
                  "correct": 507,
                  "count": 720,
                  "outer": 5,
                  "seed": 0
                },
                {
                  "accuracy_pp": 69.44444444444444,
                  "arm": "G0",
                  "correct": 500,
                  "count": 720,
                  "outer": 5,
                  "seed": 0
                },
                {
                  "accuracy_pp": 84.58333333333333,
                  "arm": "S0",
                  "correct": 609,
                  "count": 720,
                  "outer": 6,
                  "seed": 0
                },
                {
                  "accuracy_pp": 84.86111111111111,
                  "arm": "J0",
                  "correct": 611,
                  "count": 720,
                  "outer": 6,
                  "seed": 0
                },
                {
                  "accuracy_pp": 85.55555555555556,
                  "arm": "G0",
                  "correct": 616,
                  "count": 720,
                  "outer": 6,
                  "seed": 0
                },
                {
                  "accuracy_pp": 73.55263157894737,
                  "arm": "S0",
                  "correct": 559,
                  "count": 760,
                  "outer": 7,
                  "seed": 0
                },
                {
                  "accuracy_pp": 73.8157894736842,
                  "arm": "J0",
                  "correct": 561,
                  "count": 760,
                  "outer": 7,
                  "seed": 0
                },
                {
                  "accuracy_pp": 75.65789473684211,
                  "arm": "G0",
                  "correct": 575,
                  "count": 760,
                  "outer": 7,
                  "seed": 0
                },
                {
                  "accuracy_pp": 63.47222222222222,
                  "arm": "S0",
                  "correct": 457,
                  "count": 720,
                  "outer": 8,
                  "seed": 0
                },
                {
                  "accuracy_pp": 63.611111111111114,
                  "arm": "J0",
                  "correct": 458,
                  "count": 720,
                  "outer": 8,
                  "seed": 0
                },
                {
                  "accuracy_pp": 62.22222222222222,
                  "arm": "G0",
                  "correct": 448,
                  "count": 720,
                  "outer": 8,
                  "seed": 0
                },
                {
                  "accuracy_pp": 60.97222222222222,
                  "arm": "S0",
                  "correct": 439,
                  "count": 720,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 61.25,
                  "arm": "J0",
                  "correct": 441,
                  "count": 720,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 60.69444444444444,
                  "arm": "G0",
                  "correct": 437,
                  "count": 720,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 67.3529411764706,
                  "arm": "S0",
                  "correct": 458,
                  "count": 680,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 66.61764705882354,
                  "arm": "J0",
                  "correct": 453,
                  "count": 680,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 68.23529411764706,
                  "arm": "G0",
                  "correct": 464,
                  "count": 680,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 61.94444444444444,
                  "arm": "S0",
                  "correct": 446,
                  "count": 720,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 62.22222222222222,
                  "arm": "J0",
                  "correct": 448,
                  "count": 720,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 60.416666666666664,
                  "arm": "G0",
                  "correct": 435,
                  "count": 720,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 77.29729729729729,
                  "arm": "S0",
                  "correct": 572,
                  "count": 740,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 76.48648648648648,
                  "arm": "J0",
                  "correct": 566,
                  "count": 740,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 76.35135135135135,
                  "arm": "G0",
                  "correct": 565,
                  "count": 740,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 81.08108108108108,
                  "arm": "S0",
                  "correct": 600,
                  "count": 740,
                  "outer": 4,
                  "seed": 4
                },
                {
                  "accuracy_pp": 82.29729729729729,
                  "arm": "J0",
                  "correct": 609,
                  "count": 740,
                  "outer": 4,
                  "seed": 4
                },
                {
                  "accuracy_pp": 83.24324324324324,
                  "arm": "G0",
                  "correct": 616,
                  "count": 740,
                  "outer": 4,
                  "seed": 4
                },
                {
                  "accuracy_pp": 70.55555555555556,
                  "arm": "S0",
                  "correct": 508,
                  "count": 720,
                  "outer": 5,
                  "seed": 4
                },
                {
                  "accuracy_pp": 70.0,
                  "arm": "J0",
                  "correct": 504,
                  "count": 720,
                  "outer": 5,
                  "seed": 4
                },
                {
                  "accuracy_pp": 70.83333333333333,
                  "arm": "G0",
                  "correct": 510,
                  "count": 720,
                  "outer": 5,
                  "seed": 4
                },
                {
                  "accuracy_pp": 85.0,
                  "arm": "S0",
                  "correct": 612,
                  "count": 720,
                  "outer": 6,
                  "seed": 4
                },
                {
                  "accuracy_pp": 83.75,
                  "arm": "J0",
                  "correct": 603,
                  "count": 720,
                  "outer": 6,
                  "seed": 4
                },
                {
                  "accuracy_pp": 85.41666666666667,
                  "arm": "G0",
                  "correct": 615,
                  "count": 720,
                  "outer": 6,
                  "seed": 4
                },
                {
                  "accuracy_pp": 75.26315789473684,
                  "arm": "S0",
                  "correct": 572,
                  "count": 760,
                  "outer": 7,
                  "seed": 4
                },
                {
                  "accuracy_pp": 75.26315789473684,
                  "arm": "J0",
                  "correct": 572,
                  "count": 760,
                  "outer": 7,
                  "seed": 4
                },
                {
                  "accuracy_pp": 75.0,
                  "arm": "G0",
                  "correct": 570,
                  "count": 760,
                  "outer": 7,
                  "seed": 4
                },
                {
                  "accuracy_pp": 63.888888888888886,
                  "arm": "S0",
                  "correct": 460,
                  "count": 720,
                  "outer": 8,
                  "seed": 4
                },
                {
                  "accuracy_pp": 62.361111111111114,
                  "arm": "J0",
                  "correct": 449,
                  "count": 720,
                  "outer": 8,
                  "seed": 4
                },
                {
                  "accuracy_pp": 64.30555555555556,
                  "arm": "G0",
                  "correct": 463,
                  "count": 720,
                  "outer": 8,
                  "seed": 4
                }
              ],
              "disposition": "NO_SIGNAL",
              "gates": {
                "g0_vs_j0_both_seeds_positive": false,
                "g0_vs_j0_mean_at_least_0_5pp": false,
                "g0_vs_s0_both_seeds_positive": true,
                "g0_vs_s0_mean_at_least_1pp": false,
                "g0_vs_s0_subject_risk": true
              },
              "paired_seed_count": 2,
              "subject_count": 9
            },
            "Zhou2016": {
              "allowed_g0_vs_s0_harmed_subjects": 0,
              "contrasts": {
                "G0_minus_J0": {
                  "ci95_pp": [
                    -1.1858076563958917,
                    0.4722222222222222
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": -0.46790382819794585,
                  "per_seed_pp": [
                    -0.1580298786181139,
                    -0.7777777777777778
                  ],
                  "per_subject_pp": [
                    -1.2605042016806722,
                    1.0,
                    -0.5,
                    -1.1111111111111112
                  ]
                },
                "G0_minus_S0": {
                  "ci95_pp": [
                    -0.2916666666666667,
                    0.7552521008403362
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 0.3211951447245565,
                  "per_seed_pp": [
                    -0.027777777777777776,
                    0.6701680672268907
                  ],
                  "per_subject_pp": [
                    0.8403361344537815,
                    0.5,
                    0.5,
                    -0.5555555555555556
                  ]
                },
                "J0_minus_S0": {
                  "ci95_pp": [
                    -0.125,
                    1.7145191409897294
                  ],
                  "harmed_at_least_10pp": 0,
                  "harmed_at_least_5pp": 0,
                  "mean_pp": 0.7890989729225023,
                  "per_seed_pp": [
                    0.13025210084033614,
                    1.4479458450046685
                  ],
                  "per_subject_pp": [
                    2.100840336134454,
                    -0.5,
                    1.0,
                    0.5555555555555556
                  ]
                }
              },
              "coordinate_schema": [
                "seed",
                "outer",
                "arm"
              ],
              "coordinates": [
                {
                  "accuracy_pp": 84.87394957983193,
                  "arm": "S0",
                  "correct": 101,
                  "count": 119,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 87.39495798319328,
                  "arm": "J0",
                  "correct": 104,
                  "count": 119,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 84.87394957983193,
                  "arm": "G0",
                  "correct": 101,
                  "count": 119,
                  "outer": 0,
                  "seed": 0
                },
                {
                  "accuracy_pp": 78.0,
                  "arm": "S0",
                  "correct": 78,
                  "count": 100,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 75.0,
                  "arm": "J0",
                  "correct": 75,
                  "count": 100,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 78.0,
                  "arm": "G0",
                  "correct": 78,
                  "count": 100,
                  "outer": 1,
                  "seed": 0
                },
                {
                  "accuracy_pp": 86.0,
                  "arm": "S0",
                  "correct": 86,
                  "count": 100,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 87.0,
                  "arm": "J0",
                  "correct": 87,
                  "count": 100,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 87.0,
                  "arm": "G0",
                  "correct": 87,
                  "count": 100,
                  "outer": 2,
                  "seed": 0
                },
                {
                  "accuracy_pp": 84.44444444444444,
                  "arm": "S0",
                  "correct": 76,
                  "count": 90,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 84.44444444444444,
                  "arm": "J0",
                  "correct": 76,
                  "count": 90,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 83.33333333333333,
                  "arm": "G0",
                  "correct": 75,
                  "count": 90,
                  "outer": 3,
                  "seed": 0
                },
                {
                  "accuracy_pp": 82.3529411764706,
                  "arm": "S0",
                  "correct": 98,
                  "count": 119,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 84.03361344537815,
                  "arm": "J0",
                  "correct": 100,
                  "count": 119,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 84.03361344537815,
                  "arm": "G0",
                  "correct": 100,
                  "count": 119,
                  "outer": 0,
                  "seed": 4
                },
                {
                  "accuracy_pp": 74.0,
                  "arm": "S0",
                  "correct": 74,
                  "count": 100,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 76.0,
                  "arm": "J0",
                  "correct": 76,
                  "count": 100,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 75.0,
                  "arm": "G0",
                  "correct": 75,
                  "count": 100,
                  "outer": 1,
                  "seed": 4
                },
                {
                  "accuracy_pp": 88.0,
                  "arm": "S0",
                  "correct": 88,
                  "count": 100,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 89.0,
                  "arm": "J0",
                  "correct": 89,
                  "count": 100,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 88.0,
                  "arm": "G0",
                  "correct": 88,
                  "count": 100,
                  "outer": 2,
                  "seed": 4
                },
                {
                  "accuracy_pp": 80.0,
                  "arm": "S0",
                  "correct": 72,
                  "count": 90,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 81.11111111111111,
                  "arm": "J0",
                  "correct": 73,
                  "count": 90,
                  "outer": 3,
                  "seed": 4
                },
                {
                  "accuracy_pp": 80.0,
                  "arm": "G0",
                  "correct": 72,
                  "count": 90,
                  "outer": 3,
                  "seed": 4
                }
              ],
              "disposition": "NO_SIGNAL",
              "gates": {
                "g0_vs_j0_both_seeds_positive": false,
                "g0_vs_j0_mean_at_least_0_5pp": false,
                "g0_vs_s0_both_seeds_positive": false,
                "g0_vs_s0_mean_at_least_1pp": false,
                "g0_vs_s0_subject_risk": true
              },
              "paired_seed_count": 2,
              "subject_count": 4
            }
          },
          "decision_scope": "independent dataset dispositions; no pooled rescue and no Claim",
          "disposition_by_dataset": {
            "BNCI2014002": "NO_SIGNAL",
            "BNCI2014004": "NO_SIGNAL",
            "Zhou2016": "NO_SIGNAL"
          },
          "matrix": {
            "check_count": 162,
            "dataset_fit_counts": {
              "BNCI2014002": 84,
              "BNCI2014004": 54,
              "Zhou2016": 24
            },
            "fit_count": 162,
            "fit_seal_sha256": "d4dfc106a1a7a4a1cf5a8e021cab1a80d150584346d12a19439efa854d8cdd53"
          }
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-view-ce-balance-xdataset-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-view-ce-balance-xdataset-development-v1",
      "round_id": "mvcnet-view-ce-balance-xdataset-development-v1",
      "run": {
        "bundle_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 13.304,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 324,
        "recorded_at": "2026-11-27T18:23:08.711699+00:00",
        "round_id": "mvcnet-view-ce-balance-xdataset-development-v1",
        "run_prefix": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-27T18:23:35.693537+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-bundle",
              "contract_sha256": "bfd0092145cc3bfd64df7cf878cf0a34b40eabef9a6386db57b036bef2381473",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-full-w1",
              "source_manifest_sha256": "c5c7dae59302417c62bd9c7f845d99a9f72ae28f7bd7b64c00946fd599d8c29b",
              "verified_files": 70
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-27T18:23:38.982481+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-27T18:23:44.061555+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bfd0092145cc3bfd64df7cf878cf0a34b40eabef9a6386db57b036bef2381473",
                "execution_seconds": 2.841238498687744,
                "queue_seconds": 0.7480173110961914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-full-w1",
                "transaction_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 3.5892558097839355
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
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-ifnet-reference-rank1-001-development-v1",
        "run_action": "STOP",
        "view_ce_balance_analysis": {
          "contrasts": {
            "G0_minus_J0": {
              "ci95_pp": [
                -1.5817901234567902,
                0.7137345679012346
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.4340277777777778,
              "per_seed_pp": [
                -1.253858024691358,
                0.38580246913580246
              ],
              "per_subject_pp": [
                0.6076388888888888,
                -1.2152777777777777,
                -3.0381944444444446,
                -0.8680555555555556,
                1.6493055555555556,
                -0.08680555555555555,
                -2.951388888888889,
                -0.5208333333333334,
                2.517361111111111
              ]
            },
            "G0_minus_S0": {
              "ci95_pp": [
                -1.3409047067901234,
                0.7426697530864198
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": -0.23148148148148148,
              "per_seed_pp": [
                -0.9259259259259259,
                0.46296296296296297
              ],
              "per_subject_pp": [
                0.9548611111111112,
                -3.3854166666666665,
                0.0,
                0.5208333333333334,
                1.1284722222222223,
                -0.08680555555555555,
                -2.6041666666666665,
                -0.4340277777777778,
                1.8229166666666667
              ]
            },
            "J0_minus_S0": {
              "ci95_pp": [
                -0.636574074074074,
                1.1284722222222223
              ],
              "harmed_at_least_10pp": 0,
              "harmed_at_least_5pp": 0,
              "mean_pp": 0.2025462962962963,
              "per_seed_pp": [
                0.3279320987654321,
                0.07716049382716049
              ],
              "per_subject_pp": [
                0.3472222222222222,
                -2.170138888888889,
                3.0381944444444446,
                1.3888888888888888,
                -0.5208333333333334,
                0.0,
                0.3472222222222222,
                0.08680555555555555,
                -0.6944444444444444
              ]
            }
          },
          "coordinate_schema": [
            "seed",
            "outer",
            "arm"
          ],
          "coordinates": [
            {
              "accuracy_pp": 67.01388888888889,
              "arm": "S0",
              "correct": 386,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 68.05555555555556,
              "arm": "J0",
              "correct": 392,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 65.79861111111111,
              "arm": "G0",
              "correct": 379,
              "count": 576,
              "outer": 0,
              "seed": 0
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "J0",
              "correct": 243,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 39.236111111111114,
              "arm": "G0",
              "correct": 226,
              "count": 576,
              "outer": 1,
              "seed": 0
            },
            {
              "accuracy_pp": 78.125,
              "arm": "S0",
              "correct": 450,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 82.46527777777777,
              "arm": "J0",
              "correct": 475,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 77.60416666666667,
              "arm": "G0",
              "correct": 447,
              "count": 576,
              "outer": 2,
              "seed": 0
            },
            {
              "accuracy_pp": 52.951388888888886,
              "arm": "S0",
              "correct": 305,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 53.99305555555556,
              "arm": "J0",
              "correct": 311,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 53.125,
              "arm": "G0",
              "correct": 306,
              "count": 576,
              "outer": 3,
              "seed": 0
            },
            {
              "accuracy_pp": 41.84027777777778,
              "arm": "S0",
              "correct": 241,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 41.145833333333336,
              "arm": "J0",
              "correct": 237,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 40.798611111111114,
              "arm": "G0",
              "correct": 235,
              "count": 576,
              "outer": 4,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "S0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 45.3125,
              "arm": "J0",
              "correct": 261,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 42.88194444444444,
              "arm": "G0",
              "correct": 247,
              "count": 576,
              "outer": 5,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "S0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 58.15972222222222,
              "arm": "J0",
              "correct": 335,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 55.208333333333336,
              "arm": "G0",
              "correct": 318,
              "count": 576,
              "outer": 6,
              "seed": 0
            },
            {
              "accuracy_pp": 72.22222222222223,
              "arm": "S0",
              "correct": 416,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.04861111111111,
              "arm": "J0",
              "correct": 415,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "G0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 0
            },
            {
              "accuracy_pp": 69.44444444444444,
              "arm": "S0",
              "correct": 400,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.31944444444444,
              "arm": "J0",
              "correct": 382,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 71.35416666666667,
              "arm": "G0",
              "correct": 411,
              "count": 576,
              "outer": 8,
              "seed": 0
            },
            {
              "accuracy_pp": 66.66666666666667,
              "arm": "S0",
              "correct": 384,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 66.31944444444444,
              "arm": "J0",
              "correct": 382,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 69.79166666666667,
              "arm": "G0",
              "correct": 402,
              "count": 576,
              "outer": 0,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 41.666666666666664,
              "arm": "J0",
              "correct": 240,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 42.1875,
              "arm": "G0",
              "correct": 243,
              "count": 576,
              "outer": 1,
              "seed": 4
            },
            {
              "accuracy_pp": 80.03472222222223,
              "arm": "S0",
              "correct": 461,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 81.77083333333333,
              "arm": "J0",
              "correct": 471,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 80.55555555555556,
              "arm": "G0",
              "correct": 464,
              "count": 576,
              "outer": 2,
              "seed": 4
            },
            {
              "accuracy_pp": 48.263888888888886,
              "arm": "S0",
              "correct": 278,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 50.0,
              "arm": "J0",
              "correct": 288,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 49.13194444444444,
              "arm": "G0",
              "correct": 283,
              "count": 576,
              "outer": 3,
              "seed": 4
            },
            {
              "accuracy_pp": 41.31944444444444,
              "arm": "S0",
              "correct": 238,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 40.97222222222222,
              "arm": "J0",
              "correct": 236,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.61805555555556,
              "arm": "G0",
              "correct": 257,
              "count": 576,
              "outer": 4,
              "seed": 4
            },
            {
              "accuracy_pp": 44.09722222222222,
              "arm": "S0",
              "correct": 254,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 41.666666666666664,
              "arm": "J0",
              "correct": 240,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 43.923611111111114,
              "arm": "G0",
              "correct": 253,
              "count": 576,
              "outer": 5,
              "seed": 4
            },
            {
              "accuracy_pp": 61.28472222222222,
              "arm": "S0",
              "correct": 353,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 61.979166666666664,
              "arm": "J0",
              "correct": 357,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 59.02777777777778,
              "arm": "G0",
              "correct": 340,
              "count": 576,
              "outer": 6,
              "seed": 4
            },
            {
              "accuracy_pp": 72.39583333333333,
              "arm": "S0",
              "correct": 417,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 72.74305555555556,
              "arm": "J0",
              "correct": 419,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 71.35416666666667,
              "arm": "G0",
              "correct": 411,
              "count": 576,
              "outer": 7,
              "seed": 4
            },
            {
              "accuracy_pp": 67.53472222222223,
              "arm": "S0",
              "correct": 389,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 69.27083333333333,
              "arm": "J0",
              "correct": 399,
              "count": 576,
              "outer": 8,
              "seed": 4
            },
            {
              "accuracy_pp": 69.27083333333333,
              "arm": "G0",
              "correct": 399,
              "count": 576,
              "outer": 8,
              "seed": 4
            }
          ],
          "gates": {
            "g0_vs_j0_both_seeds_positive": false,
            "g0_vs_j0_mean_at_least_0_5pp": false,
            "g0_vs_s0_both_seeds_positive": false,
            "g0_vs_s0_mean_at_least_1pp": false,
            "g0_vs_s0_subject_risk": true
          },
          "paired_seed_count": 2,
          "subject_count": 9
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-ifnet-reference-rank1-001-development-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-ifnet-reference-rank1-001-development-v1",
      "round_id": "mvcnet-ifnet-reference-rank1-001-development-v1",
      "run": {
        "bundle_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 14.609,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-11-28T05:59:24.487322+00:00",
        "round_id": "mvcnet-ifnet-reference-rank1-001-development-v1",
        "run_prefix": "2026-11-28_mvcnet_reference_rank1_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-28T05:59:31.832854+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-bundle",
              "contract_sha256": "e0d2e6281771ed4c075ed88e0a15b23c74e93d08a3929c472d59a23cac9b961c",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-full-w1",
              "source_manifest_sha256": "08f96c5f82b583e72eb0207e724b2c40b740b3ffcb3b1500ddfb1f532b646690",
              "verified_files": 56
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-28T05:59:35.434402+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T05:59:57.103291+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "e0d2e6281771ed4c075ed88e0a15b23c74e93d08a3929c472d59a23cac9b961c",
                "execution_seconds": 17.75497317314148,
                "queue_seconds": 1.9134023189544678,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-full-w1",
                "transaction_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.668375492095947
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T11:03:20.815857+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "e0d2e6281771ed4c075ed88e0a15b23c74e93d08a3929c472d59a23cac9b961c",
                "execution_seconds": 15805.754630804062,
                "queue_seconds": 3.274580240249634,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-full-w1",
                "transaction_id": "2026-11-28_mvcnet_reference_rank1_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15809.029211044312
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
        "evidence_binding": {
          "analysis_status": "VERIFIED",
          "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
          "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
          "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-tx"
        },
        "next_training_authorized": false,
        "reason": "DEVELOPMENT_GATE_FAILURE",
        "round_id": "mvcnet-damvnet-001-development-v1",
        "run_action": "STOP",
        "verified_analysis": {
          "accuracy_percent": {
            "B0": 56.12461419753086,
            "F0": 59.32677469135802,
            "G0": 59.70293209876544,
            "P0": 58.46836419753086,
            "S0": 58.46836419753087
          },
          "analysis_role": "development_only_no_paper_claim",
          "analysis_status": "VERIFIED",
          "bootstrap": {
            "interval_role": "descriptive only",
            "replicates": 20000,
            "seed": 20261128,
            "unit": "subject cluster, preserving paired seeds"
          },
          "conditional_risk": {
            "F0_vs_G0": {
              "single_seed_subject_drops_at_least_10_pp": 0,
              "subjects_drop_at_least_5_pp": 0
            },
            "F0_vs_P0": {
              "single_seed_subject_drops_at_least_10_pp": 0,
              "subjects_drop_at_least_5_pp": 0
            }
          },
          "controller_binding": {
            "metric_unit": "accuracy_pp",
            "program_id": "mvcnet",
            "research_stage": "full",
            "round_id": "mvcnet-damvnet-001-development-v1",
            "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
            "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-tx"
          },
          "decision": "NO_SIGNAL",
          "decision_scope": "BNCI2014001, seed 0/4, nine held-check subjects, fixed development protocol",
          "effects": {
            "F0_minus_B0": {
              "ci95_subject_bootstrap_pp": [
                1.1091820987654313,
                5.295138888888888
              ],
              "mean_pp": 3.2021604938271597,
              "per_seed_pp": {
                "0": 3.1635802469135785,
                "4": 3.2407407407407414
              },
              "per_subject_pp": [
                6.076388888888889,
                3.9062500000000036,
                3.21180555555555,
                6.944444444444443,
                -2.170138888888893,
                1.4756944444444464,
                8.159722222222221,
                0.17361111111111427,
                1.0416666666666643
              ]
            },
            "F0_minus_G0": {
              "ci95_subject_bootstrap_pp": [
                -1.408179012345681,
                0.6269290123456774
              ],
              "mean_pp": -0.37615740740740833,
              "per_seed_pp": {
                "0": -0.21219135802469363,
                "4": -0.540123456790123
              },
              "per_subject_pp": [
                0.8680555555555571,
                0.08680555555555713,
                1.64930555555555,
                1.5624999999999964,
                -2.0833333333333357,
                -1.7361111111111107,
                -2.5173611111111107,
                0.6076388888888928,
                -1.8229166666666714
              ]
            },
            "F0_minus_P0": {
              "ci95_subject_bootstrap_pp": [
                0.05787037037037142,
                1.7264660493827182
              ],
              "mean_pp": 0.8584104938271611,
              "per_seed_pp": {
                "0": 2.006172839506173,
                "4": -0.2893518518518508
              },
              "per_subject_pp": [
                0.6944444444444429,
                2.690972222222225,
                0.2604166666666643,
                1.9965277777777786,
                -0.6944444444444464,
                -0.26041666666666785,
                3.0381944444444464,
                0.08680555555555713,
                -0.08680555555555003
              ]
            },
            "F0_minus_S0": {
              "ci95_subject_bootstrap_pp": [
                -0.2893518518518516,
                2.035108024691358
              ],
              "mean_pp": 0.85841049382716,
              "per_seed_pp": {
                "0": 1.2345679012345667,
                "4": 0.4822530864197532
              },
              "per_subject_pp": [
                2.34375,
                -0.2604166666666643,
                1.9097222222222143,
                4.166666666666668,
                0.434027777777775,
                -2.083333333333332,
                1.7361111111111143,
                0.34722222222222143,
                -0.8680555555555571
              ]
            },
            "factorial_interaction_F0_minus_P0_minus_G0_plus_S0": {
              "ci95_subject_bootstrap_pp": [
                -1.3695987654320991,
                0.66550925925926
              ],
              "interpretation": "descriptive factorial interaction; does not alone establish synergy",
              "mean_pp": -0.37615740740740716,
              "per_seed_pp": {
                "0": 0.5594135802469127,
                "4": -1.311728395061727
              },
              "per_subject_pp": [
                -0.78125,
                3.0381944444444464,
                0.0,
                -0.6076388888888928,
                -3.211805555555557,
                0.08680555555555358,
                -1.2152777777777786,
                0.34722222222222854,
                -1.0416666666666643
              ]
            }
          },
          "gate_policy": {
            "F0_minus_G0_mean_minimum_pp": 0.5,
            "F0_minus_G0_minimum_positive_subjects": 6,
            "F0_minus_P0_mean_minimum_pp": 0.5,
            "F0_minus_P0_minimum_positive_subjects": 6,
            "F0_minus_S0_mean_minimum_pp": 1.0,
            "ci_is_a_gate": false,
            "each_conditional_contrast_maximum_single_seed_subject_drops_at_least_10_pp": 0,
            "each_conditional_contrast_maximum_subjects_drop_at_least_5_pp": 0,
            "each_required_seed_difference_strictly_positive": true,
            "maximum_subjects_drop_at_least_10_pp_vs_S0": 0,
            "maximum_subjects_drop_at_least_5_pp_vs_S0": 1,
            "rounding_used_for_gate_evaluation": false
          },
          "gates": {
            "acm_conditional_value": false,
            "acm_individual_risk": true,
            "acm_positive_subjects": false,
            "acm_seed_direction": false,
            "individual_risk": true,
            "primary_seed_direction": true,
            "primary_utility": false,
            "view_ratio_conditional_value": true,
            "view_ratio_individual_risk": true,
            "view_ratio_positive_subjects": true,
            "view_ratio_seed_direction": false
          },
          "individual_risk_vs_S0": {
            "per_subject_F0_minus_S0_pp": [
              2.34375,
              -0.2604166666666643,
              1.9097222222222143,
              4.166666666666668,
              0.434027777777775,
              -2.083333333333332,
              1.7361111111111143,
              0.34722222222222143,
              -0.8680555555555571
            ],
            "subjects_drop_at_least_10_pp": 0,
            "subjects_drop_at_least_5_pp": 0
          },
          "intake": {
            "contract_file_sha256": "f1f07cb7f2f61730c694798f1a34f541924e18f048337589c4369b6017b0ca68",
            "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
            "historical_reference": {
              "arms": [
                "B0",
                "S0",
                "G0"
              ],
              "path": "./ai4s\\programs\\mvcnet\\research\\damvnet_001_20261128\\reuse\\RESULT.json",
              "sha256": "269a2f16f652085ba873d29865a26ec1f09541d6360afc3d42460287adcd9c5b"
            },
            "new_run": {
              "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
              "fit_seal_sha256": "2101bdfee05a8ca41d317afc2b3346e5840e26ee3d79ea11af97cd74282670b2",
              "new_arms": [
                "P0",
                "F0"
              ],
              "new_check_count": 36,
              "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1"
            },
            "trial_order_and_label_identity": "all 90 cells matched the exact frozen split and paired references",
            "verified_prediction_cells": 90
          },
          "limitation": "A positive screen is development evidence only and does not establish independent confirmation or synergy.",
          "matrix": {
            "arms": [
              "B0",
              "S0",
              "P0",
              "G0",
              "F0"
            ],
            "external_trial_label_identity_check_required": true,
            "per_cell_count": 576,
            "rows": 90,
            "seeds": [
              0,
              4
            ],
            "subjects": [
              0,
              1,
              2,
              3,
              4,
              5,
              6,
              7,
              8
            ]
          },
          "schema": "damvnet-001-five-arm-development-analysis-v1"
        }
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-damvnet-001-development-v1_repair1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-damvnet-001-development-v1-repair1",
      "round_id": "mvcnet-damvnet-001-development-v1",
      "run": {
        "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-bundle",
        "campaign_budget_check": {
          "cap_seconds": 172800,
          "closeout_reserve_seconds": 3600,
          "prior_verified_queue_seconds": 583.1742627620697,
          "remaining_seconds": 161365.3798558712,
          "transaction_timeout_seconds": 157494
        },
        "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/runtime/recovery1/transaction_contract.yaml",
        "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 66,
        "estimated_training_hours": 4.125,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 72,
        "recorded_at": "2026-11-28T16:05:16.818629+00:00",
        "round_id": "mvcnet-damvnet-001-development-v1",
        "run_prefix": "2026-11-28_mvcnet_damvnet_001_lab10_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-11-28T16:05:20.736307+00:00",
            "result": {
              "action": "UPLOADED",
              "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-bundle",
              "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
              "existing_files": 0,
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
              "source_manifest_sha256": "d74da757f544e5bc1d69c78ee0369f19d74a6198009a0d9808f178c255615457",
              "verified_files": 66
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-11-28T16:05:23.405523+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-28T16:05:38.944716+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
                "execution_seconds": 13.542948246002197,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
                "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.542948246002197
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-11-29T02:40:41.322884+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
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
    }
  ],
  "continuation_history": [
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T03:28:33.011537+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-2",
      "contract": "research/mvcnet-lab10-l2-seed910-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T03:26:02.352786+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T03:27:18.782335+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l1-seed78-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0",
      "parent_verified_intake": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024_r1b-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "round_slot": 2,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T12:13:26.525251+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-3",
      "contract": "research/mvcnet-lab10-l3-seed1112-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T12:10:11.359621+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T12:10:59.539889+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l2-seed910-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l2-seed910-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l2_seed910_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "round_slot": 3,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T16:09:04.732950+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-4",
      "contract": "research/mvcnet-lab10-l4-seed1314-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T16:08:11.743329+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T16:09:01.873963+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l3-seed1112-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l3-seed1112-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l3_seed1112_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "round_slot": 4,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-01T22:11:00.611170+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-5",
      "contract": "research/mvcnet-lab10-l5-seed1516-fixed1024-v1.0.yaml",
      "created_at": "2026-09-01T20:11:41.403350+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-01T22:10:57.751739+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l4-seed1314-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l4-seed1314-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l4_seed1314_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "round_slot": 5,
      "run_prefix": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-02T04:16:01.581269+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-6",
      "contract": "research/mvcnet-lab10-l6-seed1718-fixed1024-v1.0.yaml",
      "created_at": "2026-09-02T04:15:09.169557+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-02T04:15:58.633356+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l5-seed1516-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l5-seed1516-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-01_ai4s_mvcnet_lab10_l5_seed1516_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "round_slot": 6,
      "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    },
    {
      "bundle_id": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_bundle_fixed1024_r1",
      "campaign_id": "mvcnet-lab10-three-round-fixed1024-20260831",
      "consumed_at": "2026-09-02T08:15:38.984875+00:00",
      "continuation_id": "mvcnet:mvcnet-lab10-three-round-fixed1024-20260831:slot-7",
      "contract": "research/mvcnet-lab10-l7-seed1920-fixed1024-v1.0.yaml",
      "created_at": "2026-09-02T08:14:58.498902+00:00",
      "executor_id": "lab10",
      "frozen_at": "2026-09-02T08:15:36.334393+00:00",
      "parent_decision": "SCREEN_POSITIVE",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-lab10-l6-seed1718-fixed1024-v1.0_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "parent_round_id": "mvcnet-lab10-l6-seed1718-fixed1024-v1.0",
      "parent_verified_intake": "2026-09-02_ai4s_mvcnet_lab10_l6_seed1718_fixed1024_r1-full-w1",
      "program_id": "mvcnet",
      "round_id": "mvcnet-lab10-l7-seed1920-fixed1024-v1.0",
      "round_slot": 7,
      "run_prefix": "2026-09-02_ai4s_mvcnet_lab10_l7_seed1920_fixed1024_r1",
      "status": "CONSUMED_BY_RUN"
    }
  ],
  "discovery_history": [
    {
      "decision": "DISCOVER_NEXT",
      "execution_authorized": false,
      "next_design": {
        "arms": [
          "S0",
          "P0",
          "N0",
          "C0"
        ],
        "contrast": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "data_scope_id": "seven-source-fresh-split63-64-developmental",
        "intervention_id": "source-class-mean-alignment-v01",
        "next_stage": "source_class_mean_alignment_screen",
        "next_transition": "SCREEN_NEW",
        "question_id": "source-class-feature-centroid-alignment",
        "source_evidence_ids": [
          "AI4S-MVCNET-mvcnet-source-class-relation-screen-ccmu-r6",
          "AI4S-MVCNET-mvcnet-source-excluded-distillation-screen-lab10-r4",
          "AI4S-MVCNET-mvcnet-source-factorized-head-screen-lab10-r2",
          "AI4S-MVCNET-mvcnet-source-risk-screen-lab10-r1",
          "AI4S-MVCNET-mvcnet-cross-objective-collision-screen-lab10-r8",
          "AI4S-MVCNET-mvcnet-vogr-d0-diagnostic-lab10-r1"
        ]
      },
      "record": "ai4s/programs/mvcnet/research/discover_next_20261006/DESIGN_TRANSITION.json",
      "recorded_at": "2026-10-06T09:28:43.591618+00:00",
      "research_brief": {
        "path": "ai4s/programs/mvcnet/research/discover_next_20261006/RESEARCH_BRIEF.md",
        "sha256": "d0d8dbb792e3b8efd8b76169cbded97c93db9aac2918864a222208d8c1384d9a"
      },
      "run_action": "DESIGN_ONLY",
      "runtime_status_preserved": "COMPLETE_MAX_ROUNDS",
      "sha256": "e2ec1a8b50b278b5d90c4a89d81023e902dda747a862fe678a6ae8130c770fb1",
      "status": "DESIGN_READY"
    },
    {
      "decision": "DISCOVER_NEXT",
      "execution_authorized": false,
      "next_design": {
        "arms": [
          "S0",
          "P0",
          "N0",
          "C0"
        ],
        "contrast": [
          "P0-S0",
          "P0-N0",
          "P0-C0"
        ],
        "data_scope_id": "seven-source-prospective-split65-66-developmental",
        "eligible_for_training": false,
        "intervention_id": "source-disjoint-head-meta-v01",
        "method_originality": "known MLDG(FC)/ANIL mechanism; no originality claim",
        "next_stage": "source_disjoint_head_meta_screen",
        "next_transition": "SCREEN_NEW",
        "qualification_state": "INCOMPLETE; strict profile-source occupancy unproven",
        "question_id": "source-shared-readout-update-compatibility",
        "source_evidence_ids": [
          "AI4S-MVCNET-mvcnet-source-class-mean-alignment-screen-ccmu-r1",
          "AI4S-MVCNET-mvcnet-source-class-relation-screen-ccmu-r6",
          "AI4S-MVCNET-mvcnet-source-excluded-distillation-screen-lab10-r4",
          "AI4S-MVCNET-mvcnet-source-factorized-head-screen-lab10-r2",
          "AI4S-MVCNET-mvcnet-source-risk-screen-lab10-r1",
          "AI4S-MVCNET-mvcnet-vogr-d0-diagnostic-lab10-r1",
          "AI4S-MVCNET-mvcnet-conv-sam-screen-lab10-r7",
          "AI4S-MVCNET-mvcnet-srtd-d0-diagnostic-lab10-r1"
        ]
      },
      "record": "ai4s/programs/mvcnet/research/discover_next_20261007/DESIGN_TRANSITION.json",
      "recorded_at": "2026-10-07T10:49:47.296083+00:00",
      "research_brief": {
        "path": "ai4s/programs/mvcnet/research/discover_next_20261007/RESEARCH_BRIEF.md",
        "sha256": "8b12d317fb3432f2bcf6602d561ce2bdefb08ef5f7c7504d239d2360208e4ddf"
      },
      "run_action": "DESIGN_ONLY",
      "runtime_status_preserved": "COMPLETE_MAX_ROUNDS",
      "sha256": "259851ae3385f4244ca19a4405355d272ee6a42af33d72ac4e78a4dc2056e0b9",
      "status": "DESIGN_READY_QUALIFICATION_PENDING",
      "superseded_as_current_design_at": "2026-10-09T14:03:40.583171+08:00",
      "superseded_reason": "consumed by head-meta campaign and closed by r4; preserve historical qualification snapshot"
    }
  ],
  "discovery_transition": {
    "decision": "DISCOVER_NEXT",
    "execution_authorized": false,
    "governance_chain_id": "mvcnet-transaction-v3.1",
    "next_design": {
      "arms": [
        "S0",
        "N0",
        "P0",
        "C0"
      ],
      "data_scope_id": "prospective-seven-source-developmental-not-frozen",
      "eligible_for_training": false,
      "execution_authorized": false,
      "intervention_id": "augmentation-readout-separation-v01",
      "mechanism_contrasts": [
        "P0-N0",
        "P0-C0"
      ],
      "method_originality": "known-mechanism-adaptation; novelty-unverified",
      "primary_contrast": "P0-S0",
      "qualification_state": "synthetic_only; actual_runner_GPU_and_frozen_contract_pending",
      "question_id": "augmentation-specific-training-readout",
      "review_verdict": "ACCEPT_WITH_LIMITS"
    },
    "record": "ai4s/programs/mvcnet/research/discover_next_20261009/DESIGN_TRANSITION.json",
    "recorded_at": "2026-10-09T14:03:40.583171+08:00",
    "research_brief": {
      "path": "ai4s/programs/mvcnet/research/discover_next_20261009/RESEARCH_BRIEF.md",
      "sha256": "fc9529a2a4223cd65c9e4d3f90d986e79e26c85d5a04a03d9a5e1ff8817e4b34"
    },
    "run_action": "DESIGN_ONLY",
    "runtime_status_preserved": "COMPLETE_MAX_ROUNDS",
    "sha256": "b0b279bfddc7484bc0828df87e355423f84b23bea418cbfe585f55c6573d9cfd",
    "status": "DESIGN_READY_QUALIFICATION_PENDING"
  },
  "engineering_diagnosis": {
    "contract": "programs\\mvcnet\\research\\conv_sam\\gpu_diagnosis_r3_20260928\\diagnosis_contract.json",
    "role": "bounded_engineering_fault_reproduction_no_scientific_intake",
    "run_id": "2026-09-28_conv_sam_r3_gpu_trace",
    "status": "COMPLETE_TECHNICAL_ONLY",
    "verification": "programs\\mvcnet\\research\\conv_sam\\GPU_DIAGNOSIS_VERIFY.json"
  },
  "engineering_state_repairs": [
    {
      "at": "2026-09-28T09:51:15.225883+00:00",
      "budget_check": {
        "allowed": true,
        "estimate_basis": "runtime_anchor",
        "expected_training_hours": 7.0,
        "reason": "fits remaining budget",
        "remaining_hours": 8.372
      },
      "reason": "extend-campaign preserves BUDGET_EXHAUSTED despite sufficient newly authorized budget; restore already authorized r4 READY without resetting clocks or authorization"
    }
  ],
  "evidence_status": "mvcnet_017_repair2_active_exact_two_oom_recovery_with_18C_reused_no_claim",
  "external_interruption_recovery": {
    "failed_run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
    "reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
    "recorded_at": "2026-12-02T15:55:14.406709+00:00",
    "replacement_round_id": "mvcnet-paired-temporal-binding-001-development-v1",
    "report": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/REDEPLOYMENT_REPORT.json",
    "research_gate": {
      "hypothesis_id": "mvcnet-paired-temporal-binding-001-development-v1",
      "module_id": "src.models.ai4s.mvcnet.paired_temporal_binding",
      "paired_seed_cap": 5,
      "paired_seeds_after_freeze": [
        0,
        4
      ],
      "transition": "SCREEN_NEW"
    }
  },
  "failed_attempts": [
    {
      "detail": "entrypoint exit=1",
      "failed_run_id": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1-check",
      "failed_status": "failed",
      "reason": "missing_DBConformer_import_dependency_before_P1_check",
      "recorded_at": "2026-08-30T05:40:20.694905+00:00",
      "repaired_by_bundle_id": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1_bundle_r1b",
      "repaired_by_run_prefix": "2026-08-30_ai4s_mvcnet_r01_seed56_b0p1b",
      "round_id": "mvcnet-r01-vcn-p1-new-seed-stability-v0.1"
    },
    {
      "detail": "entrypoint exit=1",
      "failed_run_id": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024-full-w1",
      "failed_status": "failed",
      "reason": "scheduler-only_priority_field_violated_strict_frozen_task_schema_before_training",
      "recorded_at": "2026-08-31T17:18:35.803010+00:00",
      "repaired_by_bundle_id": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_bundle_fixed1024_r1b",
      "repaired_by_run_prefix": "2026-08-31_ai4s_mvcnet_lab10_l1_seed78_fixed1024_r1b",
      "round_id": "mvcnet-lab10-l1-seed78-fixed1024-v1.0"
    },
    {
      "evidence_status": "user_terminal_report_not_verified_intake",
      "failed_run_id": "2026-09-06_mvcnet_tapr_lab10_r2-full-w1",
      "failed_status": "FAILED_USER_REPORTED",
      "reason": "Adam post-step hook API unavailable",
      "recorded_at": "2026-09-06T10:27:20.341324+00:00",
      "repaired_by_bundle_id": "2026-09-06_mvcnet_tapr_lab10_bundle_r3",
      "repaired_by_run_prefix": "2026-09-06_mvcnet_tapr_lab10_r3",
      "round_id": "mvcnet-tapr-v0.1-screen-lab10-r1",
      "source_report_sha256": "21ee877f98f9878be48728f7167c0d1106849f8eb1357e5f0cee2b9155d7e37e"
    },
    {
      "failed_run_id": "2026-09-06_mvcnet_tapr_lab10_r3-full-w1",
      "reason": "resource queue consumed legacy 1800 second smoke timeout",
      "repaired_by_run_prefix": "2026-09-07_mvcnet_tapr_lab10_r4",
      "scientific_result": false,
      "source_ledger_sha256": "78f06469f4096fb5f18d7c29e8df6ebe310d2d87f7b3813f3929c8d69f35b9cb"
    },
    {
      "failed_run_id": "2026-09-07_mvcnet_tapr_lab10_r4-full-w1",
      "reason": "eight nonfinite parameter failures, all on GPU2",
      "repaired_by_run_prefix": "2026-09-07_mvcnet_tapr_lab10_r5",
      "source_archive_sha256": "8356e71140d237b4dcc7c7f478d9243239fca5928f4b7f5716f8594f335c3bef"
    },
    {
      "failed_run_id": "2026-09-07_mvcnet_vogr_lab10_r2-full-w1",
      "reason": "seven nonfinite parameter failures, all on GPU2",
      "repaired_by_run_prefix": "2026-09-07_mvcnet_vogr_lab10_r3",
      "source_archive_sha256": "e73a39c872bbd595770614da736c6a093c2e772ff03226d2c6738cac001812aa"
    },
    {
      "attempt_class": "user_authorized_scheduler_repair_before_any_fit",
      "failed_run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
      "failure_ledger_sha256": "32fb9bcef382f746672b28ad816ee5a0994e599d4969b9ae77fa157f12ae690e",
      "partial_artifacts_eligible": false,
      "reason": "whole-account lock blocked independent GPUs",
      "recorded_at": "2026-09-07T18:29:28.029390+00:00",
      "repaired_by_run_prefix": "2026-09-08_mvcnet_ocst_lab10_r2",
      "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1",
      "scientific_result": false,
      "source_run": {
        "bundle_id": "2026-09-08_mvcnet_ocst_lab10_bundle_r1",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T17:56:46.319278+00:00",
          "path": "ai4s/_work/ocst_20260908/remote_launch/transaction_status.json",
          "sha256": "5c7935f528cf792fdb9b00b62774f32e06e50dd674fded64cebf3092a63b2f79",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.917,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-07T17:55:37.115168+00:00",
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1",
        "run_prefix": "2026-09-08_mvcnet_ocst_lab10_r1",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T17:56:46.319278+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "receipt": "ai4s/programs/mvcnet/research/OCST_UPLOAD_RECEIPT_20260908.json"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T17:56:46.319278+00:00",
            "result": {
              "action": "REMOTE_ACCEPTED",
              "pid": "[REDACTED_MACHINE]",
              "receipt_sha256": "5c7935f528cf792fdb9b00b62774f32e06e50dd674fded64cebf3092a63b2f79",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T17:56:47.797768+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.4682133197784424,
                "queue_seconds": 44.229721546173096,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": true,
                "wall_seconds": 47.69793486595154
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T17:57:44.666044+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.4672019481658936,
                "queue_seconds": 101.10063004493713,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": true,
                "wall_seconds": 104.56783199310303
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T18:07:03.281334+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.467240810394287,
                "queue_seconds": 659.9768307209015,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": true,
                "wall_seconds": 663.4440715312958
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T18:20:00.195072+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "smoke",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "d622d22d7074801c3ce8aea9c5cd28a912a51869edc8c1e200e1724baee65555",
                "execution_seconds": 3.4663069248199463,
                "queue_seconds": 1044.9685266017914,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r1",
                "waiting_for_resources": false,
                "wall_seconds": 1048.4348335266113
              }
            }
          }
        ]
      },
      "zero_fit_tasks_verified": true
    },
    {
      "attempt_class": "actual_execution_timeout_with_oom_partial_results",
      "failed_run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
      "partial_failure_capture_sha256": "0742ff38c2a3fe77ebd4920c9eed22e00caef00a454c1eefec958a34553073f8",
      "partial_successes": 34,
      "recorded_at": "2026-09-08T04:46:53.855070+00:00",
      "repaired_by_run_prefix": "2026-09-08_mvcnet_ocst_lab10_r3",
      "scientific_result": false,
      "source_run": {
        "bundle_id": "2026-09-08_mvcnet_ocst_lab10_bundle_r2",
        "dispatch_receipt": {
          "observed_at": "2026-09-07T18:30:46.997431+00:00",
          "path": "ai4s/_work/ocst_20260908/r2_launch/transaction_status.json",
          "sha256": "8fa286812d4f2863ac39111570698b74811986f06829d23e33d4a45b987843e2",
          "type": "transaction_ledger"
        },
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.917,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 95,
        "recorded_at": "2026-09-07T18:29:28.029390+00:00",
        "retry_of": "2026-09-08_mvcnet_ocst_lab10_r1-full-w1",
        "round_id": "mvcnet-ocst-v0.1-screen-lab10-r1-repair1",
        "run_prefix": "2026-09-08_mvcnet_ocst_lab10_r2",
        "ssh_alias": "[REDACTED_MACHINE]",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-09-07T18:30:46.997431+00:00",
            "result": {
              "action": "UPLOADED_VERIFIED",
              "receipt": "ai4s/programs/mvcnet/research/OCST_R2_UPLOAD_RECEIPT_20260908.json"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-09-07T18:30:46.997431+00:00",
            "result": {
              "action": "REMOTE_ACCEPTED",
              "pid": "[REDACTED_MACHINE]",
              "receipt_sha256": "8fa286812d4f2863ac39111570698b74811986f06829d23e33d4a45b987843e2",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-07T18:31:38.377396+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "14c6996542e8156d2317325a109d21d9c8962c551d8a21983b2ccc861024081c",
                "execution_seconds": 83.15452837944031,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r2",
                "waiting_for_resources": false,
                "wall_seconds": 83.15452837944031
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-09-08T04:36:58.762237+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "screen",
              "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "14c6996542e8156d2317325a109d21d9c8962c551d8a21983b2ccc861024081c",
                "execution_seconds": 27072.47567009926,
                "queue_seconds": 3115.0681054592133,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-09-08_mvcnet_ocst_lab10_r2-full-w1",
                "transaction_id": "mvcnet-ocst-tx-20260908-r2",
                "waiting_for_resources": false,
                "wall_seconds": 30187.54377555847
              }
            }
          }
        ]
      }
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "engineering_reason": "User instructed no concurrency-count caps; planned scheduler-only interruption and immutable recovery",
      "failed_run_id": "2026-09-10_mvcnet_sfh_lab10_r1-full-w1",
      "partial_artifacts_eligible": "engineering_reuse_until_verified_intake",
      "recorded_at": "2026-09-10T07:34:27.292111+00:00",
      "recovery_manifest": "ai4s/programs/mvcnet/staging/2026-09-10_mvcnet_sfh_lab10_bundle_r2/recovery_source/manifest.json",
      "rerun_task_ids": [
        "N0-seed31-subject2",
        "S0-seed31-subject3",
        "P0-seed31-subject3",
        "N0-seed31-subject3",
        "S0-seed31-subject4",
        "P0-seed31-subject4",
        "N0-seed31-subject4",
        "S0-seed31-subject5",
        "P0-seed31-subject5",
        "N0-seed31-subject5",
        "S0-seed31-subject6",
        "P0-seed31-subject6",
        "N0-seed31-subject6",
        "S0-seed31-subject7",
        "P0-seed31-subject7",
        "N0-seed31-subject7",
        "S0-seed31-subject8",
        "P0-seed31-subject8",
        "N0-seed31-subject8",
        "S0-seed32-subject0",
        "P0-seed32-subject0",
        "N0-seed32-subject0",
        "S0-seed32-subject1",
        "P0-seed32-subject1",
        "N0-seed32-subject1",
        "S0-seed32-subject2",
        "P0-seed32-subject2",
        "N0-seed32-subject2",
        "S0-seed32-subject3",
        "P0-seed32-subject3",
        "N0-seed32-subject3",
        "S0-seed32-subject4",
        "P0-seed32-subject4",
        "N0-seed32-subject4",
        "S0-seed32-subject5",
        "P0-seed32-subject5",
        "N0-seed32-subject5",
        "S0-seed32-subject6",
        "P0-seed32-subject6",
        "N0-seed32-subject6",
        "S0-seed32-subject7",
        "P0-seed32-subject7",
        "N0-seed32-subject7",
        "S0-seed32-subject8",
        "P0-seed32-subject8",
        "N0-seed32-subject8"
      ],
      "reused_task_ids": [
        "N0-seed31-subject0",
        "N0-seed31-subject1",
        "P0-seed31-subject0",
        "P0-seed31-subject1",
        "P0-seed31-subject2",
        "S0-seed31-subject0",
        "S0-seed31-subject1",
        "S0-seed31-subject2"
      ],
      "round_id": "mvcnet-source-factorized-head-screen-lab10-r1",
      "scientific_decision": false,
      "source_ledger": "ai4s/programs/mvcnet/research/source_factorized_head/repair_r2/capture/run/transaction_status.json"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-energy-complementarity-20260910",
      "engineering_reason": "authorized energy device diagnostic recovery after nonfinite on GPU2 and scheduler family OOM",
      "failed_run_id": "2026-09-10_mvcnet_energy_lab10_r1-full-w1",
      "partial_artifacts_eligible": "engineering_reuse_until_verified_intake",
      "recorded_at": "2026-09-11T09:01:05.901282+00:00",
      "recovery_manifest": "ai4s/programs/mvcnet/staging/2026-09-11_mvcnet_energy_lab10_bundle_r2/recovery_source/manifest.json",
      "rerun_task_ids": [
        "C0-seed33-subject7",
        "C0-seed34-subject2",
        "C0-seed34-subject4",
        "S0-seed34-subject5",
        "S0-seed34-subject8",
        "C0-seed34-subject8",
        "P0-seed34-subject8"
      ],
      "reused_task_ids": [
        "C0-seed33-subject0",
        "C0-seed33-subject1",
        "C0-seed33-subject2",
        "C0-seed33-subject3",
        "C0-seed33-subject4",
        "C0-seed33-subject5",
        "C0-seed33-subject6",
        "C0-seed33-subject8",
        "C0-seed34-subject0",
        "C0-seed34-subject1",
        "C0-seed34-subject3",
        "C0-seed34-subject5",
        "C0-seed34-subject6",
        "C0-seed34-subject7",
        "P0-seed33-subject0",
        "P0-seed33-subject1",
        "P0-seed33-subject2",
        "P0-seed33-subject3",
        "P0-seed33-subject4",
        "P0-seed33-subject5",
        "P0-seed33-subject6",
        "P0-seed33-subject7",
        "P0-seed33-subject8",
        "P0-seed34-subject0",
        "P0-seed34-subject1",
        "P0-seed34-subject2",
        "P0-seed34-subject3",
        "P0-seed34-subject4",
        "P0-seed34-subject5",
        "P0-seed34-subject6",
        "P0-seed34-subject7",
        "S0-seed33-subject0",
        "S0-seed33-subject1",
        "S0-seed33-subject2",
        "S0-seed33-subject3",
        "S0-seed33-subject4",
        "S0-seed33-subject5",
        "S0-seed33-subject6",
        "S0-seed33-subject7",
        "S0-seed33-subject8",
        "S0-seed34-subject0",
        "S0-seed34-subject1",
        "S0-seed34-subject2",
        "S0-seed34-subject3",
        "S0-seed34-subject4",
        "S0-seed34-subject6",
        "S0-seed34-subject7"
      ],
      "round_id": "mvcnet-energy-complementarity-screen-lab10-r1",
      "scientific_decision": false,
      "source_ledger": "ai4s/programs/mvcnet/research/energy_complementarity/failure_capture_r1/run/transaction_status.json"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-energy-complementarity-20260910",
      "engineering_reason": "bounded operational retry after nonfinite diagnostic was not reproduced; original scheduler OOM remains; root cause unresolved",
      "failed_run_id": "2026-09-11_mvcnet_energy_lab10_r2-full-w1",
      "partial_artifacts_eligible": "engineering_reuse_until_verified_intake",
      "recorded_at": "2026-09-11T09:10:36.901187+00:00",
      "recovery_manifest": "ai4s/programs/mvcnet/staging/2026-09-11_mvcnet_energy_lab10_bundle_r3/recovery_source/manifest.json",
      "rerun_task_ids": [
        "C0-seed33-subject7",
        "C0-seed34-subject2",
        "C0-seed34-subject4",
        "S0-seed34-subject5",
        "S0-seed34-subject8",
        "C0-seed34-subject8",
        "P0-seed34-subject8"
      ],
      "reused_task_ids": [
        "C0-seed33-subject0",
        "C0-seed33-subject1",
        "C0-seed33-subject2",
        "C0-seed33-subject3",
        "C0-seed33-subject4",
        "C0-seed33-subject5",
        "C0-seed33-subject6",
        "C0-seed33-subject8",
        "C0-seed34-subject0",
        "C0-seed34-subject1",
        "C0-seed34-subject3",
        "C0-seed34-subject5",
        "C0-seed34-subject6",
        "C0-seed34-subject7",
        "P0-seed33-subject0",
        "P0-seed33-subject1",
        "P0-seed33-subject2",
        "P0-seed33-subject3",
        "P0-seed33-subject4",
        "P0-seed33-subject5",
        "P0-seed33-subject6",
        "P0-seed33-subject7",
        "P0-seed33-subject8",
        "P0-seed34-subject0",
        "P0-seed34-subject1",
        "P0-seed34-subject2",
        "P0-seed34-subject3",
        "P0-seed34-subject4",
        "P0-seed34-subject5",
        "P0-seed34-subject6",
        "P0-seed34-subject7",
        "S0-seed33-subject0",
        "S0-seed33-subject1",
        "S0-seed33-subject2",
        "S0-seed33-subject3",
        "S0-seed33-subject4",
        "S0-seed33-subject5",
        "S0-seed33-subject6",
        "S0-seed33-subject7",
        "S0-seed33-subject8",
        "S0-seed34-subject0",
        "S0-seed34-subject1",
        "S0-seed34-subject2",
        "S0-seed34-subject3",
        "S0-seed34-subject4",
        "S0-seed34-subject6",
        "S0-seed34-subject7"
      ],
      "round_id": "mvcnet-energy-complementarity-screen-lab10-r2",
      "scientific_decision": false,
      "source_ledger": "ai4s/programs/mvcnet/research/energy_complementarity/recovery_r2/capture/run/transaction_status.json"
    },
    {
      "attempt_class": "user_authorized_scheduler_repair_before_any_fit",
      "campaign_id": "mvcnet-source-selection-transfer-d0-20260911",
      "failed_run_id": "2026-09-11_mvcnet_sstd0_lab10_r1-full-w1",
      "failure_ledger_sha256": "3729b7e29f156e399a816bb4703c1cc045e54277e5428c05d499297b8d7034be",
      "partial_artifacts_eligible": false,
      "reason": "r1 smoke timeout during resource admission; no scientific task started",
      "recorded_at": "2026-09-12T08:37:33.697491+00:00",
      "repaired_by_bundle_id": "2026-09-12_mvcnet_sstd0_lab10_bundle_r2",
      "repaired_by_run_prefix": "2026-09-12_mvcnet_sstd0_lab10_r2",
      "round_id": "mvcnet-source-selection-transfer-d0-lab10-r1",
      "scientific_result": false,
      "source_contract_sha256": "6af4a173b4d12a501527c4c96b66efb679273f0f71a0c5a9cc594da5bd75f68e",
      "zero_fit_tasks_verified": true
    },
    {
      "reason": "USER_RESOURCE_REVISION_7680_TOTAL",
      "recorded_at": "2026-09-13T01:04:10.603742+00:00",
      "repaired_by_run_prefix": "2026-09-13_mvcnet_sstd0_lab10_r3",
      "round_id": "mvcnet-source-selection-transfer-d0-lab10-r2",
      "scientific_result": false,
      "source_contract_sha256": "444a985cef226691e75e0243814f5e7d6ca7f726098341c349ab46395f87423a",
      "source_ledger_sha256": "89bc814a3633e69991809e4148a41533e75093994a1c0824a10a22aed07807fa",
      "source_run_id": "2026-09-12_mvcnet_sstd0_lab10_r2-full-w1",
      "source_smoke_preserved": true,
      "stop_receipt_sha256": "6433b3d7942caf18ef8fdec6429784ad04f998b90940e3a4fffa55e101491810"
    },
    {
      "contract_sha256": "da616313867f0097ab132b750c141554ed09e125fa6ebc4cfad32bdb1f3fa2eb",
      "reason": "execution_budget_stop_extended_by_user",
      "recorded_at": "2026-09-13T05:29:12.094452+00:00",
      "remaining_tasks": [
        "train-seed36-outer0",
        "train-seed36-outer1",
        "train-seed36-outer2",
        "train-seed36-outer3",
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6",
        "train-seed36-outer7",
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-13_mvcnet_sstd0_lab10_r4-full-w1",
      "reused_tasks": [
        "train-seed35-outer0",
        "train-seed35-outer1",
        "train-seed35-outer2",
        "train-seed35-outer3",
        "train-seed35-outer4",
        "train-seed35-outer5",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed35-outer8"
      ],
      "run_id": "2026-09-13_mvcnet_sstd0_lab10_r3-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260913-r3"
    },
    {
      "contract_sha256": "8e6bb74ef9c449bcf5d1599eb41574184421ea3a5d68156fe1e271033a644a60",
      "reason": "cuda_oom_bounded_missing_only_recovery",
      "recorded_at": "2026-09-13T16:55:24.642375+00:00",
      "remaining_tasks": [
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6",
        "train-seed36-outer7",
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r5-full-w1",
      "reused_tasks": [
        "train-seed35-outer5",
        "train-seed35-outer0",
        "train-seed35-outer3",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed35-outer2",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer3",
        "train-seed36-outer0",
        "train-seed36-outer2",
        "train-seed36-outer1"
      ],
      "run_id": "2026-09-13_mvcnet_sstd0_lab10_r4-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260913-r4"
    },
    {
      "contract_sha256": "e2a567a1d84a706ebb04b028f1218ea269ea10375b78bbb0aeb2f11ded245ca3",
      "reason": "cuda_oom_bounded_missing_only_recovery",
      "recorded_at": "2026-09-14T04:22:27.235564+00:00",
      "remaining_tasks": [
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r6-full-w1",
      "reused_tasks": [
        "train-seed35-outer5",
        "train-seed36-outer3",
        "train-seed35-outer0",
        "train-seed36-outer0",
        "train-seed35-outer3",
        "train-seed36-outer2",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed36-outer1",
        "train-seed35-outer2",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer7",
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6"
      ],
      "run_id": "2026-09-14_mvcnet_sstd0_lab10_r5-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260914-r5"
    },
    {
      "contract_sha256": "42e57443ab22da82bd686dbedae420bf404581ba2c2e1830b5229e0385cb6664",
      "reason": "cuda_oom_bounded_missing_only_recovery",
      "recorded_at": "2026-09-14T14:46:08.342240+00:00",
      "remaining_tasks": [
        "train-seed36-outer8"
      ],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r7-full-w1",
      "reused_tasks": [
        "train-seed35-outer5",
        "train-seed36-outer3",
        "train-seed35-outer0",
        "train-seed36-outer0",
        "train-seed35-outer3",
        "train-seed36-outer2",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed36-outer1",
        "train-seed35-outer2",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer7",
        "train-seed36-outer4",
        "train-seed36-outer5",
        "train-seed36-outer6"
      ],
      "run_id": "2026-09-14_mvcnet_sstd0_lab10_r6-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260914-r6"
    },
    {
      "contract_sha256": "f0f463f54dc2186e0bfca5d728c497f5a92f2adbe1fb546eeca44548de756242",
      "reason": "cross_check_model_return_interface_repair_no_training",
      "recorded_at": "2026-09-14T15:28:04.530324+00:00",
      "remaining_tasks": [],
      "replacement_run_id": "2026-09-14_mvcnet_sstd0_lab10_r8-full-w1",
      "reused_tasks": [
        "train-seed36-outer7",
        "train-seed35-outer5",
        "train-seed36-outer3",
        "train-seed35-outer0",
        "train-seed36-outer0",
        "train-seed35-outer3",
        "train-seed36-outer2",
        "train-seed36-outer4",
        "train-seed35-outer8",
        "train-seed35-outer1",
        "train-seed36-outer1",
        "train-seed35-outer2",
        "train-seed36-outer5",
        "train-seed35-outer4",
        "train-seed35-outer6",
        "train-seed35-outer7",
        "train-seed36-outer6",
        "train-seed36-outer8"
      ],
      "run_id": "2026-09-14_mvcnet_sstd0_lab10_r7-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-sstd0-tx-20260914-r7"
    },
    {
      "attempt_class": "planned_capacity_adjustment",
      "contract_sha256": "38b88c774f9c2349edbeb7e5b492c2ed81ccad420ee2456afeed2ed93696acb0",
      "evidence_ref": "ai4s/programs/mvcnet/research/shared_subnetwork/resource_r2/STOP_EVIDENCE.json",
      "reason": "user requests measured-peak plus512MiB reserve; no tasks started",
      "recorded_at": "2026-09-14T17:51:35.500045+00:00",
      "replacement_run_id": "2026-09-15_mvcnet_ssn_lab10_r2-full-w1",
      "run_id": "2026-09-15_mvcnet_ssn_lab10_r1-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r1"
    },
    {
      "attempt_class": "bounded_oom_missing_only_recovery",
      "contract_sha256": "fd497d056abc9cdacb39fc6627d28dee3a1df632f16599c0d301bec43649d5d0",
      "evidence_ref": "ai4s/programs/mvcnet/research/shared_subnetwork/recovery_r3/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-15T07:06:13.012664+00:00",
      "remaining_training": 42,
      "replacement_run_id": "2026-09-15_mvcnet_ssn_lab10_r3-full-w1",
      "reused_training": 12,
      "run_id": "2026-09-15_mvcnet_ssn_lab10_r2-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-shared-subnetwork-tx-20260915-r2"
    },
    {
      "attempt_class": "bounded_oom_missing_smoke_recovery",
      "contract_sha256": "836317c6e1e20d6cd7a1e3afbf63344f6073b0fb89c2a627a681190e006c0913",
      "evidence_ref": "ai4s/programs/mvcnet/research/contrastive_factorial/recovery_r2/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-15T17:26:41.540391+00:00",
      "replacement_run_id": "2026-09-15_mvcnet_ccf_lab10_r2-full-w1",
      "run_id": "2026-09-15_mvcnet_ccf_lab10_r1-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r1"
    },
    {
      "attempt_class": "bounded_oom_missing_training_recovery",
      "contract_sha256": "5edad2203718cffb02d1cba9d5476388b7665ee4bfe750b58d6bc728fa304ec5",
      "evidence_ref": "ai4s/programs/mvcnet/research/contrastive_factorial/recovery_r3/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-16T04:01:08.957913+00:00",
      "replacement_run_id": "2026-09-15_mvcnet_ccf_lab10_r3-full-w1",
      "run_id": "2026-09-15_mvcnet_ccf_lab10_r2a-full-w1",
      "scientific_result": false,
      "transaction_id": "mvcnet-contrastive-factorial-tx-20260915-r2a"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "7951dede3c3d527306f68c8bc38433ea18629e851efe35af71fc350f0b96107a",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r2/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-17T05:44:14.865920+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r2-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r1-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 0,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r1"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "afa7aa5a347e5e5489dcd78ffd63d9fda87f4b869928750699c0ff26f98e9ebe",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r3/SOURCE_EVIDENCE.json",
      "recorded_at": "2026-09-17T05:51:26.834512+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r3-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r2-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 0,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r2"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "c28be88306c78e28ba4abdcb6cfbc6bc457ed2cd1bda88f060e1ec2dfb2a910c",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r4/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r4/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R4.md",
      "explicit_user_authorization_sha256": "3ab071b65584650c799c9a3df5ad0f1a054b5dba384101dd169be12aa14b4750",
      "manual_extra_repair": true,
      "recorded_at": "2026-09-17T09:15:01.550182+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r4-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r3-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 2,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r3"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "287d183c7af5f8efc5698b3d8f67c37f22da5425d8268679afc0a1e00a1037d6",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r5/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r5/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R5.md",
      "explicit_user_authorization_sha256": "a0a901235d26ef53bd1a0b08f27e54ca14f13492ea7c7fb1bd709463654e958e",
      "manual_extra_repair": true,
      "recorded_at": "2026-09-17T13:01:54.981952+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r5-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r4-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 5,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r4",
      "unstarted_tasks": 51
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "546201575438b4c1a2922996313bc01410a049b33971d952647e873528501199",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r6/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r6/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R6.md",
      "explicit_user_authorization_sha256": "3885dc0b11099d4d1b7040f95284ec3ddd460df6d6e8d14947f575606e3d8470",
      "manual_extra_repair": true,
      "recorded_at": "2026-09-18T06:56:01.504893+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r6-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r5-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 13,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r5",
      "unstarted_tasks": 43
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "3bbdf04f094bb2dab326513a49939bc53fc8608c28a20ab3142cd12a76db5a3e",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r7/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r7/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R7.md",
      "explicit_user_authorization_sha256": "044183dc4b92c48aac1a02f4c1ae0ff77c14429e4536467be3d87b9e6b52988e",
      "incomplete_train": 13,
      "manual_extra_repair": true,
      "recorded_at": "2026-09-19T02:21:52.463417+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r7-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r6-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 44,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r6"
    },
    {
      "attempt_class": "engineering_capacity_repair",
      "campaign_id": "mvcnet-cross-objective-collision-20260917",
      "contract_sha256": "2b4e683ca16eb48ead0a004ba5a3148b6622a67d0a44aa9a2c08b05949892028",
      "evidence_ref": "ai4s/programs/mvcnet/research/cross_objective_collision/recovery_r8/SOURCE_EVIDENCE.json",
      "explicit_user_authorization_ref": "ai4s/programs/mvcnet/staging/2026-09-17_mvcnet_coc_lab10_bundle_r8/ai4s/programs/mvcnet/research/cross_objective_collision/AUTHORIZATION_R8.md",
      "explicit_user_authorization_sha256": "d3ee0cfef52ca1669951610d25ca3efc662e24f4b66d4efe3e0164e55130a492",
      "incomplete_train": 1,
      "manual_extra_repair": true,
      "recorded_at": "2026-09-19T07:43:26.307662+00:00",
      "replacement_run_id": "2026-09-17_mvcnet_coc_lab10_r8-full-w1",
      "run_id": "2026-09-17_mvcnet_coc_lab10_r7-full-w1",
      "scientific_result": false,
      "scientific_tasks_rerun": 0,
      "successful_tasks": 56,
      "transaction_id": "mvcnet-cross-objective-collision-tx-20260917-r7"
    },
    {
      "attempt_class": "engineering_missing_check_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/dual_atom/repair3/AUTHORIZATION.md",
      "campaign_id": "mvcnet-dual-atom-20260920",
      "reason": "one terminal cuDNN backend check failure, oom=false",
      "recorded_at": "2026-09-23T06:40:11.911056+00:00",
      "remaining_check": [
        "check-N0-seed44-outer8"
      ],
      "replacement_run_id": "2026-09-23_mvcnet_mv03_lab10_r3-full-w1",
      "reused_check": 71,
      "reused_train": 72,
      "scientific_result": false,
      "source_contract_sha256": "446be208600284dfc3041a39f603463770fd63f7020632f8a4ff421dc64dc0fe",
      "source_inventory_sha256": "ca7a223b4dd5f853baf8df22d6b1a8f571e27f82bd21a1e609df335ff370b15f",
      "source_ledger_sha256": "57dc5695ac7155132bd4dcc84749d3cecb6cadc0052b5f7dedae3d2393da3b33",
      "source_run_id": "2026-09-21_mvcnet_mv03_lab10_r2-full-w1",
      "source_transaction_id": "mvcnet-dual-atom-tx-20260921-r2"
    },
    {
      "attempt_class": "engineering_technical_telemetry_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/dual_atom/repair4/AUTHORIZATION.md",
      "campaign_id": "mvcnet-dual-atom-20260920",
      "reason": "r3 smoke execution complete but P0/C0 full-process-memory telemetry absent",
      "recorded_at": "2026-09-24T01:40:59.804767+00:00",
      "remaining_check": [
        "check-N0-seed44-outer8"
      ],
      "replacement_run_id": "2026-09-24_mvcnet_mv03_lab10_r4-full-w1",
      "reused_check": 71,
      "reused_smoke": 4,
      "reused_train": 72,
      "scientific_result": false,
      "source_contract_sha256": "f2e720a332d8d995978f763066c55abc793100f2aaa1aa016bc33cf879b53f26",
      "source_inventory_sha256": "1733b6955353f05394cbbd6db62bdca936d0dd3233a70374235b8cf29c446cfb",
      "source_ledger_sha256": "ec6d998194b98c8801ad64d5e0299cffd69396a56f5dd660a337d59d44362824",
      "source_run_id": "2026-09-23_mvcnet_mv03_lab10_r3-full-w1",
      "source_transaction_id": "mvcnet-dual-atom-tx-20260923-r3"
    },
    {
      "attempt_class": "engineering_finite_cudnn_retry",
      "authorization_ref": "ai4s/programs/mvcnet/research/ordered_pool/repair2/AUTHORIZATION.md",
      "campaign_id": "mvcnet-ordered-pool-20260925",
      "recorded_at": "2026-09-25T15:11:53.754479+00:00",
      "remaining_check": 54,
      "remaining_train": [
        "train-P0-seed49-outer2"
      ],
      "replacement_run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r2-full-w1",
      "reused_train": 53,
      "scientific_result": false,
      "source_contract_sha256": "0c0f1a6c505b02d3273c60a67dc550739761e0c709e5a65257fbbb349822f92e",
      "source_inventory_sha256": "06ec9ce028fbf92fa3c50b2c8156f46652e685555396225d8873b22e5f47b35a",
      "source_run_id": "2026-09-25_mvcnet_ordered_pool_lab10_r1-full-w1",
      "source_transaction_id": "mvcnet-ordered-pool-tx-20260925-r1"
    },
    {
      "attempt_class": "engineering_post_training_seal_metadata_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/source_head_meta/recovery_r3/AUTHORIZATION.md",
      "budget_clock_preserved": true,
      "campaign_id": "mvcnet-source-head-meta-20261008",
      "failed_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
      "new_dispatch_training_equivalent_units": 9,
      "reason": "all 72 training fits succeeded; global seal metadata identity mismatch",
      "recorded_at": "2026-10-08T09:04:34.507439+00:00",
      "remaining_tasks": 73,
      "replacement_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
      "reused_technical": 23,
      "reused_train": 72,
      "round_id": "mvcnet-source-head-meta-screen-ccmu-r2",
      "scientific_result": false,
      "source_contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
      "source_ledger_sha256": "be285b3f5e70650ecd07eafd3500913865501e3f66c124a4bac4951c13f568b6",
      "source_manifest_sha256": "e055dfd5152b81a6a00c65a4f36906921aedd2efddfd6302fb1c5553aa804d22",
      "source_report_sha256": "f05a6bc75a28c68ca5cef1b92fb1953016b3b03a8a5b0e46f3a6734886a58c17",
      "source_run": {
        "bundle_id": "2026-10-08_mvcnet_source_head_meta_ccmu_bundle_r2",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 81,
        "estimated_training_hours": 16.667,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 168,
        "recorded_at": "2026-10-07T17:37:46.338352+00:00",
        "round_id": "mvcnet-source-head-meta-screen-ccmu-r2",
        "run_prefix": "2026-10-08_mvcnet_source_head_meta_ccmu_r2",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-07T17:38:26.550237+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-07T17:38:28.337643+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-07T17:38:41.338575+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "coverage",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 12.424733638763428,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 12.424733638763428
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-07T17:39:33.209612+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 64.29411888122559,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 64.29411888122559
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T02:46:27.130840+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 32878.373270750046,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 32878.373270750046
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T05:31:12.906424+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f7708138f61aaf3eaae14dda54f3068ecb29844ba807d73d7de6c6ff04e9f32a",
                "execution_seconds": 42764.852850437164,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r2",
                "waiting_for_resources": false,
                "wall_seconds": 42764.852850437164
              }
            }
          }
        ]
      }
    },
    {
      "attempt_class": "engineering_post_training_seal_metadata_recovery",
      "authorization_ref": "ai4s/programs/mvcnet/research/source_head_meta/recovery_r4/AUTHORIZATION.md",
      "budget_clock_preserved": true,
      "campaign_id": "mvcnet-source-head-meta-20261008",
      "failed_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
      "new_dispatch_training_equivalent_units": 9,
      "reason": "r3 check entry rejected seal_summary missing operative/finite/shape/identity; all 72 failures occurred before check-data reads; GPU peak 0",
      "recorded_at": "2026-10-08T09:28:27.036406+00:00",
      "remaining_tasks": 73,
      "replacement_run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r4-full-w1",
      "reused_technical": 23,
      "reused_train": 72,
      "round_id": "mvcnet-source-head-meta-screen-ccmu-r3",
      "scientific_result": false,
      "source_contract_sha256": "6f24e4ee7de261ef02e8720dfa03e51019d28b000994f21fc2283c2bb97fe983",
      "source_ledger_sha256": "36951ac48d4ad59d84ba62b98ad78e2e6f6364c736de60dd338df4e39a5df179",
      "source_manifest_sha256": "5da3f176f4c049af586767bce033eda15a584c7dcf2b04cf60bc4e2289b3dfea",
      "source_report_sha256": "3518cef9b9a3967b36d076477c046620db45dfa43f688e7a5229dd2b1dee2534",
      "source_run": {
        "bundle_id": "2026-10-08_mvcnet_source_head_meta_ccmu_bundle_r3",
        "contract": "ai4s/programs/mvcnet/research/mvcnet-source-head-meta-screen-ccmu-r3.yaml",
        "contract_sha256": "6f24e4ee7de261ef02e8720dfa03e51019d28b000994f21fc2283c2bb97fe983",
        "dispatch_status": "REMOTE_ACCEPTED",
        "dispatch_units": 9,
        "estimated_training_hours": 1.852,
        "execution_mode": "ai4s_autopilot",
        "executor_id": "ccmu_lab",
        "planned_units": 168,
        "recorded_at": "2026-10-08T09:04:34.507439+00:00",
        "recovery_of": "2026-10-08_mvcnet_source_head_meta_ccmu_r2-full-w1",
        "round_id": "mvcnet-source-head-meta-screen-ccmu-r3",
        "run_prefix": "2026-10-08_mvcnet_source_head_meta_ccmu_r3",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-10-08T09:05:27.949051+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-10-08T09:05:29.730497+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-10-08T09:05:42.063651+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "diagnostic",
              "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f24e4ee7de261ef02e8720dfa03e51019d28b000994f21fc2283c2bb97fe983",
                "execution_seconds": 11.654631853103638,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-10-08_mvcnet_source_head_meta_ccmu_r3-full-w1",
                "transaction_id": "mvcnet-source-head-meta-tx-20261008-r3",
                "waiting_for_resources": false,
                "wall_seconds": 11.654631853103638
              }
            }
          }
        ]
      }
    },
    {
      "attempt_class": "user_confirmed_redeployment_waiting_resources",
      "engineering_reason": "The original R5 formal Run failed at science node validation before task creation; preserved the failed Run evidence and registered the exact same-round repair1 contract without reusing partial artifacts.",
      "failed_run": {
        "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.89,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-12-02T12:28:12.170854+00:00",
        "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
        "run_prefix": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T12:29:30.595455+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T12:29:34.654294+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T12:31:44.270306+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "70a2034ab918dcb6d8fc51f62963686f3d27c970030a5853b706b67d45898dde",
                "execution_seconds": 3.9108216762542725,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3.9108216762542725
              }
            }
          }
        ]
      },
      "failed_run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
      "partial_artifacts_eligible": false,
      "recorded_at": "2026-12-02T12:43:45.361131+00:00",
      "redeployment_report": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_launch_repair1/REDEPLOYMENT_REPORT.json",
      "round_id": "mvcnet-paired-temporal-binding-001-development-v1"
    },
    {
      "attempt_class": "user_authorized_mvcnet_r5_two_oom_fit_recovery",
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
      "checks_started": 0,
      "engineering_reason": "User authorized repair2 for the exact terminal repair1 Run: reuse only the 18 fully completed C fits, rerun the two OOM fits and 34 unstarted fits under the frozen replacement contract, then perform the 54 checks. Independent remote probe confirmed FAILED terminal, no live Run process, and the source manifest/scheduler hashes match the parent manifest.",
      "failed_run": {
        "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-bundle",
        "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_launch_repair1/SCIENCE_RECOVERY5_REPAIR1_CONTRACT.yaml",
        "contract_sha256": "178edb1417426af35cd79787928b27881abfb38dd15669accb54aef44765d228",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.89,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 108,
        "recorded_at": "2026-12-02T12:43:45.362026+00:00",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5-full-w1",
        "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
        "run_prefix": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-02T12:46:55.057471+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-02T12:47:07.859242+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T12:47:23.506098+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "178edb1417426af35cd79787928b27881abfb38dd15669accb54aef44765d228",
                "execution_seconds": 8.100057363510132,
                "queue_seconds": 5.604743957519531,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13.704801321029663
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-02T14:39:25.091347+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "178edb1417426af35cd79787928b27881abfb38dd15669accb54aef44765d228",
                "execution_seconds": 6564.5286338329315,
                "queue_seconds": 8.268731355667114,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
                "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6572.797365188599
              }
            }
          }
        ]
      },
      "failed_run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_recovery5_repair1-full-w1",
      "oom_fit_attempts": 2,
      "parent_recovery_manifest": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/PARENT_RECOVERY_MANIFEST.json",
      "parent_recovery_manifest_sha256": "78ca61fa76a5d9c991ba8bc96a4160f66e7c9721d677565d6cdf8386fe3ea04f",
      "partial_artifacts_eligible": false,
      "recorded_at": "2026-12-02T15:55:14.404891+00:00",
      "recovery_cost": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/RECOVERY_COST.json",
      "recovery_cost_sha256": "b4050fd435d20e573b9c4624264db6c72c145289b9041d4a1ea0365666b20de2",
      "redeployment_report": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/science_oom_repair2/REDEPLOYMENT_REPORT.json",
      "round_id": "mvcnet-paired-temporal-binding-001-development-v1",
      "scientific_fits": 18,
      "task_attempts": 20,
      "unstarted_fit_tasks": 34
    }
  ],
  "frozen_modules": [
    {
      "evidence_record": "ai4s/programs/mvcnet/research/vbr-r1/execution/repair3/analysis_20261029/PRECISE_CLOSURE.json",
      "frozen_at": "2026-10-28T18:31:35.458828+00:00",
      "module_id": "vcn-view-batch-renorm-v01",
      "prohibited_follow_up": [
        "Extra seeds, reruns or gate changes to rescue the exact v01 configuration",
        "Post-result tuning or rebranding of the same v01 BRN schedule, clipping or recipe",
        "Promoting N0 or secondary contrasts to new training or paper Claim without separate authorization"
      ],
      "reason": "Frozen VBR-R1 screen NO_SIGNAL: P0-S0 +0.019290pp, one negative seed,4/9 positive subjects; close only this fixed developmental instance",
      "status": "FROZEN_EVIDENCE_ONLY"
    },
    {
      "evidence_record": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/PRECISE_CLOSURE.json",
      "frozen_at": "2026-11-04T13:06:08.408292+00:00",
      "module_id": "xsn-cross-source-same-class-negative-protection-v01",
      "prohibited_follow_up": [
        "No extra seeds, changed thresholds, masks, temperature or rescue reruns for this exact configuration",
        "No automatic promotion of control arms, recombinations or ACM training"
      ],
      "reason": "Frozen XSN NO_SIGNAL: P0-S0 -0.192901pp, both seeds negative,5/9positive subjects; exact developmental instance only",
      "status": "FROZEN_EVIDENCE_ONLY"
    }
  ],
  "frozen_output_correction_boundary": {
    "basis": "user direction after verified SRTD-C1",
    "next_design": "ai4s/programs/mvcnet/research/source_factorized_head/PREPARATION.md",
    "preserve": "D0 labeled correctability; prior decisions and VCN-P1 anchor",
    "scope": "current SRTD frozen-logit donor/affine/condition/regularization search",
    "status": "PAUSED_BY_USER"
  },
  "handoff": {
    "completed_at": "2026-08-30",
    "confirmed_by_user": true,
    "note": "MVCNet evidence is imported as anchor, route boundary, or reference only; no proposed-research state transfers.",
    "record": "ai4s/archive/programs/mvcnet/research/PROPOSED_HANDOFF_2026-08-30.md"
  },
  "invalid_repair_authorizations": [
    {
      "authorized_at": "2026-09-03T01:07:08.856607+00:00",
      "reason": "v0.1 的 SCVA 投影未进入官方 MVCNet_LOSO 的优化器与 CVC 损失路径；v0.2 已以 release-owned IFNet 动态回归测试验证投影被优化且仅选择 CVC 表征。",
      "repair_contract": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.2.yaml",
      "repair_round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "source_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.1_decision.yaml",
      "source_round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.1",
      "source_run_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-09T16:30:48.401183+00:00",
      "reason": "CPU generator CUDA smoke mismatch; technical operative field and task data hash binding; no scientific tasks executed",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-srtd-t1-diagnostic-lab10-r2.yaml",
      "repair_round_id": "mvcnet-srtd-t1-diagnostic-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-srtd-t1-diagnostic-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-srtd-t1-diagnostic-lab10-r1",
      "source_run_id": "2026-09-10_mvcnet_srtd_t1_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-21T07:34:58.130254+00:00",
      "reason": "Fix duplicate reserve_mib in admission status merge before first GPU task; no scientific changes or reused partial outputs",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-dual-atom-screen-lab10-r2.yaml",
      "repair_round_id": "mvcnet-dual-atom-screen-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-dual-atom-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-dual-atom-screen-lab10-r1",
      "source_run_id": "2026-09-21_mvcnet_mv03_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-28T06:13:29.441832+00:00",
      "reason": "Explicitly include unchanged dynamically loaded DBConformer source; validate final package initialization; zero science started in r1.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r2.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r1",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-28T06:22:38.629197+00:00",
      "reason": "Second and final bounded engineering repair: retry exact cuDNN initialization failures per task with existing capped attempts/cooldowns; original algorithm and scientific matrix unchanged.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r3.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r3",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r2_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r2",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r2-full-w1"
    },
    {
      "authorized_at": "2026-09-28T08:57:49.289112+00:00",
      "reason": "User authorized one further engineering recovery after idle-GPU original-source replay passed; failed task retries require coordinated peers; add error-only step telemetry; no scientific design change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r4.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r4",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r3_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r3",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r3-full-w1"
    },
    {
      "authorized_at": "2026-09-29T03:13:11.961502+00:00",
      "reason": "User-authorized engineering recovery after independent source-artifact qualification; six failures rerun from seed on alternative GPUs, mandatory finite 16-step production prefix; no nonfinite repair or automatic scientific error retry.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r5.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r5",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r4_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r4",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r4-full-w1"
    },
    {
      "authorized_at": "2026-09-29T08:32:04.144924+00:00",
      "reason": "User-authorized bounded technical repair: missing positive driver-memory sample retries only technical smoke up to existing three-attempt limit, never scientific training; preserve r4 qualified 48 plus six recovery tasks.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r6.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r6",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r5_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r5",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r5-full-w1"
    },
    {
      "authorized_at": "2026-09-29T13:32:17.147385+00:00",
      "reason": "User-authorized memory-only retry admission on any GPU. Preserve 54 training, 53 successful checks and original seal; execute only the remaining N0 check. Idle source scheduler intentionally stopped; no scientific change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r7.yaml",
      "repair_round_id": "mvcnet-conv-sam-screen-lab10-r7",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-conv-sam-screen-lab10-r6_decision.yaml",
      "source_round_id": "mvcnet-conv-sam-screen-lab10-r6",
      "source_run_id": "2026-09-27_mvcnet_conv_sam_lab10_r6-full-w1"
    },
    {
      "authorized_at": "2026-09-30T04:20:48.738372+00:00",
      "reason": "User-authorized bounded engineering retry: preserve 32 independently validated teachers; four failed teachers restart from seed after a finite 16-update prefix. No loss, gradient, precision, data, GPU eligibility, or science matrix change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r2.yaml",
      "repair_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r1",
      "source_run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-09-30T05:19:44.796843+00:00",
      "reason": "User confirmed temporary GPU2 exclusion after repeated finite-gradient failures. Rerun all three technical smokes, then retain the same qualified 32 R1 teachers and retry the same four. No hardware-fault claim; no algorithm or gradient-rule change.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r3.yaml",
      "repair_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r3",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r2_decision.yaml",
      "source_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r2",
      "source_run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r2-full-w1"
    },
    {
      "authorized_at": "2026-10-03T13:30:25.826480+00:00",
      "reason": "User requested repair and rerun; qualify 36 teachers, 18 caches, 53 students independently; retry only train-N0-seed59-outer1, then seal and all 54 checks. No scientific change or cuDNN-error automatic retry.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r4.yaml",
      "repair_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r4",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-excluded-distillation-screen-lab10-r3_decision.yaml",
      "source_round_id": "mvcnet-source-excluded-distillation-screen-lab10-r3",
      "source_run_id": "2026-09-30_mvcnet_source_excluded_distillation_lab10_r3-full-w1"
    },
    {
      "authorized_at": "2026-10-05T13:17:43.794392+00:00",
      "reason": "Bounded technical repair of the R4 global Q-seal/node-result filename collision and Q file-hash comparison; same scientific screen, no reuse of R4 Q seal, students, checks, or GPU-smoke outputs.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r5.yaml",
      "repair_round_id": "mvcnet-source-class-relation-screen-ccmu-r5",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r4_decision.yaml",
      "source_round_id": "mvcnet-source-class-relation-screen-ccmu-r4",
      "source_run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r4-full-w1"
    },
    {
      "authorized_at": "2026-10-05T13:36:09.179082+00:00",
      "reason": "Final bounded technical repair of the R5 C0 GPU-smoke device-routing failure; same scientific screen and frozen matrix, with no reuse of any R5 Q/seal/smoke output or student/check artifact.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r6.yaml",
      "repair_round_id": "mvcnet-source-class-relation-screen-ccmu-r6",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-source-class-relation-screen-ccmu-r5_decision.yaml",
      "source_round_id": "mvcnet-source-class-relation-screen-ccmu-r5",
      "source_run_id": "2026-10-05_mvcnet_source_class_relation_ccmu_r5-full-w1"
    },
    {
      "authorized_at": "2026-10-11T05:20:28.358391+00:00",
      "reason": "same zero-training scientific screen; explicitly authorized new permissive deployment and storage-only memory repair",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1.yaml",
      "repair_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-augmentation-readout-screen-lab10-r1",
      "source_run_id": "2026-10-09_mvcnet_augmentation_readout_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-10-17T05:17:47.373855+00:00",
      "reason": "2026-10-17 user-authorized engineering recovery: verified exact3 complete students; remaining69 original fits; original72 seal before72 checks; same campaign cumulative300h.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1.yaml",
      "repair_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1_decision.yaml",
      "source_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-permissive-redeploy1",
      "source_run_id": "2026-10-11_mvcnet_augmentation_readout_lab10_r1_permissive_redeploy1-full-w1"
    },
    {
      "authorized_at": "2026-10-18T04:11:15.478517+00:00",
      "reason": "2026-10-18 authorized shared-GPU admission margin and bounded OOM recovery; original three students and scientific configuration preserved",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2.yaml",
      "repair_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1_decision.yaml",
      "source_round_id": "mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair1",
      "source_run_id": "2026-10-17_mvcnet_augmentation_readout_lab10_r1_resume69_repair1-full-w1"
    },
    {
      "authorized_at": "2026-10-30T04:05:05.300245+00:00",
      "reason": "Isolated lazy package exports prevent unrelated DBConformer eager import; no scientific task started in failed Run",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-repair1.yaml",
      "repair_round_id": "mvcnet-xsn-r1-screen-lab10-r1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-xsn-r1-screen-lab10-r1",
      "source_run_id": "2026-10-29_mvcnet_xsn_r1_lab10_r1-full-w1"
    },
    {
      "authorized_at": "2026-10-30T20:52:22.854460+00:00",
      "reason": "Explicit cumulative480h extension after frozen cost stop; reuse ten remotely verified completed technical qualifications, same science and fresh scientific fits only",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-budget480.yaml",
      "repair_round_id": "mvcnet-xsn-r1-screen-lab10-r1-budget480",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-xsn-r1-screen-lab10-r1-repair1_decision.yaml",
      "source_round_id": "mvcnet-xsn-r1-screen-lab10-r1-repair1",
      "source_run_id": "2026-10-30_mvcnet_xsn_r1_lab10_r1_repair1-full-w1"
    },
    {
      "authorized_at": "2026-11-04T15:41:10.382694+00:00",
      "budget_reset": false,
      "queue_credit_seconds": 0,
      "reason": "non-operative implementation repair",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/repair1/AUTHORIZATION.json",
      "repair_authorization_sha256": "401affd9c0ff0ca62878e3ca440f43d88e206e4de03cd3cf2b8d65077ff82cfe",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-r1-repair1.yaml",
      "repair_contract_sha256": "c67eb18a7d6915267d13dab4380e4a743fd0d47dc0c8216ec1c3b77c86478286",
      "repair_round_id": "mvcnet-acm-r1-screen-lab10-r1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-acm-r1-screen-lab10-r1",
      "source_run_id": "2026-11-04_mvcnet_acm_r1_lab10_r1-full-w1",
      "stopped_time_credit": false
    },
    {
      "authorized_at": "2026-11-05T13:14:49.287654+00:00",
      "budget_reset": false,
      "provenance_correction": {
        "backup_path": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/PROVENANCE_CORRECTION_BEFORE.json",
        "contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
        "corrected_at": "2026-11-05T13:20:09.233911+00:00",
        "correction_id": "acm-r1-checkrepair2-packfix1-authref-20261105",
        "new_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/AUTHORIZATION.json",
        "new_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
        "old_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/AUTHORIZATION.json",
        "old_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
        "reason": "packfix1 AUTH SHA was recorded with the pre-packfix1 path"
      },
      "queue_credit_seconds": 0,
      "reason": "non-operative implementation repair",
      "repair_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/AUTHORIZATION.json",
      "repair_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-checkrepair2.yaml",
      "repair_contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
      "repair_round_id": "mvcnet-acm-r1-screen-lab10-checkrepair2",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-acm-r1-screen-lab10-r1-repair1_decision.yaml",
      "source_round_id": "mvcnet-acm-r1-screen-lab10-r1-repair1",
      "source_run_id": "2026-11-04_mvcnet_acm_r1_lab10_r1_repair1-full-w1",
      "stopped_time_credit": false
    },
    {
      "authorized_at": "2026-11-06T05:39:46.331383+00:00",
      "reason": "Python 3.9 Path.write_text compatibility before any scheduler task dispatch",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1.yaml",
      "repair_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1-py39fix1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-cue-aligned-two-arm-full-lab10-r1_decision.yaml",
      "source_round_id": "mvcnet-cue-aligned-two-arm-full-lab10-r1",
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
    }
  ],
  "last_decision": {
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
    "decision_record": "ai4s/programs/mvcnet/research/mvcnet-session-covariance-augmentation-001-development-v1_recovery1_decision.yaml",
    "evidence_id": "AI4S-MVCNET-mvcnet-session-covariance-augmentation-001-development-v1-recovery1",
    "role": "exact_negative_boundary"
  },
  "last_run_reconciliation": "ai4s/programs/mvcnet/research/acm-r1/factorial/CONTROLLER_RECONCILIATION_20261116.json",
  "last_verified_intake": {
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
  "last_verified_preflight": {
    "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-bundle-r1",
    "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/QUALIFICATION_RECOVERY5_CONTRACT.json",
    "evidence_role": "engineering_preflight_only_no_performance_claim",
    "executor_id": "lab10",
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
    "interpretation_boundary": "Runtime-capacity evidence only; it is not a B0 comparison, candidate result, or paper claim.",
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
    "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1"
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
    "night_budget_hours": 36.0,
    "queue_time_policy": "exclude_resource_wait",
    "round_index": 0,
    "started_at": "2026-12-01T12:59:44.299990+00:00"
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
      "r
```
