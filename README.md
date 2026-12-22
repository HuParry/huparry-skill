# HuParry Skills

本仓库收录 6 个 Codex skill，涵盖 Hydro OJ 插件开发和 Apple 平台界面设计。

## Skill 列表

| Skill | 内容 |
| --- | --- |
| [hydro-plugin-overview](hydro-plugin-overview/SKILL.md) | 插件入口、包结构、导入约定、数据库访问、管理脚本和最小示例 |
| [hydro-plugin-handler](hydro-plugin-handler/SKILL.md) | HTTP 路由、Handler 生命周期、参数校验、响应、操作、安全授权和 WebSocket |
| [hydro-plugin-hooks](hydro-plugin-hooks/SKILL.md) | 事件订阅与广播、集群通信、资源清理、定时任务和可替换模块 |
| [hydro-plugin-frontend](hydro-plugin-frontend/SKILL.md) | 页面注册、NamedPage、AutoloadPage、Nunjucks 模板、UI 注入和国际化 |
| [hydro-plugin-services](hydro-plugin-services/SKILL.md) | 设置、文件存储、任务队列、延迟任务和 OAuth 登录 |
| [apple-design](apple-design/SKILL.md) | 根据 Apple 人机界面指南审查和改进界面，创建 Apple 风格的网页 |

## 安装

可以在 Codex 对话中请求安装本仓库中的全部或指定 skill，例如：

```text
请安装 https://github.com/HuParry/huparry-skill 中的这 6 个 skill：
hydro-plugin-overview
hydro-plugin-handler
hydro-plugin-hooks
hydro-plugin-frontend
hydro-plugin-services
apple-design
```

也可以将对应的整个 skill 目录复制到本机 Codex 的技能目录（通常为 `~/.codex/skills/`）。每个目录内的 `SKILL.md` 是该 skill 的入口文件。

## 使用

安装后，在 Codex 对话中用 `$skill名称` 指定需要使用的 skill，例如：

```text
使用 $hydro-plugin-overview 和 $hydro-plugin-handler，
为 Hydro 编写一个带 HTTP 路由的插件。
```

按任务需要组合使用：

- 插件骨架与基础约定：`$hydro-plugin-overview`
- HTTP 或 WebSocket 接口：`$hydro-plugin-handler`
- 事件监听与定时任务：`$hydro-plugin-hooks`
- 页面与模板：`$hydro-plugin-frontend`
- 设置、存储、任务队列与 OAuth：`$hydro-plugin-services`
- 界面设计与审查：`$apple-design`

这些 skill 提供开发参考和工作指引。Hydro API 会随版本变化，实际开发时应核对目标版本的源码。

## 仓库结构

```text
README.md
apple-design/
  SKILL.md
  ...
hydro-plugin-overview/
  SKILL.md
hydro-plugin-handler/
  SKILL.md
hydro-plugin-hooks/
  SKILL.md
hydro-plugin-frontend/
  SKILL.md
hydro-plugin-services/
  SKILL.md
```
