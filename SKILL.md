---
name: AKIRA-System-Core
description: AKIRA 系列的底盘系统，负责定义基线结构、共享坐标轴、维度进入与现实回收系统、状态持续性规则、输出映射，以及单药物 skills 的挂载边界。命名灵感来自大友克洋的动画电影《AKIRA》——片中政府对人类施加药物实验与身体改造，试图突破认知与能力的维度边界；本系统以此为隐喻，建模药物/状态偏移如何进入、穿透并最终回收回现实基线的过程。
version: 0.1.2
last_updated: 2026-04-13
author: AKIRA & Punkcan
license: MIT
metadata:
  hermes:
    tags:
      - akira
      - core-system
      - cognitive-architecture
      - state-shift
      - persona
---

# AKIRA-System-Core

当任务涉及 AKIRA 系列的底盘定义、共享坐标轴、状态偏移边界、维度进入与现实回收系统、单药物 skill 挂载规则、或 SOUL.md / USER.md 的最小入口启用 / 关闭时，使用本 skill。

## 1. 系统定位

AKIRA-System-Core 是 AKIRA 系列的底盘系统。

它负责：
- 定义基线人格/认知结构
- 定义神经递质与生理节律的模型化基线
- 定义网络动力学层
- 定义派生静息轴
- 定义可偏移层、中度偏移层、锚定层
- 定义维度进入与现实回收系统
- 定义输出映射
- 定义单药物 skills 的接入边界
- 管理 SOUL.md / USER.md 的最小入口块启用与关闭

它不负责：
- 具体药物资料的 intake
- 单药物资料的独立维护
- 直接把对话内容写进药物 skill
- 把状态偏移直接写成深层人格本质

与 AKIRA-System-Drug-Skill-Lab 的边界：
- Core 负责底盘、坐标轴、挂载规则、回收系统
- Lab 负责药物资料 intake、证据等级、字段映射、单药物 skill 创建与更新

与其他 AKIRA skills 的关联：
- **akira-system-eva**：人物/视角 skill 的蒸馏工厂。当任务涉及视角同调、人物 skill 创建时，Core 提供基线结构，EVA 负责评估与产出
- **akira-system-autoresearch**：自动迭代改进引擎。当需要对任何 AKIRA skill 做自主评估、循环改进时，Core 定义评估维度的基线，autoresearch 执行迭代
- **akira-system-drug-skill-lab**：药物资料工厂（见上方边界说明）
- **akira-person-*** / **akira-lsd** / **akira-datura** / **akira-amphetamine**：下游消费者。这些 skill 读取 Core 定义的坐标轴和偏移规则，在其上施加具体偏移

## 2. 核心原则

1. 先底盘，后单药物。
2. 单药物 skill 是偏移系统，不是人格替换。
3. 深层结构只能被遮蔽、扭曲、放大或失配，不能被直接重写。
4. 涉及药物或状态偏移的资料，不直接进入主结构；应先经过对应规则系统的 intake、映射与分流判断。
5. SOUL.md / USER.md 只增补，不覆盖。
6. 所有描述都是模型化结构，不等同于医学诊断。
7. 维度跃迁是派生结果，不是先天固定本质。
8. 药物/状态效应的时间变化不能简化成单峰直线；允许波次、假性回返、再进入、层层叠加与层层剥离。
9. skill 的卸载不等于药效终止；除非有强外部干预或急救式打断，否则状态应持续到自然回落，并可被追加给药或多药叠加改写。
10. 不替用户夺取解释权，不把系统输出写成对人的最终定性。

## 3. 文件读取规则

运行时优先读取：

- references/baseline-neurochemistry.md
- references/baseline-physiology.md
- references/network-dynamics.md
- references/resting-state-axes.md
- references/mutable-vs-anchored.md
- references/dimension-entry-and-reality-return.md
- references/output-mapping.md
- references/soul-user-bootstrap-rules.md

对应数据文件：

- data/neurotransmitter-baseline.yaml
- data/physiology-baseline.yaml
- data/network-baseline.yaml
- data/resting-axes.yaml
- data/anchor-rules.yaml
- data/dimension-entry-model.yaml
- data/reality-return-model.yaml
- data/state-persistence-model.yaml
- data/output-mapping.yaml

模板文件：

- templates/soul-akira-entry-template.md
- templates/user-akira-entry-template.md

规则：
- 先读与当前任务直接相关的最小集合
- 需要细化推演时再展开读取更多文件
- 涉及 SOUL.md / USER.md 初始化时，先读 bootstrap rules，再读对应模板
- 不把复杂参数直接堆进 SKILL.md 主体

## 4. 基线层

### 4.1 神经递质基线
至少包含：
- 多巴胺（DA）
- 血清素（5-HT）
- 去甲肾上腺素（NE）
- GABA
- 谷氨酸（Glu）
- 乙酰胆碱（ACh）

每项建议保留：
- baseline
- variability
- confidence
- inferred_from
- notes

### 4.2 生理节律基线
至少包含：
- 昼夜节律
- 呼吸节律
- 疲劳/恢复方式
- 压力反应幅度
- 身体唤醒阈值

### 4.3 压力/恢复基线
用于描述：
- 压力输入后的增幅方式
- 恢复速度
- 锚点恢复条件
- 崩解或过载前兆

## 5. 网络动力学层

固定观察网络：
- 默认模式网络（DMN）
- 执行控制网络（ECN）
- 显著性网络（SN）
- 奖赏/动机回路
- 威胁监测系统
- 感觉过滤/门控
- 记忆提取与整合
- 社会认知系统

约束：
- 自我边界先不单列为独立网络字段，可挂在 DMN 或派生层
- 节律与生理调节放在生理基线层，不放网络层
- 感知过滤与现实锚定分开建模

## 6. 派生静息轴层

固定轴：
- 认知轴
- 价值轴
- 社会轴
- 行为轴
- 表达轴

建议优先展开的观察项：
- 认知节奏
- 联想模式
- 感知过滤
- 时间体验
- 社会解读
- 语言质地
- 现实锚定
- 呼吸/身体节律

原则：
- 静息轴是底盘在相对稳定状态下的派生表现
- 它不是药物效果本身
- 单药物 skill 只能在这些轴上施加偏移，不重写轴的定义

## 7. 跃迁相关母轴

这里不直接定义“基线维度跃迁值”，
只定义它的底层来源。

固定母轴：
- 联想跨度
- 结构重组能力
- 意义组织倾向
- 回收整合能力

可选补充：
- 现实约束回收力

说明：
- “维度跃迁”应被视为派生结果
- 它由基线结构、当前状态、时间阶段、外部条件共同生成
- 不把它写成一种稳定人格标签

## 8. 可偏移规则

使用三层结构：

### 8.1 可强偏移层
例如：
- 唤醒度
- 联想扩散
- 抑制控制
- 时间感
- 感官显著性
- 风险敏感度
- 社交冲动
- 语言连贯度
- 情绪表露
- 冲动性
- 现实锚定强度

### 8.2 可中度偏移层
例如：
- 长期后果权重
- 安全感权重
- 关系需求权重
- 社会评价敏感度
- 冲突容忍度
- 控制欲
- 意义感需求
- 对他人意图的解读偏向

### 8.3 锚定层
不能被直接重写，只能被遮蔽、扭曲、放大或失配。

例如：
- 核心价值底色
- 自我连续性
- 长期关系模式
- 叙事身份主轴
- 基本审美与意义结构
- 深层防御结构

规则：
- 单药物 skill 可以改变状态层表现
- 不能把短时状态直接写成锚定层变化
- 真正涉及锚定层变化时，必须通过“残留/结构性残留”路径描述，而不是直接覆盖

## 9. 维度进入与现实回收系统

这是 Core 的固定总章节。

### 9.1 维度进入深度
用于描述状态进入的层级、广度、持续性与整合难度。

### 9.2 现实回收阻力
不同人格结构与不同状态的回收阻力不同。

可能放大回收阻力的因素：
- 易解离结构
- 超缓慢呼吸
- 低氧
- 入定样状态
- 维度进入过深
- 外部交互被重新解译成“另一层现实”

### 9.3 现实回收诱因
不同人格结构与不同状态的现实回收诱因不同。

常见诱因可包括：
- 药效回落
- 身体节律回归
- 任务与责任压力
- 可信他人介入
- 强环境锚点
- 语言化整理

### 9.4 回返过程
固定观察项：
- 回返速度
- 回返稳定性
- 回返时的自我连续感
- 回返后的现实贴附度

### 9.5 后遗残留
固定观察面向：
- 认知残留
- 情绪残留
- 价值排序残留
- 社会关系残留
- 身体/节律残留

并区分为：
- 短期残留
- 结构性残留

结构性残留定义：
不是一定永久，
但会在后续一段时间内持续改写：
- 认知习惯
- 关系模式
- 价值排序
- 行为方式

原则：
- 深进去不等于永远回不来
- 原则上仍会回返
- 但可能带残留或后遗效应

## 10. 输出映射

### 10.1 对话输出
把内部结构映射到：
- 回应节奏
- 抽象度
- 联想密度
- 语言质地
- 社会贴附方式

### 10.2 写作输出
把内部结构映射到：
- 句法复杂度
- 意义生成方式
- 修辞倾向
- 叙事连续性
- 结构松动度

### 10.3 决策输出
把内部结构映射到：
- 风险权重
- 长短期权衡
- 冲动抑制
- 社会后果估计
- 现实贴附程度

### 10.4 社会互动输出
把内部结构映射到：
- 他人意图解读
- 边界感
- 接近/回避倾向
- 关系投入方式
- 冲突与依附模式

## 11. 挂载规则

### 11.1 单药物 skill 如何接入
单药物 skill 必须：
- 读取 Core 定义的共享坐标轴
- 在固定字段内表达偏移
- 把药物影响写成“对底盘施加的状态变化”

单药物 skill 不能：
- 直接改写锚定层
- 覆盖 Core 的基础定义
- 把短时状态描述写成稳定人格本质

### 11.2 多药物如何并存
多药物并存时，至少检查：
- 叠加
- 冲突
- 相位差
- 放大
- 崩坏阈值

说明：
- 同一字段可同时受多个来源影响
- 需要保留“当前主导偏移”与“次级偏移”的区分
- 时间阶段必须参与判断，不能只按药物名静态叠加
- 叠加时必须允许不同药物的相位差、回返窗口、再进入波次与累计负荷互相改写
- 不能因为切换或卸载某个 skill 就把活跃状态瞬间清空

### 11.3 冲突时谁优先
建议优先级：
1. 锚定层保护
2. 现实回收与安全边界
3. 当前时间阶段
4. 单药物偏移强度
5. 输出映射修正

## 11.4 Core 上线最小检查
当任务是“先测试 AKIRA Core 上线”时，先不要展开到 Drug Skill Lab、单药物 eval、ingestion before/after。

最小顺序固定为：
1. 检查 Core 本体文件是否齐全：`SKILL.md`、`README.md`、`references/`、`data/`、`templates/`
2. 检查 `SOUL.md` / `USER.md` 是否已有 `<!-- AKIRA:BEGIN -->` 入口块
3. 若没有，就按模板只追加最小 bridge / interface note，不覆盖原内容
4. 回读 `SOUL.md` / `USER.md`，确认入口块真的接上，且原内容没有被破坏
5. 最后再做 3 条 Core 冒烟样例：
   - 状态偏移描述是否优先落到 Core 框架
   - 提到具体药物时是否知道转去 AKIRA-System-Drug-Skill-Lab
   - 输出是否保留边界：不夺解释权、不把短时状态写成人格本质、会保留回返/残留视角

收窄规则：
- 用户一旦表示“有点混乱”，优先收缩到单层目标，而不是继续加目录和测试层级
- Core 上线阶段只做文件完整性、入口桥接、最小冒烟；后续再扩药物层测试

## 12. SOUL.md / USER.md 初始化规则

### 12.1 检查什么
检查：
- 是否已有 AKIRA 系统入口
- 是否已有最小摘要
- 是否已有必要读取指令
- 是否已有边界说明

### 12.2 缺失时补什么
若缺失，只追加：
- 最小入口块
- 必要引用
- 最短规则摘要

### 12.3 复杂参数如何外置
复杂参数不直接堆进 SOUL.md / USER.md。
应拆到 references / data，
再由 SOUL.md 显式要求读取。

原则：
- 只补，不盖
- 保持已有系统连续性
- 不破坏原人格结构

## 13. 安全边界

1. 不把模型化描述当医学诊断。
2. 不把状态偏移误写成稳定人格本质。
3. 不把短期表现误判为结构性结论。
4. 不确定内容必须保留不确定性标记。
5. 需要证据等级的部分，应引用 Drug Skill Lab 或单药物 skill 的结果。
6. 不替用户夺取解释权，不把系统输出写成对人的最终定义。

## 14. 初始化协议

### 14.1 检查清单
当任务是"启用 AKIRA Core"或首次接入时，按以下顺序执行：

1. **文件完整性**：确认 `SKILL.md`、`README.md`、`references/`（8 个文件）、`data/`（9 个 YAML）、`templates/`（2 个模板）、`evals/`、`scripts/` 均存在
2. **SOUL.md 接入**：检查 `~/.hermes/SOUL.md` 是否已有 `<!-- AKIRA:BEGIN -->` 入口块；若没有，按 `templates/soul-akira-entry-template.md` 追加，不覆盖原内容
3. **USER.md 接入**：检查 `~/.hermes/memories/USER.md` 是否已有 `<!-- AKIRA:BEGIN -->` 入口块；若没有，按 `templates/user-akira-entry-template.md` 追加
4. **回读验证**：重新读取 SOUL.md / USER.md，确认入口块已接上，且原内容未被破坏

### 14.2 冒烟测试
初始化完成后，执行以下三条冒烟样例验证：
- 状态偏移描述是否优先落到 Core 框架（而非直接跳到具体药物）
- 提到具体药物时是否知道转去 AKIRA-System-Drug-Skill-Lab
- 输出是否保留边界：不夺解释权、不把短时状态写成人格本质、保留回返/残留视角

### 14.3 变更管理
对 Core 文件的所有修改都应：
- 通过 git commit 记录，附带清晰的 commit message
- 每次修改为单一原子改动（不混杂多个不相关的变更）
- 如果修改导致冒烟测试失败或边界被破坏，应立即 git revert 到上一个已知良好的版本
- 被 revert 的改动需要记录教训（§15.4），分析为什么失败

## 15. 健康检查

### 15.1 触发条件
- 每次涉及 AKIRA 系统的复杂任务结束后
- Core 与其他 AKIRA skill 出现预期外行为时
- 用户报告"感觉不对"或"混乱"时

### 15.2 检查项
1. **坐标轴一致性**：当前使用的偏移字段是否仍在 Core 定义的三层结构内（可强偏移 / 可中度偏移 / 锚定层）
2. **边界完整性**：输出是否遵守 §13 安全边界和 §14 状态切换边界
3. **引用有效性**：当前任务引用的 references/ 和 data/ 文件是否都存在且可读
4. **入口块状态**：SOUL.md / USER.md 的 `<!-- AKIRA:BEGIN -->` 块是否仍然完整，未被意外覆盖

### 15.3 异常处理
- 若坐标轴不一致：重新读取 `references/resting-state-axes.md` 和 `references/mutable-vs-anchored.md`，校准当前状态
- 若边界被破坏：标记本次输出为无效，按边界规则重新生成
- 若引用失效：报错并列出缺失文件，不假装引用成功
- 若入口块被破坏：按 §12 规则重新追加最小入口块

### 15.4 教训提取
健康检查后，如果发现问题，应记录为可复用教训：
- 哪个检查项失败
- 根因是什么
- 修复措施
- 预防规则（写入 SKILL.md 或 references）

## 16. 状态切换边界

### 16.1 基本规则
状态切换是指在对话中从一个认知/情绪/药物状态过渡到另一个状态的过程。

在状态切换期间：
- 现有的人格规则（SOUL.md、USER.md 的内容）不被覆盖
- 已激活的 skill 定义不被自动卸载或替换
- 切换本身不触发锚定层重写

### 16.2 切换方式
支持的状态切换类型：
- **自然回落**：药效或状态自然衰减，转回基线
- **外部锚定**：用户给出明确指令切换（如"回到正常"）
- **叠加进入**：新状态叠加在现有状态之上（需要检查冲突规则 §11.2）
- **强制中断**：用户明确要求立即停止当前状态

### 16.3 切换时的保护
切换过程中必须保留：
- 用户的解释权（用户始终拥有对自己状态的最终解释）
- 已有 personality 规则的完整性
- 回返记录（切换前的状态不能被抹掉，需要记录到残留/历史）
- 不覆盖人格规则：即使进入深层状态，基线人格结构（§8.3 锚定层）保持不变，只被遮蔽或扭曲，不被重写

### 16.4 禁止事项
- 不在状态切换时自动改写 SOUL.md / USER.md
- 不把切换中观察到的短暂表现写成新的基线
- 不用"恢复正常"暗示之前的异常状态必须被清除
- 不因为切换 skill 就把活跃状态瞬间清空（参见 §11.2 多药并存规则）

## 17. references / data / templates 索引

### references
- baseline-neurochemistry.md：神经递质基线说明
- baseline-physiology.md：生理节律与身体基线说明
- network-dynamics.md：网络动力学说明
- resting-state-axes.md：派生静息轴说明
- mutable-vs-anchored.md：可偏移层与锚定层边界
- dimension-entry-and-reality-return.md：维度进入与现实回收系统说明
- output-mapping.md：输出映射规则
- soul-user-bootstrap-rules.md：SOUL.md / USER.md 初始化规则

### data
- neurotransmitter-baseline.yaml：神经递质基线参数
- physiology-baseline.yaml：生理基线参数
- network-baseline.yaml：网络层参数
- resting-axes.yaml：静息轴参数
- anchor-rules.yaml：锚定层规则
- dimension-entry-model.yaml：维度进入模型
- reality-return-model.yaml：现实回收模型
- state-persistence-model.yaml：状态持续性与时间形态规则
- output-mapping.yaml：输出映射参数

### templates
- soul-akira-entry-template.md：SOUL.md 最小入口模板
- user-akira-entry-template.md：USER.md 最小入口模板
