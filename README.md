# plasma-panel-webview

Live interactive WebEngineView embedded directly in your KDE Plasma 6 panel.

- **Inline web page** always visible in the panel
- **Click 🌐** to open a full popup (interactive, scrollable)
- **Right-click** for menu (Refresh, Configure)
- **Auto-refresh** at configurable intervals

## Install

```bash
kpackagetool6 -t Plasma/Applet -i org.kde.inlinehtmlview/
```

Requires `qt6-webengine` (`kdePackages.qtwebengine` on NixOS).

## Configure

Right-click the widget → **Configure…** to set:

| Setting | Default |
|---|---|
| Target URL | `https://reddit.com` |
| Widget width | 400px |
| Auto-refresh | 0 (off) |

## Development

```bash
# Reload after changes
./reload-plasmoid.sh

# Test standalone
./reload-plasmoid.sh --preview
```

## License

GPL-3.0
