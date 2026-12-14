<div align="center">
  <img src="images/icon.png" width="128" height="auto">

  # Orca Theme

  Yet another dark VSCode theme.

  [![Download](https://img.shields.io/badge/Download-3B82F6?style=for-the-badge&logo=github)](https://github.com/gtumedei/vscode-orca-theme/releases/tag/v1.0.0)
  [![VS Code Marketplace](https://img.shields.io/badge/VS_Code_Marketplace-d1d5db?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzMiIgaGVpZ2h0PSIzMiIgdmlld0JveD0iMCAwIDI1NiAyNTYiPjwhLS0gSWNvbiBmcm9tIHRoZVNWRyBDb2xvciBieSB0aGVzdmcub3JnIC0gaHR0cHM6Ly9naXRodWIuY29tL2dsaW5ja2VyL3RoZXN2Zy9ibG9iL21haW4vTElDRU5TRSAtLT48cGF0aCBmaWxsPSIjZjE1MTFiIiBkPSJNMTIxLjY2NiAxMjEuNjY2SDBWMGgxMjEuNjY2eiIvPjxwYXRoIGZpbGw9IiM4MGNjMjgiIGQ9Ik0yNTYgMTIxLjY2NkgxMzQuMzM1VjBIMjU2eiIvPjxwYXRoIGZpbGw9IiMwMGFkZWYiIGQ9Ik0xMjEuNjYzIDI1Ni4wMDJIMFYxMzQuMzM2aDEyMS42NjN6Ii8+PHBhdGggZmlsbD0iI2ZiYmMwOSIgZD0iTTI1NiAyNTYuMDAySDEzNC4zMzVWMTM0LjMzNkgyNTZ6Ii8+PC9zdmc+)](https://marketplace.visualstudio.com/items?itemName=gtumedei.orca-theme)
  [![Open VSX](https://img.shields.io/badge/Open_VSX-d1d5db?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzMiIgaGVpZ2h0PSIzMiIgdmlld0JveD0iMCAwIDI0IDI0Ij48IS0tIEljb24gZnJvbSB0aGVTVkcgQ29sb3IgYnkgdGhlc3ZnLm9yZyAtIGh0dHBzOi8vZ2l0aHViLmNvbS9nbGluY2tlci90aGVzdmcvYmxvYi9tYWluL0xJQ0VOU0UgLS0+PHBhdGggZmlsbD0iIzhiMWZkNiIgZD0iTTMuMTIgMGg4Ljg2bDQuNDIxIDcuNjY3SDcuNTZabTMuODkyIDguNjg1aDguODZsLTQuNDIgNy42NDhoLTguODZabTkuOTc2IDBsNC40MiA3LjY0OEwxNi45ODggMjRsLTQuNDItNy42NjdaIi8+PC9zdmc+)](https://open-vsx.org/extension/gtumedei/orca-theme)

</div>
<br />

![Orca Theme preview](images/preview.png)

## Installation

### From the Marketplace

1. Open the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **Orca Theme**
3. Click **Install**

### From a VSIX

```bash
code --install-extension orca-theme-1.0.0.vsix
```

## Activation

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Run **Preferences: Color Theme**
3. Select **Orca Theme**

## Releasing

This project uses [release-please](https://github.com/googleapis/release-please) with [Conventional Commits](https://www.conventionalcommits.org/):

1. Commit changes with conventional messages (`feat:`, `fix:`, `chore:`, ...)
2. On push to `main`, release-please maintains a **Release PR** that bumps the version and updates the changelog
3. Merging that PR creates a git tag and GitHub Release, packages the `.vsix`, publishes it to the [VS Marketplace](https://marketplace.visualstudio.com/) and [Open VSX](https://open-vsx.org/), and attaches it to the release

## License

[MIT](LICENSE)
