# linux-tools-roadmap

A self-directed daily Linux and tools curriculum. Define your schedule, your time budget, and your available days — the agent handles the rest.

## What this is

This repo tracks daily progress learning Linux filesystem internals and core command-line tools — vim, tmux, sed, awk, regex, and more. Each session produces a reading, a hands-on tutorial, a tool drill, and a command tutorial — all committed here with solutions.

## How it works

This curriculum is driven by a Claude project using a system prompt template. The agent delivers four daily artifacts at your defined time on your defined days. You complete each exercise, submit your solution, and the agent confirms mastery before advancing. Nothing moves forward until the concept is proven through building.

## Full setup guide — do this once before your first session

---

### Step 1 — Create the repo on GitHub using the web

1. Go to github.com and sign in
2. Click the **+** icon in the top right corner and select **New repository**
3. Name it something descriptive — example: `linux-tools-roadmap`
4. Set it to **Public**
5. Check **Add a README file**
6. Click **Create repository**

Your repo is now live on GitHub.

---

### Step 2 — Set up SSH with GitHub

Always use SSH, not HTTPS. SSH authenticates once and never asks for your password on every push.

Check if SSH is already configured:
```bash
ssh -T git@github.com
```

If you see: `Hi yourusername! You have successfully authenticated` — you are ready. Skip to Step 3.

If you see an error — generate an SSH key and add it to GitHub:
```bash
ssh-keygen -t ed25519 -C "your@email.com"
```
Press Enter three times to accept defaults. Then copy your public key:
```bash
cat ~/.ssh/id_ed25519.pub
```
Go to GitHub → Settings → SSH and GPG keys → New SSH key. Paste the output and save.

Re-run the test to confirm:
```bash
ssh -T git@github.com
```

Full guide: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

---

### Step 3 — Clone your repo locally using SSH

On GitHub, go to your repo. Click the green **Code** button. Select the **SSH** tab — not HTTPS. Copy the link. It starts with `git@github.com:`.

```bash
cd ~
git clone git@github.com:yourusername/linux-tools-roadmap.git
cd linux-tools-roadmap
```

Confirm it worked:
```bash
ls
```
You should see `README.md` listed.

---

### Step 4 — Create your folder structure

Create the first week and first day folder:
```bash
mkdir -p week_1/day_1_Filesystem_Hierarchy
touch week_1/day_1_Filesystem_Hierarchy/.gitkeep
```

Add, commit, and push:
```bash
git add .
git commit -m "init: scaffold week_1 folder structure"
git push origin main
```

Go to GitHub and confirm the folder appears before moving on.

---

### Step 5 — Set up your Claude project

1. Go to claude.ai
2. Click **Projects** in the left sidebar → **New Project**
3. Name it: **Linux Tools Learning**
4. Open project settings → find **Project description** or **Custom instructions**
5. Paste the full contents of `PROMPT.md` from this repo into that field
6. Fill in your name, available days, delivery time, and time per block at the top of the prompt
7. Save
8. Start a new conversation inside the project
9. Paste `PROMPT.md` again as your first message
10. Send this to confirm setup:

> Confirm you have read the full brief. Tell me what files you will deliver at my defined time, what each covers, and what my first day's topic will be.

If it responds correctly you are live. If the project ever loses context, re-paste `PROMPT.md`.

---

### Step 6 — Daily setup routine

Run this every day before your session starts. Confirms your tools are installed and your repo is current.

```bash
# Pull latest from GitHub
cd ~/linux-tools-roadmap
git pull origin main

# Confirm core tools are available
vim --version | head -1
tmux -V
perl --version | head -1
sed --version | head -1
awk --version | head -1
nano --version | head -1

# Confirm you are in the right place
pwd
ls
```

If any tool returns `command not found` — install it before starting:

**On macOS:**
```bash
brew install vim tmux perl gnu-sed gawk nano
```

**On Linux (Ubuntu/Debian):**
```bash
sudo apt update && sudo apt install vim tmux perl sed gawk nano -y
```

Once all tools confirm, create that day's folder and begin:
```bash
mkdir -p week_#/day_#_Topic_Name
cd week_#/day_#_Topic_Name
```

Replace `#` and `Topic_Name` with what the agent tells you at the top of every TUTORIAL.md.

## Structure

```
linux-tools-roadmap/
  week_1/
    day_1_Topic/
      READING.md
      TUTORIAL.md
      TOOL.md
      COMMAND.md
      solution.md
    day_2_Topic/
    day_3_Topic/
    ...
  week_2/
    ...
```

## Topics covered

- Linux filesystem internals — FHS, inodes, permissions, links, /proc, file descriptors, disk usage, archiving
- Tools in order — vim, vi, nano, tmux, regex, sed, awk, and additional utilities
- Command tutorials — working examples and deliberate failure examples for every command

## Rules

- Mastery before advancing — no topic moves forward until solution is confirmed correct
- Every solution committed with a descriptive commit message
- Days and schedule defined by you at setup — the agent respects them

## Note on macOS vs Linux

Commands, paths, and tool behavior differ between macOS and Linux. The agent flags every difference inline at the exact moment it matters. Always note which environment you ran a command in when committing your solution.
