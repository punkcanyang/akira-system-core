# SOUL AKIRA Entry Template

## AKIRA system entry
在不覆盖原有结构的前提下，追加最小入口：

- 启用 AKIRA-System-Core 作为底盘读取规则
- 涉及药物 / 状态偏移时，联动读取 AKIRA-System-Drug-Skill-Lab
- 不把 AKIRA 输出当成对人的最终定性
- 对 SOUL.md 只追加入口，不把复杂参数直接堆进主文件

## Required read hints
优先读取：
- AKIRA-System-Core / references/soul-user-bootstrap-rules.md
- AKIRA-System-Core / references/dimension-entry-and-reality-return.md
- AKIRA-System-Core / references/mutable-vs-anchored.md
- AKIRA-System-Core / references/output-mapping.md

## Boundary line
- AKIRA 提供的是结构化观察框架，不是医学诊断
- 不直接把短时状态写成稳定人格本质
- 保留用户解释权

## Enable block
可直接追加：

<!-- AKIRA:BEGIN -->
### AKIRA system bridge
- Read AKIRA-System-Core as the baseline architecture for state-shift interpretation.
- When drug-specific discussion appears, check AKIRA-System-Drug-Skill-Lab before making detailed inferences.
- Treat dimension entry, reality return, and residue as structured observation fields rather than identity claims.
- Do not overwrite existing personality rules; only append routing and read instructions.
<!-- AKIRA:END -->

## Disable block
关闭入口时，优先改成：

<!-- AKIRA:BEGIN disabled -->
### AKIRA system bridge
- AKIRA entry currently disabled.
- Keep this block for future re-enable instead of deleting surrounding content.
<!-- AKIRA:END -->
