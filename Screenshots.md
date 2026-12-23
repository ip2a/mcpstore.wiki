# Screenshots

## Overview

![overview-home](img/overview-home.png)
Home dashboard. All services and their status.

![home-app](img/home-app.png)
Desktop app.

## Persistent services

![service-card](img/service-card.png)
One card per service. Status, sessions, start and stop.

![service-sessions](img/service-sessions.png)
Sessions hosted by the daemon, not by agents.

## Configure once

Codex and Development share Context7. Codex also has Cloudflare Docs, while Development has Git.

![Switching between the Codex and Development scopes](demo/scope-sharing-v2.gif)

[HD video (MP4, 11 s)](https://github.com/ip2a/mcpstore/wiki/demo/scope-sharing-v2.mp4)

![add-service](img/add-service.png)
Add a service once.

![agent-mcp-view](img/agent-mcp-view.png)
Every agent sees the same store. No per-agent setup.

![scope-detail](img/scope-detail.png)
Sharing by default, isolation when needed.

![agent-project-picker](img/agent-project-picker.png)
Agent project selection.

## Edit tool metadata

Tell the agent to use `Europe/London` when no time zone is specified, without changing the server.

![Editing the get_current_time tool description](demo/tool-edit-v2.gif)

[HD video (MP4, 11.5 s)](https://github.com/ip2a/mcpstore/wiki/demo/tool-edit-v2.mp4)

![tool-edit-before](img/tool-edit-before.png)
What the server ships.

![tool-edit-editing](img/tool-edit-editing.png)
Name, description and switch are editable.

![tool-edit-renamed](img/tool-edit-renamed.png)
Renamed and saved.

![tool-edit-panel](img/tool-edit-panel.png)
Edit panel.

## Gateway calls

Two simulated clients make real gateway calls. Follow the custom time tool description in the Claude scope and see how the gateway maps `find_library` to Context7’s `resolve-library-id` in the Codex scope.

![Gateway calls from the Claude and Codex scopes](demo/gateway-calls-v2.gif)

[HD video (MP4, 20 s)](https://github.com/ip2a/mcpstore/wiki/demo/gateway-calls-v2.mp4)

![gateway-name-mapping](img/gateway-name-mapping.png)
The agent calls the new name. The gateway maps it back.

![gateway-tool-call](img/gateway-tool-call.png)
A call through the gateway.

## mcpfs

![mcpfs-published-directory](img/mcpfs-published-directory.png)
A scope published as a plain directory.

![quick-cli](img/quick-cli.png)
CLI entry for shell scripts.

## Tools, prompts, resources

![tools-page](img/tools-page.png)
Tools across services.

![tool-filter](img/tool-filter.png)
Tool filter.

![prompts-page](img/prompts-page.png)
Prompts page.

![resources-page](img/resources-page.png)
Resources page.

## Market and configuration

![plugin-market](img/plugin-market.png)
Plugin market. 93 agent adapters.

![service-config-options](img/service-config-options.png)
Service configuration options.

![logging-options](img/logging-options.png)
Logging options.

![logging-system](img/logging-system.png)
Logging system.
