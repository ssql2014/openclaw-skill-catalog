# RTK — Token-Optimized CLI Proxy

## Summary
CLI 代理，压缩 LLM 命令输出，减少 60-90% token 消耗。

## Source
- Repo: https://github.com/rtk-ai/rtk
- Type: Rust binary (brew/cargo)

## Targets
- [x] Claude Code (`rtk init --global` 配 hook)
- [ ] Codex (待验证兼容性)
- [ ] Gemini (待验证兼容性)
- [x] OpenClaw agents (通过 Claude Code hook 间接生效)

## Install Steps

### Claude Code
1. `brew install rtk` (macOS Apple Silicon)
2. `rtk init --global` — 为 Claude Code 安装 auto-rewrite hook
3. 验证: `rtk --version && rtk gain`

### Codex
暂不支持，跳过。

### Gemini
暂不支持，跳过。

## Verify
- `which rtk` 返回路径
- `rtk gain` 无报错
- Claude Code 新 session 中 `git status` 被自动重写为 `rtk git status`

## Notes
- 零依赖，单 binary
- ~10ms overhead
- 支持: git, cargo test, ls, grep, diff, pytest, eslint, tsc 等
