# BashPE — The "Pro Enough" Guide to Bash Scripting

A friendly, practical guide to writing Bash scripts that handle spaces, fail loudly, clean up after themselves and pass ShellCheck, for students and new software engineers.

## Files in This Repository

- **[`pro-enough-bash-scripting-guide.md`](pro-enough-bash-scripting-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-bash-scripting-guide.html`](pro-enough-bash-scripting-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-bash-scripting-guide.pdf`](pro-enough-bash-scripting-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: Foundations** — Why script (and when to switch to Python), the 90-second history (Bourne shell, Bash, POSIX `sh`, dash, zsh and macOS's Bash 3.2), a quick shell recap, script anatomy (shebang, `chmod +x`, `PATH`), and `set -euo pipefail` with its real caveats and `IFS`.
2. **Part 2: The Core Language** — Variables and the environment, quoting (word splitting and globbing), command substitution and arithmetic, parameter expansion, arrays and associative arrays, `[[ ]]` vs `[ ]`, `if`/`case`, safe loops, functions, and exit codes with `&&`/`||`.
3. **Part 3: The Everyday Toolbelt** — Redirection and here-docs, pipes, `PIPESTATUS`, process substitution and subshells, argument parsing (`getopts` and long options), prompts, traps and `mktemp`, background jobs and `xargs -P`, `grep`/`sed`/`awk` and friends, `jq`/`yq`, `find -print0`, logging and colors, and safe config/`.env` loading.
4. **Part 4: Build a Real Tool** — `snapkeep`, a complete backup-and-rotate script built step by step: options, config, logging, `flock` locking, dry-run, atomic writes, traps, bats-core tests and a systemd timer.
5. **Part 5: Shipping Like a Pro** — Debugging with `bash -x`/`PS4` and ShellCheck, testing with bats-core, portability (POSIX, GNU vs BSD, Bash 3.2), security, scheduling (cron, systemd timers, launchd), style, and a "something broke" playbook.
6. **Appendix A:** The "Pro Enough" Bash Scripting Cheat Sheet, grouped by job.
7. **Appendix B:** A–Z Glossary.
8. **Appendix C:** Where to Learn More (books, docs, communities, video and practice).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-bash-scripting-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/BashPE/pro-enough-bash-scripting-guide.md
```

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
