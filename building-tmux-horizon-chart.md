Let's test how would vimqq help us and build one line horizon chart for tmux terminal status bar.
Data collection part will be MacOS specific; let's focus on GPU load first, as this is something we use for the LLM inference.

I have no understanding of tmux extension building, but have quite some experience with horizon bar charts and getting metrics from Apple's `powermetrics`, so it's not exactly from scratch. 

There two goals:
1) to check how much local llama with vimqq can help in the case of 'building something new'.
2) compare mistral large and llama70B 

Non goal:
1) making the tool perfect
2) making LLM write everything end to end - if I know well how to do something, I'll do it myself.

Here's a sneak peak of both vimqq and the chart of GPU utilization we are going to build.

See the chart in the bottom right corner as GPU is being used for warmup queries as we select context/type question.


https://github.com/user-attachments/assets/f1fa79ad-10bb-4dc0-bf0e-a6478a217b32



See that due to warmup we see the output of large llama70 model instantly.

### SetUp

* [vimqq](https://github.com/okuvshynov/vimqq/blob/main/doc/vimqq.txt#L62) with local model installed
* [tmux](https://github.com/tmux/tmux) installed

the result will be in github repo: https://github.com/okuvshynov/thor (**t**mux **hor**izon)

All was done on Apple M2 Ultra running llama 3.1 70B instruct quantized to 8 bits.
I'm also trying to rerun the questions with mistral large model, so I'll be updating some of the answers later

### 1. hello world in tmux

First question we ask without any extra context:

```
:Q @llama please write a tmux extension to display 'hello world' in the status bar, where 'hello' and 'world' are written with different fg and bg colors
```

<details>
  <summary>The answer:</summary>
12:36 You: @llama please write a tmux extension to display 'hello world' in the status bar, where 'hello' and 'world' are written with different fg and bg colors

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

Following these instructions and saving the file in `thor.sh`, we got hello world in the bottom right corner:

<img width="1461" alt="Screenshot 2024-08-11 at 12 46 08 PM" src="https://github.com/user-attachments/assets/9935d969-a466-4305-80cd-12e3509e9cfe">

Let's land this code and move on.
https://github.com/okuvshynov/thor/commit/00d545defb5e713e7d5e3e994fccb67bc61fda1c

### 2. Setting up metrics endpoint

To get CPU/GPU utilization one needs to use powermetrics tool on MacOS. We use `-n` flag to create a new chat, not continue previous conversation.

```
:Q -n @llama i need to create a script which would call powermetrics tool, parse its plist output and serve a formatted subset of it via http. I'd like to use some language/framework which would require as little setup as possible from users - preferable using something which is already shipped with MacOS
```

<details>
<summary>Answer:</summary>

12:56 You: @llama i need to create a script which would call powermetrics tool, parse its plist output and serve a formatted subset of it via http. I'd like to use some language/framework which would require as little setup as possible from users - preferable using something which is already shipped with MacOS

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

Now the keys are wrong, but that's also easier to lookup yourself. We need to add `-s gpu_power` to get `gpu_idle`. Also llama forgot to import json module, so let's fix that.

Now, after visiting `http://studio.local:8000/metrics` we can see something like `{"gpu_usage": 0.31152100000000005}`.

Let's land this, and get to the next step.

https://github.com/okuvshynov/thor/commit/bcc34324af629813b38d8958b3e2eb828b7f0eb3

### 3. Keep running powermetrics

Our current server is running powermetrics once every time request comes in. Instead, we should run it continuously, keep history and return last N measurements.

Let's select entire file; with the [key mappings](https://github.com/okuvshynov/vimqq/blob/main/demo_config.vim#L22) like this we can press `\wn` and the following would happen - warmup request with the file context will be sent immediately and the vim command line will be prefilled with the right prefix `:'<,'>QQ -ns @llama `. As we type, the message will be also sent to llama.cpp server. Once we typed in the question and hit enter, we see output almost immediately, despite entire file in the context.

```
:'<,'>QQ -ns @llama rather than querying powermetrics once, let's run it continuously and collect gpu_usage from every measurement. service should return last N measurements, not just one
```

In messages transcripts below I manually added some formatting in my messages to make it easier to read here.

<details>
<summary>Answer:</summary>
22:23 You: @llama Here's a code snippet:

{{{ ...
```
import json
import subprocess
import plistlib
from http.server import BaseHTTPRequestHandler, HTTPServer

# Call powermetrics tool and capture output
def get_powermetrics_data():
    output = subprocess.check_output(['sudo', 'powermetrics', '-n', '1', '-f', 'plist', '-s', 'gpu_power'])
    return plistlib.loads(output)

# Parse plist output and extract relevant data
def parse_powermetrics_data(data):
    return {'gpu_usage': 1.0 - data['gpu']['idle_ratio']}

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
}}}

rather than querying powermetrics once, let's run it continously and collect gpu_usage from every measurement. service should return last N measurements, not just one

22:23 llama: Here's an updated version of the code that runs `powermetrics` continuously and collects GPU usage data from every measurement. The service returns the last N measurements.

```python
import json
import subprocess
import plistlib
from http.server import BaseHTTPRequestHandler, HTTPServer
import threading
import time

# Configuration
MAX_MEASUREMENTS = 100  # Maximum number of measurements to store

# Global variables
measurements = []  # List to store measurements
lock = threading.Lock()  # Lock to synchronize access to measurements

# Call powermetrics tool and capture output
def get_powermetrics_data():
    output = subprocess.check_output(['sudo', 'powermetrics', '-n', '1', '-f', 'plist', '-s', 'gpu_power'])
    return plistlib.loads(output)

# Parse plist output and extract relevant data
def parse_powermetrics_data(data):
    return {'gpu_usage': 1.0 - data['gpu']['idle_ratio']}

# Function to run powermetrics continuously and collect data
def collect_data():
    while True:
        data = get_powermetrics_data()
        parsed_data = parse_powermetrics_data(data)
        with lock:
            measurements.append(parsed_data)
            if len(measurements) > MAX_MEASUREMENTS:
                measurements.pop(0)
        time.sleep(1)  # Wait for 1 second before collecting next measurement

# Start data collection in a separate thread
def start_data_collection():
    thread = threading.Thread(target=collect_data)
    thread.daemon = True  # Set as daemon thread so it exits when main thread exits
    thread.start()

# HTTP request handler
class PowerMetricsHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        with lock:
            data = measurements[:]
         self.send_response(200)
         self.send_header('Content-type', 'application/json')
         self.end_headers()
         self.wfile.write(json.dumps(data).encode())

 # Start HTTP server
 def start_server():
     server_address = ('', 8000)
     httpd = HTTPServer(server_address, PowerMetricsHandler)
     print('Starting httpd on port 8000...')
     httpd.serve_forever()

 if __name__ == '__main__':
     start_data_collection()
     start_server()
 ```

 Here's what's changed:

 1. I added a `MAX_MEASUREMENTS` constant to configure the maximum number of measurements to store.
 2. I created a `measurements` list to store the collected data, and a `lock` to synchronize access to this list.
 3. I defined a `collect_data` function that runs `powermetrics` continuously, collects the data, and appends it to the `measurements` list. If the list exceeds the maximum size, it removes the oldest meas
 urement.
 4. I created a separate thread to run the `collect_data` function using the `start_data_collection` function.
 5. In the `PowerMetricsHandler` class, I modified the `do_GET` method to return the entire `measurements` list instead of just the last measurement.

 Note that I used a daemon thread to run the data collection, so it will exit when the main thread exits. Also, I used a lock to synchronize access to the `measurements` list to ensure thread safety.

</details>

What we can note here:
1. The code works as is and gets multiple measurements;
2. it's still not the same process running, we start powermetrics every second;
3. the output produced is array of dictionaries, while it would make more sense to have list as a value:

```
[{"gpu_usage": 0.20791300000000001}, {"gpu_usage": 0.21097999999999995}, {"gpu_usage": 0.208499}, {"gpu_usage": 0.21284599999999998}]
```

Let's ask for changes - again, select the functions, press `\wn` and type in the question.

```
:'<,'>QQ -ns @llama Rather than restarting powermetrics process every second, start it once without -n qualifier, so it runs indefinitely. Keep reading to some buffer until we receive '</plist>', after that parse the buffer content, skip the 0x00 separator and keep reading
```

<details>
<summary>Answer:</summary>


22:33 You: @llama Here's a code snippet:
```
{{{ ...
def get_powermetrics_data():
    output = subprocess.check_output(['sudo', 'powermetrics', '-n', '1', '-f', 'plist', '-s', 'gpu_power'])
    return plistlib.loads(output)

# Parse plist output and extract relevant data
def parse_powermetrics_data(data):
    return {'gpu_usage': 1.0 - data['gpu']['idle_ratio']}

# Function to run powermetrics continuously and collect data
def collect_data():
    while True:
        data = get_powermetrics_data()
        parsed_data = parse_powermetrics_data(data)
        with lock:
            measurements.append(parsed_data)
            if len(measurements) > MAX_MEASUREMENTS:
                measurements.pop(0)
        time.sleep(1)  # Wait for 1 second before collecting next measurement
}}}
```

Rather than restarting powermetrics process every second, start it once without -n qualifier, so it runs indefinitely. Keep reading to some buffer until we receive '</plist>', after that parse the buffer
content, skip the x00 separator and keep reading
22:33 llama: Here's the modified code snippet that starts the `powermetrics` process once and reads from its output indefinitely:

```python
import subprocess
import plistlib
import time
import threading

# Constants
MAX_MEASUREMENTS = 100

# Shared data structures
measurements = []
lock = threading.Lock()

def get_powermetrics_data():
    # Start powermetrics process without -n qualifier
    process = subprocess.Popen(['sudo', 'powermetrics', '-f', 'plist', '-s', 'gpu_power'], stdout=subprocess.PIPE)

    while True:
        # Read from process output until we receive '</plist>'
        buffer = b''
        while True:
            chunk = process.stdout.read(1024)
            if not chunk:
                break
            buffer += chunk
            if b'</plist>' in buffer:
                break

        # Parse plist output and extract relevant data
        data = plistlib.loads(buffer)
        parsed_data = parse_powermetrics_data(data)

        # Skip the x00 separator
        process.stdout.read(1)

        # Append parsed data to measurements list
        with lock:
            measurements.append(parsed_data)
            if len(measurements) > MAX_MEASUREMENTS:
                measurements.pop(0)

def parse_powermetrics_data(data):
    return {'gpu_usage': 1.0 - data['gpu']['idle_ratio']}

# Function to run powermetrics continuously and collect data
def collect_data():
    get_powermetrics_data()

# Start collecting data in a separate thread
thread = threading.Thread(target=collect_data)
thread.daemon = True  # Set as daemon thread so it exits when main thread exits
thread.start()

# Main thread can continue doing other work...
while True:
    time.sleep(1)
    # Do something with measurements list...
    with lock:
        print(measurements[-1])  # Print latest measurement
```

In this modified code, we start the `powermetrics` process once and read from its output indefinitely. We use a buffer to accumulate the output until we receive the `</plist>` marker, at which point we parse the buffer content and extract the relevant data. We then skip the `x00` separator and continue reading from the process output.

Note that we use a separate thread to run the `collect_data` function, which allows the main thread to continue doing other work while data collection is ongoing. We also use a lock to synchronize access to the `measurements` list, which is shared between the data collection thread and the main thread.

</details>

Note that here I selected only a few functions, not entire file, so it came up with different way to use the measurements, which we'll ignore.
There's a problem with parsing, as we might discard something useful after `</plist>`. It is important to review the code we get from LLMs, that's why I don't like the idea of it typing directly in editor window - I'd rather copy/paste the parts I reviewed.

```
:'<,'>QQ -ns @llama buffer might contain something after </plist> which will get erased. Let's load plist from buffer[:position_of_</plist>] and remove that part from buffer (but keep what might be after it for next iteration)
```
<details>
<summary>Answer:</summary>
22:50 You: @llama Here's a code snippet:

```
{{{ ...
def collect_data():
    # Start powermetrics process without -n qualifier
    process = subprocess.Popen(['sudo', 'powermetrics', '-f', 'plist', '-s', 'gpu_power'], stdout=subprocess.PIPE)

    buffer = b''
    while True:
        # Read from process output until we receive '</plist>'
        while True:
            chunk = process.stdout.read(128)
            if not chunk:
                break
            buffer += chunk
            if b'</plist>' in buffer:
                break

        # Parse plist output and extract relevant data
        data = plistlib.loads(buffer)
        parsed_data = parse_powermetrics_data(data)

        # Append parsed data to measurements list
        with lock:
            measurements.append(parsed_data)
            if len(measurements) > MAX_MEASUREMENTS:
                measurements.pop(0)
}}}
```

buffer might contain something after </plist> which will get erased. Let's load plist from buffer[:position_of_</plist>] and remove that part from buffer (but keep what might be after it for next iteration)

22:50 llama: You're right, the current implementation would discard any data that comes after the `
</plist>` tag, which might be part of the next plist output.

Here's the modified code snippet that loads the plist from the buffer up to the `</plist>` tag and
keeps the remaining data in the buffer for the next iteration:
```python
def collect_data():
    # ... (rest of the code remains the same)

    buffer = b''
    while True:
        # Read from process output until we receive '</plist>'
        while True:
            chunk = process.stdout.read(128)
            if not chunk:
                break
            buffer += chunk
            plist_end_pos = buffer.find(b'</plist>')
            if plist_end_pos != -1:
                break

        # Parse plist output and extract relevant data
        plist_data = buffer[:plist_end_pos + len(b'</plist>')]
        data = plistlib.loads(plist_data)
        parsed_data = parse_powermetrics_data(data)

        # Remove the parsed plist data from the buffer
        buffer = buffer[plist_end_pos + len(b'</plist>'):]

        # Append parsed data to measurements list
        with lock:
            measurements.append(parsed_data)
            if len(measurements) > MAX_MEASUREMENTS:
                measurements.pop(0)
```
</details>

Now it worked once, but now we got `plistlib.InvalidFileException: Invalid file` error, which likely comes from `0x00` separator and newlines `powermetrics` inserts between measurements. Let's just remove it manually. Also, let's add frequency to powermetrics call `-i 500` for 0.5s and just have a list of measurements, not list of dictionaries.

Now visiting it from browser will get us something like
```
[0.20225099999999996, 0.20729699999999995, 0.208828, 0.21511100000000005, 0.21950899999999995, 0.19425899999999996, 0.20958699999999997, 0.213634, 0.19619299999999995, 0.213476, 0.20021999999999995, 0.21214100000000002, 0.22918499999999997, 0.21461200000000002, 0.20213599999999998, 0.21373399999999998, 0.20797500000000002, 0.22647499999999998, 0.20346799999999998, 0.22621100000000005, 0.21047300000000002, 0.22063699999999997, 0.218615, 0.21554700000000004, 0.20858600000000005, 0.21277500000000005, 0.20848699999999998, 0.192106, 0.19851799999999997, 0.222565, 0.21348900000000004, 0.22440899999999997, 0.203032, 0.21359300000000003, 0.20958100000000002, 0.21462499999999995, 0.21999599999999997]
```

https://github.com/okuvshynov/thor/commit/1116b9d8e278fdb45441ea9ceae9ac11ce554669

### 4. Getting the data to tmux

Now let's make tmux show the measurements in status line. We can just show them as numbers first. Let's go back to `thor.sh` file.

```
:'<,'>QQ -ns @llama rather than printing hardcoded string, I'd like to output the result of http get request to localhost:8000/metrics
```
<details>
<summary>Answer:</summary>
23:08 You: @llama Here's a code snippet:

```
{{{ ...
# Define colors
HELLO_FG="#[fg=colour231]" # White
HELLO_BG="#[bg=colour16]"  # Black
WORLD_FG="#[fg=colour40]"  # Green
WORLD_BG="#[bg=colour232]" # Dark Gray

# Output the formatted string
echo "${HELLO_FG}${HELLO_BG}hello${WORLD_FG}${WORLD_BG} world"
}}}
```

rather than printing hardcoded string, I'd like to output the result of http get request to localhost:8000/metrics


23:08 llama: You can use the `curl` command to make an H
TTP GET request to `localhost:8000/metrics` and then use
 the output in your formatted string. Here's an updated
code snippet:

```bash
# Define colors
HELLO_FG="#[fg=colour231]" # White
HELLO_BG="#[bg=colour16]"  # Black
WORLD_FG="#[fg=colour40]"  # Green
WORLD_BG="#[bg=colour232]" # Dark Gray

# Make HTTP GET request to localhost:8000/metrics
METRICS=$(curl -s http://localhost:8000/metrics)

# Output the formatted string
echo "${HELLO_FG}${HELLO_BG}hello${WORLD_FG}${WORLD_BG}
${METRICS}"
```

In this code:

* `curl -s` makes a silent HTTP GET request to `http://l
ocalhost:8000/metrics`. The `-s` flag suppresses the pro
gress meter and error messages.
* The output of the `curl` command is stored in the `MET
RICS` variable using command substitution (`$( )`).
* The formatted string is output using `echo`, with the
`METRICS` variable inserted at the end.

Note that this assumes that the output of the HTTP GET r
equest is a single line of text. If the output is multip
le lines, you may need to modify the code to handle it c
orrectly.
</details>

This looks easy. We also need to somehow tell tmux to redraw the status bar and call our script to get new measurements.

```
:'<,'>QQ -ns @llama I have this script to print in tmux status line. Is there a way to tel tmux to regenerate it every second?
```
<details>
<summary>Answer:</summary>
23:14 You: @llama Here's a code snippet:
```
{{{ ...
set -g status-right '#(~/projects/thor/thor.sh)'
}}}
```

I have this script to print in tmux status line. Is there a way to tel tmux to regenerate it every second?

23:14 llama: You can use the `status-interval` option in tmux to achieve this. By d
efault, tmux updates the status line every 15 seconds. You can set it to 1 second t
o update the status line every second.

Add the following line to your `~/.tmux.conf` file:
```
set -g status-interval 1
```
This will update the status line every 1 second.

Alternatively, you can also use the `status-refresh` option to specify a custom ref
resh interval for a specific status line segment. In your case, you can modify the
original line to:
```
set -g status-right '#(~/projects/thor/thor.sh) #(echo "%1")'
```
The `%(echo "%1")` part will refresh the status line every 1 second. The `%1` is a
special format specifier in tmux that means "update every 1 second".

Note that using `status-interval` will update the entire status line, while using `
status-refresh` will only update the specific segment. Choose the one that suits yo
ur needs!

</details>

Second option seems suspicious, but let's check it out - didn't work. First option worked well.

Let's also reduce number of last measurements we return to 15 - we won't be able to draw much more anyway.

https://github.com/okuvshynov/thor/commit/c7d5e54fbd195f9558a8e3f8b690e06b70fc672b

### 5. Plotting chart

We have at least 2 options:
* return numbers and format them as chart in script run from tmux;
* format things as chart on server side and return already prepared string.

Let's do option (2) for now.

```
:Q create a python function which would plot a bar chart using unicode block characters (empty, lower 1/8, ..., full block) with the argument being a list of numbers in range 0...1
```

<details>
<summary>Answer:</summary>
23:36 You: @llama create a python function which would plot a bar chart using unicode block characters (empty, lower 1/8, ..., full block) with the argument being a list of numbers in range 0...1
23:36 llama: Here is a Python function that uses Unicode
 block characters to plot a bar chart:

```python
import sys

def plot_bar_chart(values):
    """
    Plot a bar chart using Unicode block characters.

    Args:
        values (list): List of numbers in range 0...1

    Returns:
        None
    """
    blocks = [' ', '▁', '▂', '▃', '▄', '▅', '▆', '▇', '█
']

    for value in values:
        if value < 0 or value > 1:
            raise ValueError("Value must be in range 0..
.1")

        block_index = int(value * 8)
        block = blocks[block_index]
        print(f"{block * 10} ({value:.2f})")

# Example usage:
values = [0.1, 0.3, 0.5, 0.7, 0.9]
plot_bar_chart(values)
```
This function takes a list of numbers in range 0...1 as
input and prints a bar chart using Unicode block charact
ers. The `blocks` list contains the Unicode characters f
or empty, lower 1/8, ..., full block. The function calcu
lates the index of the block character to use for each v
alue by multiplying the value by 8 and taking the intege
r part. The block character is then repeated 10 times to
 create the bar.

You can adjust the number of repetitions to change the w
idth of the bars.

Note: This function uses Unicode characters, so it may n
ot work correctly in all environments.
</details>

I'm not entirely sure where `10 *` idea comes from, and why it decided to hardcode `* 8`.
After removing this, it works ok - best way to test it is to print it to stdout from server itself.

This, however, is monochrome and a little harder to read. Let's create color palette.

```
:Q -n @llama please give a list of 3 ANSI 256 colors, shades of green, from lighter to darker
```

<details>
<summary>Answer:</summary>
23:45 You: @llama please give a list of 3 ANSI 256 colors, shades of green, from lighter to darker
23:45 llama: Here are 3 ANSI 256 colors that are shades
of green, ranging from lighter to darker:

1. Light Green: `#C6F4D6` (ANSI 256 color code: 157)
2. Medium Green: `#34C759` (ANSI 256 color code: 40)
3. Dark Green: `#008000` (ANSI 256 color code: 28)

Note: The ANSI 256 color codes can be used in terminals
that support ANSI escape codes.
</details>

As we saw before in hello world section, white color is 231, so we can define our color palette as 

colors = [231, 157, 40, 28]

Now we need to generate a longer list of blocks

```
:'<,'>QQ -ns @llama The result of this function would be a list of strings. For each of the 3 consecutive color pairs (e.g. (231, 157)) iterate over all blocks and append the [bg=color1][fg=color2]block to th
e result. The formatting of fg and bg should be the one tmux would understand
```

<details>
<summary>Answer:</summary>
23:51 You: @llama Here's a code snippet:

```
{{{ ...
def blocks():
    colors = [231, 157, 40, 28]
    blocks = [' ', '▁', '▂', '▃', '▄', '▅', '▆', '▇', '█']
}}}
```

The result of this function would be a list of strings. For each of the 3 consecutive color pairs (e.g. (231, 157)) iterate over all blocks and append the [bg=color1][fg=color2]block to the result. The formatting of fg and bg should be the one tmux would understand
23:51 llama: Here's the completed function:

```python
def blocks():
    colors = [231, 157, 40, 28]
    blocks = [' ', '▁', '▂', '▃', '▄', '▅', '▆', '▇', '█
']
    result = []

    for i in range(len(colors) - 1):
        color1, color2 = colors[i], colors[i + 1]
        for block in blocks:
            result.append(f"#[fg={color2},bg={color1}]{b
lock}")

    return result
```

This function iterates over each pair of consecutive col
ors, and for each pair, it iterates over each block. It
then appends a string to the result list in the format t
hat tmux understands, where `fg` is the foreground color
 and `bg` is the background color.

Example use case:

```python
print(blocks())
```

This will print a list of strings, each representing a b
lock with a specific foreground and background color.
</details>

This is not entirely correct - tmux needs format of `colourXYZ`, not just `XYZ`.

After fixing this we get it working, but need to fix two more things:

1. Need to remove hello and test on more variable load.
2. After testing we got 'IndexError: list index out of range' error on high load. It happens because we get out of bounds for block selection for the 100% load. 

It's easier to fix manually than ask for help.

https://github.com/user-attachments/assets/ab28df5c-01af-4678-ae60-c3a85a4a9a38


https://github.com/okuvshynov/thor/commit/fd66ac9a51b14ba5cd2ff14559cf2b2e84288a78

6. Adding CPU usage by cluster

Let's make our server return CPU metrics by cluster as well on different endpoints. Let's use entire file as context:

```
:'<,'>QQ -ns @llama I'd like to change this service to return CPU metrics as well. We need to: 1. change measurement to become a dictionary metric->list with keys 'gpu', 'e-cpu' (efficiency), 'p-cpu' (performance) 2. Change the powermetrics output parsing to get cpu idle by cluster. 3. change the endpoint - if the path is '/gpu' return gpu measurements, etc.
```

<details>
<summary>Answer:</summary>
09:03 You: @llama Here's a code snippet:

+--101 lines: ...----

I'd like to change this service to return CPU metrics as well. We need to: 1. change measurement to become a dictionary metric->list with keys 'gpu', 'e-cpu' (efficiency), 'p-cpu' (performance) 2. Change the powermetrics output parsing to get cpu idle by cluster. 3. change the endpoint - if the path is '/gpu' ret
urn gpu measurements, etc.
09:03 llama: Here's the modified code:

```python
import subprocess
import plistlib
from http.server import BaseHTTPRequestHandler, HTTPServer
import threading
import time

# Configuration
W_CHART = 15  # Maximum number of measurements to store

# Global variables
measurements = {'gpu': [], 'e-cpu': [], 'p-cpu': []}  # Dictionary to store measurements
lock = threading.Lock()  # Lock to synchronize access to measurements

def gen_blocks():
    # shades of green
    colors = [231, 157, 40, 28]
    blocks = [' ', '▁', '▂', '▃', '▄', '▅', '▆', '▇', '█']
    result = []

    for i in range(len(colors) - 1):
        color1, color2 = colors[i], colors[i + 1]
        for block in blocks:
            result.append(f"#[fg=colour{color2},bg=colour{color1}]{block}")

    return result

def plot_bar_chart(values, metric):
    blocks = gen_blocks()

    out = []

    for value in values:
        if value < 0 or value > 1:
            raise ValueError("Value must be in range 0...1")

        block_index = int(value * len(blocks))
        block = blocks[min(block_index, len(blocks) - 1)]
        out.append(block)
    return f"{metric.upper()}:" + "".join(out)

def collect_data():
    # Start powermetrics process without -n qualifier
    process = subprocess.Popen(['sudo', 'powermetrics', '-i', '500', '-f', 'plist', '-s', 'gpu_power,cpu_idle_by_cluster'], stdout=subprocess.PIPE)

    buffer = b''
    while True:
        # Read from process output until we receive '</plist>'
        while True:
            chunk = process.stdout.read(128)
            if not chunk:
                break
            buffer += chunk
            plist_end_pos = buffer.find(b'</plist>')
            if plist_end_pos != -1:
                break

        # Parse plist output and extract relevant data
        plist_data = buffer[:plist_end_pos + len(b'</plist>')]
        data = plistlib.loads(plist_data.strip(b'\x00'))
        parsed_data = parse_powermetrics_data(data)

        # Remove the parsed plist data from the buffer
        buffer = buffer[plist_end_pos + len(b'</plist>'):]

        # Append parsed data to measurements dictionary
        with lock:
            for metric, value in parsed_data.items():
                measurements[metric].append(value)
                if len(measurements[metric]) > W_CHART:
                    measurements[metric].pop(0)

def parse_powermetrics_data(data):
    gpu_idle_ratio = 1.0 - data['gpu']['idle_ratio']
    cpu_idle_by_cluster = data['cpu_idle_by_cluster']
    e_cpu_idle_ratio = 1.0 - cpu_idle_by_cluster['E cluster idle ratio']
    p_cpu_idle_ratio = 1.0 - cpu_idle_by_cluster['P cluster idle ratio']
    return {'gpu': gpu_idle_ratio, 'e-cpu': e_cpu_idle_ratio, 'p-cpu': p_cpu_idle_ratio}

# Start data collection in a separate thread
def start_data_collection():
    thread = threading.Thread(target=collect_data)
    thread.daemon = True  # Set as daemon thread so it exits when main thread exits
    thread.start()

# HTTP request handler
class PowerMetricsHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        metric = self.path.strip('/')
        if metric not in measurements:
            self.send_response(404)
            self.end_headers()
            self.wfile.write(b"Metric not found")
            return

        with lock:
            data = measurements[metric][:]
        self.send_response(200)
        self.end_headers()
        self.wfile.write(plot_bar_chart(data, metric).encode())

# Start HTTP server
def start_server():
    server_address = ('', 8000)
    httpd = HTTPServer(server_address, PowerMetricsHandler)
    print('Starting httpd on port 8000...')
    httpd.serve_forever()

if __name__ == '__main__':
    start_data_collection()
    start_server()
```

I've made the following changes:

1. Changed the `measurements` variable to a dictionary with keys `'gpu'`, `'e-cpu'`, and `'p-cpu'`.
2. Modified the `parse_powermetrics_data` function to extract CPU idle ratios by cluster and return a dictionary with the parsed data.
3. Changed the `plot_bar_chart` function to take an additional `metric` parameter, which is used to determine the label for the chart.
4. Modified the `PowerMetricsHandler` class to extract the metric from the URL path and return the corresponding data from the `measurements` dictionary.

</details>

This gets powermetrics part wrong - both the flags and the structure. We will have to look it up manually. Server changes are good though, so let's do that first.

https://github.com/okuvshynov/thor/commit/6f50d6c14be447b75dd28cd66277d2471c20286c

Now let's add cpu load per cluster type. I created a template for this function and asked llama to finish it - it didn't seem to know the powermetrics output structure

```
:'<,'>QQ -ns @llama I need to update idle and n_cpu per cluster type (efficiency or performance) and return the aggregated idle ratio (total_idle / total_n_cpu)
```

<details>
<summary>Answer:</summary>

10:00 You: @llama Here's a code snippet:

{{{ ...
def parse_powermetrics_data(data):
    res = {'gpu': 1.0 - data['gpu']['idle_ratio']}
    # we assume cluster name starts with E or P
    for cluster in data['processor']['clusters']:
        n_cpus = len(cluster['cpus'])
        idle   = 0.0
        for cpu in cluster['cpus']:
            idle += cpu['idle_ratio']

        if cluster['name'].startswith('E'):
            # update efficiency stats
        if cluster['name'].startswith('P'):
            # update performance stats

    res['ecpu'] =
    res['pcpu'] =
}}}

I need to update idle and n_cpu per cluster type (efficiency or performance
) and return the aggregated idle ratio (total_idle / total_n_cpu)
10:00 llama: Here's the updated code snippet:

```python
def parse_powermetrics_data(data):
    res = {'gpu': 1.0 - data['gpu']['idle_ratio']}
    ecpu_idle = 0.0
    ecpu_n_cpus = 0
    pcpu_idle = 0.0
    pcpu_n_cpus = 0

    for cluster in data['processor']['clusters']:
        n_cpus = len(cluster['cpus'])
        idle   = 0.0
        for cpu in cluster['cpus']:
            idle += cpu['idle_ratio']

        if cluster['name'].startswith('E'):
            ecpu_idle += idle
            ecpu_n_cpus += n_cpus
        elif cluster['name'].startswith('P'):
            pcpu_idle += idle
            pcpu_n_cpus += n_cpus

    res['ecpu'] = ecpu_idle / ecpu_n_cpus if ecpu_n_cpus > 0 else 0.0
    res['pcpu'] = pcpu_idle / pcpu_n_cpus if pcpu_n_cpus > 0 else 0.0

    return res
```

Here's what's changed:

* I added four new variables to track the idle time and number of CPUs for
efficiency (`ecpu_idle` and `ecpu_n_cpus`) and performance (`pcpu_idle` and
 `pcpu_n_cpus`) clusters.
* Inside the loop, I updated these variables based on the cluster type.
* After the loop, I calculated the aggregated idle ratio for each cluster t
ype by dividing the total idle time by the total number of CPUs. I also add
ed a check to avoid division by zero.

Note that I used the `elif` statement to check for the 'P' cluster type, as
suming that a cluster name can only start with either 'E' or 'P'. If there
are other cluster types, you may need to modify the logic accordingly.
</details>

This looks ok. I needed to make a few smaller updates which were easier to do yourself.

https://github.com/okuvshynov/thor/commit/18d1c11d015b5664cd4405c28a0bd41ccc81de11

### 7. displaying CPU and GPU

We can do the following: 
1. by default rotate between three metrics we report now
2. set up some hotkeys to 'override' one of the metrics optionally, e.g. always show GPU.

```
:'<,'>QQ -ns @llama I need to rotate between 3 values 'gpu', 'ecpu' and 'pcpu' using environment variable. On first script execution we query for gpu, than for 'ecpu', etc
```

<details>
<summary>Llama3.1 70B Q8</summary>
10:20 You: @llama Here's a code snippet:

{{{ ...
#!/bin/bash

GPU=$(curl -s http://localhost:8000/gpu/)
echo "${GPU}"
}}}

I need to rotate between 3 values 'gpu', 'ecpu' and 'pcpu' using environmen
t variable. On first script execution we query for gpu, than for 'ecpu', et
c
10:20 llama: You can achieve this by using a environment variable to keep t
rack of the current value and rotating it on each execution. Here's an upda
ted code snippet:

```bash
#!/bin/bash

# Set the possible values
VALUES=("gpu" "ecpu" "pcpu")

# Get the current value from the environment variable, default to the first
 value
CURRENT_VALUE=${ROTATE_VALUE:-${VALUES[0]}}

# Update the environment variable for the next execution
NEXT_VALUE=${VALUES[$((${VALUES[@]/$CURRENT_VALUE} + 1)) % ${#VALUES[@]} ]}
export ROTATE_VALUE=$NEXT_VALUE

# Query the current value
GPU=$(curl -s http://localhost:8000/$CURRENT_VALUE/)
echo "${GPU}"
```

Here's how it works:

1. We define the possible values in the `VALUES` array.
2. We get the current value from the `ROTATE_VALUE` environment variable, d
efaulting to the first value in the array if it's not set.
3. We calculate the next value by finding the index of the current value in
 the array, adding 1, and taking the modulus of the length of the array to
wrap around to the start.
4. We update the `ROTATE_VALUE` environment variable with the next value.
5. We query the current value using `curl`.

Note that this assumes that the `ROTATE_VALUE` environment variable is not
set initially. If you want to persist the value across script executions, y
ou can add `export ROTATE_VALUE` to your shell configuration file (e.g., `~
/.bashrc`) or use a file to store the value.

Example use case:

```bash
$ ./script.sh
gpu

$ ./script.sh
ecpu

$ ./script.sh
pcpu

$ ./script.sh
gpu
```
</details>

This didn't quite work, I was getting error: `line 10: ecpu pcpu + 1: syntax error in expression (error token is "pcpu + 1")` asking llama to fix it was not successful.

Mistral Large found the working solution on the first attempt:

<details>
<summary>Mistral Large</summary>
10:38 You: @mstrl Here's a code snippet:

+--  6 lines: ...---------------------------------------

I need to rotate between 3 values 'gpu', 'ecpu' and 'pcp
u' using environment variable. On first script execution
 we query for gpu, than for 'ecpu', etc

10:38 mstrl:  To achieve the rotation between the values
 'gpu', 'ecpu', and 'pcpu' using an environment variable
, you can use a file to store the current state and upda
te it on each execution. Here's an example of how you ca
n modify your script to accomplish this:
1. Create a file to store the current state.
2. Read the current state from the file.
3. Update the state to the next value in the sequence.
4. Write the updated state back to the file.
5. Use the current state to query the appropriate URL.
Here's the modified script:
```bash
#!/bin/bash
# File to store the current state
STATE_FILE="state.txt"
# Possible values to rotate between
VALUES=("gpu" "ecpu" "pcpu")
# Read the current state from the file
if [ -f "$STATE_FILE" ]; then
  CURRENT_STATE=$(cat "$STATE_FILE")
else
  CURRENT_STATE="gpu"
fi
# Find the index of the current state in the array
CURRENT_INDEX=-1
for i in "${!VALUES[@]}"; do
  if [ "${VALUES[$i]}" == "$CURRENT_STATE" ]; then
    CURRENT_INDEX=$i
    break
  fi
done
# Calculate the next state index
NEXT_INDEX=$(( (CURRENT_INDEX + 1) % ${#VALUES[@]} ))
NEXT_STATE=${VALUES[$NEXT_INDEX]}
# Write the next state back to the file
echo "$NEXT_STATE" > "$STATE_FILE"
# Query the appropriate URL based on the current state
URL="http://localhost:8000/${CURRENT_STATE}/"
GPU=$(curl -s "$URL")
echo "${GPU}"
```
### Explanation:
1. **STATE_FILE**: This variable holds the name of the f
ile where the current state is stored.
2. **VALUES**: This array contains the values to rotate
between.
3. **Reading the current state**: The script checks if t
he state file exists. If it does, it reads the current s
tate from the file. If not, it defaults to 'gpu'.
4. **Finding the current index**: The script finds the i
ndex of the current state in the `VALUES` array.
5. **Calculating the next state**: The script calculates
 the index of the next state using modulo arithmetic to
wrap around the array.
6. **Writing the next state**: The script writes the nex
t state back to the state file.
7. **Querying the URL**: The script constructs the URL b
ased on the current state and queries it using `curl`.
This script will rotate between 'gpu', 'ecpu', and 'pcpu
' on each execution, querying the appropriate URL based
on the current state.
</details>

This works right away, but we can notice we made a server side error - we return idle, not load.
After fixing this, we get rotation of 3 metrics. Now let's add override, so that we can set, for example, 'always show GPU'.

```
:'<,'>QQ -ns @mstrl I'd like to add an override file, if that file exists we just use the value from that file as 'current_state' and do no rotation
```

<details>
<summary>Mistral Large</summary>
10:55 You: @mstrl Here's a code snippet:

+-- 30 lines: ...---------------------------------------

I'd like to add an override file, if that file exists we
 just use the value from that file as 'current_state' an
d do no rotation

10:55 mstrl:  Certainly! You can add an override file ch
eck at the beginning of your script. If the override fil
e exists, you'll read the value from it and use that as
the `CURRENT_STATE`. If the override file does not exist
, you'll proceed with the existing logic to read from th
e state file and rotate the values.
Here's the modified script:
```bash
#!/bin/bash
# File to store the current state
STATE_FILE="thor_state.txt"
# File to override the current state
OVERRIDE_FILE="thor_override.txt"
# Possible values to rotate between
VALUES=("gpu" "ecpu" "pcpu")
# Check if the override file exists
if [ -f "$OVERRIDE_FILE" ]; then
  CURRENT_STATE=$(cat "$OVERRIDE_FILE")
else
  # Read the current state from the state file
  if [ -f "$STATE_FILE" ]; then
    CURRENT_STATE=$(cat "$STATE_FILE")
  else
    CURRENT_STATE="gpu"
  fi
  # Find the index of the current state in the array
  CURRENT_INDEX=-1
  for i in "${!VALUES[@]}"; do
    if [ "${VALUES[$i]}" == "$CURRENT_STATE" ]; then
      CURRENT_INDEX=$i
      break
    fi
  done
  # Calculate the next state index
  NEXT_INDEX=$(( (CURRENT_INDEX + 1) % ${#VALUES[@]} ))
  NEXT_STATE=${VALUES[$NEXT_INDEX]}
  # Write the next state back to the file
  echo "$NEXT_STATE" > "$STATE_FILE"
fi
# Query the appropriate URL based on the current state
URL="http://localhost:8000/${CURRENT_STATE}/"
GPU=$(curl -s "$URL")
echo "${GPU}"
```
In this modified script:
1. An `OVERRIDE_FILE` variable is added to specify the p
ath to the override file.
2. The script first checks if the override file exists.
If it does, it reads the value from the override file an
d sets it as the `CURRENT_STATE`.
3. If the override file does not exist, the script proce
eds with the existing logic to read from the state file
and rotate the values.
4. The URL is queried based on the `CURRENT_STATE`, whic
h could be from the override file or the rotated state.
This way, if the override file exists, its value will be
 used directly, and no rotation will occur. If the overr
ide file does not exist, the script will continue to rot
ate the values as before.
</details>

Also works at first attempt.

Now let's define some hotkey to write the string to the override file from tmux.

```
:Q -n @mstrl I'd like to set tmux hotkeys to write some string to tmp file. We need to use ctrl+b + h prefix and numbers after that. For example, I press ctrl+b h1 and we write 'gpu' to /tmp/override.txt. I press ctrl+b h2 - we write cpu, I press ctrl+b h
0 and we remove that file
```

<details>
<summary>Mistral large</summary>
11:15 You: @mstrl I'd like to set tmux hotkeys to write
some string to tmp file. We need to use ctrl+b + h prefi
x and numbers after that. For example, I press ctrl+b h1
 and we write 'gpu' to /tmp/override.txt. I press ctrl+b
 h2 - we write cpu, I press ctrl+b h0 and we remove that
 file

11:15 mstrl:  To achieve this in `tmux`, you can use the
 `bind-key` command to bind custom key sequences to shel
l commands. Here's how you can set up the hotkeys as you
 described:
1. Open your `tmux` configuration file. This is usually
located at `~/.tmux.conf`.
2. Add the following lines to your `~/.tmux.conf` file:
```sh
# Bind Ctrl+b h1 to write 'gpu' to /tmp/override.txt
bind-key -T prefix h1 run-shell "echo 'gpu' > /tmp/overr
ide.txt"
# Bind Ctrl+b h2 to write 'cpu' to /tmp/override.txt
bind-key -T prefix h2 run-shell "echo 'cpu' > /tmp/overr
ide.txt"
# Bind Ctrl+b h0 to remove /tmp/override.txt
bind-key -T prefix h0 run-shell "rm -f /tmp/override.txt
"
```
3. Save the file and reload your `tmux` configuration by
 running the following command in your terminal:
```sh
tmux source-file ~/.tmux.conf
```
Now, you should be able to use the following key sequenc
es in `tmux`:
- `Ctrl+b h1` to write 'gpu' to `/tmp/override.txt`
- `Ctrl+b h2` to write 'cpu' to `/tmp/override.txt`
- `Ctrl+b h0` to remove `/tmp/override.txt`
These bindings will execute the specified shell commands
 when you press the corresponding key sequences.
</details>

This is not correct; we need to use `switch-client` to bind key sequences.
Llama 3 makes the same mistake.

Had to do it manually.

### 8. Adding memory

Let's add memory usage. It's a little tricky to read this data and even understand what to include, but let's do the following:
1. not use any third-party python tools like psutil
2. on MacOS consider active + wired to be 'used' memory.
3. parse output of vm_stat - get page_size, Pages active and Pages wired.

Let's pass the example output as context.

```
:'<,'>QQ -ns @llama Please write a python function which would call vm_stat and parse its output. We need to return active (in bytes) and wired (in bytes)
``` 

<details>
<summary>Llama3 70B</summary>
12:05 You: @llama Here's a code snippet:

```
{{{ ...
% vm_stat
Mach Virtual Memory Statistics: (page size of 16384 byte
s)
Pages free:                               96960.
Pages active:                           9824742.
Pages inactive:                          747660.
Pages speculative:                      1629808.
Pages throttled:                              0.
Pages wired down:                        176305.
Pages purgeable:                           1879.
}}}
```

Please write a python function which would call vm_stat
and parse its output. We need to return active (in bytes
) and wired (in bytes)

12:05 llama: Here is a Python function that calls `vm_st
at` and parses its output to return the active and wired
 memory in bytes:
```python
import subprocess

def get_vm_stat():
    """
    Call vm_stat and parse its output to return active a
nd wired memory in bytes.
    """
    # Call vm_stat and capture its output
    output = subprocess.check_output(['vm_stat']).decode
('utf-8')

    # Split the output into lines
    lines = output.split('
')

    # Initialize variables to store active and wired mem
ory
    active_pages = 0
    wired_pages = 0

    # Iterate over the lines to find the active and wire
d memory
    for line in lines:
        if 'Pages active:' in line:
            active_pages = int(line.split(':')[-1].strip
())
        elif 'Pages wired down:' in line:
            wired_pages = int(line.split(':')[-1].strip(
))

    # Calculate active and wired memory in bytes
    page_size = 16384  # bytes
    active_bytes = active_pages * page_size
    wired_bytes = wired_pages * page_size

    return active_bytes, wired_bytes

# Example usage:
active, wired = get_vm_stat()
print(f'Active memory: {active} bytes')
print(f'Wired memory: {wired} bytes')
```
This function uses the `subprocess` module to call `vm_s
tat` and capture its output. It then splits the output i
nto lines and iterates over them to find the active and
wired memory values. Finally, it calculates the active a
nd wired memory in bytes by multiplying the page count b
y the page size (which is assumed to be 16384 bytes, as
indicated in the `vm_stat` output).

Note that this function assumes that the `vm_stat` outpu
t format is consistent with the example you provided. If
 the output format changes, the function may need to be
modified accordingly.

</details>

Running as is, we get error parsing the '.': `ValueError: invalid literal for int() with base 10: '10130600.'`
Showing this error to llama, it correctly identified that we need to `rstrip('.')`

I manually added getting pagesize and total installed memory reading.

https://github.com/okuvshynov/thor/commit/1135afdf8bc7f5d85ee8d2abf4c73620e22412e0

### 9. Adding numeric output

Let's also add a number showing something like '94%' for the last data point.

```
:'<,'>QQ -ns @llama For the last measurement translate it to percentages and append to the returned value. Show it as integer 0..100, pad it so it is always 4 characters (100%).
```

<details>
<summary>Llama 3 70B</summary>
13:08 You: @llama Here's a code snippet:

+-- 15 lines: ...---------------------------------------

For the last measurement translate it to percentages and
 append to the returned value. Show it as integer 0..100
, pad it so it is always 4 characters (100%).
13:08 llama: Here's the modified code snippet:

```python
def plot_bar_chart(values, metric):
    """
    Generate a bar chart representation of the given val
ues.

    Args:
        values (list): List of values to plot, each in t
he range 0...1.
        metric (str): Metric name to display.

    Returns:
        str: Bar chart representation with the last valu
e as a percentage.
    """
    blocks = gen_blocks()

    out = []

    for i, value in enumerate(values):
        if value < 0 or value > 1:
            raise ValueError("Value must be in range 0..
.1")

        block_index = int(value * len(blocks))
        block = blocks[min(block_index, len(blocks) - 1)
]
        out.append(block)

        # For the last measurement, translate it to a pe
rcentage and append
        if i == len(values) - 1:
            percentage = int(value * 100)
            out.append(f" ({percentage:03d}%)")

    return f"{metric.upper()}:" + "".join(out)
```

Here's an explanation of the changes:

* I added a check to see if we're processing the last va
lue in the `values` list using `enumerate`.
* If it's the last value, I calculate the percentage by
multiplying the value by 100 and converting it to an int
eger.
* I use the `:03d` format specifier to pad the percentag
e with leading zeros, ensuring it's always 4 characters
wide (e.g., "100%").
* I append the percentage string to the `out` list, whic
h will be joined with the rest of the bar chart represen
tation.
Here's an explanation of the changes:

* I added a check to see if we're processing the last va
lue in the `values` list using `enumerate`.
* If it's the last value, I calculate the percentage by
multiplying the value by 100 and converting it to an int
eger.
* I use the `:03d` format specifier to pad the percentag
e with leading zeros, ensuring it's always 4 characters
wide (e.g., "100%").
* I append the percentage string to the `out` list, whic
h will be joined with the rest of the bar chart represen
tation.

Example usage:
```python
values = [0.2, 0.5, 0.8]
metric = "accuracy"
print(plot_bar_chart(values, metric))
```
Output:
```
ACCURACY:■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
```

</details>

Some notes:
1. code is generally correct
2. padding is done with zeroes, while 0 should be good
3. if we run it, we see that we don't reset the fb/bg attributes after the chart.

https://github.com/okuvshynov/thor/commit/b52f67a419c7d83f8323614d020f802af5b9ac12

### 10. Multiple charts

After using it for a day or so, here's the observation - if it is rotating, it is way too distracting. Sometimes I don't need it and it's ok to just hide it. At the same time, I'd rather see 2-3 short charts at the same time - we should have enough space.

Let's do the following:
1. allow multiple charts on the same screen. Rather than using path in the URL use URL params to request multiple metrics (e.g. gpu,rss,wired)
2. try changing colors to keep default green background
3. get 1 character titles.

I tagged wrong bot here, but as that bot was turned off it was directed to mistral large anyway.

```
:'<,'>QQ -ns @llama rather than picking metric based on path, expect some parameters which would allow multiple metrics to be processed. call plot_bar_chart for each and concat
```

<details>
<summary>Mistral:</summary>
13:42 You: @mistral Here's a code snippet:

+-- 16 lines: ...----------------------------------------------------------

@llama rather than picking metric based on path, expect some parameters whi
ch would allow multiple metrics to be processed. call plot_bar_chart for ea
ch and concat
13:42 mistral:  Certainly! To modify the `PowerMetricsHandler` to handle mu
ltiple metrics based on query parameters, you can parse the query parameter
s from the URL and process each metric accordingly. Here's how you can do i
t:

1. Parse the query parameters to get the list of metrics.
2. Process each metric and generate the corresponding bar chart.
3. Concatenate the results and send them as the response.

Here's the updated code:

```python
from http.server import BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs

# Assuming measurements and lock are defined elsewhere
measurements = {}
lock = None

def plot_bar_chart(data, metric):
    # Dummy implementation of plot_bar_chart
    return f"Bar chart for {metric}: {data}"

# HTTP request handler
class PowerMetricsHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed_path = urlparse(self.path)
        query_params = parse_qs(parsed_path.query)

        metrics = query_params.get('metric', [])
        if not metrics:
            self.send_response(400)
            self.end_headers()
            self.wfile.write(b"No metrics specified")
            return

        results = []
        for metric in metrics:
            if metric not in measurements:
                self.send_response(404)
                self.end_headers()
                self.wfile.write(f"Metric {metric} not found".encode())
                return
            with lock:
                data = measurements[metric][:]
            results.append(plot_bar_chart(data, metric))

        self.send_response(200)
        self.end_headers()
        self.wfile.write('
'.join(results).encode())

# Example usage
if __name__ == "__main__":
    from http.server import HTTPServer

    server_address = ('', 8000)
    httpd = HTTPServer(server_address, PowerMetricsHandler)
    print("Starting server on port 8000")
    httpd.serve_forever()
```

### Explanation:
1. **Parsing Query Parameters**:
   - `urlparse` and `parse_qs` from the `urllib.parse` module are used to p
arse the query parameters from the URL.
   - `query_params.get('metric', [])` retrieves the list of metrics from th
e query parameters.

2. **Processing Each Metric**:
   - The code iterates over each metric specified in the query parameters.
   - For each metric, it checks if the metric exists in the `measurements`
dictionary.
   - If the metric is found, it retrieves the data and generates the bar ch
art using `plot_bar_chart`.

3. **Concatenating Results**:
   - The results of each `plot_bar_chart` call are concatenated into a sing
le string with newline characters separating them.
   - The concatenated results are sent as the response.

This approach allows the handler to process multiple metrics specified in t
he query parameters and return the combined results.
</details>

We'll copy request handling part and make a few more modifications. We also need to change the way we issue queries. Let's just hardcode GPU, RSS and wired memory for now.

https://github.com/okuvshynov/thor/commit/1a014793b09d0131a69a64f7c9f56fd62b6ca418

11. non-AI changes

I've made several small changes without any AI help:
* https://github.com/okuvshynov/thor/commit/f0ca78336f5222abaa7ac43c939b7d79d774dffd
* https://github.com/okuvshynov/thor/commit/d15f12d3b055cba819de4f047bdb566cecf54bd2
* https://github.com/okuvshynov/thor/commit/8535037acf47be763322a1b652ee5f34ff9b0219
* https://github.com/okuvshynov/thor/commit/ab7c1c27475dd2a095df85d872acba6c348025c0

They were not hard and it would probably take me more time to explain what I want to achieve.

### 12. long poll

After using this tool for a few days it became clear that refreshing bar like this is not very flexible and occasionally confusing. We have two processes - reading metrics with interval I1 and querying for updates with interval I2. Instead, to make it more predictable we can make it like this:
1. We start long-polling and send current measurements in a request. 
2. As soon as the measurements on the service change (due to powermetrics update) we return new values
3. Once that happens, we set the tmux status bar area values.

**I'm making a pause in documenting everything in this level of details.**