# HuParry Skills

本仓库收录四个 Codex skill，涵盖 Hydro OJ 题面撰写与插件开发、NoneBot2 插件开发和 Apple 平台界面设计。

| Skill | 用途 |
| --- | --- |
| [hydro-problem](hydro-problem/SKILL.md) | 按 HydroOJ 中文模板撰写和审校 Markdown 题面，规范公式、样例和数据范围 |
| [hydro-plugin](hydro-plugin/SKILL.md) | 开发、调试和审查 Hydro OJ 插件，按任务加载相关文档 |
| [nonebot-plugin-dev](nonebot-plugin-dev/SKILL.md) | 编写和调试 NoneBot2 插件，处理消息、会话、定时任务和 OneBot V11 事件 |
| [apple-design](apple-design/SKILL.md) | 根据 Apple 人机界面指南审查和改进界面，创建 Apple 风格的网页 |

## 安装

在 Codex 对话中指定要安装的 skill，例如

```text
请安装 https://github.com/HuParry/huparry-skill 中的 hydro-problem、hydro-plugin、nonebot-plugin-dev 和 apple-design。
```

也可以将所需的整个 skill 目录复制到 `~/.codex/skills/`，保留 `SKILL.md` 和配套文件。

如果已安装旧版的 5 个 Hydro skill，请安装新版 `hydro-plugin`，将原有提示词中的调用名称统一改为 `$hydro-plugin`。确认新版可用后，可移除旧版的 5 个目录。

## 使用

```text
使用 $hydro-problem 将下面的题目整理成可直接粘贴到 HydroOJ 的 Markdown 题面。
```

```text
使用 $hydro-plugin 为 Hydro 编写一个带设置页面和保存接口的插件。
```

```text
使用 $nonebot-plugin-dev 编写一个支持多轮对话的天气查询插件。
```

```text
使用 $apple-design 审查这个 macOS 界面的布局和可访问性。
```

## Hydro 插件开发参考

`$hydro-plugin` 会按任务选读以下文档。涉及多个模块时，可以组合使用。

| 文档 | 内容 |
| --- | --- |
| [基础结构](hydro-plugin/references/overview.md) | 插件入口、包结构、导入约定、数据库访问、管理脚本和最小示例 |
| [请求处理](hydro-plugin/references/handler.md) | HTTP 路由、Handler 生命周期、参数校验、响应、操作、安全授权和 WebSocket |
| [事件与钩子](hydro-plugin/references/hooks.md) | 事件订阅与广播、集群通信、资源清理、定时任务和可替换模块 |
| [前端](hydro-plugin/references/frontend.md) | 页面注册、NamedPage、AutoloadPage、Nunjucks 模板、UI 注入和国际化 |
| [服务](hydro-plugin/references/services.md) | 设置、文件存储、任务队列、延迟任务和 OAuth 登录 |

Hydro API 会随版本变化，实际开发时应核对目标版本的源码。
