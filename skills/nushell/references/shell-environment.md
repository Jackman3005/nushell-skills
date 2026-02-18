# Nushell Shell Environment Reference

Load this reference when configuring Nushell's interactive shell: config.nu, env.nu, hooks, custom completions, prompts, background jobs, theming, or line editor settings.

## Configuration System

### File Locations

```nu
# View paths
$nu.config-path          # config.nu path
$nu.env-path             # env.nu path
$nu.default-config-dir   # directory containing config files

# Default locations:
# Linux/macOS: ~/.config/nushell/
# Windows: %APPDATA%\nushell\

# Files:
# env.nu       - Environment setup (runs first)
# config.nu    - Shell configuration (runs second)
# login.nu     - Login shell only (runs before env.nu)
```

### Startup Sequence

1. **login.nu** - Only for login shells (terminal launch, SSH)
2. **env.nu** - Environment variables, PATH, module paths
3. **config.nu** - Shell settings, keybindings, hooks, aliases

### XDG Variables

```nu
# Nushell respects XDG on Linux/macOS
# XDG_CONFIG_HOME - overrides config directory (default: ~/.config)
# XDG_DATA_HOME - overrides data directory (default: ~/.local/share)

# Custom config location:
# Set XDG_CONFIG_HOME before launching nu
# Or use: nu --config /path/to/config.nu --env-config /path/to/env.nu
```

## $env.config Record

### Setting Individual Keys

```nu
# In config.nu - set keys individually (preferred approach)
$env.config.show_banner = false
$env.config.buffer_editor = "nvim"
$env.config.edit_mode = "vi"             # "emacs" or "vi"
$env.config.shell_integration = true
$env.config.use_kitty_protocol = false
$env.config.highlight_resolved_externals = true
$env.config.recursion_limit = 50
```

### Key Configuration Sections

```nu
# Table display
$env.config.table = {
  mode: rounded          # rounded, basic, compact, thin, none, etc.
  index_mode: auto       # always, never, auto
  show_empty: true
  padding: {left: 1, right: 1}
  trim: {
    methodology: wrapping
    wrapping_try_keep_words: true
  }
  header_on_separator: false
}

# Completions
$env.config.completions = {
  quick: true              # show menu on single tab
  partial: true            # partial matching
  algorithm: "prefix"      # "prefix" or "fuzzy"
  case_sensitive: false
  sort: "smart"            # "smart" or "alphabetical"
  external: {
    enable: true
    max_results: 100
    completer: null        # or custom completer closure
  }
}

# History
$env.config.history = {
  max_size: 100_000
  sync_on_enter: true
  file_format: "sqlite"   # "sqlite" or "plaintext"
  isolation: false         # true: per-session history
}

# File size display
$env.config.filesize = {
  metric: false            # true: KB/MB, false: KiB/MiB
  format: "auto"           # "auto", "b", "kb", "mb", etc.
}

# Error display
$env.config.error_style = "fancy"   # "fancy" or "plain"

# LS colors
$env.config.ls = {
  use_ls_colors: true
  clickable_links: true
}

# rm behavior
$env.config.rm = {
  always_trash: false      # true: rm sends to trash instead of delete
}
```

### Viewing Full Config

```nu
# View current config
$env.config

# View specific section
$env.config.table
$env.config.completions

# Generate default config with documentation
config nu --doc              # prints documented default config
config nu --default          # prints default config (no docs)
config env --default         # prints default env.nu
```

## Environment Management

### Setting Environment Variables

```nu
# Direct assignment
$env.MY_VAR = "value"
$env.API_KEY = "secret123"

# load-env - set multiple at once
load-env {
  DATABASE_URL: "postgres://localhost/db"
  REDIS_URL: "redis://localhost:6379"
  APP_ENV: "development"
}

# with-env - temporary environment for a block
with-env {DEBUG: "true"} {
  # DEBUG is "true" only inside this block
  run-my-command
}

# Single-command environment (external commands only)
FOO=bar ^my-command            # FOO set only for this command
```

### Environment Scoping

```nu
# Environment changes in blocks are scoped
do {
  $env.SCOPED = "yes"
  print $env.SCOPED           # "yes"
}
# $env.SCOPED                 # ERROR: not found

# def commands: environment changes are scoped too
def set-var [] {
  $env.MY_VAR = "from-def"    # only inside this command
}

# def --env: environment changes persist to caller
def --env set-var [] {
  $env.MY_VAR = "persists"
}
```

### hide-env

```nu
# Remove environment variable from scope
$env.TEMP_VAR = "temporary"
hide-env TEMP_VAR
# $env.TEMP_VAR              # ERROR: not found

# Remove with error suppression
hide-env --ignore-errors MAYBE_EXISTS
```

### ENV_CONVERSIONS

```nu
# Define how environment variables convert between Nu and external formats
# Commonly used for PATH

$env.ENV_CONVERSIONS = {
  PATH: {
    from_string: {|s| $s | split row (char esep) }
    to_string: {|v| $v | str join (char esep) }
  }
  Path: {    # Windows uses "Path"
    from_string: {|s| $s | split row (char esep) }
    to_string: {|v| $v | str join (char esep) }
  }
}
```

### PATH Manipulation

```nu
# In env.nu - modify PATH
# PATH is a list in Nushell (converted via ENV_CONVERSIONS)

# Append to PATH
$env.PATH = ($env.PATH | append "/custom/bin")

# Prepend to PATH (higher priority)
$env.PATH = ($env.PATH | prepend "/priority/bin")

# Conditional PATH entry
if ("/opt/homebrew/bin" | path exists) {
  $env.PATH = ($env.PATH | prepend "/opt/homebrew/bin")
}

# Remove from PATH
$env.PATH = ($env.PATH | where $it != "/unwanted/path")

# Deduplicate
$env.PATH = ($env.PATH | uniq)
```

## Hooks

Hooks run code at specific shell lifecycle points. Configure in config.nu.

### Hook Types

```nu
$env.config.hooks = {
  # Runs before each prompt render
  pre_prompt: [
    {|| print "before prompt" }
  ]

  # Runs after Enter is pressed, before command executes
  pre_execution: [
    {|| print "about to run command" }
  ]

  # Runs when an environment variable changes
  env_change: {
    PWD: [
      {|before, after|
        print $"Changed directory from ($before) to ($after)"
      }
    ]
  }

  # Runs to format command output for display
  display_output: {||
    table
  }

  # Runs when a command is not found
  command_not_found: {|cmd_name|
    # Return a string suggestion or null
    null
  }
}
```

### Practical Hook Examples

```nu
$env.config.hooks = {
  # Auto-activate virtual environments
  env_change: {
    PWD: [
      {|before, after|
        # Activate Python venv if present
        let venv = ($after | path join ".venv/bin/activate.nu")
        if ($venv | path exists) {
          overlay use $venv
        }
      }
      {|before, after|
        # Load .env file if present
        let env_file = ($after | path join ".env")
        if ($env_file | path exists) {
          open $env_file | lines | where $it !~ "^#" and $it != ""
          | each {|line|
            let parts = ($line | split row "=" --number 2)
            {($parts.0 | str trim): ($parts.1? | default "" | str trim)}
          } | into record | load-env
        }
      }
    ]
  }

  # Timestamp commands
  pre_execution: [
    {|| $env._CMD_START = (date now | format date "%Y-%m-%d %H:%M:%S") }
  ]

  pre_prompt: [
    {||
      if ("_CMD_START" in ($env | columns)) {
        # Could log timing here
      }
    }
  ]
}
```

### Conditional Hooks

```nu
# Hooks can be conditional records
$env.config.hooks.pre_prompt = [
  {
    condition: {|| (which direnv | length) > 0 }
    code: {|| direnv export json | from json | default {} | load-env }
  }
]
```

## Custom Completions

### Basic Completers

```nu
# Define a completer function that returns a list of strings or records
def fruit-completer [] {
  ["apple" "banana" "cherry" "date"]
}

# Use with string@completer syntax
def eat [fruit: string@fruit-completer] {
  print $"Eating ($fruit)"
}
# Tab completion on `eat ` shows: apple, banana, cherry, date
```

### Completion with Descriptions

```nu
# Return records with value and description
def color-completer [] {
  [
    {value: "red", description: "Warm primary color"}
    {value: "blue", description: "Cool primary color"}
    {value: "green", description: "Nature color"}
  ]
}

def paint [color: string@color-completer] {
  print $"Painting ($color)"
}
```

### Context-Aware Completions

```nu
# Completer receives context about what's been typed
def git-branch-completer [context: string] {
  # Parse the context to provide smart completions
  ^git branch --format='%(refname:short)' | lines
}

def "my-git checkout" [branch: string@git-branch-completer] {
  ^git checkout $branch
}
```

### External Completer

```nu
# Set a global external completer for commands without custom completions
$env.config.completions.external = {
  enable: true
  max_results: 100
  completer: {|spans|
    # spans is a list of tokens typed so far
    # Return completions for external commands

    # Example: use carapace for completions
    let expanded = (^carapace $spans.0 nushell ...$spans | from json)
    $expanded
  }
}
```

### Completer Composition

```nu
# Combine multiple completers
def multi-completer [context: string] {
  let cmd = ($context | split row " " | first)
  match $cmd {
    "git" => (git-completer $context)
    "docker" => (docker-completer $context)
    _ => []
  }
}
```

## Prompts

### PROMPT_COMMAND

```nu
# Set in env.nu
$env.PROMPT_COMMAND = {||
  let path = ($env.PWD | path basename)
  let branch = try { ^git branch --show-current } catch { "" }

  if $branch != "" {
    $"($path) \(($branch)\) > "
  } else {
    $"($path) > "
  }
}

# Right prompt
$env.PROMPT_COMMAND_RIGHT = {||
  (date now | format date "%H:%M:%S")
}
```

### Prompt Indicators

```nu
# Indicator shown after prompt based on edit mode
$env.PROMPT_INDICATOR = "> "            # normal mode
$env.PROMPT_INDICATOR_VI_INSERT = ": "  # vi insert mode
$env.PROMPT_INDICATOR_VI_NORMAL = "> "  # vi normal mode
$env.PROMPT_MULTILINE_INDICATOR = "... "
```

### Transient Prompt

```nu
# Simplified prompt for previous commands (less visual noise)
$env.TRANSIENT_PROMPT_COMMAND = {||
  "> "
}
$env.TRANSIENT_PROMPT_COMMAND_RIGHT = ""
$env.TRANSIENT_PROMPT_INDICATOR = ""
```

### Third-Party Prompt Integration

```nu
# Starship
$env.STARSHIP_SHELL = "nu"
$env.PROMPT_COMMAND = {|| starship prompt }
$env.PROMPT_COMMAND_RIGHT = {|| starship prompt --right }

# Oh My Posh
$env.PROMPT_COMMAND = {|| oh-my-posh prompt print primary }
$env.PROMPT_COMMAND_RIGHT = ""
```

## Background Jobs

### Job Management

```nu
# Spawn a background job
job spawn { long-running-task }

# List running jobs
job list

# Kill a job
job kill <job-id>
```

### Inter-Job Communication

```nu
# Send messages between jobs using mailboxes
# Every job has a mailbox for receiving messages

# Spawn job that waits for messages
let worker = job spawn {
  loop {
    let msg = job recv      # blocks until message arrives
    if $msg == "quit" { break }
    print $"Got: ($msg)"
  }
}

# Send message to job
"hello" | job send $worker
"quit" | job send $worker
```

### Interactive Job Control

```nu
# Freeze current foreground job (like Ctrl+Z)
# job freeze

# List frozen jobs
job list

# Resume a frozen job in foreground
job unfreeze <job-id>
```

## Directory Stack

```nu
# Use the std/dirs module for pushd/popd functionality
use std/dirs

# Push directory onto stack (and cd to it)
dirs add /tmp
dirs add ~/projects

# Show the stack
dirs show
# ╭───┬──────────────────╮
# │ 0 │ ~/projects       │
# │ 1 │ /tmp             │
# │ 2 │ /original/dir    │
# ╰───┴──────────────────╯

# Pop (go back)
dirs drop

# Jump to specific index
dirs goto 2

# Navigate next/prev
dirs next
dirs prev
```

## Line Editor (Reedline)

### Edit Mode

```nu
# Choose editing mode
$env.config.edit_mode = "emacs"    # default
$env.config.edit_mode = "vi"       # vim keybindings
```

### Keybindings

```nu
$env.config.keybindings = [
  {
    name: "completion_menu"
    modifier: none
    keycode: tab
    mode: [emacs vi_normal vi_insert]
    event: {
      until: [
        {send: menu name: completion_menu}
        {send: menunext}
        {edit: complete}
      ]
    }
  }
  {
    name: "fuzzy_history"
    modifier: control
    keycode: char_r
    mode: [emacs vi_normal vi_insert]
    event: {send: menu name: history_menu}
  }
  {
    name: "clear_screen"
    modifier: control
    keycode: char_l
    mode: [emacs vi_insert]
    event: {send: clearscreen}
  }
  # Custom: bind Ctrl+F to accept autosuggestion
  {
    name: "accept_suggestion"
    modifier: control
    keycode: char_f
    mode: [emacs vi_insert]
    event: {edit: movetoend, send: enter}
  }
]
```

### History Configuration

```nu
$env.config.history = {
  max_size: 100_000
  sync_on_enter: true        # write after each command
  file_format: "sqlite"      # "sqlite" or "plaintext"
  isolation: false            # true: sessions don't share history
}

# History menu settings
$env.config.menus = [
  {
    name: history_menu
    only_buffer_difference: true
    marker: "? "
    type: {
      layout: list
      page_size: 10
    }
  }
]
```

## Theming

### LS_COLORS

```nu
# Set LS_COLORS for file listing colors
# Use vivid or dircolors to generate:
$env.LS_COLORS = (vivid generate molokai)

# Or set manually (GNU format)
$env.LS_COLORS = "di=34:ln=35:so=32:pi=33:ex=31:bd=34;46:cd=34;43"
```

### Color Config

```nu
$env.config.color_config = {
  # Primitives
  string: green
  int: white
  float: white
  bool: cyan
  nothing: red
  date: purple
  filesize: cyan
  duration: white
  binary: purple

  # UI elements
  separator: white
  header: green_bold
  row_index: green_bold
  empty: blue
  hints: dark_gray

  # Shapes (syntax highlighting)
  shape_string: green
  shape_int: purple_bold
  shape_float: purple_bold
  shape_bool: cyan
  shape_nothing: light_cyan
  shape_external: cyan
  shape_internalcall: cyan_bold
  shape_pipeline: purple_bold
  shape_filepath: cyan
  shape_directory: cyan
  shape_globpattern: cyan_bold
  shape_variable: purple
  shape_flag: blue_bold
  shape_operator: yellow
  shape_closure: green_bold
  shape_keyword: cyan_bold
  shape_list: cyan_bold
  shape_record: cyan_bold
  shape_table: blue_bold
  shape_block: blue_bold
  shape_literal: blue
  shape_range: yellow_bold
  shape_garbage: {fg: white, bg: red, attr: b}  # parse errors
}
```

### Color Format

```nu
# Colors can be specified as:
# - Named colors: red, green, blue, yellow, cyan, purple, white, black
# - With attributes: green_bold, red_italic, blue_underline
# - RGB: {fg: "#ff0000"} or {fg: "#ff0000", bg: "#000000"}
# - Full spec: {fg: "#ff0000", bg: "#000000", attr: "bu"} (bold+underline)

# Attribute codes: b=bold, u=underline, i=italic, s=strikethrough, d=dimmed, r=reverse
```
