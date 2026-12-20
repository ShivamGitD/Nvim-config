# Manjaro System Dependencies for This Neovim Config

1. **Core CLI & Search Tools:**
   ```bash
   sudo pacman -S --needed neovim git ripgrep fd fzf unzip curl base-devel
   ```

2. **Language Runtimes & System Linters/Formatters (for Mason, `conform.nvim`, and `nvim-lint`):**
   ```bash
   sudo pacman -S --needed python python-pip rustup taplo-cli shellcheck
   ```
   *(Optional Rust companions: `sudo pacman -S --needed bacon mold`)*
   *(Node.js via `nvm` is also required for `vtsls`, `biome`, `prettierd`, `tailwindcss`, and `svelte-language-server`.)*

3. **Offline Docs (Zeal):**
   ```bash
   sudo pacman -S --needed zeal
   ```