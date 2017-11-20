In order to capture longer running goals, Top 5 was created for management to track their most important items. Top 5 uses the standard issue priorities to rank these goals as well as allowing for multiple goals at the rank.

### Listing Top 5

#### `t5`

**Usage:** `@redminebot t5`

#### `t5for`

**Usage:** `@redminebot t5for <name>`

* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)

### Adding/Ranking Top 5

#### `t5add`

**Function:** For creating a new Top 5 issue assigned to the current user

**Usage:** `@redminebot t5add <rank> <subject>`

* `<rank>` - Rank of Top 5 issue (must be 1-5)
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot t5add 1 Top priority


redminebot [10:00] 
@mikew :white_check_mark: Created Top 5 #536 Top priority with rank `1`
```

#### `t5rank`

**Function:** For re-ranking an existing Top 5 issue

**Usage:** `@redminebot t5rank <issue #> <rank> <comment>`

* `<issue #>` - Issue ID to re-rank
* `<rank>` - New rank of Top 5 issue (must be 1-5)
* `<comment>` - Comment to add to issue (can use **all** keywords)

**Example:**
```
mikew [10:00] 
@redminebot t5rank 536 4 Reprioritizing to lower rank


redminebotAPP [10:00] 
@mikew :memo: Updated Top 5 #536 Top priority to rank `4` with comment `Reprioritizing to lower rank`
```

### Updating/Closing Top 5

In the `t5(for)` commands the issue numbers associated with the Top 5 goals are listed and can be used with `update` and `close` like any other issue. Keywords can also be used for time/progress tracking.
