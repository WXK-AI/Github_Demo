# GitHub Demo

A practice repository for a beginners' workshop on using GitHub for version
control of files and project management.

## What's in this repository

| File | Purpose |
|---|---|
| `README.md` | This overview |
| `teams.md` | A shared list of names, contributed through pull requests |

## Before you start

You need a GitHub account and [Git](https://git-scm.com/downloads). If you
haven't used Git on this computer before, tell it who you are, or it will refuse
to commit:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

This repository is public, so the name and email in your commits are too. To
keep your own address private, use the `noreply` address from your
[GitHub email settings](https://github.com/settings/emails) instead.

## Practise the workflow

You can use this repository to try the basic GitHub contribution workflow, for
example by adding your name to `teams.md`:

1. Fork the repository on GitHub, then clone your fork:

   ```bash
   git clone https://github.com/<your-username>/Github_Demo.git
   cd Github_Demo
   ```

2. Create a branch for your change:

   ```bash
   git checkout -b add-my-name
   ```

3. Add your name on a new line at the end of `teams.md`, starting with `- `
   like the others. Save the file, then commit and push:

   ```bash
   git add teams.md
   git commit -m "Add my name to teams.md"
   git push -u origin add-my-name
   ```

4. On GitHub, open a pull request from your branch to
   [`WXK-AI/Github_Demo`](https://github.com/WXK-AI/Github_Demo).

## If your pull request has a conflict

This is normal here: it means someone else's name was merged first. To fix it on
GitHub:

1. Open your pull request and select **Resolve conflicts**.
2. Keep every name, and delete the lines that start with `<<<<<<<`, `=======`
   and `>>>>>>>`.
3. Select **Mark as resolved**, then **Commit merge**.
