# aurwarden

![aurwarden: packages pass a scanning gate, safe ones continue, a dangerous one is thrown out](assets/banner.png)

A [paru](https://github.com/Morganamilo/paru) frontend for Arch Linux that lets Claude review AUR
packages for malware **before** they are built. [Deutsche Fassung](README.de.md)

- **AUR packages:** PKGBUILD, `.install` scripts, patches and helper files are checked by a local
  pattern scan and by Claude. On updates, Claude also gets the diff since your last approval.
- **Arch news:** before a system upgrade, new items are checked against your installed packages. You
  get concrete steps if something has to be done.

aurwarden is not affiliated with Arch Linux, paru or Anthropic.

## Usage

```
aurwarden                      full system upgrade (-Syu)
aurwarden -S <pkg>             like paru -S, with review
aurwarden search <term>        search the AUR, install the selection after review
aurwarden review <pkg>         review only
aurwarden news [--all]         evaluate Arch news
aurwarden forget <pkg>         delete a stored approval
```

Results are `SAFE`, `SUSPICIOUS`, `DANGEROUS` or `NOT REVIEWED`. `SAFE` continues without asking, unless
the pattern scan has a serious hit. Everything else needs your confirmation. For `DANGEROUS` you have to
type the package name.

If you reject a package during a system upgrade, it is skipped, together with packages that cannot be
built without it. The upgrade continues with the rest. Ctrl+C aborts everything. `aurwarden -S <pkg>`
stops if a package is rejected.

## Requirements

- paru, git, Python
- [Claude Code](https://code.claude.com/docs), signed in with your own account (`claude auth login`).
  Reviews count towards the usage of that account.
- optional: fzf for `aurwarden search`

A long-lived token from `claude setup-token` can be stored in `~/.config/aurwarden/oauth-token`
(`chmod 600`). It is only passed to the `claude` process, not to paru or makepkg.

## Privacy

aurwarden sends the following to Claude:

- package files, AUR metadata and commit logs of the packages under review
- for news items: kernel version, repo names and the **full list of your installed packages**

It also contacts aur.archlinux.org and archlinux.org (news).

## Limits

- **A review is no guarantee.** Claude can miss malware or be wrong. Look at the findings yourself.
- The build files are reviewed, not the downloaded upstream source code.
- Package files are untrusted input. Claude runs without tools, and the files are marked as data, but
  manipulation of the verdict (prompt injection) cannot be ruled out.
- Packages installed from local files (`-U`) or local build directories (`-B`) are not covered.
- Updates started with pacman, paru or a graphical tool directly bypass aurwarden.
- Prebuilt packages from binary repos are not reviewed. This includes third-party repos such as chaotic-aur.
  Support for chaotic-aur was removed in 1.6.0.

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

The tests use fake `paru` and `claude` commands. They need neither root nor network.

## License

[MIT](LICENSE). Large parts of this program were written with Claude.
