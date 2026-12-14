# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal dotfiles repository for macOS development environment. Manages configuration for Neovim, Zsh, Tmux, and Karabiner.

## Repository Structure

- `nvim/` - Neovim configuration (Lua-based)
  - `init.lua` - Entry point, loads modules and sets up lazy.nvim
  - `lua/packages.lua` - Plugin definitions using lazy.nvim
  - `lua/lsp.lua` - Language Server Protocol setup (`vim.lsp.enable`)
  - `lua/keymap.lua` - All keybindings organized by category
  - `lua/ai_terminal.lua` - Terminal management for Claude Code integration
  - `lua/options.lua` - Editor settings
- `karabiner/` - Keyboard customization for macOS
- `.zshrc` - Shell configuration with AI-powered git commit (`gcm`)
- `.tmux.conf` - Tmux with vim keybindings, prefix: `C-space`
- `.gitconfig` - Git config with aliases (st, co, br, ci, graph)

## Neovim Architecture

**Plugin Manager:** lazy.nvim with lockfile (`lazy-lock.json`)

**Key Subsystems:**
- LSP: no Mason; servers come from Homebrew (lua_ls, ts_ls, expert) or per-Ruby gem (ruby-lsp); nvim-lspconfig provides configs
- Completion: blink.cmp with friendly-snippets
- Formatting: Conform.nvim (Prettier for web filetypes, LSP fallback otherwise)
- Fuzzy Finding: fzf-lua for all search operations

**Leader Key:** Space

**Keymap Categories:**
- `<leader>l*` - LSP operations (hover, definition, references, rename, format)
- `<leader>f*` - File operations (find files, recent files)
- `<leader>s*` - Search (grep, buffer lines)
- `<leader>g*` - Git (status, log, blame, diff)
- `<leader>t*` - Testing (vim-test)
- `<leader>m*` - Terminal (Claude Code, shell)
- `<leader>p*` - File tree (nvim-tree)
- `<leader>x*` - Diagnostics (Trouble)

## Prerequisites

```bash
# Required for fzf-lua
brew install fzf fd rg bat delta

# Language servers and formatter
brew install lua-language-server typescript-language-server expert prettierd
gem install ruby-lsp   # per asdf Ruby version

# Font
brew tap homebrew/cask-fonts
brew install --cask font-sauce-code-pro-nerd-font

# AI commit messages (for gcm function)
# Requires Claude Code CLI: https://docs.anthropic.com/en/docs/claude-code
```

## Tmux Keybindings (prefix: C-space)

- `v` - Vertical split (current path)
- `s` - Horizontal split (current path)
- `h/j/k/l` - Pane navigation
- `H/J/K/L` - Pane resize
- `r` - Reload config

## Shell Commands

- `gcm` - AI-powered git commit message generator using Claude Code CLI
