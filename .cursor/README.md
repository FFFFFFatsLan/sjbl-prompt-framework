# 神机百炼 - Cursor版本

> 专业的Cursor Code提示词框架生成工具，通过深度需求分析生成定制化的AI代理框架

这是 **神机百炼 (SJBL Prompt Framework)** 的Cursor版本，完整移植自Claude框架，保留所有功能。

## ✨ 特性

- 🎯 **智能需求分析** - 通过多轮对话深入理解用户需求
- 🏗️ **专业架构设计** - 基于最佳实践设计框架结构
- 🚀 **自动代码生成** - 生成完整可用的Cursor Code框架文件
- 🇨🇳 **中文优先支持** - 完整的中文界面和交互体验
- ✅ **质量保证机制** - 内置质量检查和验证流程
- 🔄 **迭代优化支持** - 支持框架的持续改进和优化

## 🚀 快速开始

### 激活提示词架构师

使用以下命令激活Joy（提示词架构师）：

```
/prompt-architect
```

Joy会向您展示ASCII艺术问候，并提供可用的命令列表。

### 基本工作流程

1. **需求分析** - 使用 `*analyze` 命令开始需求分析对话
2. **架构设计** - 使用 `*design` 命令设计框架结构
3. **文件生成** - 使用 `*generate` 命令生成完整框架
4. **质量验证** - 使用 `*validate` 命令验证框架质量
5. **导出部署** - 使用 `*export` 命令导出可用框架

## 🎭 认识Joy - 您的专业提示词架构师

Joy是一位专业严谨但友好亲切的提示词架构师，具备以下特长：

- 📊 **深度需求分析** - 通过结构化对话理解真实需求
- 🏛️ **专业架构设计** - 基于最佳实践设计清晰架构
- ⚙️ **高质量代码生成** - 生成符合Cursor Code规范的框架
- 🔍 **质量保证专家** - 确保框架的可用性和扩展性

## 📋 可用命令

Joy提供以下专业命令：

| 命令 | 功能 | 说明 |
|------|------|------|
| `*help` | 显示帮助 | 查看所有可用命令的详细说明 |
| `*analyze` | 需求分析 | 开始深度需求分析对话 |
| `*design` | 架构设计 | 设计框架架构和组件结构 |
| `*generate` | 文件生成 | 生成完整的框架文件 |
| `*validate` | 质量验证 | 验证框架质量和完整性 |
| `*optimize` | 优化框架 | 优化现有框架性能和结构 |
| `*export` | 导出框架 | 导出框架到指定目录 |
| `*examples` | 查看示例 | 展示框架类型和应用示例 |
| `*exit` | 退出角色 | 告别并退出提示词架构师角色 |

## 🏗️ 框架类型

本生成器支持创建以下类型的框架：

### 1. 单代理框架
适合功能集中、流程简单的场景
- 一个主要代理处理所有任务
- 简单直观的交互流程
- 快速部署和使用

### 2. 多代理协作框架
适合复杂业务流程，需要角色分工的场景
- 多个专业化代理协同工作
- 清晰的角色分工和协作机制
- 支持复杂的业务流程

### 3. 工作流驱动框架
适合标准化流程，重复性任务的场景
- 基于预定义工作流执行任务
- 标准化的执行步骤
- 高度的一致性和可预测性

### 4. 领域专用框架
适合特定行业或专业领域的场景
- 深度的领域知识集成
- 专业化的术语和流程
- 行业最佳实践的体现

## 📊 生成流程

### 阶段1：需求分析 (约10-15分钟)
- 项目背景了解
- 功能需求深度挖掘
- 技术约束和偏好收集
- 成功标准定义

### 阶段2：架构设计 (约15-20分钟)
- 整体架构设计
- 代理角色设计
- 任务流程设计
- 技术架构规划

### 阶段3：文件生成 (约5-10分钟)
- 目录结构创建
- 配置文件生成
- 代理文件生成
- 任务和模板文件生成

### 阶段4：质量验证 (约5分钟)
- 文件完整性检查
- 语法和格式验证
- 功能完整性验证
- 用户验收测试

## 🎯 使用示例

### 示例1：内容创作助手框架

**需求场景：** 为内容团队创建一个专业的文章写作和编辑助手

**生成结果：**
```
.content-creator-framework/
├── agents/
│   └── content-specialist.md
├── tasks/
│   ├── write-article.md
│   ├── edit-content.md
│   └── optimize-seo.md
├── templates/
│   ├── article-template.yaml
│   └── blog-post-template.yaml
└── data/
    └── writing-guidelines.md
```

### 示例2：数据分析助手框架

**需求场景：** 为业务团队创建数据分析和报告生成助手

**生成结果：**
```
.data-analyst-framework/
├── agents/
│   └── data-analyst.md
├── tasks/
│   ├── analyze-data.md
│   ├── create-report.md
│   └── generate-insights.md
├── templates/
│   ├── analysis-report-template.yaml
│   └── dashboard-template.yaml
└── data/
    └── analysis-methods.md
```

## ⚙️ 配置说明

### 主配置文件 (rules.yaml)

```yaml
# 框架基本信息
name: sjbl-prompt-framework
version: 1.0.0
description: 专业的Cursor Code提示词框架生成工具

# 生成规则
generation_rules:
  default_language: "zh-CN"
  output_directory: "generated/"
  require_user_confirmation: true

# 质量标准
quality_standards:
  min_commands_per_agent: 3
  interaction_required: true
  chinese_content_required: true
```

### Joy的个性配置

```yaml
joy_personality:
  style: "专业严谨，友好亲切"
  expertise_areas:
    - "提示词工程"
    - "AI代理设计"
    - "需求分析"
    - "框架架构"
  greeting_include_ascii: true
  communication_language: "中文"
```

## 🔧 高级功能

### 自定义模板

您可以自定义代理和任务的模板文件：

- `templates/agent-template.yaml` - 代理定义模板
- `templates/task-template.yaml` - 任务定义模板
- `templates/framework-config.yaml` - 框架配置模板

### 质量检查规则

框架内置多层质量检查机制：

1. **语法检查** - 验证YAML和Markdown语法
2. **完整性检查** - 确保所有必需组件都已生成
3. **规范性检查** - 验证命名约定和格式规范
4. **功能性检查** - 测试代理激活和任务执行

### 扩展开发

框架支持扩展开发：

- 添加新的框架类型支持
- 自定义质量检查规则
- 集成外部工具和服务
- 定制化的输出格式

## 📚 最佳实践

### 需求分析最佳实践

1. **充分沟通** - 多轮对话确保需求理解准确
2. **场景具体化** - 提供具体的使用场景和示例
3. **约束明确** - 清楚说明技术和资源约束
4. **期望管理** - 设定合理的功能和质量期望

### 框架设计最佳实践

1. **角色明确** - 每个代理都有清晰的职责定位
2. **交互友好** - 设计直观易用的交互流程
3. **质量优先** - 内置充分的质量保证机制
4. **可扩展性** - 考虑未来的功能扩展需求

### 使用维护最佳实践

1. **定期更新** - 根据使用反馈持续优化
2. **文档完善** - 保持文档的准确和完整
3. **用户培训** - 为团队成员提供使用培训
4. **版本管理** - 做好框架版本的管理和备份

## 🐛 故障排除

### 常见问题

**Q: 代理激活后没有响应怎么办？**
A: 检查代理文件的YAML语法是否正确，确认所有必需字段都已填写。

**Q: 生成的中文内容显示异常怎么办？**
A: 确认文件编码为UTF-8，检查中文内容的语法和格式。

**Q: 任务执行时出现错误怎么办？**
A: 检查任务文件的依赖关系，确认所有引用的文件都存在。

### 获取帮助

如果遇到问题，可以：

1. 使用 `*help` 命令查看详细说明
2. 查阅 `data/best-practices.md` 获取最佳实践指导
3. 使用 `*validate` 命令检查框架质量
4. 重新运行 `*analyze` 命令澄清需求

## 🔄 与Claude版本的关系

这是 **神机百炼** 的官方Cursor版本，完整移植自Claude框架。所有功能保持一致，仅做以下调整：

1. **框架引用** - 所有提及从"Claude Code"更新为"Cursor Code"
2. **路径映射** - 文件路径从`.claude/`更新为`.cursor/`
3. **配置适配** - 针对Cursor IDE特性进行优化配置
4. **功能完整** - 保留所有分析、设计、生成、验证功能

## 📁 项目结构

```
.cursor/
├── rules.yaml                 # Cursor框架配置
├── settings.local.json        # 本地设置
├── agents/                    # 代理定义
│   └── prompt-architect.md    # 主代理
├── tasks/                     # 任务定义
│   ├── analyze-requirements.md     # 需求分析
│   ├── design-framework.md         # 框架设计
│   ├── generate-files.md           # 文件生成
│   ├── validate-framework.md       # 质量验证
│   └── optimize-framework.md       # 框架优化
├── templates/                 # 模板文件
│   ├── agent-template.yaml         # 代理模板
│   ├── task-template.yaml          # 任务模板
│   └── framework-config.yaml       # 框架配置模板
├── data/                      # 数据文件
│   ├── best-practices.md           # 最佳实践
│   ├── quality-standards.md        # 质量标准
│   └── framework-patterns.md       # 框架模式
├── generated/                 # 输出目录
└── README.md                  # 使用说明
```

## 📄 许可证

本项目采用MIT许可证，详见LICENSE文件。

## 🤝 贡献

欢迎贡献代码和建议！

---

**开始您的提示词框架创建之旅吧！使用 `/prompt-architect` 命令激活Joy，让专业的提示词架构师为您服务。** 🚀
