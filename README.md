# aurwarden

A [paru](https://github.com/Morganamilo/paru) frontend for Arch Linux that lets Claude review AUR
packages for malware **before** they are built. [Deutsche Fassung](README.de.md)

- **AUR packages:** PKGBUILD, `.install` scripts, patches and helper files are checked by a local
  pattern scan and by Claude. On updates, Claude also gets the diff since your last approval.
- **chaotic-aur:** prebuilt packages are unpacked and reviewed: `.INSTALL`, pacman hooks, setuid files,
  scripts, file list and build recipe. If the result is not clean, you decide whether to install or
  skip the package. The rest of the upgrade continues.
- **Arch news:** before a system upgrade, new items are checked against your installed packages. You
  get concrete steps if something has to be done.

aurwarden is not affiliated with Arch Linux, paru, Chaotic-AUR or Anthropic.

## Usage

```
aurwarden                      full system upgrade (-Syu)
aurwarden -S <pkg>             like paru -S, with review
aurwarden search <term>        search the AUR, install the selection after review
aurwarden review <pkg>         review only
aurwarden chaotic <pkg>        review a chaotic-aur package
aurwarden chaotic --installed  review installed chaotic-aur packages
aurwarden news [--all]         evaluate Arch news
aurwarden forget <pkg>         delete a stored approval
```

Results are `SAFE`, `SUSPICIOUS`, `DANGEROUS` or `NOT REVIEWED`. `SAFE` continues without asking, unless
the pattern scan has a serious hit. Everything else needs your confirmation. For `DANGEROUS` you have to
type the package name.

## Requirements

- paru, git, Python, zenity
- [Claude Code](https://code.claude.com/docs), signed in with your own account (`claude auth login`).
  Reviews count towards the usage of that account.
- optional: fzf for `aurwarden search`

A long-lived token from `claude setup-token` can be stored in `~/.config/aurwarden/oauth-token`
(`chmod 600`). It is only passed to the `claude` process, not to paru or makepkg.

## Privacy

aurwarden sends the following to Claude:

- package files, AUR metadata and commit logs of the packages under review
- for news items: kernel version, repo names and the **full list of your installed packages**

It also contacts aur.archlinux.org, archlinux.org, gitlab.com and the chaotic-aur mirrors.

## Limits

- **A review is no guarantee.** Claude can miss malware or be wrong. Look at the findings yourself.
- The build files are reviewed, not the downloaded upstream source code. Compiled code in binary
  packages cannot be reviewed.
- Package files are untrusted input. Claude runs without tools, and the files are marked as data, but
  manipulation of the verdict (prompt injection) cannot be ruled out.
- Packages installed from local files (`-U`) or local build directories (`-B`) are not covered.
- Updates started with pacman, paru or a graphical tool directly bypass aurwarden.
- Skipping a package can hold back other packages that depend on it. aurwarden lists them.

## Configuration

| Variable | Meaning |
|---|---|
| `AURWARDEN_MODEL` | Claude model, default: the CLI's own default |
| `AURWARDEN_CONFIRM=always` | ask even if the result is `SAFE` |
| `AURWARDEN_LANG` | `en` or `de`, default: system locale |
| `AURWARDEN_DRYRUN=1` | review, but only print the paru command |

Approvals and reports are stored in `~/.local/share/aurwarden`.

## Tests

```
python3 -m unittest discover tests
```

The tests use the real pacman with a fake package database. They need neither root nor network.

## License

[MIT](LICENSE). Large parts of this program were written with Claude.
