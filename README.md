# Claude Code Skills

自定义 Claude Code Skills 集合，提供强大的项目分析和文档生成能力。

## 安装

### 方式一：从 Claude Code 插件市场安装（推荐）

如果这个 skills 集合已发布到 Claude Code 插件市场，可以直接在市场中搜索并安装，无需手动配置。

### 方式二：手动安装

在 Claude Code 的 `settings.json` 中添加：

```json
"skills": {
  "dir": "/xxx/claude-code-skills/skills"
}
```

**注意**：请将路径修改为你实际的项目路径。

## Skills

| Skill | 描述 | 触发命令 |
|-------|------|----------|
| system-analyze | 系统设计分析，生成包含 Mermaid 流程图的完整技术文档 | `/system-analyze` 或 "分析这个项目的系统设计" |
| example-generator | 基于系统设计文档，生成易于理解的应用示例 | `/example-generator` 或 "生成应用示例" |
| example | 示例 skill，展示 skill 的基本结构 | `/example` |

## 使用流程

### 完整的项目分析流程

1. **系统设计分析**
   ```
   /system-analyze
   ```
   - 分��项目代码结构和技术架构
   - 生成包含 Mermaid 流程图的技术文档
   - 可自定义输出目录和文件名

2. **生成应用示例**
   ```
   /example-generator
   ```
   - 基于系统设计文档生成使用示例
   - 包含快速开始、核心功能、配置说明等
   - 可自定义输出目录和文件名

### 快速开始

```bash
# 1. 分析当前项目的系统设计
/system-analyze

# 2. 根据分析结果生成应用示例
/example-generator
```

## 重要文件

- `skills/system-analyze/skill.md` - 系统设计分析配置
- `skills/example-generator/skill.md` - 应用示例生成器配置
- `skills/example/skill.md` - 示例 skill 配置

## 新建 Skill

在 `skills/` 目录下创建子目录，并在其中放置 `skill.md` 文件。
