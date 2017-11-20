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