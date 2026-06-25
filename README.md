# animejs-web-animation — a Claude skill

A Claude [skill](https://docs.claude.com/en/docs/claude-code/skills) for building
polished, performant, accessible website motion with **anime.js v4** (the modular
`animate()` / `createTimeline()` / `stagger()` API — not the legacy v3 `anime({})`
syntax).

It teaches Claude to pick the right anime.js module for the job, adapt vetted
motion recipes, and enforce the non-negotiables of web motion: respect
`prefers-reduced-motion`, animate only compositor-friendly properties, set the
resting state in CSS, and clean up instances.

## Repository layout

```
animejs-web-animation/            # the skill (this folder is what gets installed)
├── SKILL.md                      # entry point: frontmatter + guidance
├── references/
│   ├── animejs-v4-api.md         # v4 API signatures + doc URL map
│   └── motion-recipes.md         # ready-to-adapt website motion patterns
└── assets/
    └── starter.html              # no-build importmap + CDN demo page

animejs-web-animation.skill       # packaged (zip) form, for distribution/upload
```

## Install

### Claude Code

Copy (or symlink) the **`animejs-web-animation/`** folder into a skills directory
Claude Code scans. The folder name must match the `name` in `SKILL.md`.

- **Personal** (all your projects): `~/.claude/skills/animejs-web-animation/`
- **Project** (shared via the repo): `<project>/.claude/skills/animejs-web-animation/`

```bash
# personal install
cp -r animejs-web-animation ~/.claude/skills/

# or symlink so edits here stay live
ln -s "$(pwd)/animejs-web-animation" ~/.claude/skills/animejs-web-animation
```

Restart Claude Code (or start a new session) and confirm it appears with
`/skills`. Claude invokes it automatically when a task matches the
`description` in `SKILL.md`.

### Packaged `.skill`

`animejs-web-animation.skill` is a zip of the skill folder for environments that
accept an uploaded skill bundle. Rebuild it after editing the folder — see below.

## Develop

Edit files under `animejs-web-animation/`. When `SKILL.md`'s frontmatter or any
referenced file changes, repackage the bundle:

```powershell
# PowerShell (forward-slash, spec-compliant zip)
Add-Type -AssemblyName System.IO.Compression.FileSystem
$root = (Resolve-Path .).Path
$skill = Join-Path $root 'animejs-web-animation.skill'
Remove-Item -Force $skill -ErrorAction SilentlyContinue
$zip = [System.IO.Compression.ZipFile]::Open($skill,'Create')
Get-ChildItem -Recurse -File .\animejs-web-animation | ForEach-Object {
  $rel = $_.FullName.Substring($root.Length+1).Replace('\','/')
  [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip,$_.FullName,$rel) | Out-Null
}
$zip.Dispose()
```

```bash
# macOS / Linux
zip -r -X animejs-web-animation.skill animejs-web-animation
```

To preview the demo, open `animejs-web-animation/assets/starter.html` in a
browser — it loads anime.js v4 from a CDN via importmap, no build step.
