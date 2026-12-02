# Troubleshooting Linux File Permissions

## Why I did this lab

I wanted to understand how I could own a file and still get `Permission denied` when I tried to read it. On a shared Linux system, a quick fix can give other users access they don't need. I practiced identifying the exact permission I was missing and testing the fix with my own account.

## Reproducing the error

I created `notes.txt` in `~/permissions-lab` on Ubuntu. I ran `chmod 200 notes.txt` and checked it with `ls -l notes.txt`. The first column showed `--w-------`. As the owner, I could write to the file, but reading it with `cat notes.txt` returned `Permission denied`.

![Ubuntu terminal showing the write-only file and the failed read](denied.webp)

## Fixing and verifying access

I ran `chmod 600 notes.txt` and checked the permissions again. This time, `ls -l` showed `-rw-------`. Only the owner's read permission had changed. I repeated the same `cat notes.txt` command and saw the message I had saved. That confirmed the fix worked without giving the group or other users access.

![Ubuntu terminal showing the updated permissions and a successful read](restored.webp)
