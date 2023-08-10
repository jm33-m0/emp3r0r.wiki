emp3r0r utilizes [tmux](https://github.com/tmux/tmux/wiki) to provide terminal user interface, it's important to know some key bindings

| Key Binding                            | Description                                                       |
|----------------------------------------|-------------------------------------------------------------------|
| <kbd>C-x</kbd> + <kbd>-</kbd>          | Split vertically                                                  |
| <kbd>C-x</kbd> + <kbd>_</kbd>          | Split horizontally                                                |
| <kbd>C-x</kbd> + <kbd>x</kbd>          | Kill current pane                                                 |
| <kbd>C-x</kbd> + <kbd>c</kbd>          | New tab                                                           |
| <kbd>C-x</kbd> + <kbd>[1,2,3...]</kbd> | Switch to tab that's indexed as [1, 2, 3]                         |
| <kbd>C-x</kbd> + <kbd>,</kbd>          | Rename tab                                                        |
| <kbd>C-x</kbd> + <kbd>$</kbd>          | Rename session                                                    |
| <kbd>C-x</kbd> + <kbd>q</kbd>          | Show pane index numbers, press number key to switch               |
| <kbd>C-x</kbd> + <kbd>z</kbd>          | Maximize pane, use this feature when pane is too small to use     |
| <kbd>C-x</kbd> + <kbd>Enter</kbd>      | Enter "copy mode", press <kbd>Ctrl</kbd> + <kbd>s</kbd> to search |

You can edit `.tmux.conf` to customize your experience.

Execute `tmux kill-session -t emp3r0r` to kill C2 server if something goes wrong, this command will clean up all tmux panes/windows.

In tmux, if you want to **select/copy** something just hold <kbd>Shift</kbd> key and use your mouse. Sometimes you may need to zoom in to copy the whole line, use <kbd>C-x</kbd> + <kbd>z</kbd> to do that.

If you want to scroll up and down, normally you can just use your mouse. When mouse doesn't work with your terminal, you need to press <kbd>Ctrl</kbd> + <kbd>x</kbd> and then <kbd>Enter</kbd>, now arrows keys should work.