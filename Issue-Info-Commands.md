### `<issue #>`

**Function:** To get a link to a Redmine issue

**Usage:** `@redminebot <issue #>`

* `<issue #>` - Issue ID to link

**Example:**
```
mikew [10:00] 
@redminebot 535

redminebot [10:00] 
@mikew Issue: #535 Push latest code
```

### `sum <issue #>`

**Function:** To get detailed summary of a Redmine issue

**Usage:** `@redminebot sum <issue #>`

* `<issue #>` - Issue ID to summarize

**Example:**
```
mikew [10:00] 
@redminebot sum 535

redminebot [10:00] 
@mikew :bulb: *Issue Summary:*
>:sunny: *General* #535 Push latest code (2018-01-01>?) [2.0h/0.0h] 20% :bookmark: Mike Wendt
>         #1 *Mike Wendt - 2018-01-01 09:00:00* _Changed Status from New to In Progress_
>                %20 Started code review
```