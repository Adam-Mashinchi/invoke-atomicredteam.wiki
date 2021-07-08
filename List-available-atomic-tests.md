It's helpful to know what tests are available for a given MITRE ATT&CK®
technique. Note that you must [import the Invoke-Atomic module](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Import-the-module)
before running these commands.

## List the available tests

You can view a list of all atomic tests:

```powershell
Invoke-AtomicTest All -ShowDetailsBrief
```

To view the list of tests associated with a particular technique, specify a
technique number:

```powershell
Invoke-AtomicTest <technique number> -ShowDetailsBrief
```

For example, `T1003` shows all the tests associated with [OS Credential Dumping](https://attack.mitre.org/techniques/T1003).

## View test details

To list tests alonside a verbose description, use the `-ShowDetails` flag:

```powershell
Invoke-AtomicTest <technique number> -ShowDetails
```

## Up next

- [Get test dependencies](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Get-test-dependencies)
