# OverTheWire: Bandit — Writeup

Notes and commands for each level of [Bandit](https://overthewire.org/wargames/bandit/), OverTheWire's introductory Linux/security wargame. 34 levels, 0 through 33.

---

## Day 1

### Level 0
Connect over SSH: `ssh bandit0@bandit.labs.overthewire.org -p 2220`
Password for bandit0: `bandit0`

### Level 0 → 1
The password is in a file called `readme` in the home folder. Read it with `cat readme`.
Password for bandit1: `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

### Level 1 → 2
The file is named `-`, and `cat -` reads it as a flag. Use `cat ./-`, where `./` means "the file in this folder."
Password for bandit2: `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

### Level 2 → 3
The filename has spaces and starts with dashes. Use `./` plus quotes: `cat ./"--spaces in this filename--"`.
Password for bandit3: `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

### Level 3 → 4
The password is in a hidden file (its name starts with `.`) in `inhere`. `ls -la` shows hidden files.
Password for bandit4: `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

### Level 4 → 5
Only one file in `inhere` is human-readable. `file ./*` checks the type of every file, and you want the one that says "ASCII text".
Password for bandit5: `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

### Level 5 → 6
Looking for a file that's human-readable, 1033 bytes, and not executable:
```bash
find . -type f -size 1033c ! -executable
```
The `c` means bytes.
Password for bandit6: `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

### Level 6 → 7
The file is somewhere on the server, owned by user bandit7 and group bandit6, and 33 bytes:
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
`2>/dev/null` hides the "Permission denied" spam.
Password for bandit7: `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

### Level 7 → 8
The password is next to the word "millionth": `grep millionth data.txt`.
Password for bandit8: `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

### Level 8 → 9
The password is the only line that appears once:
```bash
sort data.txt | uniq -u
```
`sort` first is needed because `uniq` only compares lines that are next to each other.
Password for bandit9: `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

### Level 9 → 10
A binary file with a readable password after several `=` signs:
```bash
strings data.txt | grep "=="
```
Password for bandit10: `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

### Level 10 → 11
The file is base64-encoded: `base64 -d data.txt`.
Password for bandit11: `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

### Level 11 → 12
The letters are rotated 13 places (ROT13). `tr` swaps them back:
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```
Password for bandit12: `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

### Level 12 → 13
A hex dump of a file that's been compressed many times over.
1. Make a temp folder with `mktemp -d`, then copy `data.txt` into it.
2. Turn the dump back into a file: `xxd -r data.txt > data`.
3. Repeat: check it with `file`, rename with `mv` to the right extension, then unpack with `gunzip`, `bunzip2`, or `tar -xf`. Stop when `file` says ASCII text.
Password for bandit13: `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

---

## Day 2

### Level 13 → 14
No password this time. bandit13's home folder has bandit14's private SSH key (`sshkey.private`), and the key itself is the login credential. The server blocks SSH-ing to localhost, so:
```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
chmod 600 sshkey.private
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```
(`scp` uses a capital `-P` for the port; SSH refuses a private key that other users can read.)
Password for bandit14: `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`

### Level 14 → 15
Send the level 14 password to port 30000 on localhost. Connect with `nc localhost 30000` (or `telnet`), paste the password, press Enter.
One-shot version: `cat /etc/bandit_pass/bandit14 | nc localhost 30000`
Password for bandit15: `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

### Level 15 → 16
Same idea, but port 30001 speaks TLS, so plain `nc` won't work:
```bash
openssl s_client -connect localhost:30001
```
Paste the password, press Enter. Add `-quiet` if output goes weird after you paste.
Password for bandit16: `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`

### Level 16 → 17
Send the level 16 password to a port between 31000 and 32000, but you don't know which one:
```bash
nmap -p 31000-32000 localhost
```
Test each open port with `openssl s_client -quiet localhost:PORT`. Some don't speak TLS at all; of the ones that do, one just echoes back whatever you type (a decoy), and the real one checks your password and returns a private SSH key. Save the key, `chmod 600` it, then log in with `ssh -i keyfile bandit17@... -p 2220`.
Password for bandit17: *(none — logged in with the private key)*

### Level 17 → 18
Two files in the home folder, `passwords.old` and `passwords.new`. The password is the one line that changed:
```bash
diff passwords.old passwords.new
```
Output like `42c42` means line 42 changed; the `>` line (from `passwords.new`) is the password. Logging in then kicks you straight out, setting up level 18.
Password for bandit18: `OQxXZjELndr90zuhOTDYBEomI0SZITXI`

### Level 18 → 19
The password is in `readme` in the home folder. Someone edited `.bashrc` so logging in over SSH immediately logs you out. The fix is to skip the shell with `scp`, which never runs `.bashrc`:
```bash
scp -r -P 2220 bandit18@bandit.labs.overthewire.org:/home/bandit18 .
cat readme
```
Password for bandit19: `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

### Level 19 → 20
A setuid binary, `bandit20-do`, owned by bandit20, runs any command you give it with bandit20's permissions:
```bash
ls -l bandit20-do          # the s in -rws is the setuid bit
./bandit20-do whoami       # prints bandit20
./bandit20-do cat /etc/bandit_pass/bandit20
```
Password for bandit20: `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`

### Level 20 → 21
A setuid binary, `suconnect`, connects to a port you give it, reads one line, and compares it to the level 20 password — so you have to be the server. In one tmux window, start a listener and paste the password in once it connects; in a second window, run the binary:
```bash
nc -l PORT          # window 1
./suconnect PORT    # window 2
```
Password for bandit21: `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY`

### Level 21 → 22
A cron job (`/etc/cron.d/cronjob_bandit22`) runs a script every minute as bandit22, writing the password to a world-readable file in `/tmp`. Read the cron file, then the script, then `cat` the output file.
Password for bandit22: `RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz`

### Level 22 → 23
Similar cron job, but the script builds its output filename from a hash that includes `whoami`'s result. Reproduce the script's naming logic yourself, substituting `bandit23` for `whoami`, to predict the filename cron will use when it runs as bandit23.
Password for bandit23: `gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw`

### Level 23 → 24
A cron job runs every file in a specific folder as bandit24, then deletes it. Drop your own script into that folder; it reads the bandit24 password and writes it somewhere readable, since cron output isn't watched. Writing straight to `/tmp` sidesteps ownership issues a custom subfolder might have.
Password for bandit24: `hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv`

### Level 24 → 25
A setuid binary on a port expects both the current password and a 4-digit PIN, so you brute-force the PIN:
1. Generate all 10,000 combinations with nested loops, write to a file.
2. Read them with `while IFS= read -r x; do echo "$x"; done < output.txt` (not `for x in $(cat file)`, which breaks on whitespace).
3. Pipe the whole loop into one long-lived `nc` connection (pipe attached to the loop's `done`, not inside the loop body).
4. The server closes the connection once it finds the right guess, which kills `nc` partway through — check the tail of the captured output for where it succeeded.
Password for bandit25: `SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P`

### Level 25 → 26
Logging in runs a restricted shell script (`/etc/passwd` points the shell to a custom script, not `/bin/bash`) that pages a text file with `more` and exits. Shrinking the terminal height forces `more` to pause instead of exiting instantly. From the paused pager, `v` opens the file in `vi`, and `vi`'s command mode can switch to and read an entirely different file — including the password file.
Password for bandit26: `jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ`

### Level 26 → 27
Still inside that same restricted-shell/`vi` setup: trying `:!command` to run shell commands just re-triggers the restricted script, because `vi`'s `!` runs through `$SHELL`, which still points there. Overriding it fixes this:
```
:set shell=/bin/bash
:!whoami
```
From there, exploring the home directory turns up a setuid binary that escalates to the next user, same pattern as level 19 → 20.
Password for bandit27: `STJLJBRRphMxKB392CT4iOr5CbzPU9ER`

### Level 27 → 28
Clone a git repo over SSH:
```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```
The password is right in the repo's README.
Password for bandit28: `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

### Level 28 → 29
The README shows a placeholder, not the real password. `git log -p` shows the full commit history with diffs — the real password was present in an earlier commit before being "redacted" in a later one.
Password for bandit29: `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

### Level 29 → 30
The default branch doesn't have it. `git branch -a` / `git log --all` reveal other branches that exist on the remote but aren't checked out locally. Switching to one (`git switch <branch>`, which auto-creates a local tracking branch from `origin/<branch>`) exposes a file with the password.
Password for bandit30: `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

### Level 30 → 31
No useful commits, branches, or `.gitignore` entries. The password is stored as a **git tag** pointing directly at a raw blob object (not a commit), which never shows up in `git log`:
```bash
git tag                 # lists all tags, including ones log won't show
git show <tagname>       # or: git cat-file -p <tagname>
```
Password for bandit31: `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`

### Level 31 → 32
The README says the task is to push a specific file to the remote repo. Checking `.gitignore` shows `*.txt` is ignored by default — removing that restriction (or working around it) and pushing the expected file to the remote gets the next password back.
Password for bandit32: `pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`

### Level 32 → 33
A restricted shell uppercases all typed input before executing it, so normal lowercase commands fail (`ls` becomes `LS`, which doesn't exist). The special shell parameter `$0` holds the shell's own invocation path (e.g. `sh`) and is never subject to the uppercase filter, since it contains no letters to transform — typing `$0` alone expands to a lowercase command and spawns a real, unrestricted shell.
Password for bandit33: `u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM`

### Level 33
Final level. Logging in confirms the wargame is complete.

---

## Things this taught me, overall
- Basic file discovery and text processing: `find`, `grep`, `sort`/`uniq`, `strings`, `base64`, `tr`, hex/compression unwrapping.
- Networking tools: `nc`, `telnet`, `openssl s_client`, `nmap`, and the difference between a one-shot connection and a long-lived piped one.
- Privilege boundaries: setuid binaries, cron jobs running as other users, and how output from an unattended process has to land somewhere readable.
- Restricted/non-standard shells, and how pagers, editors, and shell special parameters (`$0`) can be used to escape them.
- Git internals beyond the working directory: commit history, branches not checked out by default, and tags pointing at raw objects outside the commit graph.
