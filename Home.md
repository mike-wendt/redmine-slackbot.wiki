# Usage Guide

Guide with examples on how to use `redminebot`, for help within Slack use `@redminebot help`

***IMPORTANT:*** For all operators below no spaces may be used as they will be treated as separate operators. The only exception are the operators `<comment>` and `<subject>` which are the last operators of commands that use them and can include spaces.

## Creating Issues - Assigned to You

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

## Creating Issues - Assigned to Others

### `issueto`

**Function:** For creating an issue in project `General` (or the project set by `REDMINE_PROJECT`)

**Usage:** `@redminebot issueto <name> <subject>`

* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)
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
* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)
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
* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)
* `<subject>` - Title for the created issue (can use **Estimate Time** keyword)

**Example:**
```
mikew [10:00] 
@redminebot issuepvto app v1 josh Push latest code

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `App` with version `v1` assigned to Josh Patterson
```

### Assigning Issues

#### `assign`

**Function:** Assgin an existing issue to a new user with a comment

**Usage:** `@redminebot assign <issue #> <name> <comment>`

* `<issue #>` - Issue ID to assign
* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)
* `<comment>` - Comment to add to issue (can use **all** keywords)

**Example:**
```
mikew [10:00]
@redminebot assign 535 keith Can you tackle this?

redminebot [10:00]
@mikew :memo: Assigned #535 Push latest code to Keith Kraus with comment `Can you tackle this?`
```

## Updating Issues

### `update`

**Function:** For updating an existing issue with a comment

**Usage:** `@redminebot update <issue #> <comment>`

* `<issue #>` - Issue ID to update
* `<comment>` - Comment to add to issue (can use **all** keywords)

**Example:**
```
mikew [10:00] 
@redminebot update 535 Checked in code, still have to test

redminebot [10:00] 
@mikew :memo: Updated #535 Push latest code with comment `Checked in code, still have to test`
```

## Changing Status of Issues

**Function:** For updating the status an existing issue with a comment

**Usage:** `@redminebot status <issue #> <status> <comment>`

* `<issue #>` - Issue ID to update
* `<status>` - Status to set the issue to, using one of the following keywords:

| Keyword | Issue Status | Marks Closed? | When to use? |
|---------|--------------|---------------|--------------|
|`new`|New|No|New issue that has not been started|
|`in`|In Progress|No|Issue is being actively worked on|
|`feed`|Feedback|No|Issue requires feedback to move forward|
|`resolve`|Resolved|No|Issue is thought to be fixed but requires verification from creator|
|`close`|Closed|Yes|Issue is completed| 
|`reject`|Rejected|Yes|Issue is will no longer be considered|
|`hold`|Hold|No|Issue is a very low priority and will be re-evaluated in the future, no active work|

* `<comment>` - Comment to add to issue

**Example:**
```
mikew [10:00] 
@redminebot status 535 in Working on this now

redminebot [10:00] 
@mikew :white_check_mark: Changed status of #535 Push latest code to `In Progress` with comment `Working on this now`
```

## Closing & Rejecting Issues

### `close`

**Function:** For closing an existing issue with a comment

**Usage:** `@redminebot close <issue #> <comment>`

* `<issue #>` - Issue ID to close
* `<comment>` - Comment to add to issue

**Example:**
```
mikew [10:00] 
@redminebot close 535 Finished push

redminebot [10:00] 
@mikew :white_check_mark: Closed #535 Push latest code with comment `Finished push`
```

### `reject`

**Function:** For rejecting an existing issue with a comment

**Usage:** `@redminebot reject <issue #> <comment>`

* `<issue #>` - Issue ID to reject
* `<comment>` - Comment to add to issue (can use **all** keywords)

**Example:**
```
mikew [10:00] 
@redminebot reject 535 No longer needed

redminebot [10:00] 
@mikew :white_check_mark: Rejected #535 Push latest code with comment `No longer needed`
```

## Listing Issues

### `list`

**Function:** For listing all issues assigned to you

**Usage:** `@redminebot list`

### `listfor`

**Function:** For listing all issues assigned to specified user

**Usage:** `@redminebot listfor <name>`

* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)

### `listall`

**Function:** For listing all open issues

**Usage:** `@redminebot listall`

### `listun`

**Function:** For listing all open issues that are unassigned

**Usage:** `@redminebot listun`

## Scrum Report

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

## End of Day Report

The `eod(for)` commands create a scrum-like report including all issues that were `Closed or Rejected` in the last day in addition to the output of the `scrum` commands. Issues share the same detailed information as `scrum` commands.

### `eod`

**Usage:** `@redminebot eod`

### `eodfor`

**Usage:** `@redminebot eodfor <name>`

* `<name>` - User assigned to issue (can be first, last, or user name in Redmine)

## Top 5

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

## Keywords

Keywords can be used to estimate/record time as well as change the percent done of an issue within comments/subjects

### Keywords Used in `<comment>` or `<subject>`

#### Estimate Time - `$<t>h`
* Where `<t>` is an integer or decimal of the amount of time in hours to set as an estimate for this issue
* **NOTE:** When used in `<subject>` such as creating an `issue(pv)` or `t5add` this will be recorded to the issue but stripped from the title for readability
* Estimate time keywords ***overwrite*** the original value with the current value

**Example 1 - Issue Creation:**
```
mikew [10:00] 
@redminebot issue Push latest code $1h

redminebot [10:00] 
@mikew :white_check_mark: Created #535 Push latest code in project `General` assigned to Mike Wendt

>>> Redmine shows time estimate of 1 hour for #535
```

**Example 2 - Issue Update:**
```
mikew [10:00] 
@redminebot update 535 Checked in code, still need to test $0.5h

redminebot [10:00] 
@mikew :memo: Updated #535 Push latest code with comment `Checked in code, still need to test $0.5h`

>>> Redmine shows time estimate of 0.5 hour for #535
```

### Keywords Used in `<comment>` ONLY

#### Record Time - `!<t>h`
* Where `<t>` is an integer or decimal of the amount of time in hours to record for this issue
* Record time keywords are ***cummulative*** and create a new time spent entry for the current date, with the amount `<t>` recorded to the issue specified

**Example - Issue Update:**
```
mikew [10:00] 
@redminebot update 535 Checked in code, still need to test !0.5h

redminebot [10:00] 
@mikew :memo: Updated #535 Push latest code with comment `Checked in code, still need to test !0.5h`

>>> Redmine has a new time spent entry of 0.5 hour for #535
```

#### Percent Done - `%<p>`
* Where `<p>` is an integer from 0-100 and represents the amount of the issue that is completed

**Example - Issue Update:**
```
mikew [10:00] 
@redminebot update 535 Checked in code, still need to test %50

redminebot [10:00] 
@mikew :memo: Updated #535 Push latest code with comment `Checked in code, still need to test %50`

>>> Redmine shows 50% done for #535
```

## Using Multiple Keywords

**Example - Issue Update:**
```
mikew [10:00] 
@redminebot update 535 Checked in code, still need to test %50 !0.5h $1h

redminebot [10:00] 
@mikew :memo: Updated #535 Push latest code with comment `Checked in code, still need to test %50 !0.5h $1h`

>>> Redmine shows for #535
  * 1 hour estimate
  * 50% done
  * new time spent entry of 0.5 hour
```