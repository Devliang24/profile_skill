# profile_skill

面试复盘 Skill - 测试工程师个人面试复盘工具

## 功能特性

- 面试录音文档复盘分析
- 个人简历与面试表现联动分析
- 岗位JD针对性建议
- 安全测试方向覆盖（Web安全、接口安全、数据安全、渗透测试等）
- 量化评分体系（技术/表达/技巧）
- 面试官意图推断
- 多轮面试跟踪对比
- 飞书文档同步
- Webhook通知推送

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/Devliang24/profile_skill.git

# 复制到Claude Code Skills目录
cp -r profile_skill ~/.claude/skills/interview-review
```

## 使用方法

```
启动面试复盘Skill：
- 面试录音文档：[上传或粘贴文档内容]
- 个人简历：[上传或粘贴简历内容]
- 岗位JD（可选）：[粘贴JD内容]
- 飞书Webhook（可选）：[粘贴Webhook地址]

请输出完整的个人面试复盘报告。
```

## 文档结构

```
profile_skill/
├── SKILL.md                    # Skill主文件
├── README.md                   # 项目说明
├── config/                     # 配置文件
├── prompts/                    # Prompt模板
├── templates/                  # 输出模板
├── examples/                   # 使用样例
└── scripts/                   # 脚本工具
```

## License

MIT
