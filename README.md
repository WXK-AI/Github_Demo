# GitHub Demo

A practice repository for a beginners' workshop on using GitHub for version
control of files and project management.

## What's in this repository

| File | Purpose |
|---|---|
| `README.md` | This overview |
| `teams.md` | A shared list of names, contributed through pull requests |

## Practise the workflow

You can use this repository to try the basic GitHub contribution workflow, for
example by adding your name to `teams.md`:

1. Fork the repository on GitHub, then clone your fork:

   ```bash
   git clone https://github.com/<your-username>/github_demo.git
   cd github_demo
   ```

2. Create a branch for your change:

   ```bash
   git checkout -b add-my-name
   ```

3. Add your name on a new line at the end of `teams.md`, then commit and push:

   ```bash
   git add teams.md
   git commit -m "Add my name to teams.md"
   git push -u origin add-my-name
   ```

4. On GitHub, open a pull request from your branch to
   [`WXK-AI/github_demo`](https://github.com/WXK-AI/github_demo).
