These are builtin commands that can be used to interact with the editor besides its main code editing features.
Keep in mind that some of these commands are intended for interactive use and some others for use in configuration files.

## `help`
Prints help about `<command-name>`.
If <command-name> is not present, prints the name of all commands available.
- alias: `h`
- usage: `help [<command>]`

## `try`
Try executing commands without propagating errors.
Then optionally executes commands if there was an error.
- usage: `try { <commands...> } [catch { <commands...> }]`

## `macro`
Defines a new macro command.
- usage: `macro [<flags>] <name> <param-names...> { <commands> }`
- flags:
  - `-help=<help-text>` : the help text that shows when using `help` on this command
  - `-hidden` : whether this command is shown in completions or not

## `request` (TODO)

## `spawn`
Spawns a new process and then optionally executes commands on its output.
Those commands will be executed on every splitted output if `-split-on-byte` is set
or on its etirety when the process exits otherwise.
`<output-var-name>` will be text replaced in `<commands-on-output>` with the process' output.
- usage: `spawn [<flags>] <spawn-command> [<output-var-name> <commands-on-output>]`
- flags:
  - `-input=<text>` : sends `<text>` to the stdin
  - `-env=<vars>` : sets environment variables in the form `VAR=<value> VAR=<value>...`
  - `-split-on-byte=<number>` : splits process output at every <number> byte

## `replace-with-text`
Replace each cursor selection with text.
- usage: `replace-with-text <text>`

## `replace-with-output`
Replace each cursor selection with command output.
- usage: `replace-with-output [<flags>] <command>`
- flags:
  - `-pipe` : also pipes selected text to command's input
  - `-env=<vars>` : sets environment variables in the form VAR=<value> VAR=<value>...
  - `-split-on-byte=<number>` : splits output at every <number> byte

## `execute-keys`
Executes keys as if they were inputted manually.
- usage: `execute-keys <keys>`
- flags:
  - `-client=<client-id>` : send keys on behalf of client `<client-id>`

## `read-line`
Prompts for a line read and then executes commands.
`<line-var-name>` will be text replaced in `<commands>` with the line read value.
- usage: `read-line [<flags>] <line-var-name> <commands>`
- flags:
  - `-prompt=<prompt-text>` : the prompt text that shows just before user input (default: `read-line:`)

## `pick`
Opens up a menu from where an option can be picked and then executes commands.
Options can be added with the `add-picker-option` command.
`<entry-var-name>` will be text replaced in `<commands>` with the picked entry value.
- usage: `pick [<flags>] <option-var-name> <commands>`
- flags:
  - `-prompt=<prompt-text>` : the prompt text that shows just before user input (default: `pick:`)

## `add-picker-option`
Adds a new picker option that will then be shown in the next call to the `pick` command.
- usage: `add-picker-option <name>`

## `quit`
Quits this client.
With '!' will discard any unsaved changes.\n
- usage `quit[!]`
- alias: `q`

###`quit-all`
Quits all clients.
With '!' will discard any unsaved changes.
- usage: `quit-all[!]`
- alias: `qa`

## `print`
Prints arguments to the status bar.
- usage: `print [<flags>] <values...>`
- flags:
  - `-error` : will print as an error
  - `-dbg` : will also print to the stderr

## `source`
Loads a source file and execute its commands.
- usage: `source [<flags>] <path>`
- flags:
  - `-relative-to-current-dir` : interprets `<path>` as relative to the editor's current directory

## `open`
Opens a buffer up for editting.
- usage: `open [<flags>] <path>`
- alias: `o`
- flags:
  - `-line=<number>` : set cursor at line
  - `-column=<number` : set cursor at column
  - `-no-history` : disables undo/redo
  - `-no-save` : disables saving
  - `-no-word-database` : words in this buffer will not contribute to the word database
  - `-auto-close` : automatically closes buffer when no other client has it in focus

## `save`
Save buffer to file.
- usage: `save [<flags>] [<path>]`
- alias: `s`
- flags:
  - `-buffer=<buffer-id>` : if not specified, the current buffer is used

## `save-all`
Save all buffers to file.
- usage: `save-all`
- alias: `sa`

## `reload`
Reload buffer from file.
With '!' will discard any unsaved changes.
- usage: `reload[!] [<flags>]`
- alias: `r`
- flags:
  - `-buffer=<buffer-id>` : if not specified, the current buffer is used

## `reload-all`
Reload all buffers from file.
With '!' will discard any unsaved changes
- usage: `reload-all[!]`
- alias: `ra`

## `close`
Close buffer and opens previous buffer in view if any.
With '!' will discard any unsaved changes.
- usage: `close[!] [<flags>]`
- alias: `c`
- flags:
  - `-buffer=<buffer-id>` : if not specified, the current buffer is used
  - `-no-previous-buffer` : does not try to open previous buffer

## `close-all`
Close all buffers.
With '!' will discard any unsaved changes.
- usage: `close-all[!]`
- alias: `ca`

## `config`
Accesses an editor config.
- usage: `config <key> [<value>]`

## `color`
Accesses an editor theme color.
- usage: `color <key> [<value>]`

## `syntax`
Creates a syntax definition from patterns for files that match a glob.
Every line in `<definition>` should be of the form: `<token-kind> = <pattern>`
Where `<token-kind>` is one of: `keywords`, `types`, `symbols`, `literals`, `strings`, `comments` or `texts`.
And `<pattern>` is the pattern that matches that kind of token.
- usage: `syntax <glob> { <definition> }`

## `map`
Creates a keyboard mapping for an editor mode.
- usage: `map [<flags>] <from> <to>`
- flags:
  - `-normal` : set mapping for normal mode
  - `-insert` : set mapping for insert mode
  - `-read-line` : set mapping for read-line mode
  - `-picker` : set mapping for picker mode
  - `-command` : set mapping for command mode

## `register`
Accesses an editor register.
- usage: `register <key> [<value>]`

## `lsp`
Automatically starts a lsp server when a buffer matching a glob is opened.
The lsp command only runs if the server is not already running.
- usage: `lsp [<flags>] <glob> <lsp-command>`
- flags:
  - `-log=<buffer-name>` : redirects the lsp server output to this buffer
  - `-env=<vars>` : sets environment variables in the form `VAR=<value> VAR=<value>...`

## `lsp-start`
Manually starts a lsp server.
- usage: `lsp-start [<flags>] <lsp-command>`
- flags:
  - `-root=<path>` : the root path from where the lsp server will execute
  - `-log=<buffer-name>` : redirects the lsp server output to this buffer
  - `-env=<vars>` : sets environment variables in the form `VAR=<value> VAR=<value>...`

## `lsp-stop`
Stops the lsp server associated with the current buffer.
- usage: `lsp-stop`

## `lsp-stop-all`
Stops all lsp servers.
usage: `lsp-stop-all`

## `lsp-hover`
Displays lsp hover information for the current buffer's main cursor position.
- usage: `lsp-hover`

## `lsp-definition`
Jumps to the location of the definition of the item under the main cursor found by the lsp server.
- usage: `lsp-definition`

## `lsp-references`
Opens up a buffer with all references of the item under the main cursor found by the lsp server.
- usage: `lsp-references [<flags>]`
- flags:
  - `-context=<number>` : how many lines of context to show. 0 means no context is shown
  - `-auto-close` : automatically closes buffer when no other client has it in focus

## `lsp-rename`
Renames the item under the main cursor through the lsp server.
- usage: `lsp-rename`

## `lsp-code-action`
Lists and then performs a code action based on the main cursor context.
- usage: `lsp-code-action`

## `lsp-document-symbols`
Pick and jump to a symbol in the current buffer listed by the lsp server.
- usage: `lsp-document-symbols`

## `lsp-workspace-symbols`
Opens up a buffer with all symbols in the workspace found by the lsp server
optionally filtered by a query.
- usage: `lsp-workspace-symbols [<flags>] [<query>]`
- flags:
  - `-auto-close` : automatically closes buffer when no other client has it in focus

## `lsp-format`
Format a buffer using the lsp server.
- usage: `lsp-format`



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