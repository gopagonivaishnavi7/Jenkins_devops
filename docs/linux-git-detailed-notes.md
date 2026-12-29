# Linux & Git Detailed Notes

Every command is shown with an explanation. Examples use names such as `vaish`, `folder1`, and `file1` for practice.

> **Safety:** Commands such as `rm -rf`, `kill -9`, `chmod 777`, and `git reset --hard` can cause data loss, service interruption, or security exposure. Confirm the target and understand the effect before running them. Never run destructive commands in an unintended directory or on a production system.

## 1. Linux basics - system commands

These commands show the current user, machine, time, kernel, network, CPU, memory, processes, and storage.

| Command | Meaning |
| --- | --- |
| `sudo -i` | Switch to the root user. |
| `sudo su -` | Also switch to root. |
| `exit` / `Ctrl+D` | Exit the root shell or log out of the terminal. |
| `clear` / `Ctrl+L` | Clear the terminal screen. |
| `whoami` | Show the current username. |
| `who` | Show users logged in to the system. |
| `hostname` | Show the machine or server name. |
| `sudo hostnamectl set-hostname vaish` | Change the hostname to `vaish`; administrative privileges are required. |
| `uptime` | Show how long the system has been running and its load average. |
| `date` | Show the current date and time. |
| `cal` | Show the current month's calendar. |
| `cal 2026` | Show the calendar for 2026. |
| `timedatectl` | Show date, time, and timezone details. |
| `sudo timedatectl set-timezone Asia/Kolkata` | Set the timezone to India time. |
| `uname` | Show the kernel name, usually Linux. |
| `uname -r` | Show the kernel release. |
| `uname -a` | Show kernel, hostname, version, and architecture information. |
| `hostname -i` | Show the machine's IP address. |
| `ip addr` | Show network interfaces and IP addresses; modern command. |
| `ip route` | Show gateway and routing information. |
| `ifconfig` | Legacy command for network information; it may not be installed. |
| `lscpu` | Show CPU cores, model, and architecture. |
| `cat /proc/cpuinfo` | Show detailed CPU information from `/proc`. |
| `top` | Show live processes and CPU/memory usage; press `q` to exit. |
| `free -h` | Show memory usage in human-readable units. |
| `df -h` | Show filesystem disk space. |
| `du -sh *` | Show the size of each item in the current directory. |
| `sudo fdisk -l` | List disks and partitions. |
| `lsblk` | Show disks and volumes in a tree format. |
| `ps` | Show processes associated with the current terminal. |
| `ps aux` | Show processes for all users. |
| `kill PID` | Send the default SIGTERM signal, allowing a process to stop cleanly. |
| `kill -9 PID` | Send SIGKILL to force-stop a process; it cannot clean up. |
| `ss -tulpn \| grep 8080` | Find a process listening on port 8080. |
| `lsof -i :8080` | Another way to find processes using port 8080. |

> **Interview note:** Try a normal `kill` first; use `kill -9` only if necessary. `ps` lists processes, not ports.

## 2. File and directory commands

| Command | Meaning |
| --- | --- |
| `pwd` | Show the present working directory. |
| `mkdir vaish` | Create a directory named `vaish`. |
| `mkdir f1 f2 f3` | Create multiple directories. |
| `touch f1 f2 f3` | Create multiple empty files. |
| `ls` | List files and directories. |
| `ls -l` | Long listing with permissions, owner, group, size, date, and name. |
| `ll` | Common alias for `ls -l`; may not be configured on every system. |
| `ls -lr` | List in reverse alphabetical order. |
| `ls -lt` | List newest modified files first. |
| `ls -ltr` | List oldest modified files first. |
| `rm file.txt` | Remove a file. |
| `rm -f file.txt` | Force-remove a file without prompting. |
| `rm -f *` | Force-remove non-hidden files in the current directory. |
| `rm -f m*` | Force-remove matching names beginning with `m`. |
| `rm -f *.txt` | Force-remove matching `.txt` files. |
| `rmdir folder1` | Remove an empty directory. |
| `rm -rf folder1` | Recursively and forcibly remove a directory and its contents. |
| `rm -rf *` | Recursively and forcibly remove matching non-hidden items in the current directory. **Extremely destructive.** |
| `cd vaish` | Change into the `vaish` directory. |
| `cd f1/f2/f3` | Change directly into a nested directory. |
| `cd ..` | Change to the parent directory. |
| `cd ../..` | Change up two directory levels. |
| `cd -` | Return to the previous working directory. |
| `cd` / `cd ~` | Change to the current user's home directory. |
| `cd /` | Change to the filesystem root directory. |
| `touch folder1/file1` | Create `file1` inside `folder1`. |
| `mkdir -p folder1/folder2` | Create nested directories, including missing parents. |
| `cp f1 folder1/` | Copy `f1` into `folder1`; the original remains. |
| `cp f1 f2 f3 folder1/` | Copy several files into `folder1`. |
| `cp folder1/* newfolder/` | Copy matching non-hidden items from `folder1`. |
| `cp -r folder1/* newfolder/` | Recursively copy matching items, including directories. |
| `cp -r folder1 newfolder` | Recursively copy the directory as `newfolder`. |
| `mv f1 folder1/` | Move `f1` into `folder1`. |
| `mv old.txt new.txt` | Rename a file. |
| `mv folder1 folder2` | Rename a directory. |

> **Note:** In `ls -l`, `d` indicates a directory, `-` a regular file, and `l` a symbolic link. `/` is the filesystem root; a user's home directory is different.

## 3. Vim editor

Vim has modes. When a file opens, it starts in command mode.

| Command / key | Meaning |
| --- | --- |
| `vim filename` | Open a file, or create it if it does not exist. |
| `i` | Enter insert mode to type or edit text. |
| `Esc` | Return to command mode. |
| `:wq` | Save and quit. |
| `:w` | Save and stay in Vim. |
| `:q` | Quit if there are no unsaved changes. |
| `:q!` | Quit without saving changes. |
| `gg` | Go to the first line. |
| `G` | Go to the last line. |
| `:set number` | Show line numbers. |
| `yy` | Copy (yank) a line. |
| `p` | Paste below the cursor. |
| `dd` | Delete a line. |
| `u` | Undo. |
| `Ctrl+r` | Redo. |
| `/word` | Search forward; press `n` for the next match. |
| `?word` | Search backward. |
| `:%s/oldword/newword/g` | Replace all occurrences in the file. |
| `A` | Move to the end of the line and enter insert mode. |
| `I` | Move to the start of the line and enter insert mode. |
| `o` | Create a line below and enter insert mode. |
| `O` | Create a line above and enter insert mode. |

Typical flow: `vim filename` -> `i` -> edit -> `Esc` -> `:wq`.

## 4. Reading files: cat, head, and tail

| Command | Meaning |
| --- | --- |
| `cat filename` | Print the complete file. |
| `tac filename` | Print the file in reverse line order. |
| `cat -n filename` | Print the file with line numbers. |
| `head filename` | Print the first 10 lines. |
| `tail filename` | Print the last 10 lines; useful for logs. |
| `head -15 filename` | Print the first 15 lines. |
| `tail -15 filename` | Print the last 15 lines. |
| `sed -n '5,10p' filename` | Print lines 5 through 10. |
| `cat source > destination` | Write source content to destination, replacing its previous content. |
| `cat source >> destination` | Append source content to destination. |
| `cp source destination` | Copy a file; an existing destination file is replaced. |

> **Interview note:** `>` overwrites; `>>` appends.

## 5. User management

Linux is multi-user; users have separate accounts and home directories.

| Command | Meaning |
| --- | --- |
| `getent passwd` | List user accounts known to the system. |
| `cat /etc/passwd` | Show the local account database. |
| `useradd username` | Create a user; administrative privileges are required. |
| `passwd username` | Set or change a user's password. |
| `id username` | Show a user's UID, GID, and groups. |
| `su - username` | Switch to another user with a login shell. |
| `userdel username` | Delete a user account; the home directory remains. |
| `userdel -r username` | Delete a user and their home directory. |
| `ls /home/` | List home directories under `/home`. |
| `cd /home/username` | Change to the specified user's home directory. |

> **Note:** Files in one user's home directory are not automatically present in another user's home directory.

## 6. Groups, ownership, and permissions

Groups help manage access for multiple users. Ownership identifies the user and group associated with a file.

| Command / value | Meaning |
| --- | --- |
| `getent group` | List groups known to the system. |
| `cat /etc/group` | Show the local group database. |
| `groupadd groupname` | Create a group. |
| `usermod -aG groupname username` | Add a user to a supplementary group; `-a` appends and preserves existing memberships. |
| `gpasswd -d username groupname` | Remove a user from a group. |
| `chown username filename` | Change a file's owner. |
| `chgrp groupname filename` | Change a file's group. |
| `chown username:groupname filename` | Change both owner and group. |
| `chown -R username folder1` | Recursively change the owner of a directory and its contents. |
| `r = 4` | Read permission value. |
| `w = 2` | Write permission value. |
| `x = 1` | Execute permission value; also needed to traverse directories. |
| `- = 0` | No permission. |
| `-rw-r--r-- = 644` | Owner can read/write; group and others can read. |
| `chmod 644 filename` | Set owner read/write and group/others read permissions. |
| `chmod 755 filename` | Set owner full permissions and group/others read/execute. |
| `chmod 777 filename` | Give everyone read/write/execute access. **Usually unsafe.** |
| `chmod +x script.sh` | Add execute permission for the file according to the current mode's rules. |

> **Interview note:** `chmod` changes permissions; `chown` changes ownership. Omitting `-a` from `usermod -aG` can replace existing supplementary group membership.

## 7. Search: wc, grep, find, and locate

| Command | Meaning |
| --- | --- |
| `wc filename` | Show line, word, and byte counts. |
| `wc -l filename` | Count lines. |
| `wc -w filename` | Count words. |
| `wc -c filename` | Count bytes. |
| `grep "word" filename` | Search for matching text in a file. |
| `grep -i "word" filename` | Search without case sensitivity. |
| `grep -n "word" filename` | Include matching line numbers. |
| `grep -in "word" filename` | Combine case-insensitive search and line numbers. |
| `grep -ic "word" filename` | Count matching lines without case sensitivity. |
| `grep -in -e "word1" -e "word2" filename` | Search for multiple patterns in one file. |
| `grep -in "word" file1 file2` | Search multiple files. |
| `find . -name filename` | Search for a name under the current directory. |
| `find /home -name filename` | Search for a name under `/home`. |
| `find . -name "file*" -type f` | Find matching regular files. |
| `find . -name "folder*" -type d` | Find matching directories. |
| `find . -user user1 -type f` | Find files owned by `user1`. |
| `find . -group group1 -type f` | Find files owned by `group1`. |
| `find . -perm 777 -type f` | Find files with exactly the specified mode, subject to `find` permission matching behavior. |
| `yum install mlocate` | Install the `mlocate` package on compatible systems. |
| `updatedb` | Refresh the locate database; usually requires elevated privileges. |
| `locate filename` | Search the locate database for a path. |
| `ln file hardlink` | Create a hard link. |
| `ln -s file softlink` | Create a symbolic link. |
| `ps aux \| grep Z` | Search process output for entries containing `Z`; inspect results to identify zombie processes. |

> **Note:** `locate` is fast but depends on its database being updated; `find` searches the filesystem directly. A hard link refers to the same file data; a symbolic link points to a path and may become dangling if its target is removed.

## 8. Git basics

Git tracks changes locally; GitHub hosts repositories remotely.

| Command | Meaning |
| --- | --- |
| `sudo yum install git -y` | Install Git on compatible systems. |
| `git --version` | Show the installed Git version. |
| `mkdir project; cd project` | Create and enter a project directory. |
| `git init` | Initialize a repository and create `.git`. |
| `git status` | Show staged, unstaged, and untracked changes. |
| `touch file1` | Create a file for practice. |
| `git add file1` | Stage a specific file. |
| `git add *` | Stage matching non-hidden items in the current directory. |
| `git add .` | Stage changes under the current directory, including tracked changes and non-ignored untracked files. |
| `git commit -m "message"` | Commit staged changes locally. |
| `git log` | Show commit history. |
| `git log --oneline` | Show a compact commit history. |
| `git log --pretty=oneline` | Show one-line commit history in another format. |
| `git show <commit-id>` | Show a commit and its changes. |
| `vim .gitignore` | Create or edit ignore patterns. |
| `git rm --cached filename` | Stop tracking a file while leaving it in the working directory. |
| `git reset --soft HEAD~1` | Move the current branch back one commit, keeping changes staged. |
| `git reset --mixed HEAD~1` | Move the current branch back one commit, keeping changes in the working directory. |
| `git reset --hard HEAD~1` | Move the current branch back one commit and discard affected changes. **Destructive.** |
| `git revert <commit-id>` | Create a new commit that reverses a prior commit. |
| `git restore filename` | Restore a file from the index or `HEAD`, depending on its state. |
| `git restore --staged filename` | Unstage a file while keeping its working-tree changes. |

Typical flow: Working Directory -> `git add` -> Staging Area -> `git commit` -> Repository. `HEAD~1` means one commit before `HEAD`. Reset rewrites the current branch position; revert records an undo as a new commit.

## 9. Git branching

A branch is an independent line of work. Branches let developers work without directly changing the main branch.

| Command | Meaning |
| --- | --- |
| `git config --global user.name "vaish"` | Set the author name used for commits. |
| `git config --global user.email "mail"` | Set the author email used for commits. |
| `git config --list` | Show Git configuration. |
| `git branch` | List local branches; `*` marks the current branch. |
| `git checkout -b branchname` | Create a branch and switch to it. |
| `git checkout branchname` | Switch to an existing branch. |
| `git switch branchname` | Modern command to switch branches. |
| `git switch -c branchname` | Create and switch to a branch. |
| `git branch -d branchname` | Delete a branch that Git considers merged. |
| `git branch -D branchname` | Force-delete a branch, even if unmerged. |
| `git checkout main` | Switch to `main` (older notes may use `master`; use the repository's actual branch name). |
| `git cherry-pick <commit-id>` | Apply a specific commit to the current branch. |
| `git cherry-pick <id1> <id2>` | Apply multiple commits to the current branch. |

You cannot delete the branch currently checked out; switch to another branch first.

## 10. Git stash

Stash temporarily saves working changes so you can switch branches without committing unfinished work.

| Command | Meaning |
| --- | --- |
| `git stash` | Stash tracked changes. |
| `git stash list` | List stashes. |
| `git stash apply` | Apply a stash and keep it in the stash list. |
| `git stash pop` | Apply a stash and remove it from the list if successful. |
| `git stash drop` | Delete a stash entry. |
| `git stash clear` | Delete all stash entries. |

## 11. GitHub: push, pull, and clone

Push uploads local commits; pull fetches and integrates remote changes; clone creates a local copy of a repository.

| Command / action | Meaning |
| --- | --- |
| Create a repository on GitHub | Create the remote repository. |
| `git remote add origin <link>` | Add a remote named `origin`. |
| `git remote -v` | Show remote fetch and push URLs. |
| `git push -u origin main` | Push the branch and set its upstream. The example in older instructions may use `master`; use the actual branch name. |
| `git push` | Push to the configured upstream after it has been set. |
| `git push origin branchname` | Push a specific branch. |
| `git push origin --all` | Push all local branches. |
| `git pull origin branchname` | Fetch and integrate the named remote branch. |
| `git fetch` | Download remote updates without integrating them into the current branch. |
| `git clone <https-url>` | Clone over HTTPS; authentication may require a token. |
| `git clone <ssh-url>` | Clone over SSH after configuring an SSH key. |
| Generate a personal access token | Use GitHub Settings -> Developer settings -> Personal access tokens. |

> **Note:** For HTTPS Git authentication, use a personal access token rather than an account password. Do not put tokens in notes, shell history, or source code.

## 12. SSH key setup

SSH keys can authenticate Git operations without repeatedly entering a password.

| Command / action | Meaning |
| --- | --- |
| `ssh-keygen` | Generate a public/private key pair. Review the prompts and choose an appropriate key location and passphrase. |
| `ls -la ~/.ssh/` | List SSH files, including hidden entries. |
| `id_rsa` | Example private key name; never share the private key. |
| `id_rsa.pub` | Example public key name; this is the key that can be added to GitHub. |
| `cat ~/.ssh/id_rsa.pub` | Display the public key for copying. |
| GitHub SSH settings | Add the public key in **Settings -> SSH and GPG keys -> New SSH key**. |
| `ssh -T git@github.com` | Test SSH authentication to GitHub. |
| `git branch -r` | List remote-tracking branches. |
| `git branch -a` | List local and remote-tracking branches. |

> **Security:** Never share or upload the private key. If authentication fails with `Permission denied (publickey)`, verify the public key is registered with the correct GitHub account and that the SSH agent/key configuration is correct.

## 13. Merge conflicts

A merge conflict can occur when branches change overlapping parts of a file and Git cannot determine the intended result.

| Marker / action | Meaning |
| --- | --- |
| `<<<<<<< HEAD` | Start of the current branch's conflicting change. |
| `=======` | Separator between conflicting changes. |
| `>>>>>>> branchname` | End of the incoming branch's change. |
| `vim filename` | Open a conflict file to resolve it manually. |
| Accept Current Change | Keep the current branch's version in a merge tool. |
| Accept Incoming Change | Keep the incoming version in a merge tool. |
| Accept Both Changes | Keep both changes, then review the result. |
| `git add filename` | Stage the resolved file. |
| `git commit -m "resolved conflict"` | Commit the resolution when required by the merge workflow. |
| `git push` | Push the resolved branch if appropriate. |

Remove conflict markers from the resolved content before completing the merge.

## 14. Quick revision

| Topic | Reminder |
| --- | --- |
| `chmod 755` vs `777` | `755` gives owner full access and others read/execute; `777` gives everyone full access and is usually unsafe. |
| Port 8080 | `ss -tulpn \| grep 8080` can help inspect listeners. |
| `git pull` vs `git fetch` | Pull fetches and integrates; fetch only downloads updates. |
| `kill` vs `kill -9` | SIGTERM allows cleanup; SIGKILL forces termination without cleanup. |
| `df -h` vs `du -sh` | `df` reports filesystem space; `du` reports file/directory sizes. |
| `>` vs `>>` | `>` overwrites; `>>` appends. |
| Merge vs rebase | Merge joins histories; rebase replays commits on a different base. |
| Reset vs revert | Reset moves a branch reference and may discard work; revert creates a new undo commit. |
| Stash apply vs pop | Apply keeps the stash entry; pop removes it after successful application. |

Next topic: Docker images, containers, Dockerfiles, Docker Compose, volumes, and networks. Practice commands in a safe environment, not only by reading them.
