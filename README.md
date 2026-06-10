# experimental-record-skill

这是一个用于 eLabFTW 实验记录层的通用 Skill。它面向 Codex、Claude Code 等不同 Agent，核心目标是把实验或分析过程按 eLabFTW 模板提炼成可归档、可追溯的实验记录。

## 用途

- 读取 eLabFTW 中已有实验记录模板
- 按模板生成实验记录草稿
- 在写入 eLabFTW 前生成明确的写入方案
- 维护 eLabFTW 记录与 project-memory 文档之间的引用关系
- 支持按项目、方法、时间、样本、性状、bin 或记录类型检索历史记录

## 核心原则

- eLabFTW 记录是归档摘要，不是完整执行日志
- 默认只读，任何创建、修改、上传附件都需要先给方案并等待用户明确允许
- 未指定模板时，默认使用“生信分析任务模板”，但必须在方案中提示用户确认
- 生成写入方案时必须询问是否上传图片或图表附件
- 不在 Skill、项目文件、实验记录或日志中保存 URL、API key、密码、token 等凭证
- 禁止删除 eLabFTW 记录或附件

## 目录结构

```text
experimental-record/
└── SKILL.md
```

## 安装方式

将 `experimental-record` 目录放入目标 Agent 的 skills 目录中，例如：

```text
C:\Users\<User>\.codex\skills\experimental-record
C:\Users\<User>\.claude\skills\experimental-record
```

然后在新会话中显式调用：

```text
使用 experimental-record skill
```

## 安全说明

本仓库不应包含任何 eLabFTW 实例地址、API key 或其他认证信息。连接信息应由各 Agent 的配置层、环境变量或临时会话提供。
