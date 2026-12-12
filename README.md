<div align="center">
  <img src="images/icon.png" width="128" height="auto">

  # Orca Theme

  Yet another dark VSCode theme.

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
