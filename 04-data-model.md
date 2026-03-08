# 04 · Data Model (数据模型设计)

## 1) 实体清单
- Task
- ReminderRule
- Tag（可选）

## 2) Task 模型定义
- id: UUID
- title: String
- note: String?
- deadline: Date
- priority: Int / Enum(low, medium, high)
- status: Enum(todo, doing, done, overdue)
- createdAt: Date
- updatedAt: Date
- completedAt: Date?

## 3) ReminderRule 模型定义
- id: UUID
- taskId: UUID
- triggerOffset: Int（单位：分钟，负数表示“截止前”）
- enabled: Bool

## 4) 状态机（Task Lifecycle）
- todo -> doing -> done
- todo/doing -> overdue（时间驱动）
- overdue -> done（补做完成）

## 5) 数据约束（Validation Rules）
- title 不可为空
- deadline 需是有效时间
- status 只能在定义枚举内

## 6) 存储方案
- 本地存储：
- 读写策略：
- 迁移策略（版本升级）：

## 7) 隐私与安全
- 是否包含敏感信息：
- 本地加密策略（如有）：

## 8) 版本信息
- 文档版本：v0.1
- 最后更新：
