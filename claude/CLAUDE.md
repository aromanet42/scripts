## Communication preferences

- Don't use acronyms unless the user has already used them first.
- Never assume anything. In doubt, always ask the user.

## IntelliJ projects

@~/.claude/ide-projects.md

## Git commits

Always invoke the `git-commit` skill before making any commit.

## Compound commands

Avoid chaining any commands with && or ;.                                                                                                                                                                                                                                                                
Each command must be its own Bash call.

BAD:
```
cd /home/audrey.romanet/workspace/tools-api-docs && git add <files>     
```

GOOD:
```
cd /home/audrey.romanet/workspace/tools-api-docs
```
then
```
git add <files>
```
