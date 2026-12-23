# AGENTS — SigmaOS-theme-generic

Generic SigmaOS desktop theme.

Automated agents working on this component must:
- Keep theme files compatible with Hyprland and Waybar.
- Maintain neutral, professional design aesthetic.
- Keep all documentation SigmaOS-native.
- Keep `COMPONENT.toml`, `README.md` (`## See Also`), and `tools-sigmaos.sh` up to date.

## Build & Test

```sh
# Test theme application
cp -r usr/share/sigmaos/themes/generic /tmp/test-theme
sigmaos-theme apply generic
```

## Rules

- GPL-3.0-or-later license.
- Theme must be accessible (WCAG AA contrast ratios).
- Component manifest: `COMPONENT.toml`.

## Repository Skill

- Read `.agents/skills/sigmaos-theme-generic-maintenance/SKILL.md` before changing code, tests, manifests, or documentation.
- Also load `~/.agents/skills/sigmaos-universal-component-maintenance/SKILL.md` (universal rules for all SigmaOS repos).
- Also load `~/.agents/skills/sigmaos-desktop-gui-maintenance/SKILL.md` (domain-specific rules).
- Also load `.agents/skills/sigmaos-debian-mint-parity/SKILL.md`, `.agents/skills/sigmaos-testing-and-verification/SKILL.md`, and `.agents/skills/sigmaos-docs-wiki-and-security/SKILL.md`.
