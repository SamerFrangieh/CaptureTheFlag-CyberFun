# OverTheWire: Bandit

[Bandit](https://overthewire.org/wargames/bandit/) is OverTheWire's introductory Linux and security wargame. I finished it, levels 0 to 33.

> [!NOTE]
> There are no passwords or solutions here, because working them out is the game. This page covers what I practiced and why it matters.

## What I practiced

| Area | Skills |
|:--|:--|
| Files and text | Searching by name, size, owner and type, then filtering, sorting and comparing text |
| Encoding | Recognizing base64, ROT13, hex dumps and nested compression |
| Remote access | SSH with passwords and keys, and copying files with `scp` |
| Networking | Talking to services with `nc` and `openssl s_client`, and finding them with `nmap` |
| Privileges | Setuid binaries, and cron jobs that run as another user |
| Scripting | Bash loops, pipes and automated guessing |
| Restricted shells | How pagers, editors and shell variables can break out of them |
| Git | Commit history, branches, tags, ignore rules and raw objects |

## What stuck with me

- **Deleting a secret from the latest commit doesn't remove it.** Git keeps the old version, so a leaked password has to be changed.
- **A program that runs as someone else is a door into their account.** That goes for setuid binaries and scheduled jobs alike.
- **A restricted shell is only as strong as the programs it lets you open.**
- **Short PINs don't hold up** when nothing limits the number of guesses.
