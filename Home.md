Welcome to the teatime-accessibility wiki!


# Useful `gh` command line options

### list all issues in the repo
gh issue list

### view an issue
gh issue view 74

### view and issue with all comments in it
gh issue view 74 -c

### view comment in json format (and what to present)
gh issue view 74 --json number,title,body,state,comments

### issue list in json format, sorted by task number or id
gh issue list --json number,title,state | jq 'sort_by(.number)'

### different sorts by columns
`gh issue list | sort -k1`

`gh issue list | sort -k2`

`gh issue list | sort -k3`

`gh issue list | sort -k4`

`gh issue list | sort -k3 -r`

`gh issue list | sort -k1 -n`

`gh issue list | sort -k1 -n |more`

`gh issue list | sort -k2 -n`

### all issues assigned to me (or I am guessing by other assignees? by specifying their gh handle)
gh issue list --assignee @me

### issue where oneself is the author
gh issue list --author @me

### all issue with the label bug and issue still open
gh issue list --label "bug" --state open

### and the command to extract the commands above 😉 (Courtesy of Lingma)
`history | grep gh | uniq -c | awk '{==""; print substr(,3)}'`


# how to replicate one file across different branches (cherry-pick 🍒 using hash)

Source : [Lingma](https://www.alibabacloud.com/en/product/lingma?_p_lc=1)

for example if we want to replicate the changes to the CREDITS.md file and update it across the other (three for this repo) branches:

So say, we made the change on main-dev 

Hence, we need to replicate this change across the following three branches

`main`

`photosensitive-dev`

`photosensitive-version. `

Here's how to do it:

First, you'll need to find the commit that updated the CREDITS.md file:

```bash
git log --oneline --follow CREDITS.md
```

Once you have the commit hash (let's call it `<commit-hash>`), you can cherry-pick it to each branch:

1. For the main branch:
```bash
git checkout main
git pull origin main
git cherry-pick <commit-hash>
git push origin main
```

2. For the photosensitive-dev branch:
```bash
git checkout photosensitive-dev
git pull origin photosensitive-dev
git cherry-pick <commit-hash>
git push origin photosensitive-dev
```

3. For the photosensitive-version branch:
```bash
git checkout photosensitive-version
git pull origin photosensitive-version
git cherry-pick <commit-hash>
git push origin photosensitive-version
```

This approach will apply only the changes made to CREDITS.md in that specific commit to each of the target branches, without merging or rebasing entire branches. **This way, you selectively move just that one file's changes to all three branches**.

If there are any conflicts during the cherry-pick process, Git will notify you, and you'll need to resolve them before continuing with the cherry-pick.