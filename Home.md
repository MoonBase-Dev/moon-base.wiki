
## Starship (Shell Prompt)

**Starship** is a fast, customizable, and cross-shell prompt that aims to provide a rich and informative command-line experience. It's designed to be minimal in appearance by default but highly configurable to display a wide range of contextual information.

### Overview

Unlike shell-specific prompts (like Powerlevel10k for Zsh), Starship is written in Rust and operates as a standalone binary, making it compatible with virtually any shell (Bash, Zsh, Fish, PowerShell, Cmd, Nushell, etc.). This cross-shell compatibility is one of its primary strengths, allowing users to maintain a consistent prompt appearance and functionality across different environments.

Starship focuses on performance, aiming to display prompt information quickly without noticeable lag. Its modular design allows users to enable or disable specific "modules" (e.g., Git status, programming language versions, directory information) based on their needs, keeping the prompt concise.

### Key Features

  * **Cross-Shell Compatibility:** Works with Bash, Zsh, Fish, PowerShell, Cmd, Nushell, and more.
  * **Speed:** Written in Rust for blazing-fast performance.
  * **Customization:** Highly configurable via a single `starship.toml` file. Users can control:
      * What information is displayed.
      * The order of modules.
      * Symbols and colors for each module.
      * The overall prompt format (single-line, multi-line, transient).
  * **Contextual Information:** Automatically detects and displays relevant information, such as:
      * Git repository status (branch, dirty state, stashed changes).
      * Programming language versions (Node.js, Python, Rust, Go, PHP, Java, Ruby, etc.).
      * Current directory and path truncation.
      * Command execution time.
      * Kubernetes context.
      * Cloud provider (AWS, GCP, Azure).
      * Package manager status.
  * **Nerd Font Support:** Leverages Nerd Fonts for rich icons and glyphs, enhancing visual appeal and information density.
  * **Minimal by Default:** Provides a clean and uncluttered prompt out-of-the-box, with additional modules enabled as needed.

### Configuration

Starship is configured through a `starship.toml` file, typically located at `~/.config/starship.toml` (on Linux/macOS) or within the appropriate configuration directory on other operating systems. This TOML file allows users to define:

  * **`format`**: The overall layout and order of modules in the prompt.
  * **Module-specific settings**: Each module (e.g., `[git_branch]`, `[directory]`, `[python]`) has its own section where users can customize its `symbol`, `style`, `format`, and other specific behaviors.
  * **`add_newline`**: Whether to add a newline before the prompt (for a multi-line prompt).
  * **`transient_prompt`**: Controls if the prompt becomes minimal after a command executes.
  * **`palette`**: Defines custom color palettes for consistent styling.

### Installation

Installation typically involves downloading the `starship` binary and adding an initialization line to your shell's configuration file (e.g., `.bashrc`, `.zshrc`, `config.fish`, `profile.ps1`).

**Example (for Bash):**

1.  **Install Starship:**
    ```bash
    curl -sS https://starship.rs/install.sh | sh
    ```
2.  **Add to your shell config:**
    ```bash
    # ~/.bashrc or ~/.zshrc
    eval "$(starship init bash)"
    # For Zsh: eval "$(starship init zsh)"
    # For Fish: starship init fish | source
    ```

### Comparison to Other Prompts

While many shell-specific prompts exist (e.g., Powerlevel10k for Zsh, Pure for Zsh, Bash-it for Bash), Starship's key differentiator is its cross-shell compatibility and Rust-based performance. This allows users to have a consistent and fast prompt experience regardless of their preferred shell.

-----

## Starship Configuration (`starship.toml`)

The primary way to customize the Starship shell prompt is through its configuration file, `starship.toml`. This file uses the [[TOML (Tom's Obvious, Minimal Language)](https://toml.io/en/)](https://toml.io/en/) format, which is designed to be easy to read and write.

### Location

The `starship.toml` file is typically located in your user's configuration directory:

  * **Linux/macOS:** `~/.config/starship.toml`
  * **Windows:** `C:\Users\<username>\AppData\Roaming\starship\starship.toml` (or `%APPDATA%\starship\starship.toml`)
  * **Custom:** The `STARSHIP_CONFIG` environment variable can be used to specify an alternative path.

### Structure of `starship.toml`

The configuration file is divided into sections, with a global section at the top and specific sections for each Starship module.

#### Global Settings

These settings apply to the overall prompt.

  * **`format`**: This is the most crucial setting. It defines the order and appearance of the modules in your prompt. You use placeholders like `$module_name` to include modules.
    ```toml
    # Example: Two-line prompt
    format = """\
    $username@$hostname $directory $git_branch$git_status
    $character
    """
    ```
  * **`add_newline`**: A boolean (`true`/`false`) that determines if a newline is added before the prompt. Setting this to `true` is common for multi-line prompts.
    ```toml
    add_newline = true
    ```
  * **`scan_timeout`**: How long Starship should wait for a module to execute (in milliseconds). Useful to prevent slow modules from blocking the prompt.
    ```toml
    scan_timeout = 30 # milliseconds
    ```
  * **`right_format`**: Similar to `format`, but for modules that should appear on the right side of the terminal.
  * **`transient_prompt`**: Controls if the prompt becomes minimal (e.g., hides directory, Git info) after a command executes, to keep the scrollback cleaner.
    ```toml
    transient_prompt = { success_symbol = "", error_symbol = "" } # Only show symbol
    # transient_prompt = "always" # Always show a minimal prompt
    ```
  * **`palette`**: Defines custom color names that can be referenced throughout the configuration. This helps maintain consistent theming.
    ```toml
    palette = "my_colors"

    [palettes.my_colors]
    my_green = "#00FF00"
    my_blue = "#0000FF"
    ```

#### Module-Specific Settings

Each Starship module has its own section, defined by square brackets (e.g., `[git_branch]`, `[directory]`, `[python]`). Within these sections, you can customize the module's behavior and appearance.

Common module settings include:

  * **`symbol`**: The icon or character displayed before the module's content. Requires a Nerd Font for many common icons.
    ```toml
    [git_branch]
    symbol = " " # Nerd Font icon for Git branch
    ```
  * **`style`**: The text style and color for the module (e.g., `bold green`, `blue`, `bold #FF0000`).
    ```toml
    [directory]
    style = "bold cyan"
    ```
  * **`format`**: Defines how the module's content is formatted. This can include placeholders specific to the module (e.g., `$branch` for `git_branch`, `$path` for `directory`).
    ```toml
    [git_status]
    format = "([$all_status$ahead_behind]($style))"
    ```
  * **`disabled`**: A boolean (`true`/`false`) to completely disable a module.
    ```toml
    [kubernetes]
    disabled = true # Don't show Kubernetes context
    ```
  * **Module-specific options**: Many modules have unique settings relevant to their functionality. For example:
      * `[directory]` has `truncation_length`, `truncate_to_repo`.
      * `[cmd_duration]` has `min_time`.
      * `[python]` has `pyenv_version_name`.

### Example `starship.toml` Snippet

```toml
# ~/.config/starship.toml

# Overall prompt settings
add_newline = true
format = """\
$username@$hostname $directory$git_branch$git_status$python$nodejs$rust$golang$time
$character
"""
right_format = "$time" # Optional: display time on the right

# Define a custom color palette
[palettes.my_custom_colors]
prompt_green = "#6EE7B7"
prompt_red = "#FCA5A5"
prompt_blue = "#93C5FD"

# Character module (the prompt symbol)
[character]
success_symbol = "[➜](bold prompt_green)"
error_symbol = "[✗](bold prompt_red)"
vimcmd_symbol = "[V](bold prompt_blue)"
format = "$symbol "

# Directory module
[directory]
truncation_length = 3
truncate_to_repo = true
style = "bold prompt_blue"
format = "[$path]($style)[$read_only]($read_only_style) "

# Git branch module
[git_branch]
symbol = " " # Nerd Font icon for Git branch
style = "bold prompt_green"
format = "[$symbol$branch]($style) "

# Git status module
[git_status]
conflicted = "🏳‍🌈"
ahead = "🏎️💨"
behind = "🐢"
diverged = "😵‍💫"
untracked = "📝"
stashed = "📦"
modified = "✍️"
staged = "✅"
renamed = "🔁"
deleted = "🗑️"
style = "bold prompt_green"
format = "([$all_status$ahead_behind]($style))"
```

### Advanced Configuration

Starship's documentation ([https://starship.rs/config/](https://starship.rs/config/)) provides a comprehensive guide to all available modules and their configuration options, including advanced topics like custom commands, environment variable handling, and more. Experimenting with different settings is key to creating a personalized and efficient prompt.

-----