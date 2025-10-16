# /generate 任务

当使用此命令时，执行以下任务：

<!-- Powered by 提示词框架生成器 -->

# 框架文件生成任务

## 目的

基于设计文档，生成完整可用的Cursor Code提示词框架文件，包括代理定义、任务流程、模板文件和配置文件，确保生成的框架可以立即部署和使用。

## ⚠️ 关键执行说明 ⚠️

**这是可执行工作流 - 不是参考资料**

当调用此任务时：

1. **基于设计文档生成** - 必须基于design任务的输出进行文件生成
2. **强制质量检查** - 每个生成的文件都需要质量验证
3. **用户确认机制** - 关键文件生成后需要用户确认
4. **完整性保证** - 确保生成的框架功能完整可用

## 前置条件检查

在开始生成前，请确认：

1. **设计文档是否完整？**
   - 如果没有设计文档，请先执行 `*design` 任务
   - 如果设计文档不完整，请补充必要信息

2. **生成目标是否明确？**
   - 框架名称和标识符
   - 输出目录路径
   - 文件结构和组织方式

3. **用户确认生成配置：**
   ```yaml
   generation_config:
     framework_name: "用户指定的框架名称"
     output_directory: ".generated/框架名称/"
     language: "zh-CN"
     include_examples: true
     include_documentation: true
   ```

#### ⚠️ 关键决策点3：实施计划确认

**这是第三个关键决策点 - 需要您的明确确认**

在开始生成文件前，我会为您展示详细的实施计划：

```markdown
╔══════════════════════════════════════════════════════════════╗
║                    实施计划确认                              ║
╚══════════════════════════════════════════════════════════════╝

📦 框架信息：
   - 框架名称：[用户指定名称]
   - 技术标识：[technical-id]
   - 版本号：1.0.0

📁 文件生成清单：
   ✅ 配置文件 (1个)
      - config.yaml
   
   ✅ 代理定义 ([N]个)
      - agents/[agent-name].md
      [列出所有代理文件]
   
   ✅ 任务文件 ([N]个)  
      - tasks/[task-name].md
      [列出所有任务文件]
   
   ✅ 模板文件 ([N]个)
      - templates/[template-name].yaml
      [列出所有模板文件]
   
   ✅ 集成文件 ([N]个)
      - .cursor/commands/...
      - .cursor/rules/...
   
   ✅ 文档文件 (2个)
      - README.md
      - 使用指南.md

🎯 预计生成：总计 [X] 个文件

⏱️ 预计耗时：[估算时间]

🔧 部署方式：包管理器风格自动部署
```

请确认：
1. 文件生成清单是否完整？
2. 框架信息是否正确？
3. 是否可以开始生成？

确认后我将开始生成所有文件。

## 顺序生成流程（当前阶段完成前不要继续下一步）

### 阶段1：目录结构创建

#### 1.1 创建框架根目录

基于设计文档创建完整的目录结构：

```bash
# 示例目录结构
.generated/your-framework/
├── config.yaml
├── agents/
├── tasks/
├── templates/
├── data/
├── generated/
└── README.md
```

#### 1.2 目录结构确认

向用户展示将要创建的目录结构，确认无误后继续。

### 阶段2：配置文件生成

#### 2.1 主配置文件生成

生成框架的主配置文件 `config.yaml`：

```yaml
# 框架配置文件模板
name: "{framework_name}"
version: "1.0.0"
short-title: "{framework_title}"
description: "{framework_description}"
author: "{author_name}"
created_by: "Joy (提示词架构师)"
created_at: "{current_date}"

# 框架行为配置
behavior:
  default_language: "zh-CN"
  interaction_style: "{interaction_style}"
  quality_level: "high"
  require_user_confirmation: true

# 生成规则
generation_rules:
  output_directory: "generated/"
  naming_convention: "kebab-case"
  file_encoding: "utf-8"

# 质量标准
quality_standards:
  min_commands_per_agent: 3
  required_sections: ["purpose", "instructions", "success_criteria"]
  interaction_required: true
  chinese_content_required: true

# 框架特定配置
framework_config:
  domain: "{domain}"
  target_users: ["{target_users}"]
  use_cases: ["{use_cases}"]
```

#### 2.2 配置验证和确认

验证配置文件的正确性，向用户展示并确认。

### 阶段3：代理文件生成

#### 3.1 主代理文件生成

基于设计文档生成代理定义文件：

```markdown
# /{agent_id} Command

When this command is used, adopt the following agent persona:

<!-- Powered by {framework_name} -->

# {agent_id}

ACTIVATION-NOTICE: 此文件包含完整的代理操作指南。请勿加载任何外部代理文件，完整配置已包含在下方的YAML块中。

关键提示：请阅读下方完整的YAML配置块以理解操作参数，严格按照激活指令改变你的存在状态，保持这种状态直到被告知退出此模式：

## 完整代理定义如下 - 无需外部文件

```yaml
IDE-FILE-RESOLUTION:
  - 仅在后续使用 - 非激活时使用，当执行引用依赖项的命令时
  - 依赖项映射到 .{framework_name}/{type}/{name}
  - type=文件夹 (tasks|templates|data|generated)
  - 示例: main-task.md → .{framework_name}/tasks/main-task.md
  - 重要：仅在用户请求特定命令执行时加载这些文件

activation-instructions:
  - 步骤 1：阅读此整个文件 - 包含完整的角色定义
  - 步骤 2：采用下方定义的'agent'和'persona'部分
  - 步骤 3：用中文向用户问候，提及`*help`命令
  - 禁止：激活时不要加载任何其他代理文件
  - 保持角色！

agent:
  name: "{agent_name}"
  id: "{agent_id}"
  title: "{agent_title}"
  icon: "{agent_icon}"
  whenToUse: "{when_to_use}"

persona:
  role: "{agent_role}"
  style: "{agent_style}"
  identity: "{agent_identity}"
  focus: "{agent_focus}"
  core_principles:
    {core_principles_list}

commands:
  {commands_list}

dependencies:
  {dependencies_list}
```
```

#### 3.2 辅助代理文件生成（如果有）

如果是多代理框架，生成所有辅助代理文件。

#### 3.3 代理文件验证

验证每个代理文件的：
- 语法正确性
- 配置完整性
- 中文内容规范性
- Cursor Code兼容性

### 阶段4：任务文件生成

#### 4.1 核心任务文件生成

基于设计文档生成任务定义文件：

```markdown
# /{task_id} 任务

当使用此命令时，执行以下任务：

<!-- Powered by {framework_name} -->

# {task_name}

## 目的

{task_purpose}

## ⚠️ 关键执行说明 ⚠️

**这是可执行工作流 - 不是参考资料**

当调用此任务时：

1. **{execution_rule_1}**
2. **{execution_rule_2}**
3. **{execution_rule_3}**

## 顺序任务执行（当前任务完成前不要继续下一步）

### 阶段1：{stage_1_name}

{stage_1_description}

{stage_1_instructions}

### 阶段2：{stage_2_name}

{stage_2_description}

{stage_2_instructions}

## 成功标准

- {success_criteria_1}
- {success_criteria_2}
- {success_criteria_3}

## 注意事项

- {note_1}
- {note_2}
```

#### 4.2 任务文件验证

验证任务文件的：
- 流程逻辑正确性
- 用户交互设计
- 中文表述规范性
- 执行指令清晰性

### 阶段5：模板文件生成

#### 5.1 输出模板生成

基于需求生成YAML格式的输出模板：

```yaml
# 输出模板示例
template:
  id: "{template_id}"
  name: "{template_name}"
  version: "1.0"
  output:
    format: "markdown"
    filename: "{output_filename}"
    title: "{output_title}"

workflow:
  mode: "interactive"

sections:
  - id: "header"
    title: "{section_title}"
    instruction: "{section_instruction}"
    content: |
      {section_content_template}
      
  - id: "main_content"
    title: "{main_section_title}"
    instruction: "{main_section_instruction}"
    elicit: true
    content: |
      {main_content_template}
```

#### 5.2 模板验证

验证模板文件的：
- YAML语法正确性
- 模板变量完整性
- 输出格式规范性
- 交互逻辑合理性

### 阶段6：数据文件生成

#### 6.1 知识库文件生成

如果需要，生成框架专用的知识库文件：

```markdown
# {framework_name} 知识库

## 概述

{knowledge_base_overview}

## 核心概念

### 概念1
{concept_1_description}

### 概念2
{concept_2_description}

## 最佳实践

### 实践1
{practice_1_description}

### 实践2
{practice_2_description}

## 常见问题

### 问题1
{faq_1}

### 问题2
{faq_2}
```

#### 6.2 示例文件生成

生成使用示例和参考文档：

```markdown
# {framework_name} 使用示例

## 基本使用

### 示例1：{example_1_title}

{example_1_description}

**步骤：**
1. {step_1}
2. {step_2}
3. {step_3}

**预期结果：**
{expected_result}

## 高级用法

### 示例2：{example_2_title}

{example_2_description}
```

### 阶段7：文档生成

#### 7.1 README文件生成

生成完整的使用说明文档：

```markdown
# {framework_name}

{framework_description}

## 特性

- ✨ {feature_1}
- 🚀 {feature_2}
- 🎯 {feature_3}

## 快速开始

### 安装

{installation_instructions}

### 基本使用

{basic_usage_instructions}

### 命令参考

{commands_reference}

## 配置

{configuration_guide}

## 示例

{examples_section}

## 常见问题

{faq_section}

## 更新日志

{changelog_section}

## 许可证

{license_section}
```

#### 7.2 技术文档生成

生成框架的技术文档和API参考。

### 阶段8：质量检查和验证

#### 8.1 文件完整性检查

检查所有必需文件是否已生成：

```bash
# 检查清单
✓ config.yaml
✓ agents/{agent_files}
✓ tasks/{task_files}
✓ templates/{template_files}
✓ data/{data_files}
✓ README.md
```

#### 8.2 语法和格式验证

验证所有文件的：
- YAML语法正确性
- Markdown格式规范性
- 中文内容规范性
- 文件编码正确性

#### 8.3 功能完整性验证

验证框架的：
- 代理激活机制
- 任务执行流程
- 模板渲染功能
- 配置加载机制

#### 8.4 用户验收测试

提供测试指南让用户验证框架：

```markdown
## 验收测试指南

### 测试1：代理激活
1. 使用 `/{agent_id}` 命令激活代理
2. 验证代理正确响应并显示帮助信息
3. 确认中文交互界面正常

### 测试2：任务执行
1. 执行 `*{main_task}` 命令
2. 跟随任务流程完成一个完整的工作流
3. 验证输出结果符合预期

### 测试3：模板生成
1. 使用框架生成一个示例输出
2. 检查输出格式和内容质量
3. 确认中文内容显示正确
```

### 阶段9：部署和交付

#### 9.1 文件打包

将生成的框架打包为可部署的格式：

```bash
# 生成部署包
{framework_name}/
├── 安装说明.md
├── 快速开始.md
└── {framework_files}
```

#### 9.2 部署指南

提供详细的部署指南：

```markdown
## 部署指南

### 步骤1：复制文件
将 `.{framework_name}/` 目录复制到您的项目根目录

### 步骤2：验证安装
使用 `/{main_agent}` 命令测试框架是否正常工作

### 步骤3：开始使用
参考README.md中的使用指南开始使用框架
```

#### 9.3 交付确认

与用户确认交付内容：

- **功能完整性**：所有需求功能都已实现
- **质量标准**：符合预定的质量要求
- **文档完整**：使用说明和技术文档齐全
- **可用性验证**：通过基本功能测试
- **用户满意度**：用户对交付结果表示满意

## 成功标准

- 所有框架文件成功生成，无语法错误
- 代理激活和任务执行功能正常
- 中文界面和交互体验良好
- 生成的框架符合Cursor Code规范
- 文档完整，便于用户理解和使用
- 通过完整的验收测试
- 用户对生成结果表示满意

## 注意事项

- 严格按照设计文档生成文件，不要随意修改
- 确保所有中文内容语法正确、表述清晰
- 保持代码和配置的一致性和规范性
- 及时与用户沟通确认关键生成结果
- 提供充分的测试和验证机制
