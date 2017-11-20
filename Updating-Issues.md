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