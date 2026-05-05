# cpd plugin

zsh plugin to change to previous directories in the dirstack

Displays a menu of the directories stored in the buffer stack. Chose the directory you want to cd to with the cursor keys. Optionally edit the directory string, then select the directory by pressing Enter (or CTRL-X CTRL-W) or leave the menu with CTRL-C.

The dirs or pushd function can be used in addition to preload frequently used directories into the directory stack.

To use it, add `cpd` to the plugins array in your zshrc file:

```zsh
plugins=(... cpd)
```

and set the zsh option autopushd

## Navigation keys in the displayed menu

| Shortcut                          | Description                       |
|-----------------------------------|-----------------------------------|
| <kbd>Up</kbd>                     | Select previous directory         |
| <kbd>Down</kbd>                   | Select next directory             |
| <kbd>Enter</kbd>                  | Change to the selected directory  |
| <kbd>Ctrl</kbd> + <kbd>C</kbd>    | Leave the menu without changes    |

## Usage

- `cpd`

**Author**: [W.Friebel](mailto:wp.friebel@gmail.com) © 13/04/1995-2024
