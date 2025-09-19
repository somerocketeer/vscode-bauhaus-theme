# Bauhaus — VS Code Theme

Bauhaus is a dark theme using the Omarchy palette: warm coral/sand accents over cool slate surfaces.

## Install (local)
1) Build the VSIX:
```bash
npm i -g @vscode/vsce
vsce package
```
2) Install in VS Code:
```bash
code --install-extension mcw.bauhaus-0.1.0.vsix
```
3) Activate theme:
- Command Palette → "Color Theme" → "Bauhaus"

## Publish (later)
- Marketplace: `vsce publish`
- Open VSX: `ovsx publish --packagePath *.vsix`

## License
MIT
