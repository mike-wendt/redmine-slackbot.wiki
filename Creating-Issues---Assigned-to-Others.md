### `issueto`

**Function:** For creating an issue in project `General` (or the project set by `REDMINE_PROJECT`)

**Usage:** `@redminebot issueto <name> <subject>`

* `<name>` - User assigned to issue (can be last, first, or user name in Redmine)
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issueto josh Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `General` assigned to Josh Patterson
```

### `issuepto`

**Function:** For creating an issue in a specified project

**Usage:** `@redminebot issuepto <project> <name> <subject>`

* `<project>` - Project name or ID
* `<name>` - User assigned to issue (can be last, first, or user name in Redmine)
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issuepto app josh Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `App` assigned to Josh Patterson
```

### `issuepvto`

**Function:** For creating an issue in a specified project with a specified version

**Usage:** `@redminebot issuepv <project> <version> <name> <subject>`

* `<project>` - Project name or ID
* `<version>` - Version name or ID
* `<name>` - User assigned to issue (can be last, first, or user name in Redmine)
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issuepvto app v1 josh Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `App` with version `v1` assigned to Josh Patterson
```