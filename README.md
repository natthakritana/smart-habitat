# Pastel Pet Paradise

A light VS Code color theme with soft pastel editor colors. Optional decorative UI effects are in `custom-ui.css` and require a CSS injection extension.

## Install the theme

1. Open this folder in VS Code.
2. Press `F5` to launch an Extension Development Host.
3. In the new window, run **Preferences: Color Theme** and choose **Pastel Pet Paradise**.
4. To package it for installation, install `vsce` and run `vsce package` from this folder.

## Optional UI decorations

The floating pets and click sparkles are not part of standard VS Code themes. To use them, install **Custom CSS and JS Loader**, then add the absolute file URI for `custom-ui.css` to `vscode_custom_css.imports` in your user settings. For example:

```json
"vscode_custom_css.imports": [
  "file:///D:/dev/user3104/custom-ui.css"
]
```

Run the extension's **Reload Custom CSS and JS** command and restart VS Code if requested. This extension changes VS Code's workbench files and may need to be reapplied after updates; use it only if you are comfortable with that tradeoff. The color theme itself works without it. Turn on reduced motion in your operating system to minimize animation.