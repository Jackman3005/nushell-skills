# Nushell Skills for Claude Code

A comprehensive [Agent Skill](https://agentskills.io/specification) that gives Claude deep knowledge of [Nushell](https://www.nushell.sh/) -- the modern structured shell.

## What This Provides

When installed, Claude gains expertise in:

- Writing Nushell scripts and commands
- Structured data pipelines (JSON, CSV, YAML, TOML, XML)
- Converting from bash/zsh to Nushell
- Cross-platform shell scripting
- Custom commands, modules, and overlays
- Testing, standard library, and plugins
- Shell configuration, hooks, completions, and theming

## Structure

```
nushell-skills/
├── .claude-plugin/
│   └── plugin.json                    # Plugin manifest
├── skills/
│   └── nushell/
│       ├── SKILL.md                   # Core skill (always loaded)
│       └── references/
│           ├── scripting-advanced.md  # Modules, testing, stdlib, plugins
│           └── shell-environment.md   # Config, hooks, completions, theming
├── LICENSE
└── README.md
```

The skill uses progressive disclosure to keep context efficient:

| File | Loaded When | Covers |
|------|-------------|--------|
| `SKILL.md` | Always | Data types, variables, operators, pipelines, structured data ops, strings, control flow, custom commands, error handling, files/formats, external commands, basic modules, scripting, common patterns |
| `scripting-advanced.md` | Advanced scripting tasks | `def --env`/`--wrapped`, module system, overlays, testing with `std/assert`, standard library, `par-each`, externs, plugins, style guide |
| `shell-environment.md` | Shell configuration tasks | `config.nu`/`env.nu`, `$env.config`, environment management, hooks, custom completions, prompts, background jobs, directory stack, keybindings, theming |

## Installation

### As a Claude Code Plugin (recommended)

Run these two commands inside Claude Code:

```
/plugin marketplace add Jackman3005/nushell-skills
/plugin install nushell-skills@nushell-skills
```

That's it -- Claude will automatically discover and use the Nushell skill when relevant.

### Manual Installation

Copy the skill files into your Claude config directory:

```bash
git clone https://github.com/Jackman3005/nushell-skills.git
mkdir -p ~/.claude/skills/nushell
cp nushell-skills/skills/nushell/SKILL.md ~/.claude/skills/nushell/
cp -r nushell-skills/skills/nushell/references ~/.claude/skills/nushell/
```

Then add to your `~/.claude/CLAUDE.md`:

```markdown
## Nushell

When working with Nushell scripts (.nu files), structured data pipelines, cross-platform shell scripting, or converting from bash/zsh to Nushell, read and follow the skill guide at `~/.claude/skills/nushell/SKILL.md`.

When doing advanced scripting (modules, overlays, testing, standard library, parallelism, externs, plugins, or advanced custom commands), also read `~/.claude/skills/nushell/references/scripting-advanced.md`.

When configuring Nushell (config.nu, env.nu, hooks, custom completions, prompts, background jobs, or theming), also read `~/.claude/skills/nushell/references/shell-environment.md`.
```

### Cross-Platform Compatibility

The skill follows the [Agent Skills Specification](https://agentskills.io/specification), so it also works with other tools that support agent skills:

| Tool | Install Location |
|------|-----------------|
| Claude Code | `~/.claude/skills/nushell/` or via `/plugin install` |
| Cursor | `.cursor/skills/nushell/` |
| GitHub Copilot | `.github/skills/nushell/` |
| Codex CLI | `.agents/skills/nushell/` |
| Gemini CLI | `.gemini/skills/nushell/` |

Copy the `skills/nushell/` directory into the appropriate path for your tool.

## Topics Covered

### Core (SKILL.md)

- Two-stage execution model (parse time vs evaluation time)
- All data types: int (hex/octal/binary), float, 7 string formats, bool, datetime, duration, filesize, binary, cell-path, closure, null, range, list, record, table
- Variables: `let`, `mut`, `const`, `$in`, `$env`, `$nu`
- Operators: arithmetic, comparison, regex, string, logical, bitwise, spread
- Pipelines: redirections (`out>`, `err>`, `o+e>`, `e>|`), `complete`, `$env.LAST_EXIT_CODE`
- Structured data: `get`, `select`, `reject`, `where`, `any`, `all`, `each`, `update`, `insert`, `upsert`, `flatten`, `transpose`, `describe`, `sort-by`, `reduce`, `enumerate`, `merge`, `group-by`
- String operations: `parse`, `str` methods, `split`, `str join`, `fill`
- Control flow: `if`/`else`, `match` (destructuring, guards), `for`, `while`, `loop`, `break`, `continue`, `return`
- Custom commands: parameters, flags, rest params, type signatures, doc comments
- Error handling: `try`/`catch`, `error make`, `?` operator, `default`
- Files and formats: `open`, `save`, `from`/`to` (json, csv, yaml, toml, xml, url, md)
- External commands: `^` prefix, `which`, `glob`, `watch`
- Modules: `use`, `export def`, `export const`
- Scripting: shebang, `def main`, subcommands
- Common pitfalls and bash comparison

### Advanced Scripting (references/scripting-advanced.md)

- `def --env`, `def --wrapped`, input/output type signatures
- Attributes: `@example`, `@deprecated`, `@category`, `@search-terms`
- Module system: `module` keyword, `mod.nu`, `export-env`, `NU_LIB_DIRS`, `hide`, `export module` vs `export use`
- Overlays: `overlay use`/`hide`/`list`/`new`, prefix mode, `--keep-custom`/`--keep-env`
- Testing: `std/assert`, test patterns, nupm, test discovery
- Standard library: `assert`, `log`, `formats`, `dirs`, `bench`, `dt`, `xml`
- Parallelism: `par-each`, ordering, mutable limitations
- Externs and plugins
- Style guide

### Shell Environment (references/shell-environment.md)

- Configuration: file locations, startup sequence, XDG
- `$env.config`: table, completions, history, filesize, error_style, ls, rm
- Environment: `load-env`, `with-env`, scoping, `hide-env`, `ENV_CONVERSIONS`, PATH
- Hooks: `pre_prompt`, `pre_execution`, `env_change`, `display_output`, `command_not_found`
- Custom completions: `string@completer`, descriptions, context-aware, external completer
- Prompts: `PROMPT_COMMAND`, indicators, transient, Starship/Oh My Posh
- Background jobs: `job spawn`/`list`/`kill`, `send`/`recv`, `freeze`/`unfreeze`
- Line editor: edit mode, keybindings, history
- Theming: `LS_COLORS`, `color_config`, syntax highlighting

## License

MIT
