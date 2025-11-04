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