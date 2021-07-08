Executing tests on remote machines.

## Contents

- [Contents](#contents)
- [Prepare your environment](#prepare-your-environment)
  - [Enabling PowerShell remoting](#enabling-powershell-remoting)
  - [Installing PowerShell Core](#installing-powershell-core)
  - [Configure PowerShell remoting over SSH](#configure-powershell-remoting-over-ssh)
- [Establish a PowerShell session](#establish-a-powershell-session)
  - [Connecting two Windows machines](#connecting-two-windows-machines)
  - [Connecting Windows and Linux or macOS](#connecting-windows-and-linux-or-macos)
- [Executing atomic tests](#executing-atomic-tests)
- [Up next](#up-next)

## Prepare your environment

You can test on a remote machine as long as the following prerequisites are met:

| Local machine | Remote machine | Prerequisites      |
| :------------ | :------------- | :----------------- |
| Windows       | Windows        | 1. Local machine must have Invoke-Atomic installed. <br> 2. Remote machine must have PowerShell remoting enabled. |
| Windows       | Linux, macOS   | 1. Local machine must have Invoke-Atomic installed. <br> 2. Local machine must have PowerShell Core installed. <br> 3. Remote machine must be configured for PowerShell remoting over SSH. |
| Linux, macOS  | Windows        |  1. Local machine must have Invoke-Atomic installed. <br> 2. Local machine must have PowerShell Core installed. <br> 3. Remote machine must be configured for PowerShell remoting over SSH. |

### Enabling PowerShell remoting

If your local and remote machines are Windows, you need to enable PowerShell
remoting on the remote machine. See [Enable-PSRemoting](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/enable-psremoting?view=powershell-7).

If your client uses a public network profile, see the `-SkipNetworkProfileCheck`
flag.

By default, only users in the Administrators group on the remote machine can
make a PowerShell remoting connection.

### Installing PowerShell Core

If your local or remote machine isn't Windows, you need to install PowerShell
Core on the local machine. For installation instructions, see
[Installing various versions of PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-7).

### Configure PowerShell remoting over SSH

If your local or remote machine isn't Windows, you need to configure the remote
machine for PowerShell remoting over SSH. See [PowerShell remoting over SSH](https://docs.microsoft.com/en-us/powershell/scripting/learn/remoting/ssh-remoting-in-powershell-core?view=powershell-7).

## Establish a PowerShell session

Before executing an atomic test on a remote machine, you must establish a
PowerShell session (`$sess`).

### Connecting two Windows machines

To establish a session between two Windows machines, run the following from
your local machine:

```powershell
$sess = New-PSSession -ComputerName <local computer> -Credential <domain>\<username>
```

When prompted, enter the password of the user specified by `<username>`.

### Connecting Windows and Linux or macOS

To establish a session between a Windows and non-Windows machine, run the
following from your local machine:

```powershell
$sess = New-PSSession -HostName <local computer> -Username <username>
```

When prompted, enter the password of the user specified by `<username>`.

You can use the `-KeyFilePath` flag to specify a private key file.

## Executing atomic tests

Once you've established a PowerShell session, you can execute tests as on a
local machine. See [Execute an atomic test locally](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Execute-an-atomic-test-locally).

## Up next

- [Cleanup after execution](https://github.com/redcanaryco/invoke-atomicredteam/wiki/Cleanup-After-Execution)
