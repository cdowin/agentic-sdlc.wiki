## Tools per role

The lead (`agentic-sdlc:chief-of-staff`) has no `tools:` line. It inherits every tool of the session, including MCP connector tools, ToolSearch and the tools your host app adds.
Each delegate agent has a `tools:` or `disallowedTools:` line. A delegate gets only the tools its role needs.
To point a role at your own agent, put a file in `.claude/agents/<name>.md` and pass `args.agent_types`, for example `{"worker": "<name>"}`. It maps a role to an agent type and is merged over the built-in map. A key must be a role (`worker`, `reviewer` and the others in `runtimes.json`); a value must be a non-empty string. Any other key or value is refused with a line naming the key.
To forbid something everywhere, add it to `permissions.deny` in your settings. It applies to subagents too. Examples: `Agent(Explore)`, `Bash(git push --force*)`.
A `tools:` line cannot limit spawn types without also limiting the lead's other tools, so use `permissions.deny` for that.
Your own `agent` setting replaces the default main agent. The plugin's `settings.json` sets `agentic-sdlc:chief-of-staff`; set `agent` in your project or user settings to use another.

