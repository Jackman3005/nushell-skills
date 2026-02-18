---
name: nushell
description: Guide for using Nushell for structured data pipelines and scripting. Use when writing shell scripts, processing structured data, or working with cross-platform automation.
license: MIT
---

# Nushell - Modern Structured Shell

This skill activates when working with Nushell (Nu), writing Nu scripts, working with structured data pipelines, or configuring the Nu environment.

## When to Use This Skill

Activate when:
- Writing Nushell scripts or commands
- Working with structured data in pipelines
- Converting from bash/zsh to Nushell
- Configuring Nushell environment
- Processing JSON, CSV, YAML, or other structured data
- Creating custom commands or modules

## Additional References

For non-trivial programs (modules, overlays, testing, stdlib, parallelism, plugins):
- Read `references/scripting-advanced.md`

For interactive shell configuration (config.nu, hooks, completions, prompts, jobs):
- Read `references/shell-environment.md`

## Two-Stage Execution Model

Nushell processes code in two distinct stages:

1. **Parse time** - Static analysis: resolves `source`, `use`, `const`, type checks, syntax validation
2. **Evaluation time** - Dynamic execution: runs commands, evaluates expressions, handles pipelines

This matters because:

```nu
# const is evaluated at parse time - must be a literal or const expression
const config_path = "~/.config/app"

# let is evaluated at run time - can use dynamic values
let user_input = (input "Enter name: ")

# source/use paths must be known at parse time
const mod_path = "utils.nu"
use $mod_path  # Works - const is parse-time
# use $some_var  # FAILS - let vars don't exist at parse time

# Conditional source is NOT possible
# if $env.DEBUG { source debug.nu }  # FAILS - source is parse-time only
```

**Key rule**: `source`, `use`, `overlay use`, and `const` are parse-time. Everything else is run-time.

## Data Types

### Numeric Types

```nu
# Integers
42
-10
0xff        # hex: 255
0o77        # octal: 63
0b1010      # binary: 10

# Floats
3.14
-2.5
1e6         # scientific: 1000000.0
inf         # infinity
-inf        # negative infinity
NaN         # not a number

# Duration (with units)
3sec
5min
2hr
1day
500ms
100us
10ns

# Filesize (with units)
1kb         # 1000 bytes
1kib        # 1024 bytes
5mb
2gib
```

### String Types

Nushell has 7 string formats:

```nu
# 1. Double-quoted - supports escapes and interpolation base
"hello\nworld"
"tab\there"
"unicode \u{1F600}"

# 2. Single-quoted - literal, no escapes
'hello\nworld'     # literal backslash-n, not newline
'C:\Users\path'    # useful for Windows paths

# 3. Interpolated double-quoted
$"Hello, ($name)! You are ($age) years old."
$"Result: (2 + 3)"

# 4. Interpolated single-quoted - interpolates but no escapes
$'File: ($path)\nstill literal backslash-n'

# 5. Bare strings (unquoted) - in certain contexts
echo hello     # "hello" as bare string
ls foo.txt     # "foo.txt" as bare string

# 6. Raw strings - no escapes, custom delimiters for embedding quotes
r#'contains "quotes" and 'single' too'#
r##'even has #'# inside'##

# 7. Backtick strings - for glob patterns
`**/*.txt`
`file?.nu`
```

### Boolean

```nu
true
false

# Comparison results
3 > 2       # true
"a" == "b"  # false
```

### DateTime

```nu
# Literal datetime (RFC 3339)
2024-01-15T10:30:00-05:00
2024-01-15                    # date only

# From string
"2024-01-15" | into datetime

# Current time
date now

# Arithmetic
(date now) - 7day             # 7 days ago
(date now) + 1hr
```

### Other Types

```nu
# Binary data
0x[FF AA 00]            # hex bytes
0b[11111111 10101010]   # binary bytes

# Cell-path - for navigating structured data
$.name
$.users.0.email

# Closure
{|x| $x + 1}
{|| print "hello"}

# Nothing/null
null

# Range
1..10           # inclusive: 1 to 10
1..<10          # exclusive end: 1 to 9
1..2..10        # step: 1, 3, 5, 7, 9

# any type (used in signatures to accept anything)
```

### Collections

```nu
# List
[1 2 3 4 5]
["apple" "banana" "cherry"]
[1, 2, 3]              # commas optional

# Record
{name: "Alice", age: 30, city: "NYC"}
{name: "Alice" age: 30}  # commas optional

# Record with variable keys
let key = "name"
{$key: "Alice"}         # key is "name"

# Table (list of records)
[[name age]; ["Alice" 30] ["Bob" 25]]   # header syntax
# Or equivalently:
[{name: "Alice", age: 30} {name: "Bob", age: 25}]

# Nested structures
{
  users: [
    {name: "Alice", scores: [90 85 92]}
    {name: "Bob", scores: [78 88 95]}
  ]
}
```

## Variables

### Immutable Variables (let)

```nu
let name = "Alice"
let age = 30
let colors = ["red" "green" "blue"]

# let bindings are immutable
# $name = "Bob"  # ERROR: cannot mutate immutable variable
```

### Mutable Variables (mut)

```nu
mut counter = 0
$counter += 1           # shorthand assignment operators
$counter -= 1
$counter *= 2

# All assignment operators: =, +=, -=, *=, /=, ++=
mut list = [1 2]
$list ++= [3 4]        # append: [1, 2, 3, 4]
```

### Constants (const)

```nu
# Evaluated at parse time - must be computable without runtime info
const MAX_RETRIES = 3
const PI = 3.14159
const DEFAULT_PATH = "~/.config/app"

# Can use const expressions
const DOUBLE_PI = $PI * 2

# Useful for source/use paths (which require parse-time values)
const LIB = "lib/utils.nu"
use $LIB
```

### Special Variables

```nu
# $in - pipeline input (scoped to current expression)
ls | where ($in.size > 1mb)
"hello" | ($in | str upcase)  # "HELLO"

# $in scoping - each closure/block gets its own $in
[1 2 3] | each { $in * 2 }   # $in is each list item

# $env - environment variables record
$env.PATH
$env.HOME
$env.MY_VAR = "value"

# $nu - Nushell constants (read-only)
$nu.home-path        # Nu config directory
$nu.config-path      # config.nu path
$nu.env-path         # env.nu path
$nu.default-config-dir
$nu.temp-path
$nu.pid              # process ID
$nu.os-info          # OS details record
$nu.current-exe      # Nu binary path
$nu.startup-time
```

### Variable Naming

```nu
# Use snake_case for variables
let my_variable = 42
let file_path = "/tmp/data"
mut total_count = 0

# Hyphens NOT allowed in variable names (unlike commands)
# let my-var = 5  # ERROR
```

## Operators

### Arithmetic

```nu
5 + 3       # 8
10 - 4      # 6
3 * 7       # 21
20 / 3      # 6 (integer division for ints)
20 / 3.0    # 6.666... (float division)
20 // 3     # 6 (explicit floor division)
20 mod 3    # 2 (modulo)
2 ** 10     # 1024 (exponentiation)
```

### Comparison

```nu
5 == 5      # true
5 != 3      # true
5 > 3       # true
5 < 3       # false
5 >= 5      # true
5 <= 4      # false

# Regex match
"hello" =~ "hel+"    # true
"hello" !~ "^world"  # true

# String operators
"hello world" starts-with "hello"   # true
"hello world" ends-with "world"     # true

# Membership
"apple" in ["apple" "banana"]       # true
"cherry" not-in ["apple" "banana"]  # true
```

### Logical

```nu
true and false    # false
true or false     # true
not true          # false
true xor false    # true
```

### Bitwise

```nu
0b1010 bit-and 0b1100   # 0b1000 (8)
0b1010 bit-or 0b1100    # 0b1110 (14)
0b1010 bit-xor 0b1100   # 0b0110 (6)
2 bit-shl 3             # 16
16 bit-shr 2            # 4
```

### Spread Operator

```nu
# Spread in lists
let base = [1 2 3]
let extended = [...$base 4 5]       # [1, 2, 3, 4, 5]

# Spread in records
let defaults = {color: "red", size: 10}
let custom = {...$defaults, size: 20}  # {color: "red", size: 20}

# Spread in command calls
let args = [--verbose --all]
^some-command ...$args

# List append operator
[1 2] ++ [3 4]          # [1, 2, 3, 4]
```

## Pipelines

### Basics

```nu
# Data flows left to right through pipes
ls | where size > 1kb | sort-by modified | reverse

# Multi-line pipelines (pipe at end of line)
ls
| where size > 1kb
| sort-by modified
| reverse

# Semicolons separate statements
let x = 5; print $x
```

### Redirections

```nu
# Redirect stdout to file
ls | save files.txt              # Nu way
^some-command out> output.txt    # redirect stdout

# Redirect stderr to file
^some-command err> errors.txt

# Redirect both
^some-command out> output.txt err> errors.txt
^some-command o+e> combined.txt  # both to same file

# Pipe stderr to next command
^some-command e>| next-command

# Pipe both stdout and stderr
^some-command o+e>| next-command

# Append mode
^some-command out>> output.txt
^some-command err>> errors.txt

# Null redirect (suppress)
^some-command out> /dev/null
^some-command err> /dev/null
```

### Capturing External Command Output

```nu
# complete - captures stdout, stderr, and exit_code
let result = (^some-command | complete)
$result.stdout
$result.stderr
$result.exit_code

# Last exit code
^some-command
$env.LAST_EXIT_CODE    # 0 for success

# Check success
^some-command
if $env.LAST_EXIT_CODE != 0 {
  print "Command failed"
}
```

## Structured Data Operations

### Accessing Data

```nu
# get - extract value by cell-path (errors on missing)
{name: "Alice", age: 30} | get name       # "Alice"
[{a: 1} {a: 2}] | get a                   # [1, 2]
{a: {b: {c: 42}}} | get a.b.c             # 42

# get with index
["a" "b" "c"] | get 1                     # "b"

# select - keep columns (returns table/record)
[{a: 1, b: 2, c: 3}] | select a c        # [{a: 1, c: 3}]

# reject - remove columns
[{a: 1, b: 2, c: 3}] | reject b           # [{a: 1, c: 3}]
```

### Filtering

```nu
# where - filter rows
ls | where size > 1mb
ls | where type == file
ls | where name =~ "test"
ls | where size > 1kb and type == file

# any - check if any match
[1 2 3] | any {|x| $x > 2}        # true

# all - check if all match
[1 2 3] | all {|x| $x > 0}        # true
```

### Transforming

```nu
# each - map over items
[1 2 3] | each {|x| $x * 2}           # [2, 4, 6]

# update - modify existing column
[{name: "alice"}] | update name {|r| $r.name | str upcase}

# insert - add new column
[{name: "Alice"}] | insert greeting {|r| $"Hi ($r.name)"}

# upsert - update or insert
[{name: "Alice"}] | upsert age 30

# flatten - unnest nested lists/records
[[1 2] [3 4]] | flatten                # [1, 2, 3, 4]
[{a: 1, b: {c: 2}}] | flatten b       # [{a: 1, b_c: 2}]

# transpose - pivot rows/columns
{name: "Alice", age: 30} | transpose key value
# Gives: [{key: "name", value: "Alice"}, {key: "age", value: 30}]

# describe - show type information
42 | describe              # "int"
[1 "a"] | describe         # "list<any>"
```

### Sorting

```nu
# sort - sort list values
[3 1 2] | sort                      # [1, 2, 3]
["banana" "apple"] | sort           # ["apple", "banana"]
[3 1 2] | sort --reverse            # [3, 2, 1] (or -r)
[3 1 null 2] | sort --natural       # nulls handled (-n)

# sort-by - sort table by columns
ls | sort-by size
ls | sort-by size --reverse
ls | sort-by type size              # multi-column sort
ls | sort-by modified --reverse     # newest first
```

### Reducing and Aggregating

```nu
# reduce - fold into single value
[1 2 3 4 5] | reduce {|it, acc| $acc + $it}        # 15
[1 2 3] | reduce --fold 10 {|it, acc| $acc + $it}  # 16

# enumerate - add index
["a" "b" "c"] | enumerate
# [{index: 0, item: "a"}, {index: 1, item: "b"}, {index: 2, item: "c"}]

# merge - combine records/tables
{a: 1} | merge {b: 2}              # {a: 1, b: 2}

# group-by
[{type: "a", val: 1} {type: "b", val: 2} {type: "a", val: 3}]
| group-by type
# {a: [{type: "a", val: 1}, {type: "a", val: 3}], b: [{type: "b", val: 2}]}

# length, math sum, math avg, math max, math min
[1 2 3] | length            # 3
[1 2 3] | math sum          # 6
[1 2 3] | math avg          # 2
[1 2 3] | math max          # 3
```

## String Operations

### All String Formats

```nu
# See Data Types > String Types section for all 7 formats

# Key: use double-quoted for escapes, single-quoted for literal,
# $"..." for interpolation, raw strings for embedded quotes
```

### Parse Command

```nu
# parse - extract structured data from strings using pattern
"John is 30 years old" | parse "{name} is {age} years old"
# {name: "John", age: "30"}

# parse with regex
"2024-01-15" | parse --regex '(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})'

# parse lines
"name: Alice\nage: 30" | lines | parse "{key}: {value}"
```

### String Methods

```nu
# Case conversion
"hello" | str upcase          # "HELLO"
"WORLD" | str downcase        # "world"

# Trimming
"  spaces  " | str trim
"  left" | str trim --left
"right  " | str trim --right
"xxhelloxx" | str trim --char "x"

# Replace (first occurrence)
"hello world" | str replace "world" "nu"
# Replace all occurrences
"aaa" | str replace --all "a" "b"     # "bbb"
# Replace with regex
"foo123bar" | str replace --regex '\d+' "NUM"

# Contains / starts-with / ends-with
"hello world" | str contains "world"      # true
"hello world" | str starts-with "hello"   # true
"hello world" | str ends-with "world"     # true

# Length, reverse, substring
"hello" | str length           # 5
"hello" | str reverse          # "olleh"
"hello world" | str substring 0..5  # "hello"

# Split
"a,b,c" | split row ","       # ["a", "b", "c"]
"hello" | split chars          # ["h", "e", "l", "l", "o"]
"col1 col2 col3\nval1 val2 val3" | split column " "

# Join
["a" "b" "c"] | str join ", "  # "a, b, c"

# Padding
"42" | fill --alignment right --character '0' --width 5  # "00042"
```

## Control Flow

### If / Else

```nu
# if is an expression (returns value)
let status = if $age >= 18 { "adult" } else { "minor" }

# if-else if-else
if $score >= 90 {
  "A"
} else if $score >= 80 {
  "B"
} else if $score >= 70 {
  "C"
} else {
  "F"
}
```

### Match (Pattern Matching)

```nu
# Basic match
match $value {
  1 => "one"
  2 => "two"
  _ => "other"
}

# Match with ranges
match $age {
  0..17 => "minor"
  18..64 => "adult"
  _ => "senior"
}

# Destructuring records
match $record {
  {type: "error", msg: $m} => $"Error: ($m)"
  {type: "ok"} => "Success"
  _ => "Unknown"
}

# Destructuring lists
match $list {
  [$first, ..$rest] => $"First: ($first)"
  [] => "Empty"
}

# Guards
match $x {
  $n if $n > 0 => "positive"
  0 => "zero"
  _ => "negative"
}
```

### For Loop

```nu
# Loop over range
for i in 1..5 {
  print $i
}

# Loop over list
for name in ["Alice" "Bob" "Charlie"] {
  print $"Hello, ($name)"
}

# NOTE: for loops don't return values - use each for transformation
```

### While Loop

```nu
mut i = 0
while $i < 5 {
  print $i
  $i += 1
}
```

### Loop (Infinite)

```nu
mut count = 0
loop {
  $count += 1
  if $count >= 10 { break }
}
```

### Break / Continue / Return

```nu
# break - exit loop
for i in 1..100 {
  if $i > 5 { break }
  print $i
}

# continue - skip iteration
for i in 1..10 {
  if ($i mod 2) == 0 { continue }
  print $i    # odd numbers only
}

# return - exit command early
def find_first [items: list] {
  for item in $items {
    if $item > 10 { return $item }
  }
  null
}
```

## Custom Commands

### Basic Definition

```nu
# Simple command
def greet [name: string] {
  $"Hello, ($name)!"
}

greet "Alice"    # "Hello, Alice!"
```

### Parameters

```nu
# Required parameters
def add [a: int, b: int] {
  $a + $b
}

# Optional parameters (with default)
def greet [name: string = "World"] {
  $"Hello, ($name)!"
}

# Optional parameters (nullable)
def search [pattern: string, path?: string] {
  let target = ($path | default ".")
  # ...
}

# Rest parameters
def sum [...nums: int] {
  $nums | math sum
}
sum 1 2 3 4    # 10
```

### Flags

```nu
def copy-files [
  source: path
  dest: path
  --recursive (-r)           # boolean flag
  --verbose (-v)             # boolean flag
  --depth (-d): int = 1      # named flag with default
] {
  if $verbose { print $"Copying ($source) to ($dest)" }
  if $recursive { print $"Depth: ($depth)" }
}

copy-files ./src ./dst --recursive --verbose --depth 3
copy-files ./src ./dst -r -v -d 3
```

### Type Signatures

```nu
# Input/output types
def double []: [int -> int, float -> float] {
  $in * 2
}

# Pipeline input via $in
def uppercase []: [string -> string] {
  $in | str upcase
}
"hello" | uppercase    # "HELLO"

# Accept pipeline input
def filter-large []: [table -> table] {
  where size > 1mb
}
ls | filter-large
```

### Documentation Comments

```nu
# Comments before def become help text
# Usage: greet <name>
#
# Greet someone by name.
def greet [
  name: string  # The person's name
] {
  $"Hello, ($name)!"
}
# `help greet` shows the documentation
```

## Error Handling

### Try / Catch

```nu
# Basic try-catch
try {
  open missing.txt
} catch {
  print "File not found"
}

# With error value
try {
  open missing.txt
} catch {|err|
  print $"Error: ($err.msg)"
}

# Try without catch returns null on error
let result = try { open missing.txt }
# $result is null if file doesn't exist
```

### Error Make

```nu
# Create custom errors
error make {
  msg: "Invalid input"
  label: {
    text: "expected a positive number"
    span: (metadata $value).span
  }
  help: "Provide a number greater than 0"
}

# Simple error (no span)
if $x < 0 {
  error make {msg: "Value must be non-negative"}
}
```

### Null / Optional Handling

```nu
# ? operator - returns null instead of error on missing
{name: "Alice"} | get age?         # null (no error)
[{a: 1}] | where b? == 2          # empty (no error)

# default - provide fallback for null
$env.MY_VAR? | default "fallback"
null | default 42                  # 42

# Chained optional access
$record.users?.0?.name? | default "unknown"
```

## Aliases

```nu
# Simple alias
alias ll = ls -l

# Alias with flags
alias la = ls --all

# Alias for external commands
alias g = git
alias k = kubectl

# Aliases are parse-time - they expand before execution
# They cannot accept parameters (use def for that)
```

## Print vs Echo

```nu
# print - outputs to stdout as side effect, returns nothing
print "Hello"
print $"Value: ($x)"

# echo - passes value through pipeline (identity function)
echo "Hello"                # "Hello" in pipeline
echo 42 | $in + 8           # 50

# In practice: use print for display, echo for pipeline values
# Most of the time, just use the value directly:
"Hello"      # same as echo "Hello" in pipeline
```

## Files and Formats

### Open and Save

```nu
# open auto-detects format by extension
open data.json           # parsed JSON
open config.toml         # parsed TOML
open data.csv            # parsed CSV table
open file.txt            # raw string

# open with explicit format
open data.txt | from json
open file.dat | from csv

# save auto-detects format
{name: "Alice"} | save user.json
[{a: 1} {a: 2}] | save data.csv

# save with explicit format
{name: "Alice"} | to json | save user.txt

# save flags
"content" | save file.txt            # overwrite
"content" | save --append file.txt   # append (-a)
"content" | save --force file.txt    # force (-f) overwrite
```

### Format Conversion

```nu
# From formats (parse string to structured data)
'{"a": 1}' | from json
"a,b\n1,2" | from csv
"key: value" | from yaml
"key = 'value'" | from toml
"<root><a>1</a></root>" | from xml
"name=value&foo=bar" | from url

# To formats (structured data to string)
{a: 1} | to json
{a: 1} | to json --indent 2    # pretty print (-i)
[{a: 1}] | to csv
{a: 1} | to yaml
{a: 1} | to toml
{a: 1} | to xml
{a: 1} | to url
{a: 1} | to md                 # markdown table
```

## External Commands

### Running External Commands

```nu
# ^ prefix explicitly calls external command
^git status
^ls -la

# When needed: disambiguate from Nu built-in
^sort          # external sort, not Nu's sort

# Without ^, Nu first checks its built-in commands
git status     # works because "git" is not a Nu built-in
```

### Which and Glob

```nu
# which - find command location
which git
which git | get path.0

# glob - find files matching pattern
glob "**/*.nu"
glob "src/**/*.{ts,tsx}"
glob "*.txt" --depth 2
```

### Watch

```nu
# watch - run command on file changes
watch . --glob "**/*.nu" {|op, path|
  print $"($op): ($path)"
}
```

## Basic Modules

```nu
# utils.nu
export def greet [name: string] {
  $"Hello, ($name)!"
}

export def add [a: int, b: int] {
  $a + $b
}

export const VERSION = "1.0.0"
```

```nu
# main script
use utils.nu                   # import as namespace
utils greet "Alice"
utils add 5 3

use utils.nu [greet add]      # import specific items
greet "Alice"

use utils.nu *                 # import all
greet "Alice"
```

For advanced module features (module keyword, mod.nu, overlays, export-env), see `references/scripting-advanced.md`.

## Scripting

### Shebang Scripts

```nu
#!/usr/bin/env nu

# Script description
def main [] {
  print "Hello from script!"
}
```

Make executable (Unix):
```bash
chmod +x script.nu
./script.nu
```

### Script Parameters via main

```nu
#!/usr/bin/env nu

def main [
  input: path              # required positional
  --output (-o): path      # named flag
  --verbose (-v)           # boolean flag
  ...rest: string          # rest params
] {
  if $verbose {
    print $"Processing ($input)..."
  }
  let data = open $input
  if ($output != null) {
    $data | save $output
  }
}
```

### Subcommands

```nu
#!/usr/bin/env nu

# Default (no subcommand)
def main [] {
  print "Usage: tool <subcommand>"
}

# Subcommands
def "main build" [target: string] {
  print $"Building ($target)..."
}

def "main test" [--coverage (-c)] {
  print "Running tests..."
}

def "main deploy" [env: string = "staging"] {
  print $"Deploying to ($env)..."
}
```

```bash
./tool.nu build release
./tool.nu test --coverage
./tool.nu deploy production
```

## Common Patterns

### File Processing

```nu
# Process all JSON files
glob "*.json" | each {|file|
  let data = open $file
  print $"($file): ($data | length) items"
}

# Batch rename
ls *.txt | each {|f|
  let new = ($f.name | str replace ".txt" ".md")
  mv $f.name $new
}

# Find large files
ls **/* | where type == file and size > 10mb | sort-by size --reverse
```

### Data Transformation

```nu
# CSV to JSON
open data.csv | to json | save data.json

# Filter and export
open users.json
| where active == true
| select name email
| to csv
| save active_users.csv
```

### HTTP Requests

```nu
# GET
http get https://api.example.com/users

# POST with body
http post https://api.example.com/users {name: "Alice", email: "alice@ex.com"}

# With headers
http get --headers [Authorization "Bearer token"] https://api.example.com/data

# Other methods
http put $url $body
http patch $url $body
http delete $url
```

### System Information

```nu
# OS info
$nu.os-info

# Process info
ps | where name =~ "node"

# System stats
sys host
sys cpu
sys mem
sys disks
```

## Common Pitfalls

### Parse-Time vs Run-Time

```nu
# WRONG: dynamic source path
let path = "utils.nu"
source $path           # ERROR: source needs parse-time value

# RIGHT: use const for source/use paths
const path = "utils.nu"
source $path           # OK
```

### Variable Scope

```nu
# Variables are block-scoped
if true {
  let x = 5
}
# $x is NOT available here

# Use mut for wider scope
mut x = 0
if true {
  $x = 5
}
print $x    # 5

# Closures can read but not mutate outer mut variables
mut total = 0
# [1 2 3] | each {|x| $total += $x}  # ERROR
# Use reduce instead:
let total = [1 2 3] | reduce {|it, acc| $acc + $it}
```

### External vs Internal Commands

```nu
# Nu's `ls` returns structured data
ls | where size > 1mb     # works

# External `ls` returns text
^ls | where size > 1mb    # FAILS - text, not structured data

# Parse external output into structured data
^ls -la | lines | parse "{perms} {links} {owner} {group} {size} {month} {day} {time} {name}"
```

### Immutability in Closures

```nu
# WRONG: mutating in each/where/etc.
mut count = 0
[1 2 3] | each {|x| $count += 1}   # ERROR

# RIGHT: use reduce for accumulation
let count = [1 2 3] | length

# RIGHT: use reduce for complex accumulation
let sum = [1 2 3] | reduce {|it, acc| $acc + $it}
```

### String Interpolation Requires $""

```nu
# WRONG: regular quotes don't interpolate
let name = "Alice"
"Hello, ($name)"           # literal string: "Hello, ($name)"

# RIGHT: use $"..." for interpolation
$"Hello, ($name)"          # "Hello, Alice"
```

### Null Propagation

```nu
# WRONG: accessing missing key throws error
{name: "Alice"} | get age     # ERROR

# RIGHT: use ? for optional access
{name: "Alice"} | get age?    # null
{name: "Alice"} | get age? | default 0  # 0
```

### Comparison with Bash

```nu
# Bash: find . -name "*.txt" | wc -l
# Nu:
glob "**/*.txt" | length

# Bash: cat file.json | jq '.users[] | select(.age > 25) | .name'
# Nu:
open file.json | get users | where age > 25 | get name

# Bash: for file in *.txt; do mv "$file" "${file%.txt}.md"; done
# Nu:
ls *.txt | each {|f| mv $f.name ($f.name | str replace ".txt" ".md")}

# Bash: echo "$var" | tr '[:upper:]' '[:lower:]'
# Nu:
$var | str downcase

# Bash: grep -r "pattern" --include="*.py" .
# Nu:
glob "**/*.py" | each {|f| open $f | lines | where $it =~ "pattern" | each {|l| $"($f):($l)"}} | flatten

# Bash: export FOO=bar && command
# Nu:
FOO=bar command       # single-command env (external only)
# Or:
with-env {FOO: "bar"} { command }
```
