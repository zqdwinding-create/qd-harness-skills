---
name: qd-harness-run-health-check
displayName: QdHarness · 运行健康检查 SKILL
version: 1.1.0
status: v1.1.0 正式版（对外发布）
description: 被问 qd-harness 运行情况/最近跑得怎么样时用：任务存活、台账活跃、停滞告警、遥测连续性，产出健康结论。
---

> 路径适配：示例中的 `~/.openclaw/workspace/qd-harness/` 为默认引擎部署路径，按你的实际部署替换。

# qd-harness 运行情况检查

task-memory 状态文件是工作日志不是运行健康（收工才更新，常滞后数日），运行证据在 `qd-harness/data/` 与 launchd。四步全只读，结论按「正常/需注意」两级汇报。

## 1. 定时任务存活
```bash
launchctl list | grep qdh
ls -lat ~/.openclaw/workspace/qd-harness/data/console-logs/
```
常驻巡检以 launchd 任务运行（对账巡检 / 派单扫描，标签与时刻以 `launchctl list` 实际输出为准，plist 在 ~/Library/LaunchAgents/）。判据：两个 out.log 当天早上有新写入且对应 err.log 为 0 字节 = 存活；launchctl 首列非 0 = 上次异常退出。

## 2. 台账活跃度与近期变更
台账已按项目分流：新单进 data/task-events/<项目>.jsonl，旧单在 ingress.jsonl——只扫 ingress 会假报零事件，扫全部流：
```bash
cd ~/.openclaw/workspace/qd-harness/data/task-events && python3 -c "
import json, glob
for f in sorted(glob.glob('*.jsonl')):
    for l in open(f):
        e=json.loads(l)
        if e.get('ts','')>='<起始日>': print(f, e['ts'], e['task_id'], e['type'])
"
git -C ~/.openclaw/workspace/qd-harness log --oneline --since="<起始日>"
```
全部流都零事件 = 登记簿安静，无新任务时属正常；转录里有用户派工却零登记 = 漏登异常，排查与补登走转录溯源扫描流程（随引擎仓提供，或按本节第 2 步手工比对）。runtime 追加文件（PROBLEM.md、console-logs/*.jsonl）显示未提交属常态。

## 3. 停滞告警汇总
`tail -30 ~/.openclaw/workspace/qd-harness/PROBLEM.md`，把 `[A-stale-progress]` 行按工单与停滞小时数汇总。逐单定性（假停滞/并入母单/关单/刷新计时）走 qd-harness-stale-ticket-triage 技能，本步只汇总不处置。

## 4. 遥测连续性
shadow_decisions.jsonl 是事件驱动：只在新登记/归入工单时追加一行；派单扫描任务的决策只打印进 out.log 不写它。所以「扫描在跑 + jsonl 连续零新增」若同期台账也无新单 = 正常安静不是断档；只有「台账有新登记事件而 jsonl 无对应新增行」才是写入路径断了。逐日数行数核对（macOS/BSD 与 Linux 的 grep 行为不同：`'A\|B'` 按字面量匹配必得假零，多模式要用 `grep -E 'A|B'`）：
```bash
cd ~/.openclaw/workspace/qd-harness/data/console-logs
for d in 01 02 03 04 05; do printf "12-$d: "; grep -c "2026-12-$d" shadow_decisions.jsonl; done
ls -la shadow_decisions.jsonl
```
真断档才报「需注意」并建议派一个只读巡检 agent 核写入路径；观测管道问题不影响人工派单主链路，不当故障夸大。

## 汇报口径
- 正常：任务存活 + 遥测连续 + 告警有已知归属。
- 需注意：err.log 非 0 字节 / jsonl 断档 / 告警无处置——建议动作单独列出，不埋进进度表。
- IM 通道汇报按部署方字数纪律，结论先行。

## 面板健康验证（2026-12-18 实证补）
- 面板数据源＝宿主 server.js（工作区 dashboard/ 目录，端口与路由以你的部署为准，可用 `lsof -nP -iTCP -sTCP:LISTEN` 查）实时直读事件流，无缓存；`data/panel-live/` 下的 index.html 是一次性导出的静态旧物（mtime 停在导出日），**不要拿它的 mtime 判数据新鲜度**。
- curl 验证法：面板页返 302→登录路由且登录页返 200＝服务与路由健康（鉴权正常，非故障）；API 401 同理。别把 302/401 当故障上报。具体路由以你的部署为准。
- 全簿状态分布统计必须按每单**最后一条事件的 to_status**，不按「最后事件类型」：verdict/close 后追加的对账补记 progress（archived→archived 形态）不改状态，按类型判会把已闭环单误报成未闭环（12-16 实证：按类型统计会显著高估未闭环量（曾出现约 1.7 倍偏差），一律以 to_status 为准）。