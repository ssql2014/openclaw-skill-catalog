# Awesome OpenClaw Skills

Skill catalog for OpenClaw agents. Skills are auto-installed via `sync-skills.sh`.

## Skills

| Skill | Description | Status |
|-------|-------------|--------|
| [rtk](skills/rtk/) | Token-optimized CLI proxy, 减少 60-90% token 消耗 | ✅ |
| [tweetclaw](skills/tweetclaw/) | X/Twitter automation skill + OpenClaw plugin，支持 tweet/reply 搜索、粉丝导出、用户查询、监控、webhook、抽奖与审批后发帖 | ✅ |

## How It Works

1. 每个 skill 有一个 `skills/<name>/README.md`，包含安装说明
2. `sync-skills.sh` 检测新增/更新的 skill
3. Claude 读取 README 并自动执行安装（本机 + 远程机器）
4. 安装状态记录在 `~/.openclaw/state/installed-skills.json`

## Adding a Skill

1. 在 `skills/` 下创建目录，写 `README.md`
2. README 格式参考 `skills/rtk/README.md`
3. Push 后运行 `sync-skills.sh`
