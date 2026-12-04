A focused Neovim frontend built with GPUI. This is an early development release.

## Changes in 0.0.14

- Standardised the product name as `zvim` throughout menus, windows, About and Settings, CLI output, documentation, and release metadata.
- Renamed the macOS bundle to `zvim.app` and updated the Homebrew cask and development installers to match.
- Kept the existing application identifier and settings location so preferences and saved layouts survive upgrades. Existing `ZvimTerminal` / `ZvimProject` commands and uppercase environment variables remain compatible.
- The CLI installer recognises launchers written by earlier releases. If you use a case-sensitive filesystem, reinstall the launcher from Settings after upgrading to refresh its application path.

## Install

Requires an Apple Silicon Mac running macOS 13 or newer. Install with `brew install --cask z0mbix/tap/zvim`, or quit all existing zvim instances, download the macos-arm64 archive, and replace `/Applications/zvim.app`. Reopen zvim to use the new application host. Use Settings → General → Command-line launcher to install the optional CLI. Keep the chosen bin directory on your shell's PATH.

The bundled Neovim loads your existing Neovim configuration. zvim includes the Ghostty engine and its resources. `SHA256SUMS.txt` contains the archive checksum.

## Known limitations

The terminal remains experimental. Shell input IME support and interactive Wayland testing remain open. Remember terminal layouts restores pane geometry and shell directories by starting fresh shells. GitHub Actions builds and tests Linux x86_64, and the public release archive targets Apple Silicon Macs.

The macOS application uses ad-hoc signing. If macOS quarantines a manually installed copy, use `xattr -dr com.apple.quarantine /Applications/zvim.app` after verifying the archive checksum.
