A focused Neovim frontend built with GPUI. This is an early development release.

## Changes in 0.0.15

- Bundled Neovim 0.13.0, which adds multicursor editing, `vim.async`, a redesigned command-line window and easier `:connect`. [Neovim 0.13 release notes](https://neovim.io/news/release-0.13/)
- Neovim 0.13 changes some defaults: `Q` now adds cursors instead of replaying the last recorded macro, and opening a directory shows the new built-in directory browser instead of netrw. Neovim's [breaking changes](https://neovim.io/doc/user/news-0.13/) show how to restore the old `Q` mapping.
- Updated the development toolchain to Rust 1.101.0 and refreshed the Rust dependencies.

## Install

Requires an Apple Silicon Mac running macOS 13 or newer. Install with `brew install --cask z0mbix/tap/zvim`, or quit all existing zvim instances, download the macos-arm64 archive, and replace `/Applications/zvim.app`. Reopen zvim to use the new application host. Use Settings → General → Command-line launcher to install the optional CLI. Keep the chosen bin directory on your shell's PATH.

The bundled Neovim loads your existing Neovim configuration. zvim includes the Ghostty engine and its resources. `SHA256SUMS.txt` contains the archive checksum.

## Known limitations

The terminal remains experimental. Shell input IME support and interactive Wayland testing remain open. Remember terminal layouts restores pane geometry and shell directories by starting fresh shells. GitHub Actions builds and tests Linux x86_64, and the public release archive targets Apple Silicon Macs.

The macOS application uses ad-hoc signing. If macOS quarantines a manually installed copy, use `xattr -dr com.apple.quarantine /Applications/zvim.app` after verifying the archive checksum.
