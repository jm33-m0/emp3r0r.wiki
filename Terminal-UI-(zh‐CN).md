# tmux 快捷键绑定

`emp3r0r` 使用 [tmux](https://github.com/tmux/tmux/wiki) 提供终端用户界面。熟悉以下快捷键对高效导航非常重要：

| 快捷键                                 | 描述                                             |
|----------------------------------------|--------------------------------------------------|
| <kbd>C-x</kbd> + <kbd>-</kbd>          | 垂直分割当前窗格                                 |
| <kbd>C-x</kbd> + <kbd>_</kbd>          | 水平分割当前窗格                                 |
| <kbd>C-x</kbd> + <kbd>x</kbd>          | 关闭当前窗格                                     |
| <kbd>C-x</kbd> + <kbd>c</kbd>          | 创建新标签                                       |
| <kbd>C-x</kbd> + <kbd>[1,2,3...]</kbd> | 切换到索引为 [1, 2, 3, ...] 的标签               |
| <kbd>C-x</kbd> + <kbd>,</kbd>          | 重命名当前标签                                   |
| <kbd>C-x</kbd> + <kbd>$</kbd>          | 重命名当前会话                                   |
| <kbd>C-x</kbd> + <kbd>q</kbd>          | 显示窗格索引编号；按下对应的数字键以切换         |
| <kbd>C-x</kbd> + <kbd>z</kbd>          | 最大化当前窗格；当窗格太小无法使用时请使用此功能 |
| <kbd>C-x</kbd> + <kbd>Enter</kbd>      | 进入“复制模式”；按 <kbd>/</kbd> 进行搜索         |
| Mouse Scroll                           | 进入“复制模式”；按 <kbd>/</kbd> 进行搜索         |
| Mouse Select                           | Select and copy text to tmux buffer              |
| <kbd>C-x</kbd> + <kbd>]</kbd>          | Paste text from tmux buffer to current pane      |
| <kbd>C-x</kbd> + <kbd>p</kbd>          | Paste text from tmux buffer to current pane      |
| <kbd>C-x</kbd> + <kbd>P</kbd>          | Select buffer to paste                           |

您可以通过编辑 `.tmux.conf` 文件来定制自己的 `tmux` 体验。

## 管理会话

如果出现问题，可以执行以下命令来关闭 C2 服务器并清理所有 `tmux` 窗格/窗口：

```bash
tmux kill-session -t emp3r0r
```

## 选择和复制

要 **选择/复制** 文本，请按住 <kbd>Shift</kbd> 键并使用鼠标。如果需要复制整行，您可能需要先放大，按 <kbd>C-x</kbd> + <kbd>z</kbd>。

# 滚动

要上下滚动，您通常可以使用鼠标。但是，如果鼠标在您的终端中不起作用，请按 <kbd>Ctrl</kbd> + <kbd>x</kbd>，然后按 <kbd>Enter</kbd>。现在箭头键应该可以用于滚动。
