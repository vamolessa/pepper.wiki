These are builtin commands that can be used to interact with the editor besides its main code editing features.
Keep in mind that some of these commands are intended for interactive use and some others for use in configuration files.

### `help`
Prints help about `<command-name>`.
If <command-name> is not present, prints the name of all commands available.
- alias: `h`
- usage: `help [<command>]`

### `try`
Try executing commands without propagating errors.
Then optionally executes commands if there was an error.
- usage: `try { <commands...> } [catch { <commands...> }]`

### `macro`
Defines a new macro command.
- usage: `macro [<flags>] <name> <param-names...> { <commands> }`
- flags:
  - `-help=<help-text>` : the help text that shows when using `help` on this command
  - `-hidden` : whether this command is shown in completions or not

### `request` (TODO)

### `spawn`
Spawns a new process and then optionally executes commands on its output.
Those commands will be executed on every splitted output if `-split-on-byte` is set
or on its etirety when the process exits otherwise.
`<output-var-name>` will be replaced in `<commands-on-output>` with the process' output.
- usage: `spawn [<flags>] <spawn-command> [<output-var-name> <commands-on-output>]`
- flags:
  - `-input=<text>` : sends `<text>` to the stdin
  - `-env=<vars>` : sets environment variables in the form `VAR=<value> VAR=<value>...`
  - `-split-on-byte=<number>` : splits process output at every <number> byte

### `replace-with-text`
Replace each cursor selection with text.
- usage: `replace-with-text <text>`

### `replace-with-output`
Replace each cursor selection with command output.
- usage: `replace-with-output [<flags>] <command>`
- flags:
  - `-pipe` : also pipes selected text to command's input
  - `-env=<vars>` : sets environment variables in the form VAR=<value> VAR=<value>...
  - `-split-on-byte=<number>` : splits output at every <number> byte

### `execute-keys`
Executes keys as if they were inputted manually.
- usage: `execute-keys <keys>`
- flags:
  - `-client=<client-id>` : send keys on behalf of client `<client-id>`

### `read-line`
Prompts for a line read and then executes commands.
`<line-var-name>` will be text replaced in `<commands>` with the line read value.
- usage: `read-line [<flags>] <line-var-name> <commands>`
- flags:
  - `-prompt=<prompt-text>` : the prompt text that shows just before user input (default: `read-line:`)

### `pick`
Opens up a menu from where an option can be picked and then executes commands.
Options can be added with the `add-picker-option` command.
`<entry-var-name>` will be text replaced in `<commands>` with the picked entry value.
- usage: `pick [<flags>] <option-var-name> <commands>`
- flags:
  - `-prompt=<prompt-text>` : the prompt text that shows just before user input (default: `pick:`)

### `add-picker-option`
Adds a new picker option that will then be shown in the next call to the `pick` command.
- usage: `add-picker-option <name>`

### `quit`
Quits this client.
With '!' will discard any unsaved changes.\n
- usage `quit[!]`
- alias: `q`

### `quit-all`
Quits all clients.
With '!' will discard any unsaved changes.
- usage: `quit-all[!]`
- alias: `qa`

### `print`
Prints arguments to the status bar.
- usage: `print [<flags>] <values...>`
- flags:
  - `-error` : will print as an error
  - `-dbg` : will also print to the stderr

### `source`
Loads a source file and execute its commands.
- usage: `source [<flags>] <path>`
- flags:
  - `-relative-to-current-dir` : interprets `<path>` as relative to the editor's current directory



----
# OLD


## keymap

#### `keymap.normal(from: string, to: string)`
Maps keys in `from` to keys in `to` when in normal mode.

#### `keymap.insert(from: string, to: string)`
Maps keys in `from` to keys in `to` when in insert mode.

## syntax

A `SyntaxRule` object may have these members:

key | type | doc
--- | --- | ---
`keyword` | `[Pattern]` | all keyword patterns
`symbol` | `[Pattern]` | all symbol patterns
`type` | `[Pattern]` | all type patterns
`literal` | `[Pattern]` | all literal patterns
`string` | `[Pattern]` | all string patterns
`comment` | `[Pattern]` | all comment patterns
`text` | `[Pattern]` | patterns that match regular text in a syntax

Note that syntax tokens are always matched in the order above.

#### `syntax.rules(glob: Glob, rules: SyntaxRules)`
Creates a new syntax that will be used when a buffer's path matches `glob`.
The syntax is defined by the `rules` object.

## glob

#### `glob.compile(pattern: string) -> Glob`
Compiles a pattern into a `Glob` object.

#### `glob.matches(glob: Glob, path: string) -> bool`
Returns true if `glob` matches `path`. False otherwise.

## config

`config` is a global object containing general config values.

key | type | doc
--- | --- | ---
`tab_size` | `integer` | size of a tab relative to space
`indent_with_tabs` | `bool` | if false, the editor will indent with `tab_size` spaces
`visual_empty` | `char` | the character that will be drawn to indicate end of buffer
`visual_space` | `char` | the character that will be drawn in place of spaces
`visual_tab_first` | `char` | the first character that will be drawn in place of a tab
`visual_tab_repeat` | `char` | the character that will be drawn repeatedly in place of a tab until we read a tab stop
`picker_max_height` | `integer` | max number of lines that are shown at a time when a picker ui is opened

## theme

`theme` is a global object containing theme color values.
All colors have type `integer` and are encoded as RGB hex values as `0xRRGGBB`.

key |  doc
--- | ---
`background` | The color displayed behind the characters on the screen
`highlight` | The color of search highlights that appear behind search matches. Also the cursor color while in insert mode
`cursor` | The cursor color while in any mode except insert mode
`token_whitespace` | All highlighted `whitespace` tokens have this color
`token_text` | All highlighted `text` tokens have this color
`token_comment` | All highlighted `comment` tokens have this color
`token_keyword` | All highlighted `keyword` tokens have this color
`token_type` | All highlighted `type` tokens have this color
`token_symbol` | All highlighted `symbol` tokens have this color
`token_string` | All highlighted `string` tokens have this color
`token_literal` | All highlighted `literal` tokens have this color

## registers

`registers` is a global object containing all editor registers values.
Registers are strings that are shared between the editor and the user.
`registers` is indexed by the register names which is a single lowercase letter string (that is `[a-z]`).

Here are some special registers:

register name | doc
--- | ---
`a` | Auto macro register. It contains the recorded keys for the macro that replays when you normaly press `.`
`k` | Key queue register. If you set this register with keys, they will be played as soon as you leave script mode
`s` | Search register. It contains the pattern of the last search performed. Setting it will perform a new search the next time you try to move to next search result

Note that when you record a macro, it will be store on the register of the key you press after `q`.