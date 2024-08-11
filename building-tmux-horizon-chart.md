Let's test how would vimqq help us and build one line horizon chart for tmux terminal status bar.
Data collection part will be MacOS specific; let's focus on GPU load first, as this is something we use for the LLM inference.

I have no understanding of tmux extension building, but have quite some experience with horizon bar charts and getting metrics from Apple's `powermetrics`, so it's not exactly from scratch. 

The goal is to check how much local llama with vimqq can help in the case of 'building something new'.

Here's a sneak peak of both vimqq we'll be using and the chart of GPU utilization we are going to build.

See the chart in the bottom right corner as GPU is being used for warmup queries as we select context/type question.

https://github.com/user-attachments/assets/ab28df5c-01af-4678-ae60-c3a85a4a9a38

See that due to warmup we see the output of large llama70 model instantly.

### SetUp

* [vimqq](https://github.com/okuvshynov/vimqq/blob/main/doc/vimqq.txt#L62) with local model installed
* [tmux](https://github.com/tmux/tmux) installed

the result will be in github repo: https://github.com/okuvshynov/thor (**t**mux **hor**izon)

All was done on Apple M2 Ultra running llama 3.1 70B instruct quantized to 8 bits.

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
There's a problem with parsing, as we might discard something useful after </plist>. It is important to review the code we get from LLMs, that's why I don't like the idea of it typing directly in editor window - I'd rather copy/paste the parts I reviewed.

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

This looks good and easy. We also need to somehow tell tmux 
to redraw the statusbar and call our script to get new measurements.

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

second option seems suspicious, but let's check it out - didn't work. First option worked well.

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

