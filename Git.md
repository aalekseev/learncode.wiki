# Crazy Git

## Resources
### Git hooks
- [husky](https://github.com/typicode/husky)
- [example gist](https://gist.github.com/wacko/62560b45c1d191859d6b)
- [atlassian git hooks explanation](https://www.atlassian.com/git/tutorials/git-hooks/local-hooks)

## Only include certain files

    # .gitignore
    *
    !.vimrc

## Step throught changes and add changes instead files
Useful when you need to add certain changes in file and not a file

`git add -p`

## View your latest 5 commits each on new line
`git log -5 --pretty --oneline`

## Quickly get a list of contributors and see how many commits each person has
`git shortlog -sn`

## like a tig but with vanilla git
`git log --all --graph --decorate --oneline --simplify-by-decoration`

## How many lines of code you written today?
`git diff --shortstat "@{0 day ago}"`

## Like a cd -
`git checkout -`

## If commits to sqash was only you
`git reset --soft HEAD~3`

## Reinstate steps
`git reflog`

## View latest branches
`git latest = for-each-ref --count=30 --sort=-committerdate refs/heads/ --format='%(refname:short)'`

## Git autocorrect (in seconds)
`git config --global help.autocorrect -1`

## Squash staged files to last commit
`git commit --amend`

## Get commit from other branch to your branch
`git cherry-pick [hash]`

## Interactive rebase
`git rebase -i HEAD~4`

## Stash with message
`git stash save "message"`

## Remove file from git but let it in filesystem
`git rm –cached`

## Remove untracked files
`git clean -xfd`

## See changes in commit
`git show –color –pretty=format:%b [hash]`

## Include untracked files in stash
`git stash -u`

`alias glop=”git log –pretty=format:’%C(yellow)%h|%Cred%ad|%Cblue%an|%Cgreen%d %Creset%s’ –date=short | column -ts ‘|’ | less -r”`

## Stash incremently
`git stash -p`

## Display commits that has deleted files
`git log --diff-filter=D --summary`

## Clone repository without all that history
`git clone <repository URL> --depth 1`

## Clear stash
`git stash clear`

## Display commits by author
`git log --author="AuthorName"`

## Delete remote branch
`git push origin --delete branch-name`

## View old version of file
`git show commitHash:myFile.txt`

