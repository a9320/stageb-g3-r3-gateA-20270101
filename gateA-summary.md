# Gate A · 代理预检（V0–V8）· 执行摘要 · r3 新 run `g3-r3-20270101` · 2027-01-01

- **授权**：用户（Gate 0 = PASS 后）2027-01-01 回复「**确认授权 Gate A 代理预检**」→ `G3-r3-GateA-授权文本-已授权-20270101.md`
- **依据**：G3 任务书 **v1.2 FINAL**（112,582 B `a7afa91f…79d4dc`；GPT建议123 FINAL ACCEPTED）§3.8 Gate A；规格 `G3-专用代理副本-规格与验证计划-v1.2-20270101.md`（9,886 B `0f98a1ed…1271`；含 GPT120 V1 勘误）
- **结果**：**V0–V8 全部 PASS**（V2b 以 attempt4 有效通过；V7 以更正记录为准）；证据目录 `ic27-tmp/g3-r3-20270101/00-precheck/proxy-v11/` + `MANIFEST.sha256`
- **预算监控（Gate A 步 1）**：核验 Gate 0 ② 的同一实例仍在运行——pid **23164**，state ts 13:58:43.233524（age **4.16s** ≤10s）；**未启动第二个监控实例**（`00-budget-monitor-verify.txt`）

## 启动隔离检查（§2.2 ①；Gate A 首条 WSL 操作）
`00-startup-isolation-check.txt`：WSL 13:59 boot（此前空闲停止 → 首条 WSL 命令唤起）→ 脚本 SHA 全匹配（isolation `63eac81f…` / g3 proxy `de4e6357…` / g2 `abfaea7a…` / g1 `3b9982ed…`）→ `g1c_apply_isolation.sh` apply_rc=0（GW=172.18.16.1 DEV=eth0）→ 六项复验 PASS（rule 100 `fwmark 0x1`→table 100；main 无默认路由；table 100 `default via 172.18.16.1`；IPv6 仅 fe80::/64；rp_filter 0/0）→ Docker 仍 masked/inactive×3、drop-in 目录不存在。

## V0–V8 结果
| 步 | 结果 | 证据 |
|---|---|---|
| V0 | `/root/g3/g3_allowlist_proxy.py` 已存在（r2 Gate A 部署）→ **核验 SHA 相符后复用（未 copy）**：10,499 B / sha256 `de4e6357…481ae` MATCH；原 g2/g1 代理与 isolation sha 未变；py_compile rc=0；`--idle-timeout` 0 / -1 / nan / inf / -inf 均 rc=2（argparse error 拒绝） | `V0-deploy-sha-argvalidate.txt` |
| V1 | >60s 单向 HTTPS 下载（`--limit-rate 25k`）：curl_rc=0；HTTP 200；`size_download=2,513,550` == `content-length: 2513550`；`time_total=271.399s` >60；new_connects=1；日志 `normal_eof`（duration **271.624s**，与 time_total 差 0.225s；bytes_upstream_to_client 2,525,739 仅佐证）。**注：服务器文件较 r2 更新（last-modified 2027-01-01 03:23:09；2,513,550 B vs r2 2,513,528 B +22B）；按同层判据（size_download==content-length）记录，不称“与 r2 相同”**。证据由原始件重解析（见「事件/偏离」） | `V1-long-download.txt`、`V1-headers.txt`、`V1-proxy.log` |
| V2a | 18081 idle=5s：CONNECT 200 后两方向静默 → **5.02s** 关闭；日志 `idle_timeout_close` | `V2a-idle-close.txt`、`V2a-proxy.log` |
| V2b | **attempt4（有效）**：18082 idle=**5.0s**（日志确认）；单连接下载 **237.312s** >5s；curl_rc=0；HTTP 200；`size 2,513,550 == CL`；`normal_eof`（duration 237.611s，差 0.30s）；无 `idle_timeout_close`。**GPT 已裁定 PASS**。attempt1（idle5，有效）`--max-time 120` 超时 rc=28 归档 `V2b-attempt1-timeout/`；attempt2/3 因脚本漏 `--idle-timeout 5`（实为 600.0）作废归档 `V2b-attempt2-invalid-idle600-timeout/`、`V2b-attempt3-invalid-idle600/` | `V2b-oneway-active.txt`、`V2b-proxy.log`、`V2b-headers.txt`（+ 3 个尝试归档目录） |
| V2c | 18082 idle=30s：CONNECT 200 → SO_LINGER RST → 日志 `relay_error`（`ConnectionResetError(104)` dir=client_to_upstream，0.627s 内出现） | `V2c-relay-error.txt`、`V2c-proxy.log` |
| V3 | 4 探针全 403：example.com:443 / foo.cdn.alpinelinux.org:443 / cdn.alpinelinux.org:8443 / `GET http://example.com/`；日志含 `deny_not_allowlisted` + `deny_port` | `V3-allowlist-regression.txt`、`V3-proxy.log` |
| V4 | `proxy_start` 含 port 18080 / allow [cdn.alpinelinux.org] / idle_timeout 600.0；V3 deny JSONL；conn_end 三类齐全（V1/V2b `normal_eof`、V2a `idle_timeout_close`、V2c `relay_error`）；payload 关键词计数 0 | `V4-log-format.txt` |
| V5 | `ss -lntup` 仅 127.0.0.1:18080；隔离复验（rule 100 / main 无默认 / table 100 default / IPv6 link-local / rp_filter 0/0）；**直连 bypass 失败（curl rc=7）** | `V5-listen-bypass.txt` |
| V6 | g2→v113 语义 diff（`--strip-trailing-cr`）= **6 hunk**（+85/−10）；raw diff 1 hunk 因 g3 为 CRLF。关键词检查：idle_timeout / _cur_target / normal_eof / idle_timeout_close / relay_error / G3_PROXY_LOG_FAIL / faillog / math.isfinite / proxy_start 全 True（`import math` 检查 False 仅因 import 为逗号合并行 `import argparse, datetime, json, math, …`，该行含 math） | `V6-diff-stripcr.txt`、`V6-diff-summary.txt`、`V6-diff.txt` |
| V8 | GPT113 流程：`proxy_start` 已写→CONNECT→HTTP/1.1 200→`decision: allowed` 已写（0.003s）→`mv 日志→bak; mkdir 同名目录`→close→`normal_eof`→**0.564s**（≤15s）`.faillog` 出现 `log_write_failed`（orig_event=normal_eof，`IsADirectoryError(21)`）+ stderr `G3_PROXY_LOG_FAIL event=normal_eof` + 代理存活 + 主日志路径为目录；清理恢复 | `V8-logfail-fallback.txt`、`V8-faillog`、`V8-stderr.txt`、`v8/` |
| V7 | 停 18080 主代理 pid 410（14:06:43 SIGTERM）→ 现 `/proc/410` 已消失；WSL `ps` 无 g3_allowlist_proxy 进程；WSL `ss` 18080/18081/18082 无监听；Windows `netstat` 无 18080–82；Windows curl 127.0.0.1:18080 rc=7。**旧 `V7-stop-all-ports.txt` 原样保留；更正记录 `V7-stop-all-ports-correction.txt`（修正 zombie 误判，含 14:28:47 重核）——V7 以更正记录为准 = PASS** | `V7-stop-all-ports.txt`、`V7-stop-all-ports-correction.txt` |

## 事件 / 偏离（如实披露，不覆盖）
1. **WSL 空闲停止 → 13:59 重启**：Gate 0 后无 keepalive（已披露）；Gate A 首条 WSL 命令（13:59:03）唤起 WSL（boot 13:59）。按 §2.2 已在任何 V 测试前完成 SHA→apply→六项复验 PASS（`00-startup-isolation-check.txt`）。
2. **V1 证据重解析**：首份 `V1-long-download.txt` 的自动解析把 CONNECT 响应里的 `Content-Length: 0` 当成 content-length（后接 HTTP/2 块里的 `content-length: 2513550`），且读日志早于 `normal_eof` 落盘（当时显示 dur None）。已从**未改动的原始件**（`V1-headers.txt`、`V1-proxy.log`、`V1-proxy.pid`；curl 原始指标保留）重解析并注明；未重跑 V1、未改原始件。
3. **V2b 多次尝试**：见上表；attempt1 有效但超时；attempt2/3 因脚本漏 `--idle-timeout 5` 无效（归档，不作为判定）；attempt4 有效通过（GPT 裁定 PASS）。
4. **V7 zombie 误判更正**：旧检查以 `/proc/410` 存在判“存活”→ zombie（父进程 driver 未 reap）造成 `main_proxy_alive_after=yes` 误判；旧文件保留，新增 `V7-stop-all-ports-correction.txt`（含当时未记录 `/proc/410/stat` State 字段的限制说明 + 14:28:47 重核）。
5. **链路速度差异（环境）**：本次 WSL→cdn.alpinelinux.org 实测 ~9–11 kB/s（V1 271.4s、V2b4 237.3s；r2 当时 97.9s / 22.8s）；未人为对齐 r2 时长、未改判据；cdn 文件本身更新（+22B，etag/last-modified 已变）。
6. 其他：未启动 Docker Engine；未部署/修改代理（复用 r2 部署的 v1.1.3，SHA 未变）；未改冻结件、未动 r2 EV；预算监控 pid 23164 持续运行。

## 评审请求
- 请 GPT 核验 V0–V8（含 V7 更正记录）与 summary/MANIFEST → 若通过，请签发 **Gate A — PASS**。
- **Gate B（S00–S13 新 run `g3-r3-20270101`）未授权**；Gate A 核验通过后由用户单独授权。
