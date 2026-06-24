To push the current branch to GitHub:

1. Run `git status` to check the current state and identify files to commit.
2. If there are uncommitted changes:
   - Run `git add -A` to stage all changes.
   - Run `git commit -m "<message>"` with a descriptive message.
3. Ensure the remote URL uses HTTPS:
   - Run `git remote set-url origin https://github.com/alemdobilhao/ALB.git`
4. Run `git push origin main` (or the current branch name).
5. If the push fails with "Connection was reset", retry `git push origin main` once.
