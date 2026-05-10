# Claude Code Learning Skills

Claude Code 自主学习技能集合。这些技能让 Claude Code 能够从互联网自主学习，并将学到的知识自动生成速查手册。

## 技能列表

| 技能 | 用途 | 触发词 |
|------|------|--------|
| [self-learn](self-learn/) | 自主学习引擎——从 GitHub、技术博客、论坛、论文中自动学习 | `自主学习`, `学习一下`, `learn about X` |
| [learned-android-reverse-engineering](learned-android-reverse-engineering/) | 安卓逆向工程速查——APK 反编译、Frida Hook、动态静态分析 | `逆向安卓`, `分析 APK`, `Hook Java` |
| [learned-money-making](learned-money-making/) | 赚钱思路速查——AI 副业、SaaS 模板、出海工具链、独立开发者资源 | `赚钱`, `副业`, `被动收入`, `SaaS` |

## 安装方法

将技能目录复制到 `~/.claude/skills/` 下即可：

```bash
# 克隆仓库
git clone https://github.com/kun66126/claude-skills.git

# 复制技能到 Claude Code 技能目录
cp -r claude-skills/self-learn ~/.claude/skills/
cp -r claude-skills/learned-android-reverse-engineering ~/.claude/skills/
cp -r claude-skills/learned-money-making ~/.claude/skills/
```

或者只安装你需要的技能。

## 使用方法

安装后在 Claude Code 中直接使用：

```
# 自主学习 30 分钟
/self-learn

# 学习特定主题 1 小时
/self-learn Rust --time 1h

# 自动循环学习（每 30 分钟一轮）
/self-learn --loop 30m
```

学习完成后，Claude 会自动生成总结报告，并可选择将所学内容生成为 `learned-*` 技能文件。

## 工作原理

```
用户触发学习
    │
    ▼
┌─────────────────┐
│  选择主题        │ ← 手动指定 或 从 progress.md 自动选择
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  多源搜索        │ ← WebSearch + WebFetch + GitHub + 技术博客
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  提取知识        │ ← 只记录可操作的知识：命令、代码、最佳实践
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  时间检查        │ ← 未达标则继续学习下一个主题
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  生成报告 + 技能  │ ← 总结报告 + 可选生成 learned-* 技能文件
└─────────────────┘
```

## 技能生成机制

学习完成后，Claude 会询问是否将所学内容生成为技能文件：

- **新主题** → 创建 `learned-{topic}/SKILL.md`
- **已有主题** → 自动合并到已有技能文件（去重）

生成的技能文件包含：
- 速查表（命令/模式/用途/示例）
- 最佳实践
- 常见问题与解决方案
- 重要资源链接

## License

MIT
