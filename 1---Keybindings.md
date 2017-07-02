## Shell
See readline documentation for basics: http://tiswww.case.edu/php/chet/readline/readline.html

## TMUX

### Basic commands
- Create a new tab: `ctrl + b + c` 
- Close currently focused panel: `ctrl + b + x`.
- Vertically split panel: `ctrl + b + %`

### Advanced commands
- Switch between tabs (where $NUMBER is the tab number) : `ctrl + b + $NUMBER`
- Horizontal Split of Panels: `ctrl + b + "` 
- Hide all splits except the currently focused panel (zoom): `ctrl + b + z`
- Open history fuzzy search: `ctrl + r`
- Open file fuzzy search: `ctrl + t`
- Enter vi mode: `ctrl + b [`. In that mode you can use the following (there are
other bindings, these are just a few options):
  - `ctrl + u` for going up half a page.
  - `ctrl + d` for going down half a page.
  - `v` enters visual mode, which is used to select text. You can then copy
  to your clipboard the selection made by typing `y`.
- Paste from tmux clipboard: `ctrl + b + ]`
- Switch panels in the current window around: `ctrl + b + {`
- Take the currently focused panel and place it in a new window: `ctrl + b + !`
- Send panel to specific window: `ctrl + b + s`