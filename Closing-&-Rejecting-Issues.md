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