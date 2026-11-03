# Logger.configure()

The <mark style="color:orange;">`Logger.configure()`</mark> method is the first step in any Filelogr setup.

***

### Overview

Configures the logger and must be called before you use Filelogr.

If you skip this step, Filelogr does not know where to save logs, so logging fails. If the log directory does not exist, `Logger.configure()` creates it.

### Example code

```python
from filelogr import Logger

Logger.configure(data_dir="logs", log_file="app.log")
```

```python
from filelogr import Logger

Logger.configure(data_dir="logs", log_file="app.log", no_console=False, default_tag="INFO")
```

***

### Arguments

<table><thead><tr><th width="125" align="center">Argument</th><th width="124" align="center">Expects</th><th width="311" align="center">Description</th><th width="119" align="center">Required?</th></tr></thead><tbody><tr><td align="center"><mark style="color:cyan;"><strong><code>data_dir</code></strong></mark></td><td align="center">A string</td><td align="center">The directory path for the log file. This value is required.</td><td align="center">Yes</td></tr><tr><td align="center"><mark style="color:cyan;"><strong><code>log_file</code></strong></mark></td><td align="center">A string</td><td align="center">The log file name. It cannot be an absolute path. Use a relative path instead, such as <code>app.log</code>.</td><td align="center">Yes</td></tr><tr><td align="center"><mark style="color:cyan;"><strong><code>no_console</code></strong></mark></td><td align="center">A boolean</td><td align="center">Sets the default behavior of <a href="logger.log_action.md"><mark style="color:orange;"><code>Logger.log_action()</code></mark></a>. If set to <code>True</code>, <mark style="color:orange;"><code>Logger.log_action()</code></mark> does not print to the console by default. If not passed, it defaults to <code>False</code>.</td><td align="center">No</td></tr><tr><td align="center"><mark style="color:cyan;"><strong><code>default_tag</code></strong></mark></td><td align="center">A string</td><td align="center">Sets the default tag that prefixes all log messages, such as <code>INFO</code> or <code>ERROR</code>. If <mark style="color:blue;"><code>None</code></mark>, no tag is added. If not passed, it defaults to <mark style="color:blue;"><code>None</code></mark>.</td><td align="center">No</td></tr></tbody></table>

### Raises

<mark style="color:orange;">`Logger.configure()`</mark> will raise a <mark style="color:pink;">`ValueError`</mark> if <mark style="color:cyan;background-color:$tint;">`data_dir`</mark> or <mark style="color:cyan;">`log_file`</mark> are missing, or if <mark style="color:cyan;">`log_file`</mark> is an absolute path.