# Templates for Publishing Plugins

## Complete plugin.json Template

```json
{
  "name": "plugin-name",
  "version": "1.0.0",
  "description": "One-line description of what the plugin does.",
  "author": {
    "name": "Liam Lin",
    "url": "https://github.com/liamlin"
  },
  "repository": "https://github.com/liamlin/REPO_NAME",
  "license": "MIT",
  "keywords": ["tag1", "tag2", "tag3"]
}
```

## Complete marketplace.json Entry Template

```json
{
  "name": "plugin-name",
  "source": {
    "source": "github",
    "repo": "liamlin/REPO_NAME"
  },
  "description": "One-line description matching plugin.json.",
  "version": "1.0.0",
  "license": "MIT",
  "category": "workflow",
  "tags": ["tag1", "tag2"]
}
```

## Categories

Choose one:
- `workflow` — Session management, productivity, learning
- `devops` — CI/CD, infrastructure, parallel development
- `learning` — Education, curriculum, skill-building
- `utility` — General-purpose tools

## README Install Section Template

```markdown
## Installation

Via the marketplace (recommended):

\```
/plugin marketplace add liamlin/claude-plugins
/plugin install {PLUGIN_NAME}
\```

Or install directly from this repo:

\```
/plugin install liamlin/{REPO_NAME}
\```
```

## README Plugin Entry Template (for marketplace README)

```markdown
### {plugin-name}

{One-line description.}

- {Key feature 1}
- {Key feature 2}
- {Key feature 3}

**Commands:** `/cmd1`, `/cmd2` (if the plugin has slash commands)

[Source](https://github.com/liamlin/{REPO_NAME})
```

## Existing Plugins Reference

Current plugins in the marketplace as of 2026-04-07:

| Plugin Name | Repo | Category |
|---|---|---|
| `lg` | liamlin/learning-guide | workflow |
| `parallel-dev-preview` | liamlin/claude-plugin-parallel-preview | devops |
| `park` | liamlin/claude-skill-park | workflow |

## Converting a Standalone Skill to a Plugin

Before (standalone skill):
```
skill-dir/
└── SKILL.md
```

After (plugin):
```
skill-dir/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── skill-name/
│       └── SKILL.md
├── README.md
└── LICENSE
```

Steps:
1. `mkdir -p .claude-plugin skills/{skill-name}`
2. Create `.claude-plugin/plugin.json` using template above
3. Copy `SKILL.md` to `skills/{skill-name}/SKILL.md`
4. Update README with marketplace install instructions
5. Add LICENSE file if missing
```
