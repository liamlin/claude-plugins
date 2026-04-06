# Claude Plugins by Liam Lin

A curated collection of Claude Code plugins for learning, workflow management, and development infrastructure.

## Quick Start

```bash
# Add this marketplace (one-time)
/plugin marketplace add liamlin/claude-plugins

# Install any plugin
/plugin install lg
/plugin install parallel-dev-preview
/plugin install park
```

## Plugins

### lg (Learning Guide)

A learn-by-building system that turns project development into structured learning opportunities. Provides phased learning plans with dual-track progress tracking (learning milestones + project deliverables).

**Commands:** `/lg:init`, `/lg:next`, `/lg:progress`, `/lg:review`, `/lg:decide`, `/lg:adjust`

[Source](https://github.com/liamlin/learning-guide)

### parallel-dev-preview

Set up any monorepo for parallel agent development with isolated ports, databases, and live preview URLs per git worktree. Enables multiple Claude Code agents to work simultaneously without port or database collisions.

[Source](https://github.com/liamlin/claude-plugin-parallel-preview)

### park

Capture, view, and resume unfinished work across sessions. Persists structured parked files so any future agent can discover and continue work.

**Commands:** `/park`, `/park list`, `/park resume`, `/park done`

[Source](https://github.com/liamlin/claude-skill-park)

## License

MIT
