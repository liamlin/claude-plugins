# Claude Plugins by Liam Lin

A collection of Claude Code plugins for structured learning, workflow management, and parallel development infrastructure.

## Quick Start

```
# Add this marketplace (one-time)
/plugin marketplace add liamlin/claude-plugins

# Install any plugin
/plugin install lg
/plugin install parallel-dev-preview
/plugin install park
```

## Plugins

### lg (Learning Guide)

A learn-by-building system that turns project development into structured learning opportunities. Provides phased learning plans with dual-track progress tracking — every phase tracks both learning milestones AND project deliverables.

- Interactive curriculum generation customized to your background and goals
- Dependency-aware phase navigation (not just linear)
- Design decision points where you write the critical code
- Background-specific analogies and doc-grounded content
- Context-aware sessions that persist across compaction and restarts

**Commands:** `/lg:init`, `/lg:next`, `/lg:progress`, `/lg:review`, `/lg:decide`, `/lg:adjust`

[Source](https://github.com/liamlin/learning-guide)

### parallel-dev-preview

Set up any monorepo for parallel agent development with isolated ports, databases, and live preview URLs per git worktree. Enables multiple Claude Code agents to work simultaneously without collisions.

- Deterministic port assignment per worktree (stable across restarts)
- Auto-isolated PostgreSQL databases per agent
- Dev launcher with auto-install, auto-migrate, and port cleanup
- Port discovery for reviewers (`pnpm dev:ports`)
- Full teardown with stale resource detection

[Source](https://github.com/liamlin/claude-plugin-parallel-preview)

### park

Capture, view, and resume unfinished work across sessions. Persists structured parked files so any future agent (in any session or worktree) can discover and continue work.

- Aggressive context inference — one confirmation round max
- Captures key decisions, rationale, and pickup instructions
- Creates tasks from remaining items on resume
- Multi-agent safe with unique filenames and branch references

**Commands:** `/park`, `/park list`, `/park resume`, `/park done`

[Source](https://github.com/liamlin/claude-skill-park)

## License

MIT
