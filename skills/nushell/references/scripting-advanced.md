# Nushell Advanced Scripting Reference

Load this reference when working with modules, overlays, testing, standard library, parallelism, externs, plugins, or advanced custom commands.

## Advanced Custom Commands

### def --env (Modify Caller Environment)

```nu
# Regular def: environment changes are scoped
def set-path [] {
  $env.MY_PATH = "/new/path"    # only inside this command
}

# def --env: changes persist to caller's environment
def --env set-path [] {
  $env.MY_PATH = "/new/path"    # persists after command returns
}

set-path
print $env.MY_PATH    # "/new/path"
```

### def --wrapped (Pass Unknown Flags Through)

```nu
# --wrapped collects all unknown args into $rest
def --wrapped my-git [...rest: string] {
  print $"Running: git ($rest | str join ' ')"
  ^git ...$rest
}

my-git log --oneline -5    # passes --oneline and -5 through
```

### Input/Output Type Signatures

```nu
# Multiple input/output type pairs
def double []: [int -> int, float -> float, string -> string] {
  match ($in | describe) {
    "int" => { $in * 2 }
    "float" => { $in * 2.0 }
    "string" => { $in ++ $in }
  }
}

42 | double         # 84
3.14 | double       # 6.28
"ab" | double       # "abab"

# Nothing input (no pipeline)
def greet [name: string]: [nothing -> string] {
  $"Hello, ($name)!"
}
```

### Attributes

```nu
# @example - provide usage examples shown in help
@example "add two numbers" { add 2 3 } --result 5
@example "add negatives" { add -1 1 } --result 0
def add [a: int, b: int] -> int {
  $a + $b
}

# @deprecated - mark command as deprecated
@deprecated "Use new-command instead"
def old-command [] { }

# @category - organize in help
@category "math"
def multiply [a: int, b: int] -> int {
  $a * $b
}

# @search-terms - improve discoverability
@search-terms ["find" "locate" "search"]
def find-files [pattern: string] { glob $pattern }
```

## Deep Module System

### Module Keyword

```nu
# Inline module definition
module greetings {
  export def hello [name: string] {
    $"hello ($name)"
  }

  export def bye [name: string] {
    $"bye ($name)"
  }

  # Non-exported (private to module)
  def internal-helper [] {
    "private"
  }
}

use greetings hello
hello "world"
```

### mod.nu Convention (Directory Modules)

```nu
# Directory structure:
# my-module/
#   mod.nu          # Module entry point (like __init__.py)
#   utils.nu        # Submodule
#   helpers.nu      # Submodule

# my-module/mod.nu
export use utils.nu *
export use helpers.nu [specific-command]
export def main-command [] { }

# Usage from outside:
use my-module/          # loads mod.nu
my-module main-command
```

### export-env

```nu
# export-env runs when the module is used, setting environment
module my-config {
  export-env {
    $env.MY_APP_HOME = ($env.HOME | path join ".my-app")
    $env.MY_APP_VERSION = "2.0"
  }

  export def status [] {
    print $"App home: ($env.MY_APP_HOME)"
  }
}

# When `use my-config` runs, export-env block executes immediately
use my-config
# $env.MY_APP_HOME is now set
```

### NU_LIB_DIRS

```nu
# Configure module search paths in env.nu
$env.NU_LIB_DIRS = [
  ($nu.default-config-dir | path join "scripts")
  ($env.HOME | path join ".local/share/nu/lib")
  "/opt/nu-libs"
]

# Now use works with these paths
use my-utils.nu         # found in any NU_LIB_DIRS directory
```

### hide and hide-env

```nu
# hide - remove custom command from scope
use utils.nu greet
greet "Alice"       # works
hide greet
# greet "Alice"     # ERROR: not found

# hide-env - remove environment variable
$env.MY_VAR = "test"
hide-env MY_VAR
# $env.MY_VAR      # ERROR: not found
```

### export module vs export use

```nu
# export module - re-export as nested namespace
module parent {
  export module child {
    export def hello [] { "from child" }
  }
}
use parent
parent child hello    # "from child"

# export use - re-export flattened into parent namespace
module parent2 {
  export use child.nu hello
}
use parent2
parent2 hello         # "from child" (no child namespace)
```

### Private Definitions

```nu
module math-utils {
  # Private helper - not exported
  def validate-positive [n: number] {
    if $n < 0 { error make {msg: "Must be positive"} }
  }

  # Public - exported
  export def safe-sqrt [n: number] {
    validate-positive $n    # can use private helper
    $n | math sqrt
  }
}

use math-utils
# math-utils validate-positive 5    # ERROR: not found
math-utils safe-sqrt 25             # 5.0
```

## Overlays

Overlays provide isolated, switchable environments (like Python virtualenvs).

### Basic Usage

```nu
# Create overlay from module
module dev-env {
  export-env {
    $env.ENV_TYPE = "dev"
    $env.DEBUG = "true"
  }
  export def status [] { $"Environment: ($env.ENV_TYPE)" }
}

# Activate overlay
overlay use dev-env
$env.ENV_TYPE          # "dev"
status                 # "Environment: dev"

# Deactivate overlay (restores previous state)
overlay hide dev-env
# $env.ENV_TYPE      # back to previous value or error
```

### Overlay from File

```nu
# dev-tools.nu
export-env {
  $env.TOOLS_PATH = "/opt/dev-tools/bin"
  $env.PATH = ($env.PATH | prepend $env.TOOLS_PATH)
}
export def lint [file: path] { ^eslint $file }
export def fmt [file: path] { ^prettier $file }

# In session:
overlay use dev-tools.nu
lint src/main.ts
overlay hide dev-tools.nu
```

### Overlay Options

```nu
# Prefix mode - namespace all definitions
overlay use dev-tools.nu --prefix
dev-tools lint src/main.ts    # prefixed with overlay name

# Rename overlay
overlay use dev-tools.nu as tools
overlay hide tools

# Keep custom definitions when hiding
overlay hide dev-env --keep-custom

# Keep environment changes when hiding
overlay hide dev-env --keep-env

# List active overlays
overlay list

# Create empty overlay (for scratch work)
overlay new scratch
# ... make changes ...
overlay hide scratch          # all changes discarded
```

## Testing

### std/assert Module

```nu
use std/assert

# Basic assertions
assert true
assert (2 + 2 == 4)

# Equality
assert equal (2 + 2) 4
assert not equal 3 4

# Comparison
assert greater 5 3
assert greater or equal 5 5
assert less 3 5
assert less or equal 3 3

# String assertions
assert str contains "hello world" "world"

# Length
assert length [1 2 3] 3

# Error testing - assert that a closure errors
assert error {|| error make {msg: "boom"}}
```

### Test Script Pattern

```nu
#!/usr/bin/env nu

use std/assert

# Test functions - prefix with "test_"
def test_addition [] {
  assert equal (2 + 2) 4
  assert equal (0 + 0) 0
  assert equal (-1 + 1) 0
}

def test_string_ops [] {
  assert equal ("hello" | str upcase) "HELLO"
  assert str contains "hello world" "world"
}

def test_list_ops [] {
  let result = [3 1 2] | sort
  assert equal $result [1 2 3]
  assert length $result 3
}

# Run all tests
def main [] {
  test_addition
  test_string_ops
  test_list_ops
  print "All tests passed!"
}
```

### nupm Test Integration

```nu
# nupm discovers and runs test files in tests/ directory
# Test files should export test commands

# tests/test_math.nu
use std/assert

export def test_add [] {
  assert equal (add 2 3) 5
}

export def test_subtract [] {
  assert equal (subtract 5 3) 2
}
```

### Test Discovery Patterns

```nu
# Run all .nu files in tests/ directory
glob "tests/test_*.nu" | each {|f|
  print $"Running ($f)..."
  nu $f
}

# Or with error collection
let results = glob "tests/test_*.nu" | each {|f|
  let result = try {
    nu $f
    {file: $f, status: "pass"}
  } catch {|err|
    {file: $f, status: "fail", error: $err.msg}
  }
  $result
}

$results | where status == "fail"
```

## Standard Library

### Import Patterns

```nu
# Import entire std module
use std

# Import specific submodule
use std/assert
use std/log
use std/formats *

# Available in env.nu / config.nu
use std/dirs                  # directory stack
```

### Key Standard Library Modules

```nu
# std/assert - testing assertions (see Testing section)
use std/assert

# std/log - structured logging with levels
use std/log
log info "Application started"
log warning "Disk space low"
log error "Connection failed"
log debug "Processing item 42"
log critical "System failure"
# Log levels: critical, error, warning, info, debug

# std/formats - additional format support
use std/formats *
# Provides: from jsonl, to jsonl, from ndjson, to ndjson, etc.

# std/dirs - directory stack (pushd/popd equivalent)
use std/dirs
dirs add /tmp          # push directory
dirs show              # list stack
dirs drop              # pop directory
dirs goto 2            # jump to index

# std/bench - benchmarking
use std/bench
bench { [1 2 3] | each {|x| $x * 2} }
# Returns: {mean: 15us, std: 2us, ...}

# std/dt - datetime utilities
use std/dt *
# Additional datetime formatting and parsing

# std/xml - XML utilities
use std/xml *
# Enhanced XML processing beyond basic from xml/to xml
```

### Performance Consideration

```nu
# std modules are loaded on demand
# Only import what you need to minimize startup time
use std/assert          # loads only assert module
# NOT: use std          # loads entire standard library
```

## Parallelism

### par-each

```nu
# par-each - parallel version of each
# Processes items concurrently using multiple threads
[1 2 3 4 5] | par-each {|x|
  # each item processed in parallel
  sleep 1sec
  $x * 2
}
# Completes in ~1 second instead of ~5

# With thread count
ls **/*.json | par-each --threads 4 {|f|
  open $f.name | get data | length
}
```

### Ordering

```nu
# par-each does NOT guarantee order
[1 2 3] | par-each {|x| $x}  # might be [2, 1, 3]

# If order matters, enumerate first
[1 2 3] | enumerate | par-each {|item|
  {index: $item.index, result: ($item.item * 2)}
} | sort-by index | get result
```

### Mutable Variable Limitations

```nu
# CANNOT mutate outer variables in par-each (same as each)
mut total = 0
# [1 2 3] | par-each {|x| $total += $x}  # ERROR

# Instead: collect results and aggregate after
let results = [1 2 3] | par-each {|x| $x * 2}
let total = $results | math sum
```

## Externs

Define type-checked wrappers for external commands:

```nu
# Basic extern declaration
extern "git push" [
  remote?: string
  branch?: string
  --force (-f)
  --set-upstream (-u)
  --tags
]

# With completer
extern "docker run" [
  image: string@docker-images
  --detach (-d)
  --name: string
  --port (-p): string
  ...args: string
]

def docker-images [] {
  ^docker images --format "{{.Repository}}:{{.Tag}}" | lines
}
```

## Plugins

Plugins extend Nushell with commands written in any language.

### Plugin Management

```nu
# Add a plugin (register it)
plugin add ~/.cargo/bin/nu_plugin_formats
plugin add /path/to/nu_plugin_my_custom

# Use plugin (load into session)
plugin use formats

# List registered plugins
plugin list

# Remove plugin
plugin rm formats

# Stop a running plugin process
plugin stop formats
```

### NU_PLUGIN_DIRS

```nu
# Configure plugin search paths in env.nu
$env.NU_PLUGIN_DIRS = [
  ($nu.default-config-dir | path join "plugins")
  ($env.HOME | path join ".cargo/bin")
]
```

### Core Plugins

Common plugins distributed with Nushell:

- `nu_plugin_formats` - additional format support (eml, ics, vcf, etc.)
- `nu_plugin_query` - query data (JSON path, XPath, web selectors)
- `nu_plugin_gstat` - git status information
- `nu_plugin_inc` - increment versions
- `nu_plugin_polars` - dataframe operations (large dataset processing)

### Plugin Garbage Collection

```nu
# Plugins auto-stop after inactivity
# Configure in config.nu:
$env.config.plugin_gc = {
  default: {
    enabled: true
    stop_after: 10sec       # stop after 10s of inactivity
  }
  plugins: {
    # Per-plugin overrides
    polars: {
      enabled: true
      stop_after: 60sec     # keep polars alive longer
    }
  }
}
```

## Error Creation

### error make Details

```nu
# Full error structure
error make {
  msg: "Division by zero"                    # required: error message
  label: {                                   # optional: source annotation
    text: "this value is zero"               # annotation text
    span: (metadata $divisor).span           # source location
  }
  help: "Ensure the divisor is non-zero"     # optional: help text
}

# Without label (no source annotation)
error make {
  msg: "Configuration file not found"
  help: $"Expected config at ($config_path)"
}

# Using metadata for spans
def positive [n: int] {
  if $n <= 0 {
    error make {
      msg: "Expected positive integer"
      label: {
        text: "not positive"
        span: (metadata $n).span
      }
    }
  }
  $n
}
```

## Style Guide

### Naming Conventions

```nu
# Commands: kebab-case
def my-custom-command [] { }
def parse-config-file [] { }

# Variables: snake_case
let my_variable = 42
mut total_count = 0
const max_retries = 3

# Environment variables: SCREAMING_SNAKE_CASE
$env.MY_APP_HOME = "/path"
$env.DATABASE_URL = "postgres://..."

# Modules: kebab-case (matching directory/file name)
# my-utils.nu, data-processing.nu

# Flags: kebab-case with short aliases
def cmd [--long-flag (-l): string] { }
```

### Formatting Rules

```nu
# Spaces around operators
let x = 1 + 2         # not: let x=1+2

# Space after comma in parameters (optional in lists)
def cmd [a: int, b: int] { }
[1 2 3]                # spaces or commas in lists

# Opening brace on same line
if $condition {        # not: if $condition \n {
  action
}

# Pipeline formatting - pipe at end of line for multi-line
ls
| where size > 1mb
| sort-by modified

# Indent with 2 spaces
def my-command [] {
  if true {
    print "indented"
  }
}
```

### Documentation Style

```nu
# Document public commands
# Short description of what this does
#
# Longer explanation if needed.
def public-command [
  param: string    # What this parameter does
  --flag (-f)      # What this flag controls
] {
  # Implementation
}
```
