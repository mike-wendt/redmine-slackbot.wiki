### `wadd`

**Function:** Add user to an existing issue as a watcher with an _optional_ comment

**Usage:** `@redminebot wadd <issue #> <name> [comment]`

* `<issue #>` - Issue ID to watch
* `<name>` - User added as a watcher of the issue (can be last, first, or user name in Redmine)
* `[comment]` - **OPTIONAL** comment to add to issue (can use **all** keywords)

**Example - With Comment:**
```
mikew [10:00]
@redminebot wadd 535 keith Just an FYI that I may need help

redminebot [10:00]
@mikew :eyes: Added Keith Kraus as a watcher of #535 Push latest code with comment
> Just an FYI that I may need help
*Watchers:*
> :eyes: _Keith Kraus, Mike Wendt_
```

**Example - Without Comment:**
```
mikew [10:00]
@redminebot wadd 535 keith

redminebot [10:00]
@mikew :eyes: Added Keith Kraus as a watcher of #535 Push latest code
*Watchers:*
> :eyes: _Keith Kraus, Mike Wendt_
```

### `wdel`

**Function:** Remove user from an existing issue as a watcher with an _optional_ comment

**Usage:** `@redminebot wdel <issue #> <name> [comment]`

* `<issue #>` - Issue ID to remove watcher
* `<name>` - User removed as a watcher of the issue (can be last, first, or user name in Redmine)
* `[comment]` - **OPTIONAL** comment to add to issue (can use **all** keywords)

**Example - With Comment:**
```
mikew [10:00]
@redminebot wdel 535 keith Thanks for the help, I've got this from here

redminebot [10:00]
@mikew :eyes: Removed Keith Kraus as a watcher of #535 Push latest code with comment
> Thanks for the help, I've got this from here
*Watchers:*
> :eyes: _Mike Wendt_
```

**Example - Without Comment:**
```
mikew [10:00]
@redminebot wdel 535 keith

redminebot [10:00]
@mikew :eyes: Removed Keith Kraus as a watcher of #535 Push latest code
*Watchers:*
> :eyes: _Keith Kraus_
```