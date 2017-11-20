The `scrum(for)` commands create a scrum-like report listing all issues assigned to the user grouped by the following statuses in order: `In Progress, Feedback, Resolved, New, Hold`

Issues have additional detailed info, for example:
```
redminebot [10:00]
@mikew :newspaper: *Daily Scrum Report for Mike Wendt:*
*In Progress (1)*
>:zap: General #535 Push latest code (2017-11-20>?) [1.0h/0.5h] 50%
```
* `(2017-11-20>?)` - represents the start/due date
  * With the above example `?` is shown as there is no due date set
* `[1.0h/0.5h]` - represents time estimated/spent for this issue
  * `1.0h` is the estimated time for the issue which can be set by the **Estimate Time** keyword `$<t>h`
  * `0.5h` is the total spent time for the issue which can be set by the **Record Time** keyword `!<t>h`
* `50%` - represents the percent done of the issue
  * Percent done of the issue can be set by the **Percent Done** keyword `%<p>`
  
### `scrum`

**Usage:** `@redminebot scrum`

### `scrumfor`

**Usage:** `@redminebot scrumfor <name>`

* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)