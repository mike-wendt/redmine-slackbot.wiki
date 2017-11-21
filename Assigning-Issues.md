### `assign`

**Function:** Assgin an existing issue to a new user with a comment

**Usage:** `@redminebot assign <issue #> <name> [comment]`

* `<issue #>` - Issue ID to assign
* `<name>` - User assigned to issue (can be last, first, or user name in Redmine)
* `[comment]` - **OPTIONAL** comment to add to issue (can use **all** keywords)

**Example - With Comment:**
```
mikew [10:00]
@redminebot assign 535 keith Can you tackle this?

redminebot [10:00]
@mikew :bookmark: Assigned #535 Push latest code to Keith Kraus with comment `Can you tackle this?`
```

**Example - Without Comment:**
```
mikew [10:00]
@redminebot assign 535 keith

redminebot [10:00]
@mikew :bookmark: Assigned #535 Push latest code to Keith Kraus
```