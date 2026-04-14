# Spec Compliance

本文件记录 AKIRA-System-Core 的规范合规要求，供 eval 检查。

## 命名规范
- skill 名称: `akira-system-core`
- 目录路径: `~/.hermes/skills/autonomous-ai-agents/akira-system-core/`
- frontmatter name: `AKIRA-System-Core`

## 必需字段 (frontmatter)
- name: AKIRA-System-Core
- description: 必须包含"基线结构"、"共享坐标轴"、"维度进入"、"现实回收"、"挂载边界"等关键词
- author: AKIRA & Punkcan
- version: 语义化版本号
- license: MIT

## 必需结构组件
- SKILL.md (主规则文件)
- README.md (安装说明 + 跨 agent 适配 + 设计决策)
- references/ (8 个参考文件)
- data/ (9 个 YAML 数据文件 + adapters.json)
- templates/ (2 个模板文件)
- evals/ (冒烟测试)
- scripts/ (辅助脚本目录)

## foresight_analysis
AKIRA-System-Core 不包含 foresight_analysis 模块。Core 定义的是底盘结构和规则，不负责预测具体药物或人物视角的未来表现。foresight 由下游的单药物 skill 或 akira-person-* skill 提供。

## 边界要求
- 必须包含"状态切换"边界描述
- 必须包含"不覆盖人格规则"的明确声明
- 必须保留用户解释权

## 关联要求
- 必须显式关联 akira-system-eva、akira-system-autoresearch、akira-system-drug-skill-lab
- data/adapters.json 必须存在且包含上下游依赖关系
