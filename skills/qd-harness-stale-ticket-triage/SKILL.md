---
name: qd-harness-stale-ticket-triage
displayName: QdHarness · 停滞工单核查与状态处置 SKILL
version: 1.1.0
status: v1.1.0 正式版（对外发布）
description: qd-harness 停滞告警/工单核查/归属分组异常（未分组）用：查已并入母单定性；补 verdict 关单、刷新计时、归属补记或列选项拍板。
---

> 路径适配：示例中的 `~/.openclaw/workspace/qd-harness/` 为默认引擎部署路径，按你的实际部署替换。

# qd-harness 停滞告警/工单核查

登记簿事件流是唯一真相：`qd-harness/data/task-events/` 按分区存放——主账 `ingress.jsonl`，带 `--project` 登记的工单落同名 `<project>.jsonl`（append-only，不改删历史行）。查/流转前先确认工单在哪本账：status_cli/events 默认只读主账，项目账工单不带同一个 `--project` 一律报「工单不存在」。告警入口通常在 `qd-harness/PROBLEM.md` 尾部（`[A-stale-progress]` 行）。

## 定性停滞告警
1. 提取该单事件流，一行一条（时间/类型/状态流转/注记）——先试主账，不存在再查各 `<project>.jsonl`：
```bash
cd qd-harness && grep '"task_id": "<ID>"' data/task-events/ingress.jsonl data/task-events/*.jsonl | python3 -c "
import sys, json
for line in sys.stdin:
    line = line.split(':', 1)[1] if line.startswith('/') else line
    e = json.loads(line)
    p = e.get('payload') or {}
    a = (p.get('attributes') if 'attributes' in p else p) or {}
    note = a.get('note') or a.get('goal') or a.get('title_v2') or ''
    print(e['ts'], e['type'], e['from_status'], '->', e['to_status'], '|', str(note)[:80])
"
```
2. **先找「已并入」**：progress 事件 note 含「已并入 <母单ID>」→ 真实活动在母单；成员单状态不随母单流转是登记簿已知盲区，此类告警多为假停滞，不要按告警文本定性。
3. 读母单（<母单ID>）事件流尾部找 verdict：母单已 done → 底层工作完结，走「补 verdict 关单」；母单仍 registered/in_progress → 问 owner 实况：仍在推进 → 走「刷新停滞计时」；施工完成但无验收记录 → 走「验收缺签」。
4. 盘上核底层工作实况（项目状态文件、挂载/服务实测健康），证据齐才下结论。

## 归属/分组核查（面板显示「未分组」）
1. **禁用 board-snapshot.json 定分组**：其 tasks[].project 每行都是摄取流名 ingress，不是业务项目分组，照它答必错。
2. 真实分组优先级：末条「项目归属更正」note > create 事件 attributes.project > `panel.TASK_PROJECT_OVERRIDE` 常量 > 「未分组」。验证：
```bash
cd qd-harness/engineering/qdharness && python3 - <<'PY'
import sys; sys.path.insert(0, ".")
import events, panel
s = events.load_stream("ingress", events_dir="~/.openclaw/workspace/qd-harness/data/task-events")
print(panel._project_fix_map(s))
PY
```
3. 补归属走 append-only 更正事件（create 不可改写）。先跑 `engineering/scripts/panel_project_fix.py --dry-run` 预览再实跑——它幂等自动补「事件所在流≠ingress」的有流证据单，无流证据单进 no_evidence 清单原样跳过；无证据单须经 owner 拍板标题关键词映射后，写显式 ID→项目清单脚本批量补，不逐张手敲。手工补记追加 progress 事件，note 必须写「项目归属更正：项目名（原因）」——关键词必须是「更正」（写「补记」解析不到），项目名后紧跟 （(，,。;； 之一（破折号等会粘连进项目名）；用 `events.append_event` 追加，后写覆盖先写。
4. 追加后跑第 2 步验证，输出项目名精确一致才收工。新登记漏归属先验数据层再补记：`events._task_attributes(events.load_stream("ingress"), tid)` 应含 project——显式 `--project` 由 ingest_cli 写进 attrs，缺省不写（面板显示「未分组」）并 stderr 软提醒；传了参仍未分组就查 ingest_cli→ingress.ingest 的 attrs 透传链，别只重复补记。`--parent` 归入已有工单时仍禁带 `--project`（见下）。
5. 改 ingest 链路后在隔离台账自检，别碰真登记簿：`events.py` 认 `HARNESS_EVENTS_DIR` 环境变量；先 `import path_constants as pc` 改 `pc.SNAPSHOT_PATH`/`pc.DISPATCH_DECISION_LOG` 再 import views/ingest_cli（否则 refresh_snapshot_safe 拿测试数据覆写真快照），然后 `ingest_cli.main([...])` 断言 attrs 与分区文件，跑完删临时目录。

## 补 verdict 关单 / 状态流转
带 `--project` 登记的工单落分区账，status_cli 必须带同一个 `--project`；状态流转必须先认领（registered 直跳已交付被拒，仅进行中可交付）：
```bash
cd qd-harness/engineering && python3 qdharness/status_cli.py --task <ID> --project <登记时的项目名> --actor <角色标识> --status 进行中
python3 qdharness/status_cli.py --task <ID> --project <登记时的项目名> --actor <角色标识> --status 已交付 --validation-run --validation-detail "<证据链>" --artifact "<报告相对路径>"
```
- 关单类走已交付 + 证据三件套；报「工单不存在」先查分区账再怀疑登记。
- 关单后核对：grep 该 task_id 尾行应出现 `verdict done`（主账工单）或 deliver 事件（分区账）。
- 台账数据（task-events/*.jsonl）与代码改动分开 commit；状态文件（task-memory/*-状态.md）当轮回写收工段。

## 刷新停滞计时（owner 澄清仍在推进）
- 停滞计时看最后一条事件的时间戳，而 `status_cli` 在状态不变时是 no-op（报「已在进行中（无操作）」，不追加任何事件）——刷不了计时。
- 刷新计时用活动追加（写 progress.payload.activity）：
```bash
cd qd-harness/engineering && python3 qdharness/ingest_cli.py --channel <通道名> --sender <发送者标识> --text "<注记：谁何时确认推进中+实质进展>" --parent <ID>
```
- `--parent` 只在默认 ingress 流里校验工单，**禁止带 `--project`**（业务项目名≠流名，带了必报「工单不存在」并往 PROBLEM.md 追加噪音行）。对称盲区（2026-12-18 实证）：**分区账工单（<project>.jsonl）也无法 `--parent` 归入**——校验只扫主账，报同一句「工单不存在」；给分区账工单记活动/注记改用 `status_cli`（带同一 `--project`）或 `events.append_event(project_id, ...)` 追加 progress，不要反复重试 --parent 刷噪音响。
- `done` 为终态不可回退（2026-12-18 实证：done→in_progress/done→checkpointed 均被拒；误签已完成只能 `events.append_event` 追 progress 注记纠正语义，账面以注记为准）；blocked 单处置需先解阻到进行中才能签终态（done→checkpointed 同被拒）。
- 追加后核对：grep 该 task_id 尾行应出现新 progress 事件。

## 验收缺签（施工完成但无 verdict）
- 施工证据齐、但验收依赖用户拍板的观察期/质量结论且无记录 → **不代签 verdict**：列 A/B/C 选项（A 直接关单 / B 派巡检补质量抽查 / C 开整改）让用户拍板，拍板后才落账；请求方若答复「仍在推进」→ 转「刷新停滞计时」。

## 全簿对账（批量清点停滞单）
1. 枚举停滞集按每张工单**最后一条事件的 to_status 字段**过滤（in_progress/registered 为活单候选），不按「最后事件类型」判——verdict/close 之后追加的簿记 progress（type 补齐/归属更正/对账补记）不改变 to_status（如 archived→archived），按事件类型判会把已归档单误判成未闭环；算完总数与 与请求方口径对上才开工。
2. 每张三选一，宁挂不猜：to_status=in_progress 但事件流里有 deliver＝缺验收签字（引擎链交付只写 deliver 不推进状态，verdict 仅指定角色可签发），交付记录在案即可补签；无 deliver 的按完成证据（PROBLEM/日流水销账）签；均在 note 附证据出处。仍在推进→维持进行中+note 写实况与下一步；无证据且近 7 天无活动→标暂停+note「无完成证据，最后活动<日期>，待认领」。registered/blocked 单状态机拒直跳终态，先「进行中」中转再「已完成」两步走（blocked 此举同时解除阻塞）。done 是终态：done→in_progress/checkpointed 一律被拒收，误签已完成改不回，只能 `events.append_event('<流名>', <ID>, 'progress', '<角色标识>', payload={'note': 语义纠正说明})` 追加注记（账面语义以注记为准）——批量签字前先核单据归属。TEST/DEMO/演示单统一归测试组单列，不逐张深挖。
3. 证据源按性价比：项目 TODO/问题台账销账记录 → 当日工作日志 → 交付物目录实存性 → 各仓 git log；出处必须落到具体文件路径（相对路径按 ~/.openclaw/workspace 根解析，找不到先换根再判捏造）。
4. 主线验收抽样回源：随机抽 ≥3 张「已完成」打开其引用文件核对内容相符，再抽台账行与报告逐字一致；append-only 用处置前后 sha256 对账。
5. 收尾实跑 status_cli 查询与 panel.py snapshot-stdout，页面状态分布与报告一致才闭环。