## ADDED Requirements

### Requirement: 技能名称和发现入口
本库技能 MUST 按 AGENTS.md 的技术范围与职责使用唯一的小写短横线标识，目录和声明一致，插件清单、双语索引与调用示例指向有效入口。

#### Scenario: 按名称选取技能
- **WHEN** 从索引或插件登记中选择 `electron-upgrade-link`
- **THEN** 唯一对应 `skills/electron-upgrade-link/SKILL.md`，其声明与调用标识均为 `electron-upgrade-link`。
