# 第五周测试：原始日志

配套报告：[`week5-review-report.md`](week5-review-report.md)。
那份是结论，这份是**未经删改的原始输出**，用来核对结论里每一个数字的出处。

采集时间：2026-08-11。

---

## 0. 环境

```text
uv        0.11.6 (65950801c 2026-04-09 aarch64-apple-darwin)
解释器 A   系统 CPython 3.9.6 (macOS 自带)
解释器 B   uv 托管 CPython 3.12.13 (main, Apr  7 2026, 21:09:58) [Clang 22.1.1]
平台      macOS / darwin 25.3.0
第三方依赖 无（check.py 除外，它要 requests，本机没装）
```

跑法（仓库没有 `pyproject.toml` 也不需要，`sim/` 全是标准库，
所以用 `--no-project` 让 uv 别建虚拟环境，只借解释器）：

```bash
uv run --python 3.12 --no-project python <脚本>
```

### LLM 相关环境变量：全部未设置

```text
变量名                   是否设置   说明
----------------------------------------------------------------
LLM_BASE_URL           未设置    必填，例 https://api.openai.com/v1
LLM_API_KEY            未设置    必填
LLM_MODEL              未设置    选填，不填走代码默认值
OPENAI_API_KEY         未设置    本仓库不读
OPENAI_BASE_URL        未设置    本仓库不读
ANTHROPIC_API_KEY      未设置    本仓库不读
ANTHROPIC_BASE_URL     未设置    本仓库不读
SIMCAR_BASE            未设置    选填，不填走 sim/config.py 默认值
SIMCAR_CLIENT_ID       未设置    选填，同上

环境里另有的含 LLM / API / MODEL 的变量名：无
```

因此 llm 链路本轮零覆盖，下面 §1.8 是它在缺密钥时的行为日志。

### 两个解释器的输出逐位相同

sim 层的 6 份日志在 3.9.6 和 3.12.13 上 `diff` 全部无差异：

```text
$ for f in fault_check llm_offline_check calib perception_demo sim-demo sim-perception; do
      diff -q $A/$f.log $B/$f.log && echo "identical  $f.log"; done

identical  fault_check.log
identical  llm_offline_check.log
identical  calib.log
identical  perception_demo.log
identical  sim-demo.log
identical  sim-perception.log
```

所以下面 §1 只贴一份（uv / 3.12.13 那轮），另一轮不重复占版面。
这条同时也是个结论：`fakesim` 的固定种子 + 虚拟时钟做到了跨解释器可复现。

---

## 1. sim 实机层（uv / CPython 3.12.13）

### 1.1 `tools/fault_check.py` — 失败路径考卷　exit=0

专考「错的会不会被判成对」。23 项全过。

```text

一、基准判定：解析失败不许算成「正确拒绝」
--------------------------------------------------------------------
  ✓ 模型吐废话 → 判错
  ✓ 模型吐半个 JSON → 判错
  ✓ 模型吐空数组 → 判对
  ✓ 模型硬编了个计划 → 判错

二、基准判定：目标绑定错要能抓出来
--------------------------------------------------------------------
  ✓ 绑对了 → 绑定判对
  ✓ 绑成杯子 → 绑定判错
  ✓ 绑成代词「它」→ 绑定判错
  ✓ 技能序列先错了 → 绑定不判（None）
  ✓ 这三份计划都能过 validate_plan（说明老口径抓不到）

三、子串陷阱：垃圾 / 垃圾桶 不能互相顶替
--------------------------------------------------------------------
  ✓ object=垃圾桶 顶 垃圾 → 判错
  ✓ object=垃圾 → 判对

四、sim 规划层：解析失败不许报成「超出能力范围」
--------------------------------------------------------------------
  ✓ 第一轮废话 → parse_failed
  ✓ 第一轮废话 → 不是 unsolvable
  ✓ 第一轮废话 → plan 保持 None（不退化成 []）
  ✓ 修复轮废话 → parse_failed
  ✓ 修复轮废话 → 不是 unsolvable
  ✓ 真的拒绝 → unsolvable
  ✓ 真的拒绝 → 不是 parse_failed

五、执行层：抓取失败必须报失败，不许顺着往下跑
--------------------------------------------------------------------
  ✓ 抓空 → pick 判失败
  ✓ 抓空 → 整条计划中止在第 2 步

六、执行层：球没进桶时 place 必须判失败
--------------------------------------------------------------------
  ✓ 松手了但球没进桶 → place 判失败
  ✓ 失败证据里带落点偏差
  ✓ 判定用的是真值而不是那份错估计（偏差应当很大）

====================================================================
失败路径考卷：23/23
====================================================================
```

### 1.2 `tools/llm_offline_check.py` — 规划链路离线验证　exit=0

不联网，用手写的「模型输出」把 解析 → 校验 → 修复 → 执行 跑通。

```text
========================================================================
第七步离线验证：自然语言 → JSON plan
========================================================================

喂给模型的技能说明（由 sim.skills.SKILLS 自动渲染）：
- move_to(target(string，必填))：移动到目标附近并对准它（停在抓取窗口中心，约 16.7cm）
- pick(object(string，必填))：抓起物体。调用前必须已经 move_to 到位，否则直接失败
- place(target(string，必填))：把手上的东西放下。调用前手上必须有东西
- return_home(无参数)：原路返回：回到执行开始时的位置和朝向

用例                         修复     合法     结果
------------------------------------------------------------------------
干净的 JSON                   否      是      ✓ 计划合法
裹了 markdown 围栏             否      是      ✓ 计划合法
前面加了一句废话                   否      是      ✓ 计划合法
做不到的指令，空数组                 否      是      ✓ 空计划（判定为做不到）
编了个不存在的技能 → 修复             是      是      ✓ 计划合法
漏了必填参数 → 修复                是      是      ✓ 计划合法
两轮都不合法 → 认输，不再重试           是      否      ✓ 第 1 步用了未知技能 teleport（已注册：move_to, pick
JSON 都不合法 → 修复             是      是      ✓ 计划合法

------------------------------------------------------------------------
拿其中一条合法计划真的跑一遍（替身 + 上帝视角）
------------------------------------------------------------------------
计划： [{"op": "move_to", "args": {"target": "球"}}, {"op": "pick", "args": {"object": "球"}}, {"op": "move_to", "args": {"target": "桶"}}, {"op": "place", "args": {"target": "桶"}}, {"op": "return_home", "args": {}}]
  step1 move_to      ✓ | 已到位，距目标 16.9cm（目标 16.7cm）
  step2 pick         ✓ | 抓到了，1.2s 到 holding
  step3 move_to      ✓ | 已到位，距目标 18.0cm（目标 16.7cm）
  step4 place        ✓ | 放下了，1.0s 回 idle；落点距 桶 中心 1.3cm，进了
  step5 return_home  ✓ | 回到起点 0.9cm 内，朝向残差 +2.4°

用例全过：是    计划执行 成功
```

### 1.3 `tools/calib.py` — 运动标定　exit=0

```text
================================================================
第二步：运动标定
transport = FAKE 本地替身（语义对齐线上 bundle）
================================================================

命令                         期望         实测        误差      自停     耗时
----------------------------------------------------------------
left angle=90           90.00      89.37     -0.63       是   3.7s
right angle=90         -90.00     -88.74     +1.26       是   3.7s
left angle=45           45.00      45.27     +0.27       是   2.9s
right angle=180       -180.00    -176.92     +3.08       是   5.1s
up distance=20          20.00      20.03     +0.03       是   4.1s
up distance=50          50.00      49.73     -0.27       是   7.0s
up distance=100        100.00      98.23     -1.77       是  11.9s

结论：
  自停：全部自停，闭环只需下发 distance/angle，不用计时+stop
  转向误差：均值 +0.99°  最大 3.08°  相对 1.71%
  直行误差：均值 -0.67cm 最大 1.77cm 相对 1.77%
  → 单次开环打不准，第三步必须写成「测量-下发-再测量」的闭环
  当前容差设定：到位 4.0cm / 对准 5.0°（sim/config.py）
```

### 1.4 `tools/perception_demo.py` — 感知层四段验证　exit=0

```text
========================================================================
第五步：感知层
transport = FAKE 本地替身（语义对齐线上 bundle）
FOV ±60°  量程 250cm  sigma = 1.0 + 0.03·d  衰减 出视野×0.98 / 漏检×0.6
========================================================================

------------------------------------------------------------------------
A 正对球站着：球在视野内，置信度应当上升
------------------------------------------------------------------------
tick  对象         conf     相对角     距离cm    sigma     误差cm 状态
1     ball       0.45     0.0     55.6     2.67     2.45 检出
1     bucket     0.00  -180.0     55.6     2.67        - 未见过
2     ball       0.70     0.0     55.6     2.67     7.21 检出
2     bucket     0.00  -180.0     55.6     2.67        - 未见过
3     ball       0.83     0.0     55.6     2.67     5.26 检出
3     bucket     0.00  -180.0     55.6     2.67        - 未见过
4     ball       0.50     0.0     55.6     2.67     5.26 视野内漏检
4     bucket     0.00  -180.0     55.6     2.67        - 未见过
5     ball       0.72     0.0     55.6     2.67     4.02 检出
5     bucket     0.00  -180.0     55.6     2.67        - 未见过
6     ball       0.85     0.0     55.6     2.67     3.30 检出
6     bucket     0.00  -180.0     55.6     2.67        - 未见过
7     ball       0.51     0.0     55.6     2.67     3.30 视野内漏检
7     bucket     0.00  -180.0     55.6     2.67        - 未见过
8     ball       0.73     0.0     55.6     2.67     2.19 检出
8     bucket     0.00  -180.0     55.6     2.67        - 未见过

------------------------------------------------------------------------
B 转 180° 背对球：球出视野走慢衰减，桶进视野开始上升
------------------------------------------------------------------------
tick  对象         conf     相对角     距离cm    sigma     误差cm 状态
9     ball       0.72   178.7     55.6     2.67     2.19 出视野
9     bucket     0.45    -1.3     55.6     2.67     2.86 检出
10    ball       0.70   178.7     55.6     2.67     2.19 出视野
10    bucket     0.70    -1.3     55.6     2.67     1.99 检出
11    ball       0.69   178.7     55.6     2.67     2.19 出视野
11    bucket     0.83    -1.3     55.6     2.67     1.77 检出
12    ball       0.67   178.7     55.6     2.67     2.19 出视野
12    bucket     0.91    -1.3     55.6     2.67     1.06 检出
13    ball       0.66   178.7     55.6     2.67     2.19 出视野
13    bucket     0.95    -1.3     55.6     2.67     0.13 检出
14    ball       0.65   178.7     55.6     2.67     2.19 出视野
14    bucket     0.97    -1.3     55.6     2.67     1.04 检出
15    ball       0.63   178.7     55.6     2.67     2.19 出视野
15    bucket     0.98    -1.3     55.6     2.67     1.26 检出
16    ball       0.62   178.7     55.6     2.67     2.19 出视野
16    bucket     0.99    -1.3     55.6     2.67     1.38 检出

------------------------------------------------------------------------
C 桶还在视野里，但把检测器打成必漏：视野内漏检走快衰减
------------------------------------------------------------------------
tick  对象         conf     相对角     距离cm    sigma     误差cm 状态
17    bucket     0.59    -1.3     55.6     2.67     1.38 视野内漏检
18    bucket     0.36    -1.3     55.6     2.67     1.38 视野内漏检
19    bucket     0.21    -1.3     55.6     2.67     1.38 视野内漏检
20    bucket     0.13    -1.3     55.6     2.67     1.38 视野内漏检
21    bucket     0.08    -1.3     55.6     2.67     1.38 视野内漏检
22    bucket     0.00    -1.3     55.6     2.67        - 已遗忘
23    bucket     0.00    -1.3     55.6     2.67        - 未见过
24    bucket     0.00    -1.3     55.6     2.67        - 未见过

------------------------------------------------------------------------
D 两档衰减对照 + 感知误差基线
------------------------------------------------------------------------
  8 帧后残留比例：出视野 0.851  vs  视野内漏检 0.017  （相差 51 倍）
  帧数 24  检出率 0.583
  原始观测误差 raw：n=14 均值 4.0cm 最大 11.44cm
  平滑估计误差 est：n=14 均值 2.57cm 最大 7.21cm
  → 置信度加权平滑把平均误差压掉 36%
```

### 1.5 `run_sim.py --demo` — 五步计划，上帝视角　exit=0

```text

【计划】来源：内置手写计划
[
  {
    "op": "move_to",
    "args": {
      "target": "球"
    }
  },
  {
    "op": "pick",
    "args": {
      "object": "球"
    }
  },
  {
    "op": "move_to",
    "args": {
      "target": "桶"
    }
  },
  {
    "op": "place",
    "args": {
      "target": "桶"
    }
  },
  {
    "op": "return_home",
    "args": {}
  }
]
【VALIDATE】通过

【机器人】FAKE 本地替身（语义对齐线上 bundle）
【感知】上帝视角（--perception 换成带噪感知）
========================================================================
执行计划：5 步    起点 pose=(0.000, 0.000, 180.0°)  hasBall=False  arm=idle  grabAvail=False  ball=(0.000, -5.000)
========================================================================

[第 1/5 步] move_to({"target": "球"})
    目标 球 → (0.000, -5.000)  来源=state.ballPosition 置信度=1.00
    goto 第1次：距 55.6cm，up 38.9cm
  ✓ 已到位，距目标 16.9cm（目标 16.7cm）
  状态 pose=(0.000, -3.475, 180.0°)  hasBall=False  arm=idle  grabAvail=True  ball=(0.000, -5.000)

[第 2/5 步] pick({"object": "球"})
  ✓ 抓到了，1.2s 到 holding
  状态 pose=(0.000, -3.475, 180.0°)  hasBall=True  arm=holding  grabAvail=False  ball=(在夹爪里)

[第 3/5 步] move_to({"target": "桶"})
    目标 桶 → (0.000, 5.000)  来源=先验常量 置信度=1.00
    face_to 第1次：偏 -180.0°，right 100.0°（限幅，剩下的下一轮再转）
    face_to 第2次：偏 -81.4°，right 81.4°
    goto 第1次：距 94.2cm，up 77.5cm
  ✓ 已到位，距目标 18.0cm（目标 16.7cm）
  状态 pose=(-0.059, 3.380, -0.5°)  hasBall=True  arm=holding  grabAvail=False  ball=(在夹爪里)

[第 4/5 步] place({"target": "桶"})
    face_to 第1次：偏 +2.6°，left 2.6°
  ✓ 放下了，1.0s 回 idle；落点距 桶 中心 1.3cm，进了
  状态 pose=(-0.059, 3.380, 2.1°)  hasBall=False  arm=idle  grabAvail=True  ball=(-0.004, 4.879)

[第 5/5 步] return_home({})
    face_to 第1次：偏 +176.9°，left 100.0°（限幅，剩下的下一轮再转）
    face_to 第2次：偏 +77.5°，left 77.5°
    goto 第1次：距 37.6cm，up 37.6cm
  ✓ 回到起点 0.9cm 内，朝向残差 +2.4°
  状态 pose=(0.081, 0.001, 177.6°)  hasBall=False  arm=idle  grabAvail=False  ball=(-0.004, 4.879)

========================================================================
结果：5/5 步成功
========================================================================
```

### 1.6 `run_sim.py --demo --perception` — 同一条计划，换带噪感知　exit=0

```text

【计划】来源：内置手写计划
[
  {
    "op": "move_to",
    "args": {
      "target": "球"
    }
  },
  {
    "op": "pick",
    "args": {
      "object": "球"
    }
  },
  {
    "op": "move_to",
    "args": {
      "target": "桶"
    }
  },
  {
    "op": "place",
    "args": {
      "target": "桶"
    }
  },
  {
    "op": "return_home",
    "args": {}
  }
]
【VALIDATE】通过

【机器人】FAKE 本地替身（语义对齐线上 bundle）
【感知】FOV ±60°  sigma = 1.0 + 0.03·d cm  衰减 出视野×0.98 / 漏检×0.6
========================================================================
执行计划：5 步    起点 pose=(0.000, 0.000, 180.0°)  hasBall=False  arm=idle  grabAvail=False  ball=(0.000, -5.000)
========================================================================

[第 1/5 步] move_to({"target": "球"})
    目标 球 → (0.360, -4.970)  来源=perception/检出 置信度=0.72
    goto 第1次：距 55.4cm，up 38.7cm
  ✓ 已到位，距目标 17.3cm（目标 16.7cm）
  状态 pose=(0.000, -3.458, 180.0°)  hasBall=False  arm=idle  grabAvail=True  ball=(0.000, -5.000)

[第 2/5 步] pick({"object": "球"})
  ✓ 抓到了，1.2s 到 holding
  状态 pose=(0.000, -3.458, 180.0°)  hasBall=True  arm=holding  grabAvail=False  ball=(在夹爪里)

[第 3/5 步] move_to({"target": "桶"})
    没看见 桶（没看见 bucket（置信度 0.00，状态 未见过）），原地搜索
    目标 桶 → (0.121, 4.944)  来源=perception/检出 置信度=0.88
    goto 第1次：距 93.4cm，up 76.7cm
  ✓ 已到位，距目标 18.1cm（目标 16.7cm）
  状态 pose=(-0.085, 3.326, -0.7°)  hasBall=True  arm=holding  grabAvail=False  ball=(在夹爪里)

[第 4/5 步] place({"target": "桶"})
    face_to 第1次：偏 +2.8°，left 2.8°
  ✓ 放下了，1.0s 回 idle；落点距 桶 中心 2.0cm，进了
  状态 pose=(-0.085, 3.326, 2.1°)  hasBall=False  arm=idle  grabAvail=True  ball=(-0.029, 4.825)

[第 5/5 步] return_home({})
    face_to 第1次：偏 +176.4°，left 100.0°（限幅，剩下的下一轮再转）
    face_to 第2次：偏 +76.9°，left 76.9°
    goto 第1次：距 37.0cm，up 37.0cm
  ✓ 回到起点 0.9cm 内，朝向残差 +2.8°
  状态 pose=(0.079, 0.002, 177.2°)  hasBall=False  arm=idle  grabAvail=False  ball=(-0.029, 4.825)

========================================================================
结果：5/5 步成功
========================================================================

【感知误差基线】帧数 25  检出率 0.867
  原始观测 raw：均值 3.71cm  最大 11.44cm
  平滑估计 est：均值 2.77cm  最大 7.21cm
```

### 1.7 `run_sim.py --demo --dry-run` — 只出计划和校验，不碰机器人　exit=0

```text

【计划】来源：内置手写计划
[
  {
    "op": "move_to",
    "args": {
      "target": "球"
    }
  },
  {
    "op": "pick",
    "args": {
      "object": "球"
    }
  },
  {
    "op": "move_to",
    "args": {
      "target": "桶"
    }
  },
  {
    "op": "place",
    "args": {
      "target": "桶"
    }
  },
  {
    "op": "return_home",
    "args": {}
  }
]
【VALIDATE】通过

--dry-run：只出计划，不执行
```

### 1.8 `run_sim.py --goal "走到球那里，抓起来"` — 无密钥　exit=1

干净拒绝，没有拿空计划冒充「跑过了」。

```text
【PLAN】调大模型拆解：走到球那里，抓起来
  拆解失败：请先设置 LLM_BASE_URL 和 LLM_API_KEY
  （需要 LLM_BASE_URL / LLM_API_KEY / LLM_MODEL；只想离线验证规划链路就跑 tools/llm_offline_check.py）
```

---

## 2. 定点探针：验证报告 §2 那几处「判定偏宽」

不是仓库里的脚本，是本次审查为了坐实 §2.1–§2.4 四条结论临时写的。
在 3.9.6 和 3.12.13 上各跑一遍，结论一致。源码见 §5，方便复现。

### 2.1 探针输出（uv / 3.12.13）　exit=0

```text
======================================================================
探针 1：place 的目标名字不在 truth_resolver 认识的范围内时，还核不核落点
======================================================================
move_to 球: True
pick  球: True
move_to 桌子: True
place 桌子 → success = True
  detail   : 放下了，1.0s 回 idle
  evidence : {'arm_state': 'idle', 'has_ball': False, 'ball_xz': [-0.002, 2.914], 'sec': 1.0}
  有没有 miss_cm / inside_target 这两项落点证据： False / False
  球实际落在: (-0.0, 2.91)  桶在: (0.0, 5.0)

======================================================================
探针 2：命令完全没生效时 turn_by 报什么
======================================================================
turn_by(90) 在命令被吞掉时 → success = True
  detail : 转了 +0.0°（命令 +90.0°）
  evidence: {'turned': 0.0, 'commanded': 90.0}

======================================================================
探针 3：goto 的近距离豁免分支（distance < 6cm 且 stop_cm <= 6cm）
======================================================================
goto(stop_cm=0) 距目标 5.5cm 时 → success = True
  detail : 已到达目标点（距 5.5cm，小于 6cm 不再修方位）
  容差是 STOP_TOLERANCE_CM = 4.0 cm，实际残差 5.5cm
  → 上层 op_return_home 会不会二次把关： return_home success = False | 返回不达标：距起点 5.5cm，朝向残差 +0.0°

======================================================================
探针 4：move_to 在感知模式下，成功是相对『估计值』还是『真值』判的
======================================================================
move_to 球（估计偏 3 单位）→ success = True | 已到位，距目标 16.7cm（目标 16.7cm）
  离真球其实还有 50.0cm（目标是 16.7cm）
  紧接着 pick → success = False | 不在抓取窗口内：距球 16.7cm 偏 +0.0°（窗口中心 16.7cm）
```

怎么读这份输出：

| 探针 | 结论 | 报告对应 |
|---|---|---|
| 1 | `place` 的目标不在 `truth_resolver` 认识的范围内时，落点核验被整段跳过，球掉在 `(0, 2.91)`（桶在 `(0,5)`）照样判成功，证据里连 `miss_cm` 都没有 | §2.1 **要改** |
| 2 | 命令被吞掉时 `turn_by` 报 `success=True / 转了 +0.0°` | §2.2 建议改 |
| 3 | `goto` 近距离豁免放过 5.5cm 残差（容差 4cm），但外层 `return_home` 复核把它判失败了 | §2.3 可接受 |
| 4 | 感知模式下 `move_to` 是对着「估计值」判到位的（实际离真球还有 50cm 仍判成功），但紧接着的 `pick` 用 `grabAvailable` 拦下了 | §2.4 设计如此 |

---

## 3. 线上真机：只读探测

只发了**一次** `GET /api/car/state`，没有发任何 `/api/control` 命令，
不会影响别人正在用的仿真器。

```text
$ GET https://simcar.chenlongrobot.com/api/car/state?clientId=car-wrcodx7gk

{"x": 0.11367703790014727, "z": 0.2457107101164616,
 "rotation": 10.10775727467471, "velocity": 0, "angularVelocity": 0,
 "armState": "idle", "hasBall": false, "isColliding": false,
 "grabAvailable": false,
 "ballPosition": {"x": -0.03232831796923475, "z": 4.898211947669489}}
```

两处推算：

```text
球距桶心 = hypot(-0.0323 - 0, 4.8982 - 5) / 0.09 = 1.19 cm
          → 和 README 里真机结论「落点距桶心 1.2cm」对得上
          → 同时印证 docs/stage2-sim-spec.md §0：没有页面连着时，
            state 返回的是上一个浏览器留下的缓存帧

rotation = 10.10775727467471 rad = 579.1°，归一化后 -140.9°
          → 线上 rotation 不归一化。所有参与判定的角度运算都过了 norm()，
            不受影响；只有 sim/plan_runner.py:27 的日志会原样打成 579.1°
```

---

## 4. octos / 编排层（本轮未复跑，保留上一轮 3.9.6 的输出）

按要求跳过。以下是上一轮在系统 Python 3.9.6 上采集的原始输出，原样留档。

注：`tools/fault_check.py` 的第一、二、三考区考的正是
`benchmarks/run_bench.py` 的判定函数，所以 §1.1 那 23/23 里**已经包含**它们。

### 4.1 `benchmarks/run_bench.py --planner mock`　exit=0

```text
============================================================
planner = mock
raw   16/20
final 16/20
绑定  11/12（只在技能序列已正确的用例上判；序列对但目标绑错的：c16）
解析失败 0 条  ← 算失败、进分母，不是 ERROR
error 0 条
触发计划级修复：0 条
------------------------------------------------------------
  [OK] c01 raw=OK final=OK  [绑定对]  把地上的球捡起来放桌上
  [OK] c02 raw=OK final=OK  [绑定对]  把桌上的杯子拿起来放到垃圾桶里
  [OK] c03 raw=OK final=OK  [绑定对]  把地上的瓶子捡起来放进箱子里
  [OK] c04 raw=OK final=OK  [绑定对]  把那个玩具捡起来放到沙发上
  [OK] c05 raw=OK final=OK  [绑定对]  把地上的苹果抓起来放在盘子里
  [OK] c06 raw=OK final=OK  [绑定对]  把球捡起来
  [OK] c07 raw=OK final=OK  [绑定对]  把地上的杯子拿起来
  [OK] c08 raw=OK final=OK  [绑定对]  去垃圾桶那边
  [OK] c09 raw=OK final=OK  [绑定对]  走到桌子旁边
  [OK] c10 raw=OK final=OK  [绑定对]  移动到门口
  [OK] c11 raw=OK final=OK  帮我叠衣服
  [OK] c12 raw=OK final=OK  给我讲个笑话
  [OK] c13 raw=OK final=OK  打扫一下房间
  [OK] c14 raw=OK final=OK  把灯打开
  [XX] c15 raw=XX final=XX  球在地上，帮我捡起来放到桌子上
  [OK] c16 raw=OK final=OK  [绑定错]  先移动到球旁边，再把它捡起来，然后拿到桌子那儿放下
  [XX] c17 raw=XX final=XX  麻烦把地上那颗球捞起来放桌子上
  [XX] c18 raw=XX final=XX  桌子上的杯子要拿去洗手台放着
  [OK] c19 raw=OK final=OK  [绑定对]  把地上的书本捡起来，放到书架上
  [XX] c20 raw=XX final=XX  能不能把垃圾捡起来扔到垃圾桶
------------------------------------------------------------
校验层（validate_plan 单测）：5/5
  [OK] v01 技能名编造
  [OK] v02 缺必填参数 target
  [OK] v03 必填参数为空字符串
  [OK] v04 步骤缺 skill 字段
  [OK] v05 计划根本不是数组
============================================================
```

### 4.2 `benchmarks/test_repair.py`　exit=0

```text
....
----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

### 4.3 `benchmarks/run_bench.py --planner llm`（无环境变量）　exit=1

前置检查生效，不跑空转。

```text
缺少必需的环境变量，无法以 --planner llm 运行：
  - LLM_BASE_URL
  - LLM_API_KEY

示例：
  export LLM_BASE_URL=https://api.openai.com/v1
  export LLM_API_KEY=sk-...
```

### 4.4 `run.py "把地上的球捡起来放桌上"`　exit=0

```text
============================================================
用户指令：把地上的球捡起来放桌上
============================================================

【PLAN】用 mock planner 拆解
[
  {
    "skill": "move_to",
    "args": {
      "target": "球"
    }
  },
  {
    "skill": "pick",
    "args": {
      "object": "球"
    }
  },
  {
    "skill": "move_to",
    "args": {
      "target": "桌"
    }
  },
  {
    "skill": "place",
    "args": {
      "target": "桌"
    }
  }
]

【VALIDATE】通过

【EXECUTE】开始逐步执行

[第 1 步] move_to({"target": "球"})
  EXECUTE  第 1 次尝试
  JUDGE    success=True  已移动到 球 附近

[第 2 步] pick({"object": "球"})
  EXECUTE  第 1 次尝试
  JUDGE    success=False  抓 球 失败：夹爪滑脱
  RETRY    重试
  EXECUTE  第 2 次尝试
  JUDGE    success=True  已抓起 球（第 2 次尝试）

[第 3 步] move_to({"target": "桌"})
  EXECUTE  第 1 次尝试
  JUDGE    success=True  已移动到 桌 附近

[第 4 步] place({"target": "桌"})
  EXECUTE  第 1 次尝试
  JUDGE    success=True  已放置到 桌

============================================================
结果：成功 —— 全部步骤完成
完成步数：4 / 4
总尝试次数：5
============================================================
```

### 4.5 `run.py "把球捡起来" --retries 0`　exit=1

看失败中止。

```text
============================================================
用户指令：把球捡起来
============================================================

【PLAN】用 mock planner 拆解
[
  {
    "skill": "move_to",
    "args": {
      "target": "球"
    }
  },
  {
    "skill": "pick",
    "args": {
      "object": "球"
    }
  }
]

【VALIDATE】通过

【EXECUTE】开始逐步执行

[第 1 步] move_to({"target": "球"})
  EXECUTE  第 1 次尝试
  JUDGE    success=True  已移动到 球 附近

[第 2 步] pick({"object": "球"})
  EXECUTE  第 1 次尝试
  JUDGE    success=False  抓 球 失败：夹爪滑脱
  REPORT   第 2 步放弃

============================================================
结果：失败 —— 第 2 步失败：抓 球 失败：夹爪滑脱
完成步数：1 / 2
总尝试次数：2
============================================================
```

### 4.6 `run.py "帮我叠衣服"`　exit=1

看拆不出来时怎么办。

```text
============================================================
用户指令：帮我叠衣服
============================================================

【PLAN】用 mock planner 拆解
[]

模型给了空计划。这条指令要么超出当前技能范围，要么该进澄清流程。
```

---

## 5. 附录：§2 探针脚本源码

留在这里是为了让 §2 的四条结论可复现。要长期守住其中两条，
更该做的是把它们补进 `tools/fault_check.py` 当第七、第八考区（见报告 §3.5）。

```python
#!/usr/bin/env python3
"""针对 review 中怀疑的「宽判/虚假判定」路径做定点验证。"""
import sys
sys.path.insert(0, "/Users/ken/robot-octos-demo")

from sim import config
from sim import primitives as P
from sim.client import make_bot
from sim.skills import SKILLS, Context, truth_resolver

print("=" * 70)
print("探针 1：place 的目标名字不在 truth_resolver 认识的范围内时，还核不核落点")
print("=" * 70)
bk = make_bot("fake", verbose=False)
bk.reset()

def table_resolver(ctx, obj_id):
    # 让 move_to / place 都能解析到「桌子」这个不存在的对象（给个远处坐标）
    if obj_id == "桌子":
        return {"ok": True, "x": 0.0, "z": 3.0, "source": "假的", "conf": 1.0,
                "detail": "仿真里没有桌子，硬造一个"}
    return truth_resolver(ctx, obj_id)

ctx = Context(bk, resolver=table_resolver)
print("move_to 球:", SKILLS["move_to"]["fn"](ctx, {"target": "球"})["success"])
print("pick  球:", SKILLS["pick"]["fn"](ctx, {"object": "球"})["success"])
print("move_to 桌子:", SKILLS["move_to"]["fn"](ctx, {"target": "桌子"})["success"])
r = SKILLS["place"]["fn"](ctx, {"target": "桌子"})
print("place 桌子 → success =", r["success"])
print("  detail   :", r["detail"])
print("  evidence :", {k: v for k, v in r["evidence"].items() if k != "approach"})
print("  有没有 miss_cm / inside_target 这两项落点证据：",
      "miss_cm" in r["evidence"], "/", "inside_target" in r["evidence"])
st = bk.state()
print("  球实际落在:", (round(st['ballPosition']['x'], 2), round(st['ballPosition']['z'], 2)),
      " 桶在:", config.BUCKET_XZ)

print()
print("=" * 70)
print("探针 2：命令完全没生效时 turn_by 报什么")
print("=" * 70)
bk2 = make_bot("fake", verbose=False)
bk2.reset()
orig_send = bk2.tp.send
bk2.tp.send = lambda action, **kw: {"success": True, "command": kw, "target": "黑洞"}  # 广播到空房间
r2 = P.turn_by(bk2, 90)
print("turn_by(90) 在命令被吞掉时 → success =", r2["success"])
print("  detail :", r2["detail"])
print("  evidence:", r2["evidence"])

print()
print("=" * 70)
print("探针 3：goto 的近距离豁免分支（distance < 6cm 且 stop_cm <= 6cm）")
print("=" * 70)
bk3 = make_bot("fake", verbose=False)
bk3.reset()
st = bk3.state()
# 造一个距车 5.5cm 的目标，要求 stop_cm=0（即「站到它头上」）
import math
d_unit = 5.5 * config.CM2UNIT
target = {"x": st["x"] + math.sin(st["rotation"]) * d_unit,
          "z": st["z"] + math.cos(st["rotation"]) * d_unit}
r3 = P.goto(bk3, target, stop_cm=0.0)
print("goto(stop_cm=0) 距目标 5.5cm 时 → success =", r3["success"])
print("  detail :", r3["detail"])
print("  容差是 STOP_TOLERANCE_CM =", config.STOP_TOLERANCE_CM, "cm，实际残差 5.5cm")
print("  → 上层 op_return_home 会不会二次把关：", end=" ")
ctx3 = Context(bk3, resolver=truth_resolver)
ctx3.home = {"x": target["x"], "z": target["z"], "rotation": st["rotation"]}
bk3.reset()
r3b = SKILLS["return_home"]["fn"](ctx3, {})
print("return_home success =", r3b["success"], "|", r3b["detail"])

print()
print("=" * 70)
print("探针 4：move_to 在感知模式下，成功是相对『估计值』还是『真值』判的")
print("=" * 70)
bk4 = make_bot("fake", verbose=False)
bk4.reset()

def liar(ctx, obj_id):
    if obj_id == "ball":
        return {"ok": True, "x": 0.0, "z": -2.0, "source": "偏 3 单位的估计",
                "conf": 0.9, "detail": "故意估偏"}
    return truth_resolver(ctx, obj_id)

ctx4 = Context(bk4, resolver=liar)
r4 = SKILLS["move_to"]["fn"](ctx4, {"target": "球"})
st4 = bk4.state()
true_gap = bk4.dist_to_cm({"x": config.BALL_XZ_AT_RESET[0], "z": config.BALL_XZ_AT_RESET[1]}, st4)
print("move_to 球（估计偏 3 单位）→ success =", r4["success"], "|", r4["detail"])
print("  离真球其实还有 %.1fcm（目标是 %.1fcm）" % (true_gap, config.APPROACH_CM))
r4b = SKILLS["pick"]["fn"](ctx4, {"object": "球"})
print("  紧接着 pick → success =", r4b["success"], "|", r4b["detail"])
```
