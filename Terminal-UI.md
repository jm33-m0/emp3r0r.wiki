# tmux Key Bindings

`emp3r0r` utilizes [tmux](https://github.com/tmux/tmux/wiki) to provide a terminal user interface. Familiarizing yourself with the following key bindings is important for efficient navigation:

| Key Binding                            | Description                                                                   |
|----------------------------------------|-------------------------------------------------------------------------------|
| <kbd>C-x</kbd> + <kbd>-</kbd>          | Split the current pane vertically                                             |
| <kbd>C-x</kbd> + <kbd>_</kbd>          | Split the current pane horizontally                                           |
| <kbd>C-x</kbd> + <kbd>x</kbd>          | Kill the current pane                                                         |
| <kbd>C-x</kbd> + <kbd>c</kbd>          | Create a new tab                                                              |
| <kbd>C-x</kbd> + <kbd>[1,2,3...]</kbd> | Switch to the tab indexed as [1, 2, 3, ...]                                   |
| <kbd>C-x</kbd> + <kbd>,</kbd>          | Rename the current tab                                                        |
| <kbd>C-x</kbd> + <kbd>$</kbd>          | Rename the current session                                                    |
| <kbd>C-x</kbd> + <kbd>q</kbd>          | Show pane index numbers; press the corresponding number key to switch         |
| <kbd>C-x</kbd> + <kbd>z</kbd>          | Maximize the current pane; use this when the pane is too small                |
| <kbd>C-x</kbd> + <kbd>Enter</kbd>      | Enter "copy mode"; press <kbd>/</kbd> to search for text in current tmux pane |
| Mouse Scroll                           | Enter "copy mode"; press <kbd>/</kbd> to search for text in current tmux pane |
| Mouse Select                           | Select and copy text to tmux buffer                                           |
| <kbd>C-x</kbd> + <kbd>]</kbd>          | Paste text from tmux buffer to current pane                                   |
| <kbd>C-x</kbd> + <kbd>p</kbd>          | Paste text from tmux buffer to current pane                                   |
| <kbd>C-x</kbd> + <kbd>P</kbd>          | Select buffer to paste                                                        |

You can customize your `tmux` experience by editing the `.tmux.conf` file.

## Managing Sessions

If something goes wrong, you can execute the following command to kill the C2 server and clean up all `tmux` panes/windows:

```bash
tmux kill-session -t emp3r0r
```

## Selecting and Copying

To **select/copy** text, hold down the <kbd>Shift</kbd> key and use your mouse. If you need to copy a whole line, you may need to maximize the current tmux pane first by pressing <kbd>C-x</kbd> + <kbd>z</kbd>.

## Scrolling

To scroll up and down, you can typically use your mouse. However, if the mouse does not work with your terminal, press <kbd>Ctrl</kbd> + <kbd>x</kbd>, then <kbd>Enter</kbd>. The arrow keys should now work for scrolling.
