Let's build oneline horizon chart for tmux terminal status bar.

I have very little understanding of tmux extension building, but have some experience with horizon bar charts and getting metrics from apple's powermetrics, so it's not exactly 'from scratch'. 

The goal is to check how much local llms with vimqq can help. 

### setup

* vimqq
* llama.cpp server running
* tmux
* github repo: https://github.com/okuvshynov/thor (**t**mux **hor**izon)

### 1. hello world

First question:

```
:Q @llama please write a tmux extension to display 'hello world' in the status bar, where 'hello' and 'world' are written with different fg and bg colors
```

<details>
  <summary>The answer:</summary>

```
12:36 llama: To create a tmux extension that displays 'h
ello world' in the status bar with 'hello' and 'world' w
ritten in different foreground and background colors, yo
u can follow these steps. This example assumes you have
basic knowledge of tmux and its configuration.

First, ensure you have a recent version of tmux installe
d, as older versions might not support all the features
used here.

1. **Create a Script**: You'll need a script that output
s the formatted string. Create a file named `hello_world
_status.sh` (or any name you prefer) in a directory of y
our choice (e.g., `~/scripts/`):

#!/bin/bash

# Define colors
HELLO_FG="#[fg=colour231]" # White
HELLO_BG="#[bg=colour16]"  # Black
WORLD_FG="#[fg=colour40]"  # Green
WORLD_BG="#[bg=colour232]" # Dark Gray

# Output the formatted string
echo "${HELLO_FG}${HELLO_BG}hello${WORLD_FG}${WORLD_BG}
world"

2. **Make the Script Executable**: Run the following com
mand to make your script executable:

chmod +x ~/scripts/hello_world_status.sh

3. **Add to tmux Configuration**: Open your tmux configu
ration file (usually `~/.tmux.conf`) and add the followi
ng line to call your script and display its output in th
e status bar:

set -g status-right '#(~/scripts/hello_world_status.sh)'

4. **Reload tmux Configuration**: After adding the line
to your `~/.tmux.conf`, reload the tmux configuration by
 running:

tmux source-file ~/.tmux.conf

Now, you should see 'hello world' in your tmux status ba
r, with 'hello' and 'world' displayed in different color
s as specified in your script.

**Note**: The color codes used (`colour231`, `colour16`,
 etc.) are examples and might not work as expected in al
l terminals or systems. tmux uses a limited color palett
e by default, but you can enable 256-color mode by addin
g `set -g default-terminal "screen-256color"` to your `~
/.tmux.conf` if your terminal supports it.
```

</details>

Following these instructions, we got hello world in the bottom right corner:

<img width="105" alt="Screenshot 2024-08-10 at 12 46 43 PM" src="https://github.com/user-attachments/assets/b07bce9c-d308-4ae4-b184-1f0a392de4c7">

Let's land this code and move on.
https://github.com/okuvshynov/thor/commit/00d545defb5e713e7d5e3e994fccb67bc61fda1c



