Let's build oneline horizon chart for tmux terminal status bar. Data collection part will be MacOS specific.
let's focus on GPU load, as this is something we use for the LLM inference - but other metrics could be added as well.

I have very little understanding of tmux extension building, but have quite some experience with horizon bar charts and getting metrics from Apple's `powermetrics`, so it's not exactly from scratch. 

The goal is to check how much local llama with vimqq can help. 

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

12:36 llama: To create a tmux extension that displays 'hello world' in the status bar with 'hello' and 'world' written in different foreground and background colors, you can follow these steps. This examp
le assumes you have basic knowledge of tmux and its configuration.

First, ensure you have a recent version of tmux installed, as older versions might not support all the features used here.

1. **Create a Script**: You'll need a script that outputs the formatted string. Create a file named `hello_world_status.sh` (or any name you prefer) in a directory of your choice (e.g., `~/scripts/`):

```bash
#!/bin/bash

# Define colors
HELLO_FG="#[fg=colour231]" # White
HELLO_BG="#[bg=colour16]"  # Black
WORLD_FG="#[fg=colour40]"  # Green
WORLD_BG="#[bg=colour232]" # Dark Gray

# Output the formatted string
echo "${HELLO_FG}${HELLO_BG}hello${WORLD_FG}${WORLD_BG} world"
```

2. **Make the Script Executable**: Run the following command to make your script executable:

```bash
chmod +x ~/scripts/hello_world_status.sh
```

3. **Add to tmux Configuration**: Open your tmux configuration file (usually `~/.tmux.conf`) and add the following line to call your script and display its output in the status bar:

```bash
set -g status-right '#(~/scripts/hello_world_status.sh)'
```

4. **Reload tmux Configuration**: After adding the line to your `~/.tmux.conf`, reload the tmux configuration by running:

```bash
tmux source-file ~/.tmux.conf
```

Now, you should see 'hello world' in your tmux status bar, with 'hello' and 'world' displayed in different colors as specified in your script.

**Note**: The color codes used (`colour231`, `colour16`, etc.) are examples and might not work as expected in all terminals or systems. tmux uses a limited color palette by default, but you can enable 256
-color mode by adding `set -g default-terminal "screen-256color"` to your `~/.tmux.conf` if your terminal supports it.


</details>

Following these instructions, we got hello world in the bottom right corner:

<img width="105" alt="Screenshot 2024-08-10 at 12 46 43 PM" src="https://github.com/user-attachments/assets/b07bce9c-d308-4ae4-b184-1f0a392de4c7">

Let's land this code and move on.
https://github.com/okuvshynov/thor/commit/00d545defb5e713e7d5e3e994fccb67bc61fda1c

### 2. Setting up metrics endpoint

To get CPU/GPU utilization one needs to use powermetrics tool on MacOS. 

```
:Q -n @llama i need to create a script which would call powermetrics tool, parse its plist output and serve a formatted subset of it via http. I'd like to use some language/framework which would require as li
ttle setup as possible from users - preferable using something which is already shipped with MacOS
```

<details>
<summary>Answer:</summary>
12:56 llama: Given the constraints, I'd recommend using Python, which is already shipped with macOS. You can use the `subprocess` module to call the `powermetrics` tool, and the `plistlib` module to parse
 the output. For serving the data via HTTP, you can use the `http.server` module.

Here's a script to get you started:
```python
import subprocess
import plistlib
from http.server import BaseHTTPRequestHandler, HTTPServer

# Call powermetrics tool and capture output
def get_powermetrics_data():
    output = subprocess.check_output(['powermetrics', '-i', '1', '-n', '1', '-x', '-o', 'plist'])
    return plistlib.loads(output)

# Parse plist output and extract relevant data
def parse_powermetrics_data(data):
    # Extract the data you're interested in, e.g.:
    cpu_usage = data['CPU usage (%)']
    memory_usage = data['Memory usage (%)']
    # ...
    return {'cpu_usage': cpu_usage, 'memory_usage': memory_usage}

# HTTP request handler
class PowerMetricsHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        data = get_powermetrics_data()
        parsed_data = parse_powermetrics_data(data)
        self.send_response(200)
        self.send_header('Content-type', 'application/json')
        self.end_headers()
        self.wfile.write(json.dumps(parsed_data).encode())

# Start HTTP server
def start_server():
    server_address = ('', 8000)
    httpd = HTTPServer(server_address, PowerMetricsHandler)
    print('Starting httpd on port 8000...')
    httpd.serve_forever()

if __name__ == '__main__':
    start_server()
```
This script uses the `powermetrics` tool to capture data, parses the plist output, and serves a JSON response with the extracted data via HTTP.

To run the script, save it to a file (e.g., `powermetrics_server.py`) and execute it using Python:
```bash
python powermetrics_server.py
```
Then, open a web browser and navigate to `http://localhost:8000` to see the formatted data.

Note: This script assumes that the `powermetrics` tool is installed and available on the system. If you encounter any issues, ensure that the tool is properly installed and configured.
</details>

Copying the code as is, we can notice that it fails as powermetrics needs to run with sudo. It's better to run powermetrics only with sudo than entire script with sudo, so let's do that.

Now it fails with a different error:

```
plistlib.InvalidFileException: Invalid file
```

Seems likely that powermetrics arguments are wrong. It's easier to check that manually (`man powermetrics`). Indeed, llama generated odd argument keys - key for format is `-f` not `-o`. 

Let's change the powermetrics launch command to this:

```
['sudo', 'powermetrics', '-n', '1', '-f', 'plist']
```

Now the keys are wrong, but that's also easier to lookup yourself. We need to add `-s gpu_power` to get `gpu_idle`. Also it forgot to import json module, so let's fix that.

Now, after visiting `http://studio.local:8000/metrics` we can see something like `{"gpu_usage": 0.31152100000000005}`.

Let's land this, and get to the next step.

https://github.com/okuvshynov/thor/commit/bcc34324af629813b38d8958b3e2eb828b7f0eb3
