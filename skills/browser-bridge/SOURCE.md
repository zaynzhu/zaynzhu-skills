# Browser Bridge 分发副本

本目录只分发 `SKILL.md`。扩展、本地 daemon、CLI 与安装脚本不在本仓库。

## 真源

- 仓库：[zaynzhu/zaynzhu-browser-extensions](https://github.com/zaynzhu/zaynzhu-browser-extensions)
- 目录：`extensions/browser-bridge/`
- 同步对象：`extensions/browser-bridge/skill/SKILL.md`

## 安装

1. 克隆真源仓库
2. 运行 `node extensions/browser-bridge/daemon/install.js`
3. 在 `chrome://extensions` 加载 `extensions/browser-bridge/`
4. 运行 `node ~/.browser-bridge/bin/cli.js token` 获取配对令牌，填入扩展设置页
5. 把本目录的 `SKILL.md` 复制到目标平台技能目录（如 `~/.claude/skills/browser-bridge/`）

## 同步规则

真源的 `skill/SKILL.md` 是唯一事实源。修改后复制到本目录，并保持两边内容一致；不要在本目录单独改工具说明。
