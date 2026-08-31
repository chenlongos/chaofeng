# 第五周工作：代码审查 + 测试报告

审查对象：SimCar 实机探测层（`sim/`、`run_sim.py`、`tools/`、`check.py`）
以及本周对判定口径的改动（`benchmarks/run_bench.py`、`orchestrator/planner.py`、
`orchestrator/judge.py`、`benchmarks/cases.json`、`run.py`）。

环境：macOS / 无第三方依赖（`check.py` 除外，见 §4.4）。
解释器跑了两个：系统 Python 3.9.6，以及 uv 托管的 CPython 3.12.13（见 §3.6）。
审查日期：2026-08-11。

> **原始日志另存一份：[`week5-test-logs.md`](week5-test-logs.md)。**
> 这份是结论，那份是未经删改的完整输出（含探针脚本源码），
> 本文里每一个数字都能在那边查到出处。

---

## 1. 结论先说

**没有发现「把失败粉饰成成功」的虚假判定。** 这套代码在判定这件事上的
基本盘是干净的，而且是本仓库里被显式当成设计目标来做的一件事：

- 判定一律回读 state，不采信接口返回的 `success:true`
  （`sim/client.py` 顶部注释 + `docs/stage2-sim-spec.md` §0 都把这条写成硬约束）；
- `place` 的成功与否用**上帝视角真值**核落点，不用同一份带噪估计
  （`sim/skills.py:207-226`），代码注释原话是「不能让考生自己批卷子」；
- `return_home` 要位置和朝向**双双**达标才算成功（`sim/skills.py:244-246`）；
- 计划执行器遇到未知技能或任一步失败就**中止**，不跳步、不带病往下跑
  （`sim/plan_runner.py:84-126`）；
- 本周对基准判定的改动方向也是**收紧**而不是放宽：解析失败不再退化成 `[]`
  被当成「正确拒绝」，ERROR 不再吃掉分母，新增目标绑定维度
  （`benchmarks/run_bench.py`、`orchestrator/planner.py:264-269`）；
- `orchestrator/judge.py` 主动给自己贴了 `judged_by: "self-report(mock)"` 标签，
  声明那条链路的成功率恒等于 100%、没有信息量——这是把自己的短板写在明处。

还专门有一份**反向考卷** `tools/fault_check.py`（23 项），考的就是「错的会不会
被判成对」。这次实跑 23/23 全过。

审查中确实找到 3 处**判定偏宽**的地方，其中 1 处是真实可复现的假成功路径
（§2.1）。都不是"作弊"，是边界没兜住，改动量都很小。

---

## 2. 审查发现

### 2.1 `place` 的目标不认识时，跳过落点核验直接判成功【要改】

位置：`sim/skills.py:207-226`

```python
truth = truth_resolver(ctx, canonical(target_name))
...
if truth.get("ok") and ball:      # ← 只有进了这个分支才核落点
    ...
    result["success"] = bool(result["success"] and inside)
```

`truth_resolver` 只认识 `ball / bucket / home`，别的名字返回 `ok=False`。
一旦目标名字不在这个表里（比如计划写成 `place(target="桌子")`），
落点核验整段被跳过，`place` 就退化成「松手了就算成功」——
而这正是 `op_place` 注释里点名要防的那件事。

**实测复现**（探针脚本，见 §3.5）：

```
place 桌子 → success = True
  detail   : 放下了，1.0s 回 idle
  evidence : {'arm_state': 'idle', 'has_ball': False, 'ball_xz': [-0.002, 2.914], ...}
  有没有 miss_cm / inside_target 这两项落点证据： False / False
  球实际落在: (-0.0, 2.91)   桶在: (0.0, 5.0)
```

球掉在空地上，日志打绿的，证据里连 `miss_cm` 都没有。

**可达性**：`validate_plan` 只查参数非空、不查语义，所以模型吐一个
`place(target="桌子")` 能过校验直接跑到这里；`--plan-file` 手写计划同理。
目前示例计划都写 `桶`，所以线上那次 5 步跑通不受影响。

**建议改法**：`truth` 解不出来时判失败，别沉默放行。

```python
if not (truth.get("ok") and ball):
    result["success"] = False
    result["detail"] += f"；无法核验落点（{target_name} 没有可用真值），不判成功"
    result["evidence"]["verified"] = False
```

### 2.2 `turn_by` 在命令完全没生效时报成功【建议改】

位置：`sim/primitives.py:250-266`

`send_and_settle` 的第 4 个返回值 `started` 表示「有没有观察到运动」，
`face_to` / `goto` 丢掉它没问题——它们是循环，下一轮重新测量会自己纠回来。
但 `turn_by` 是**单发**，丢掉 `started` 之后就没有任何东西兜底了：

```
turn_by(90) 在命令被吞掉时 → success = True
  detail : 转了 +0.0°（命令 +90.0°）
  evidence: {'turned': 0.0, 'commanded': 90.0}
```

这恰好是本仓库反复强调的那个失效模式（「`success:true` 不是执行成功的证据」）
在自家原语里的一个残留。好在 `evidence.turned=0.0` 如实记了，事后可审计；
调用方只有 `search_for`（转不动会表现为「扫了 360° 没找到」，是个安全的假阴性）
和 `tools/perception_demo.py`，主链路没有调它，所以危害有限。

**建议改法**：`_started` 为 False，或 `|turned|` 远小于命令值时判失败。

### 2.3 `goto` 的近距离豁免会放过超容差的残差【可接受，但要知道】

位置：`sim/primitives.py:109-113`

`distance < 6cm 且 stop_cm <= 6cm` 时直接返回成功，不再看 `STOP_TOLERANCE_CM(4cm)`。
实测：目标 `stop_cm=0`、实际停在 5.5cm，`goto` 判成功。

这是个有明确理由的取舍（站在目标点上算方位角会让 `face_to` 左右横跳，
`docs/stage2-sim-spec.md` 第 6 条有真机实测记录）。而且**外层复核兜住了**：

```
goto(stop_cm=0) 距目标 5.5cm → success = True
return_home                  → success = False | 返回不达标：距起点 5.5cm
```

唯一没有外层复核的消费者是 `op_move_to` 显式传小 `stop_cm` 的情况，
而当前提示词不会产出 `stop_cm` 参数，实际不可达。保持现状可以，
但值得在 `goto` 的 detail 里写清「这是豁免返回，不是达标返回」。

### 2.4 感知模式下 `move_to` 的成功是相对「估计值」判的【设计如此，已被下游兜住】

`move_to` 只能对着自己看到的估计位置判到没到位，这跟真机一致。
实测把球的估计故意偏 3 个单位：

```
move_to 球 → success = True | 已到位，距目标 16.7cm（目标 16.7cm）
  离真球其实还有 50.0cm
  紧接着 pick → success = False | 不在抓取窗口内：距球 16.7cm 偏 +0.0°
```

链路整体没有产生假成功——`pick` 用仿真器自己的 `grabAvailable` 把它拦下了。
这条记在这里是为了说明：**单看 `move_to` 的绿色不能当作「机器人真的到了物体旁边」的证据**，
能当证据的是 `pick` 的 `grabAvailable` 和 `place` 的 `miss_cm`。

---

## 3. 测试结果

全部离线可跑，不需要 API key，不需要浏览器页面。
「uv」列 = 是否在 uv 托管的 CPython 3.12.13 上复跑过（§3.6）；
第 7-11 行属 octos / 编排层，本轮按要求跳过复跑，保留上一轮 3.9.6 的结果。

| # | 命令 | 退出码 | uv | 结果 |
|---|---|---|---|---|
| 1 | `tools/fault_check.py` | 0 | ✅ | **失败路径考卷 23/23** |
| 2 | `tools/llm_offline_check.py` | 0 | ✅ | 8/8 用例符合预期；抽一条合法计划实跑 5/5 步成功 |
| 3 | `tools/calib.py` | 0 | ✅ | 7 条命令全部自停；转向误差 ≤3.08°(1.71%)，直行误差 ≤1.77cm(1.77%) |
| 4 | `tools/perception_demo.py` | 0 | ✅ | 四段性质全部复现；两档衰减相差 51 倍；平滑把平均误差从 4.00cm 压到 2.57cm（-36%） |
| 5 | `run_sim.py --demo` | 0 | ✅ | 5/5 步；落点距桶心 1.3cm；回起点 0.9cm / 朝向残差 +2.4° |
| 6 | `run_sim.py --demo --perception` | 0 | ✅ | 5/5 步；检出率 0.867；raw 3.71cm → est 2.77cm |
| 7 | `run_sim.py --demo --dry-run` | 0 | ✅ | 出计划 + 校验通过后停住，不碰机器人 |
| 8 | `run_sim.py --goal "走到球那里，抓起来"` | 1 | ✅ | 无密钥时干净拒绝，提示缺 `LLM_BASE_URL`/`LLM_API_KEY`，不拿空计划冒充跑过 |
| 9 | `benchmarks/run_bench.py --planner mock` | 0 | — | raw 16/20，final 16/20，绑定 11/12，解析失败 0，error 0；校验层 5/5 |
| 10 | `benchmarks/test_repair.py` | 0 | — | 4 个单测全过 |
| 11 | `run.py "把地上的球捡起来放桌上"` | 0 | — | 4/4 步，5 次尝试（第 2 步重试 1 次后成功） |
| 12 | `run.py "把球捡起来" --retries 0` | 1 | — | 如期在第 2 步失败中止 |
| 13 | `run.py "帮我叠衣服"` | 1 | — | 空计划，报「模型给了空计划」而不是「拆不出步骤」 |
| 14 | `benchmarks/run_bench.py --planner llm`（无环境变量） | 1 | — | 前置检查生效，列出缺失的 `LLM_BASE_URL` / `LLM_API_KEY`，不跑空转 |

### 3.1 几个值得单独说的数

- **`fault_check.py` 23/23**：`reports/README.md` 里写的「23 项」与实跑一致。
  六个考区分别覆盖：解析失败不算正确拒绝、目标绑定错要抓得出、
  垃圾/垃圾桶的子串陷阱、sim 规划层的 `parse_failed` 与 `unsolvable` 不许混、
  抓空必须中止计划、球没进桶时 `place` 必须判失败。
- **基准 c16 被新增的绑定维度抓出来了**：技能序列 `move_to/pick/move_to/place`
  完全正确、`validate_plan` 也过，但参数绑成了 `它 / 下`。
  旧口径给 `raw=OK final=OK`，新口径 `[绑定错]`。这正是本周改判定口径的意义所在。
- **c15/c17/c18/c20 判错**是 mock planner 的规则拆解能力问题，不是判定问题。
  `plan_mock` 本来就不是交付物（README 已声明）。

### 3.2 线上真机（只读探测）

只发了**一次只读的 `/api/car/state`**，没有发任何 `/api/control` 命令，
不会影响别人正在用的仿真器：

```json
{"x": 0.1137, "z": 0.2457, "rotation": 10.1078, "velocity": 0,
 "armState": "idle", "hasBall": false, "isColliding": false,
 "grabAvailable": false, "ballPosition": {"x": -0.0323, "z": 4.8982}}
```

两个发现：

1. **README 里「球进桶，落点距桶心 1.2cm」这条真机结论，被服务端的缓存帧独立佐证了。**
   拿这一帧算：球 `(-0.0323, 4.8982)`，桶 `(0, 5)`，距离
   `hypot(0.0323, 0.1018) / 0.09 = 1.19cm`。和报告里写的 1.2cm 对得上。
   这也同时印证了 `docs/stage2-sim-spec.md` §0 的说法——没有页面连着时，
   state 返回的就是上一个浏览器留下的**缓存帧**。
2. **线上的 `rotation` 是不归一化的**：这一帧是 `10.1078 rad = 579.1°`（归一化后 -140.9°）。
   查了一遍代码：所有参与**判定**的角度运算都过了 `norm()`
   （`rel_angle_deg`、`turn_to_heading`、`op_return_home`），**不受影响**。
   只有 `sim/plan_runner.py:27` 的日志会原样打成 `579.1°`，纯显示问题。

### 3.3 未测到的部分（不要当成已验证）

- **`--mode live` 全链路没跑**：需要浏览器开着仿真器页面。
  本次只做了只读 state 探测，`HttpTransport.send/reset`、重试退避、
  真机上那七个坑的修复代码，这次都**没有执行到**。
- **`--planner llm` / `run_sim.py --goal` 没跑**：环境里一个 LLM 密钥都没有，
  详见 §3.7。`reports/README.md` 里「llm 相关结论一律按未测算」的说法依然成立。
  > **补记 2026-08-14**：密钥已配（DeepSeek `deepseek-v4-pro`），这一条**已不再成立**。
  > 20 条基准 raw/final 20/20、绑定 16/16、零解析失败、零修复轮；
  > 真机也用模型出的计划跑通了五步。详见 `week5-weekly-report.md` §3.6。
  > 本节保留原文不改，因为它记录的是 08-11 审查当时的事实。
- **`check.py` 跑不了**：见 §4.4。

### 3.4 复现方式

```bash
# sim 实机层（本轮重点，uv 下复跑过一遍，见 §3.6）
uv run --python 3.12 --no-project python tools/fault_check.py        # 23/23
uv run --python 3.12 --no-project python tools/llm_offline_check.py
uv run --python 3.12 --no-project python tools/calib.py
uv run --python 3.12 --no-project python tools/perception_demo.py
uv run --python 3.12 --no-project python run_sim.py --demo
uv run --python 3.12 --no-project python run_sim.py --demo --perception

# octos / 编排层（本轮按要求跳过，命令留档）
python3 benchmarks/run_bench.py --planner mock
python3 benchmarks/test_repair.py
python3 run.py "把地上的球捡起来放桌上"
```

`--no-project`：仓库没有 `pyproject.toml`，也不需要——`sim/` 全是标准库。
加这个参数是让 uv 别去找项目、别建虚拟环境，只借它托管的解释器。

以上每条命令的**完整原始输出**都在 [`week5-test-logs.md`](week5-test-logs.md)，
按 §1 sim 层 / §2 探针 / §3 线上只读探测 / §4 octos 层 分好了。

### 3.5 §2 里那些探针

§2.1 / 2.2 / 2.3 / 2.4 的四个结论都来自一个一次性探针脚本
（分别用假 resolver、把 `tp.send` 换成黑洞、构造 5.5cm 目标、故意估偏 3 单位），
在 3.9.6 和 uv 的 3.12.13 上各跑一遍，四条结论完全一致。
脚本没有进仓库——如果要长期守住这几条，建议把 §2.1 和 §2.2 补成
`tools/fault_check.py` 的第七、第八考区，那才是它们该待的地方。

### 3.6 用 uv 复跑一遍（CPython 3.12.13）

仓库没有 `pyproject.toml`，也确实不需要——`sim/` 全是标准库。
所以用 `--no-project` 直接借 uv 托管的解释器跑，不建虚拟环境、不装任何包：

```bash
uv run --python 3.12 --no-project python tools/fault_check.py
uv run --python 3.12 --no-project python tools/llm_offline_check.py
uv run --python 3.12 --no-project python tools/calib.py
uv run --python 3.12 --no-project python tools/perception_demo.py
uv run --python 3.12 --no-project python run_sim.py --demo
uv run --python 3.12 --no-project python run_sim.py --demo --perception
uv run --python 3.12 --no-project python run_sim.py --demo --dry-run
```

7 条全部 exit=0。**而且每一个数字和 3.9.6 那轮逐位相同**：

| 指标 | Python 3.9.6 | uv / CPython 3.12.13 |
|---|---|---|
| 失败路径考卷 | 23/23 | 23/23 |
| `run_sim --demo` | 5/5 步，落点 1.3cm，回起点 0.9cm / +2.4° | 完全一致 |
| `--perception` | 5/5 步，检出率 0.867，raw 3.71 → est 2.77cm | 完全一致 |
| 标定 | 转向 ≤3.08°(1.71%)，直行 ≤1.77cm(1.77%) | 完全一致 |
| 感知演示 | 检出率 0.583，raw 4.00 → est 2.57cm，衰减差 51 倍 | 完全一致 |

这条本身就是一个结论：`fakesim` 的**固定种子 + 虚拟时钟**确实做到了可复现，
跨解释器版本（3.9 → 3.12）都没有漂。基准和考卷的分数因此可以横向比。

另外 `run_sim.py --goal "..."` 在没有密钥时 exit=1，报的是

```
拆解失败：请先设置 LLM_BASE_URL 和 LLM_API_KEY
（需要 LLM_BASE_URL / LLM_API_KEY / LLM_MODEL；只想离线验证规划链路就跑 tools/llm_offline_check.py）
```

——干净地拒绝，没有拿一份空计划冒充"跑过了"。这也算过了一项判定考。

### 3.7 LLM 相关的环境变量：当前一个都没有

按 `orchestrator/planner.py._call_llm` 和 `benchmarks/run_bench.py.REQUIRED_LLM_ENV`
的口径，实测本机状态：

| 变量名 | 必填 | 当前 | 说明 |
|---|---|---|---|
| `LLM_BASE_URL` | 是 | **未设置** | 例：`https://api.openai.com/v1` |
| `LLM_API_KEY` | 是 | **未设置** | 密钥本体 |
| `LLM_MODEL` | 否 | 未设置 | 不填走代码里的默认值 |
| `OPENAI_API_KEY` / `OPENAI_BASE_URL` | — | 未设置 | 本仓库不读这两个 |
| `ANTHROPIC_API_KEY` / `ANTHROPIC_BASE_URL` | — | 未设置 | 同上 |
| `SIMCAR_BASE` / `SIMCAR_CLIENT_ID` | 否 | 未设置 | 不填走 `sim/config.py` 里的默认值 |

环境里也搜不到任何其他含 `LLM` / `API` / `MODEL` 的变量名。
所以 **llm 链路这次仍然是零覆盖**，只有 `tools/llm_offline_check.py`
用手写的"模型输出"覆盖了解析→校验→修复→执行这一段。

> **补记 2026-08-14**：上表是 08-11 的状态。密钥已于 08-14 配好，写在
> `robot-octos-demo/.env`（已被 `.gitignore` 排除，不进仓库）：
> `LLM_BASE_URL=https://api.deepseek.com`、`LLM_MODEL=deepseek-v4-pro`。
> 代码一行未改——DeepSeek 走的就是标准 OpenAI 兼容 `/chat/completions`。

要跑真模型，补上这两个再重跑（密钥别写进仓库）：

```bash
export LLM_BASE_URL=https://api.openai.com/v1
export LLM_API_KEY=sk-xxx
export LLM_MODEL=gpt-4o-mini          # 可选

uv run --python 3.12 --no-project python run_sim.py --goal "走到球那里，抓起来，然后走到桶那里放下，最后原路返回"
```

### 3.8 本轮没测的：octos / 编排层

按要求跳过。涉及的是 `run.py`、`orchestrator/`、`benchmarks/run_bench.py`、
`benchmarks/test_repair.py` 这几处（上一轮在 3.9.6 上跑过，结果见 §3 的表 7-11 行）。

有一处交叉要说明：`tools/fault_check.py` 的第一、二、三考区考的是
`benchmarks/run_bench.py` 的判定函数，所以这次跑考卷时那部分**顺带被覆盖到了**，
23 项全过里包含它们。

---

## 4. 其他小问题

### 4.1 `config.APPROACH_CM` 注释和代码对不上

`sim/config.py:43-44` 注释写「留 1cm 余量防止把球顶跑」，但代码是
`APPROACH_CM = GRAB_REACH_UNIT * UNIT2CM`（16.67），没有减 1cm。
抓取半径 1.5 单位（16.7cm）很宽松，实际不影响成功率，但注释要么改掉、
要么把余量真加上。

### 4.2 `run_bench.py` 的 `assert final_score >= raw_score`

这个不变量本身是对的，也确实追查过：`plan_and_repair` 只在
`validate_plan` 报错时才触发修复，而 `judge_case` 判 `raw_ok=True` 的前提就包含
「过了 `validate_plan`」，所以 `raw_ok=True` 的用例根本不会进修复轮，
断言在当前逻辑下不可达。保留没问题（注释里写明了「宁可报错也不出错报告」），
只提醒一句：它一旦触发会**丢掉整批已跑完的结果**，
换成打印警告 + 在报告 JSON 里落一个 `invariant_violated` 字段会更保险。

### 4.3 `fakesim.reset()` 里的 `self._vt = self._vt`

`sim/fakesim.py:94` 这行是空操作，意图（虚拟时钟不回退）靠的是它下面
`_reset_world()` 没碰 `_vt`。留着当注释可以，但写成注释更清楚。

### 4.4 `check.py` 依赖 `requests`，当前环境跑不起来

`check.py:1` `import requests`，而本机没装（`ModuleNotFoundError`），
README 又写着「无依赖，Python 3.8+ 即可」。这个文件是第五周最早那版
一次性探测脚本，它要问的三个问题（自停？速率？场景几何？）后来都被
`tools/calib.py` 用标准库重写并覆盖了。建议二选一：
删掉，或者移到 `tools/` 下并改成 `urllib`，顺便在 README 里给它一句话交代。

---

## 5. 第五周工作总结

### 做完了什么

把阶段 1 那套全 mock 的编排层，接到了一个**真的会动的东西**上，并且在这个
过程中把「怎么判断一步到底成没成功」这件事重新做了一遍。

**A. 实机层（`sim/`，7 步）**

审查当时的“约 1400 行”是功能尚未收尾时的粗略统计；本次交付按
`sim/**/*.py` 统计为 **1698 行**。两者统计时点不同，不再并列作为规模结论。

| 模块 | 干什么 |
|---|---|
| `client.py` | `bk` 唯一硬件入口；HTTP / 替身两个 transport 同签名；10Hz 轮询；`wait_still` 按位姿判停、`wait_moving` 防叠命令 |
| `fakesim.py` | 本地替身，语义照着线上 bundle 的 `U0/Th/Qo/R0` 对齐，连「球在夹爪里时 `ballPosition` 报局部坐标」这个坑都复现了；虚拟时钟，一整套 demo 跑完不到 1 秒且可复现 |
| `primitives.py` | 闭环原语，统一是「测量 → 下发 → 停稳 → 再测量」，迭代到上限就如实报失败 |
| `perception.py` | FOV 门控 + 距离相关噪声 + 两档置信度衰减，真值留着当 ground truth 算感知误差 |
| `skills.py` | `move_to/pick/place/return_home`；目标解析抽成 resolver，上帝视角和带噪感知可整体替换 |
| `plan_runner.py` | 未知技能中止、失败即停，绝不跳步 |
| `llm_plan.py` | 一句话 → JSON 计划，一次性出全；`unsolvable` 与 `parse_failed` 严格分开 |

**B. 真机上撞出来的七个坑，全部有代码对应**（`docs/stage2-sim-spec.md`）
reset 不生效、起步就贴着桶、掉帧慢十倍、恰好 180° 的转向边界、
偶发 SSL 超时、站在目标点上算方位角、「还没开始」和「已经停了」同形。
这七条不是读文档读出来的，是跑出来的，每条都能指到具体的修法。

**C. 把判定口径收紧了一轮**（本周对 `orchestrator/` 和 `benchmarks/` 的改动）
- 解析失败返回 `None` 而不是 `[]`，不再和「模型明确拒绝」同形；
- ERROR 只给「调用本身失败」，模型吐垃圾照样进分母，不免单；
- 新增目标绑定维度（等价类查表，不做子串匹配），当场抓出 c16 这条老口径的漏网之鱼；
- 每条用例存 `raw_text`，让报告事后可审计；
- 旧报告在 `reports/README.md` 里明确标注「不要引用分数」，并写清高估在哪。

**D. 四把离线的尺子**（`tools/`）
标定、感知演示、规划链路离线验证，以及那份专考「错的会不会被判成对」的失败路径考卷。

### 这周真正的收获

不是「跑通了」，是**搞清楚了什么东西不能当成跑通的证据**：

1. 接口的 `success:true` 不是证据——没有页面连着时它对任何 action 都返回 true；
2. 技能自报的 `success` 不是证据——`skills/*/main` 全是无条件返回 True 的假技能，
   所以 `judge.py` 给自己贴了 `self-report(mock)` 的标签；
3. 带噪感知的估计值不能用来判自己成没成功——`place` 因此坚持用真值核落点；
4. 成功路径全绿不是证据——它只证明「对的判成了对」，
   所以要有 `fault_check.py` 单独考「错的判不判成错」。

### 下一步（按优先级）

1. 补掉 §2.1（`place` 目标不认识时不许判成功）和 §2.2（`turn_by` 没动别报成功），
   并把这两条写进 `fault_check.py` 当第七、第八考区；
2. ~~配好 `LLM_BASE_URL` / `LLM_API_KEY`，用新口径重跑 20 条基准~~
   —— **08-14 已完成**，`bench-llm.json` 的「不要引用」已撤。
   剩 `bench-llm-repeat3.json` 仍是旧口径，需单独重跑三轮；
3. 真机再跑一轮，重点验这次没执行到的 `HttpTransport` 重试路径，
   顺便用 `tools/calib.py --mode live` 把 `fakesim` 那两个动力学系数标定回来；
4. 处理 §4.4 的 `check.py`（删掉或用标准库重写进 `tools/`）；
5. `contracts/skills.md` 发给曹志伟和蒋丰泽，把待确认项敲掉。
