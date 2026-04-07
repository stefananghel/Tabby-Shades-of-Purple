# Tabby Shades of Purple

An unofficial [Tabby](https://tabby.sh/) terminal theme inspired by the original Shades of Purple look from VS Code.

Original Shades of Purple for VS Code was created by Ahmad Awais ⚡  
[ahmadawais.com](https://ahmadawais.com)

This repo adapts that terminal palette for Tabby.

## Files

- [`themes/shades-of-purple.tabby.yaml`](themes/shades-of-purple.tabby.yaml) contains the reusable Tabby color scheme object.
- [`snippets/config.example.yaml`](snippets/config.example.yaml) contains a ready-to-paste example for `config.yaml`.

## Install

1. Open your Tabby config file.
   On macOS, it is usually `~/Library/Application Support/tabby/config.yaml`.
2. Add the theme from [`themes/shades-of-purple.tabby.yaml`](themes/shades-of-purple.tabby.yaml) to `terminal.customColorSchemes`.
3. Set it as your active theme by either:
   - selecting `Shades of Purple` in Tabby settings, or
   - copying the same theme block into `terminal.colorScheme`
4. If you want a ready-made example, use [`snippets/config.example.yaml`](snippets/config.example.yaml) and merge it with your existing config.
5. Restart Tabby if the new colors do not appear immediately.

## Notes

- This is a Tabby adaptation, not the official VS Code theme.
- Credit for the original Shades of Purple design and palette goes to Ahmad Awais ⚡.
