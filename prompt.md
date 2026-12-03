Fix my clone of the BeeSense-Docs repo (our shared Obsidian vault). Dror pushed a change to origin/main that stops tracking these per-device files, because they kept causing merge conflicts:

- .obsidian/plugins/word-reader/data.json
- .obsidian/plugins/obsidian-git/data.json
- .claudian/sessions/ (whole folder)

Goal: these stay on my disk but are no longer tracked by git, and I lose none of my work.

Do this in order:

1. Find my BeeSense clone and go to its root. Ask me to confirm Obsidian is closed. Run git status. If a merge or rebase is already in progress, stop and tell me.

2. Copy the files listed above to a backup folder outside the repo. If any are missing, recover them from commit 24f8b50 with git show 24f8b50:<path>, saved as UTF-8.

3. Run git fetch, then git ls-tree -r --name-only origin/main. If any of the files above are still listed, stop and tell me Dror has not pushed yet.

4. Run: git rm -r --cached -f --ignore-unmatch .obsidian/plugins/word-reader/data.json .obsidian/plugins/obsidian-git/data.json .claudian/sessions

5. Show me my other uncommitted changes. After I approve, commit them together with the removal from step 4. Do not add the per-device files back.

6. Move the per-device files out of the repo (they are already backed up), then run git merge origin/main.
   - Modify/delete conflict on a per-device file: git rm --cached -f <file>. Never git add it.
   - Conflict in .gitignore: use origin/main's version plus any extra rules of mine.
   - Conflict in any other file: stop and ask me.
   Commit the merge if git has not already done so.

7. Copy the per-device files from the backup to their original paths.

8. Check and show me:
   - git ls-files -ci --exclude-standard prints nothing
   - git status does not list the per-device files
   - the files exist on disk, and both data.json files are valid JSON without conflict markers

9. Ask me before git push. Never use force-push, git reset --hard, or git add -f.

At the end, tell me what you did and where the backup folder is.