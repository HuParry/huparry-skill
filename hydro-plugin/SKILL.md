---
name: hydro-plugin
description: Build, debug, or review Hydro OJ (HydroOJ) plugins. Use for Hydro 插件开发, plugin structure, database access, HTTP routes and handlers, WebSockets, events and hooks, frontend pages and templates, settings, storage, background tasks, and OAuth.
---

# Hydro plugin development

Identify the parts of the plugin affected by the request. Read the matching guides before writing or reviewing code. Combine guides when a change spans several areas.

| Task | Guide |
| --- | --- |
| Start a plugin, choose an entry point, import Hydro APIs, access the database, or add a management script | [Overview](references/overview.md) |
| Register routes, implement HTTP or WebSocket handlers, validate parameters, check permissions, or return responses | [Handlers](references/handler.md) |
| Subscribe to events, broadcast across workers, clean up resources, run periodic tasks, or provide modules | [Hooks](references/hooks.md) |
| Register pages, use NamedPage or AutoloadPage, write Nunjucks templates, inject UI, or localize text | [Frontend](references/frontend.md) |
| Configure settings, store files, queue jobs, schedule delayed tasks, or register OAuth providers | [Services](references/services.md) |

For a new plugin, start with the overview. For an existing plugin, inspect its entry point and follow its conventions. Check version-sensitive APIs against the target Hydro source or installed type declarations when available.

For example, a settings page with a save action needs the frontend, handlers, and services guides. Trace the form fields through validation and storage, then check how the page displays the saved values.
