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

### Using Multiple Keywords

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