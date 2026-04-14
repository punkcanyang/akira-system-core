# SOUL and USER Bootstrap Rules

## 1. 目的
定义如何给 SOUL.md / USER.md 增补或关闭 AKIRA 系统入口，而不覆盖原结构。

## 2. 支持的两种动作
- enable：把 AKIRA 的最小入口块接上 SOUL.md / USER.md
- disable：关闭 AKIRA 入口块，使其不再作为活动入口

## 3. enable 时检查内容
- 是否已有 AKIRA 入口
- 是否已有最小摘要
- 是否已有必要读取指令
- 是否已有边界说明

## 4. enable 时补什么
只追加：
- 最小入口块
- 必要引用
- 最短规则摘要

## 5. disable 原则
- 不粗暴删除整段历史内容
- 优先把 AKIRA 入口块整体标记为 disabled / inactive
- 若入口块使用了明确起止标记，则只关闭该块，不碰其他内容
- 关闭的是入口，不是 skill 文件本体

## 6. 外置原则
复杂参数不直接塞进 SOUL.md / USER.md。
应拆到 references / data，再由入口文件要求读取。

## 7. 分工
- SOUL.md：放系统原则、读取提示、行为边界
- USER.md：放用户相关长期画像接口与 AKIRA 提示
- references / data：放复杂参数与结构细节

## 8. 推荐入口块格式
推荐使用明确标记，便于其他人加载或关闭：
- <!-- AKIRA:BEGIN -->
- <!-- AKIRA:END -->

关闭时可改成：
- <!-- AKIRA:BEGIN disabled -->
- <!-- AKIRA:END -->

## 9. 禁止事项
- 不覆盖原内容
- 不破坏已有人格结构
- 不把临时任务说明写成长期规则
- 不把 AKIRA 输出直接当成对用户的最终定性
