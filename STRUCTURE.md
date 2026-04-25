# Harness Skill 目录结构

```
harness-skill/
├── README.md              # 使用指南
├── harness-core/
│   ├── SKILL.md           # 核心框架 Skill
│   └── lib/
│       ├── state.sh       # 状态检测
│       ├── validate.sh    # 数据验证
│       ├── io.sh          # 文件读写
│       ├── git.sh         # Git 操作
│       └── prompt.sh      # 交互模板
├── harness-init/
│   └── SKILL.md           # 初始化 Skill
├── harness-plan/
│   └── SKILL.md           # 规划 Skill
├── harness-run/
│   └── SKILL.md           # 执行 Skill
├── harness-status/
│   └── SKILL.md           # 状态 Skill
└── templates/
    ├── feature_list.json  # 任务清单模板
    ├── config.json        # 配置模板
    └── init.sh            # 启动脚本模板
```

## 安装方式

### 全局安装

```bash
# 克隆仓库
git clone git@github.com:a5635268/harness-skill.git

# 复制到 Claude Code 全局 Skills 目录
cp -r harness-skill/* ~/.claude/skills/
```

### 项目级安装

```bash
# 复制到项目根目录
cp -r harness-skill/* /path/to/your/project/.harness-skills/
```

## 可用命令

| 命令 | 功能 |
|------|------|
| `/harness-init` | 初始化项目 Harness 环境 |
| `/harness-plan` | 任务规划（三种模式） |
| `/harness-run` | 状态驱动的自动任务执行 |
| `/harness-status` | 查看进度和状态 |