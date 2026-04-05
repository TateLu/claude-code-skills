# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是 Claude Code Skills 的集合仓库。Skills 是通过 `settings.json` 配置的自定义命令扩展系统。

## 技术架构

### Skills 系统

- **位置**: 所有 skills 位于 `skills/` 目录
- **结构**: 每个 skill 是一个独立的子目录，必须包含 `skill.md` 文件
- **配置**: 通过 Claude Code 的 `settings.json` 中的 `skills.dir` 字段指向 `skills/` 目录来启用
- **发现**: Claude Code 会自动发现并加载 `skills/` 目录下的所有 skill.md 文件

### Skill 文件格式

每个 `skill.md` 文件定义一个 skill，包含：
- 触发条件（何时应该调用这个 skill）
- 执行的操作（skill 的具体行为）
- 使用示例（如何调用）

### 示例 Skill

参考 `skills/example/skill.md` 了解基本结构。

## 添加新 Skill

1. 在 `skills/` 目录创建新的子目录
2. 在该目录中创建 `skill.md` 文件
3. 按照示例格式编写 skill 定义

## 常用命令

此项目不需要编译或构建过程。Skills 通过文件系统直接加载。

### 测试 Skill 配置

在 Claude Code 中使用 `/help` 命令查看已加载的 skills 列表。

## 开发注意事项

- Skills 是纯声明性配置文件，不包含可执行代码
- Skill 的触发条件和操作描述应清晰明确，以便 Claude Code 正确理解和执行
- 中英文混合使用：项目文档使用中文，技术术语保持英文
