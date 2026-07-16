# KFileD is a lightweight command-line tool for downloading repositories from GitHub, gitverse.ru, and sourcecraft.dev.

## Usage

### Required options
- `--name <repo>`: repository or project name
- One source flag: `-github`, `-gitverse`, or `-sourcecraft`
- One format flag: `-zip` or `-folder`

### Optional options
- `--user <username>`: required for gitverse/sourcecraft, optional for GitHub
- `--release <tag>`: only used for GitHub releases
- `--branch <branch>`: branch selection for all sources

## Sources

### github
- If `--user` is provided, KFileD downloads from that owner/repo.
- If `--user` is omitted, KFileD searches GitHub by repository name.
- `--release` downloads a GitHub release by tag.
- Without `--release`, it downloads the branch specified by `--branch`, or `main` by default.

### gitverse
- Requires `--user`.
- Ignores `--release`.
- Default branch: `main`.

### sourcecraft
- Requires `--user`.
- Ignores `--release`.
- Default branch: `master`.

## Examples
- `kfiled -github --name docker -zip`
- `kfiled -github --name zapret --release v72.12 --user bol-van -zip`
- `kfiled -gitverse --user nik --name myrepo --branch dev -folder`
- `kfiled -sourcecraft --user nik --name myrepo --branch master -zip`
