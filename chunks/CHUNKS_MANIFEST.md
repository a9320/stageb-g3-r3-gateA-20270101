# CHUNKS_MANIFEST · givegpt.rar · base64 分块（9 块）

**目标文件**：`givegpt.rar`，49685 字节，SHA-256 `2187437eac3bbe403b467443ba15dc331b010cdfcf91ecd91f2a19da63ae9331`。
**拼法**：按 part01 → part09 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 66248 个字符的 base64 串；`base64.b64decode(...)` 后应为 49685 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `6f58e73851b2cbd7ccca4f2922fcaefc3885aafd7f1b5d5950b656ccb29fc87b` | 6000 | `783dee94f7160b7044131cb96326fb9d88a54a701ad56e8c2755afa873bcf37c` |
| `part02.txt` | 8000 | `fbe615d8422399c86eb12354cab1691496e5f498122648b70cb30c6896974c64` | 6000 | `1a57e23944a99fd3c867f8c88060dbaa5c4954ff0d7a7fc60447887f114d054b` |
| `part03.txt` | 8000 | `9d808069469a2ed7f1ebaaf715c0d6d564afa83c7b93304b3433a9549dbcce8a` | 6000 | `c9a928547ea651e4c6a23f9f72aa5e26ddea042cdc9b834ac78da7387bae0043` |
| `part04.txt` | 8000 | `9493ddab68b78e036c65edb4db80752fe7fd125bd166b98ec817943d34133c9f` | 6000 | `7510722f28d236a710bdd80a354ce1df70c87f076f228a2f46c83b7971ca7437` |
| `part05.txt` | 8000 | `0ca641b5cdd3c1a8c3645f82765ebe88540d0bf703f57ffd1c759201762fbf7f` | 6000 | `7a153d43311cc05b20a76dfdfe96a67907105fabf31ca0bf2d9537fbbc3e7654` |
| `part06.txt` | 8000 | `8591d4a38501a2c48aaada6e3275cae5a912f7e03ad847542094b952e6334ea6` | 6000 | `d6e39b2dadad390c15e3d68649e968074d22991b2af338ec63b7702277afa6fc` |
| `part07.txt` | 8000 | `9fefd7917b539dd8054c2dfebd4cd75618f0b51a706845b4a29bf18b0d8908e0` | 6000 | `be5e519794466fbd7a009795bcb386441a6c44dbfe28197ac2e8b2aac5f90dce` |
| `part08.txt` | 8000 | `ee1f349b1d5cacf63df757e952931aa55def1aa364fdcb0d1e73960c2c8ec8fe` | 6000 | `73ab0eeeb351edbccc58b23d40737c1fe14d4ad460360ba2133d10f04ab202a6` |
| `part09.txt` | 2248 | `cb39cbb3a00613756e817182faeb1658e903abf26f4e4ced0372a4e6ec8a0b3d` | 1685 | `86226f93ef051b2215dacaf3aa29a4059d338e31f77c42cd9935f5d593f756c5` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "6f58e73851b2cbd7ccca4f2922fcaefc3885aafd7f1b5d5950b656ccb29fc87b", "decoded_bytes": 6000, "decoded_sha256": "783dee94f7160b7044131cb96326fb9d88a54a701ad56e8c2755afa873bcf37c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "fbe615d8422399c86eb12354cab1691496e5f498122648b70cb30c6896974c64", "decoded_bytes": 6000, "decoded_sha256": "1a57e23944a99fd3c867f8c88060dbaa5c4954ff0d7a7fc60447887f114d054b"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "9d808069469a2ed7f1ebaaf715c0d6d564afa83c7b93304b3433a9549dbcce8a", "decoded_bytes": 6000, "decoded_sha256": "c9a928547ea651e4c6a23f9f72aa5e26ddea042cdc9b834ac78da7387bae0043"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "9493ddab68b78e036c65edb4db80752fe7fd125bd166b98ec817943d34133c9f", "decoded_bytes": 6000, "decoded_sha256": "7510722f28d236a710bdd80a354ce1df70c87f076f228a2f46c83b7971ca7437"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "0ca641b5cdd3c1a8c3645f82765ebe88540d0bf703f57ffd1c759201762fbf7f", "decoded_bytes": 6000, "decoded_sha256": "7a153d43311cc05b20a76dfdfe96a67907105fabf31ca0bf2d9537fbbc3e7654"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "8591d4a38501a2c48aaada6e3275cae5a912f7e03ad847542094b952e6334ea6", "decoded_bytes": 6000, "decoded_sha256": "d6e39b2dadad390c15e3d68649e968074d22991b2af338ec63b7702277afa6fc"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "9fefd7917b539dd8054c2dfebd4cd75618f0b51a706845b4a29bf18b0d8908e0", "decoded_bytes": 6000, "decoded_sha256": "be5e519794466fbd7a009795bcb386441a6c44dbfe28197ac2e8b2aac5f90dce"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "ee1f349b1d5cacf63df757e952931aa55def1aa364fdcb0d1e73960c2c8ec8fe", "decoded_bytes": 6000, "decoded_sha256": "73ab0eeeb351edbccc58b23d40737c1fe14d4ad460360ba2133d10f04ab202a6"}, {"part": "part09.txt", "chars": 2248, "text_sha256": "cb39cbb3a00613756e817182faeb1658e903abf26f4e4ced0372a4e6ec8a0b3d", "decoded_bytes": 1685, "decoded_sha256": "86226f93ef051b2215dacaf3aa29a4059d338e31f77c42cd9935f5d593f756c5"}]
```

