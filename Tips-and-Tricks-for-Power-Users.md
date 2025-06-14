## Tips and Tricks for Power Users

Starship is already incredibly powerful out-of-the-box, but a few tips and tricks can elevate your prompt experience even further, boosting your productivity and making your terminal a more efficient workspace.

### 1. Master Your `starship.toml`

Your `starship.toml` is the heart of your Starship configuration. Becoming proficient with it is key to unlocking Starship's full potential.

* **Comment Liberally:** Use `#` to add comments explaining your choices. This helps you (and others) understand your configuration later.
* **Logical Grouping:** Group related module configurations together. For instance, put all Git-related settings (`[git_branch]`, `[git_status]`) next to each other.
* **Use Palettes:** Define custom color palettes at the top of your `starship.toml` using `[palettes.<name>]`. This centralizes your color definitions, making it easy to change your entire theme by modifying a few lines.
    ```toml
    [palettes.my_theme]
    accent_green = "#A7CC33"
    prompt_blue = "#61AFEF"

    [git_branch]
    style = "bold accent_green"
    ```
* **Experiment with `format` Strings:** Don't be afraid to try different combinations of `$placeholder` variables, fixed text, and styling within module `format` strings.
    * **Conditional Formatting:** Some placeholders only appear if their value exists (e.g., `$virtualenv` in `[python]`).
    * **Literal Text:** Wrap literal text in quotes or use escape characters for special symbols.

### 2. Leverage Unicode and Nerd Fonts Effectively

Nerd Fonts are what give Starship its visual flair. Maximize their impact:

* **Choose a Good Font:** MesloLGS NF, FiraCode Nerd Font, and DroidSansMono Nerd Font are popular and well-supported choices. Ensure your terminal emulator is configured to use it.
* **Browse Glyphs:** Use a Nerd Font cheat sheet (e.g., [[nerdfonts.com/cheat-sheet](https://www.nerdfonts.com/cheat-sheet)](https://www.nerdfonts.com/cheat-sheet)) to find the perfect icon for each module. Copy and paste the actual glyph into your `symbol` setting.
* **Powerline Separators:** For a Powerlevel10k-like segmented look, use powerline characters like `\ue0b0` (right arrow) and `\ue0b2` (left arrow) between modules. The trick is to match the foreground color of the separator to the background color of the *next* module, and the background color of the separator to the background color of the *current* module. This often requires careful color planning.

### 3. Optimize for Performance

A slow prompt is a frustrating prompt.

* **Disable Unused Modules:** If you don't use a specific language or tool, disable its module by adding `disabled = true` within its section in `starship.toml`. This is the quickest win for speed.
* **Adjust Timeouts:**
    * `scan_timeout`: Controls how long Starship waits for file system operations (like checking `package.json`). Increase if you have slow disks or network file systems, but keep it as low as possible.
    * `command_timeout`: Controls how long Starship waits for external commands (like `git` or language version managers). Adjust as needed, but be aware of the trade-off with responsiveness.
* **Use `starship timings`:** This command is your best friend for profiling performance. It will show you exactly how long each module takes to render, helping you identify and optimize bottlenecks.
    ```bash
    starship timings
    ```
* **`transient_prompt`:** While not directly a performance boost, enabling `transient_prompt` makes your prompt lighter *after* a command executes, reducing visual clutter and potentially perceived latency on subsequent prompts.

### 4. Smart Contextual Display

Make your prompt smarter by only showing information when it's truly relevant.

* **`detect_files`, `detect_extensions`, `detect_folders`:** Many language modules (e.g., `[python]`, `[nodejs]`) can be configured to only appear when specific files, extensions, or folders are detected in the current directory or its parents. This prevents language versions from showing up in non-project folders.
    ```toml
    [python]
    detect_files = ["requirements.txt", "pyproject.toml"]
    detect_extensions = ["py"]
    ```
* **`when` Condition for Custom Modules:** For custom modules, the `when` field allows you to run a shell command and only display the module if the command exits successfully (status code 0).
    ```toml
    [custom.my_tool_status]
    command = "which my-cli-tool > /dev/null" # Only show if tool is in PATH
    format = "[󰤨 my-tool is installed]($style)"
    style = "bold green"
    ```
* **Hide Empty Modules:** By default, Starship automatically hides modules that have no relevant information to display (e.g., `git_branch` when not in a Git repo). Trust this behavior.

### 5. Leverage Custom Modules

The `[custom.<name>]` module is a sandbox for displaying almost anything.

* **System Status:** Show CPU load, memory usage, network status, or even a simple "coffee break?" message based on time.
* **Application Status:** Indicate if a specific application (e.g., Docker Desktop, a local server) is running.
* **Project-Specific Information:** Display data from a project's `.env` file, the current project version, or a reminder about a specific task.
* **Quick Shortcuts:** Create a custom module that shows a symbol if a certain alias or function is available.

### 6. Effective Troubleshooting

When things don't look right:

* **Check Your Terminal Font:** Is your terminal emulator actually using the Nerd Font you installed? This is the most common reason for broken characters.
* **`starship explain`:** This command is invaluable. It will print your entire parsed `starship.toml` configuration, showing you exactly what Starship is interpreting. Look for syntax errors, typos, or unexpected overrides.
* **`starship init <shell>`:** Ensure the `eval "$(starship init <shell>)"` line is correctly placed in your shell's config file (e.g., `.bashrc`, `.zshrc`) and that it's being sourced.
* **Simplify to Debug:** If you have a complex configuration, comment out large sections (or temporarily use a very minimal `starship.toml`) to isolate the problematic module or setting.
* **Check Starship Documentation:** The official Starship documentation ([https://starship.rs/](https://starship.rs/)) is comprehensive and always up-to-date. It's the ultimate reference for module options and advanced features.

By incorporating these tips and tricks, you can fine-tune your Starship prompt to be a truly personalized and highly effective part of your command-line workflow.