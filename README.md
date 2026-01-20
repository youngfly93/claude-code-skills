# Claude Code Custom Skills

我的 Claude Code 自定义 Skills 集合。

## 安装方式

```bash
# 克隆仓库
git clone https://github.com/youngfly93/claude-code-skills.git

# 复制 skill 到 Claude Code skills 目录
cp -r claude-code-skills/habit-analyzer ~/.claude/skills/
```

## Skills 列表

### habit-analyzer

分析 Claude Code 使用习惯，发现高频输入模式，推荐并创建 slash commands。

**触发方式**：
- 说"分析我的使用习惯"
- 说"查看高频输入"
- 说"帮我创建自定义命令"

**功能**：
1. 统计高频输入（排除内置命令）
2. 按项目统计活跃度
3. 按输入长度分层分析
4. 关键词聚类发现模式
5. 推荐并创建 slash commands

## 参考

- [Claude Code Skills 官方文档](https://code.claude.com/docs/en/skills)
