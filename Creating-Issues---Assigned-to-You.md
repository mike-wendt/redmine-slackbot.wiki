### `issue`

**Function:** For creating an issue in project `General` (or the project set by `REDMINE_PROJECT`)

**Usage:** `@redminebot issue <subject>`

* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issue Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `General` assigned to Mike Wendt
```

### `issuep`

**Function:** For creating an issue in a specified project

**Usage:** `@redminebot issuep <project> <subject>`

* `<project>` - Project name or ID
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issuep app Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `App` assigned to Mike Wendt
```

### `issuepv`

**Function:** For creating an issue in a specified project with a specified version

**Usage:** `@redminebot issuepv <project> <version> <subject>`

* `<project>` - Project name or ID
* `<version>` - Version name or ID
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issuepv app v1 Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `App` with version `v1` assigned to Mike Wendt
```