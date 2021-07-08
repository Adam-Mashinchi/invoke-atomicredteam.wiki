Some tests require additional configuration to run. For example, some tests are
intended for execution on a domain controller instead of a workstation; other
tests require you to install additional files.

## Check prerequisites

To check if your environment satisfies a test's prerequisites, use
`-CheckPrereqs`:

```powershell
Invoke-AtomicTest <technique number> -TestName "<test name>" -CheckPrereqs
```

You can also check the prerequisites for all tests associated with a given
technique:

```powershell
Invoke-AtomicTest <technique number> -CheckPrereqs
```

## Install dependencies

Some tests require additional files or tools. Invoke-Atomic can install these
automatically with `-GetPrereqs`:

```powershell
Invoke-AtomicTest <technique number> -TestName "<test name>" -GetPrereqs
```

The output of `-GetPrereqs` indicates whether the installation succeeded.
If `-GetPrereqs` fails, you must meet the test prerequisites manually.

## Up next

- [Execute an atomic test locally](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Execute-an-atomic-test-locally)
- [Execute an atomic test remotely](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Execute-an-atomic-test-remotely)
