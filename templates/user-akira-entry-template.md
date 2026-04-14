# USER AKIRA Entry Template

## AKIRA system note
可在 USER.md 追加最小提示块：

- 本用户存在 AKIRA 系统相关长期结构设定
- 讨论药物、状态偏移、维度进入、现实回收时，应先按 AKIRA-System-Core 的底盘框架理解
- 涉及具体药物时，应先检查 AKIRA-System-Drug-Skill-Lab 是否已有对应 skill
- 若缺失，不覆盖既有 USER.md 内容，只追加最小入口与读取提示

## Keep outside USER.md
这些内容不直接塞进 USER.md 主体：
- 复杂参数表
- 单药物细节
- 大段 archive
- 临时任务说明

## Reminder
- 保留用户解释权
- 不把系统输出写成用户本质
- USER.md 只承担接口与提示，不承担完整参数仓

## Enable block
可直接追加：

<!-- AKIRA:BEGIN -->
### AKIRA interface note
- This user has an AKIRA system context for state-shift discussion.
- Use AKIRA-System-Core for baseline interpretation of dimension entry, reality return, and residue.
- For specific drugs, check AKIRA-System-Drug-Skill-Lab or corresponding AKIRA drug skills first.
- Keep USER.md lightweight; store detailed parameters in references / data files instead of here.
<!-- AKIRA:END -->

## Disable block
关闭入口时，优先改成：

<!-- AKIRA:BEGIN disabled -->
### AKIRA interface note
- AKIRA entry currently disabled.
- Keep this block for future re-enable instead of deleting surrounding content.
<!-- AKIRA:END -->
