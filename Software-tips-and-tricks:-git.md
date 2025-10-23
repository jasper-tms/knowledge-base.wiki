## Token
I have my git token stored in `~/.git_token`. Make sure to `chmod 400 ~/.git_token` so no one else can see it.

## Reset
`git reset --soft HEAD~1` undoes the latest commit but keeps the code changes that were part of that commit, which means that after running this there will be uncommitted changes in the local code. I assume `git reset HEAD~1` rolls back the latest commit AND rolls back the code, but haven’t tried it. Note to self, `git revert` creates a new commit that reverts a previous commit, which is what you need to do if you’ve already `git push`ed your bad commit, but if you haven’t pushed yet, `reset` is cleaner since then there’s no record of your unwanted commit.

## .gitignore
#### Ignore certain uncommitted files
To have a file in a repo that isn’t committed and which you want git to ignore (i.e. not tell you “Untracked file!” every time you `git status`), create a file named `.gitignore` in the repo and put the name of the file in there. You can define a global `.gitignore` file that will be used by all repos by putting it somewhere like `~/.gitignore_global` and then calling `git config --global core.excludesfile ~/.gitignore_global`.

There are a million `.gitignore` templates online. Here are a few entries to start with:
```
build/
dist/
*.egg-info
*.pyc
.ipynb_checkpoints
*.swp
.DS_Store
```

####  Ignore changes to a committed file
If you want to make changes to a committed file but not have git see those changes, meaning the file would not be listed in `git status`, putting it in .gitignore won’t do it. Instead call `git update-index --skip-worktree $filename` and it’ll be ignored. Call this again but with `--no-skip-worktree` to make git see the changes again.

## Password cache
To have git cache your GitHub password for a week: `git config --global credential.helper 'cache --timeout=604800'`

## Other configs

To make vim the default editor for git operations:
`git config --global core.editor vim`

To create an alias `git adog`, a helpful way to visualize the branching structure of multiple branches in a repo, and also often just a better version of `git log` when you want a compact output:
`git config --global alias.adog 'log --all --decorate --oneline --graph'`

You can see what your current settings are by running the following command in your terminal:
`git config --global --list`
