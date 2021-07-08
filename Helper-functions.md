Invoke-Atomic includes a few useful helper functions.

## Contents

- [Contents](#contents)
- [`New-Atomic*`](#new-atomic)
- [`Invoke-WebRequestVerifyHash`](#invoke-webrequestverifyhash)
- [`Invoke-MalDoc`](#invoke-maldoc)

## `New-Atomic*`

The following functions are available to help you create new atomic tests:

- `New-AtomicTechnique` Specifies a new Atomic Red Team technique. This function
  produces output intended to be piped directly to `ConvertTo-Yaml`.
- `New-AtomicTest` Specifies the name of a new atomic technique.
- `New-AtomicTestDependency` Adds a dependency to an atomic test.
- `New-AtomicTestInputArgument` Adds an input parameter to an atomic test.

Detailed documentation including usage examples is available by calling
`Get-Help`.

## `Invoke-WebRequestVerifyHash`

The function `Invoke-WebRequestVerifyHash` downloads a file if the file hash
matches a specified value.

```powershell
Invoke-WebRequestVerifyHash <url> <output file> <hash>
```

The function returns `$true` if successful and `$false` if not. For a usage
example, see the [Windows credential editor test](https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1003/T1003.md#atomic-test-3---windows-credential-editor).

We recommend using this function to validate files from sources other than
Github.

## `Invoke-MalDoc`

The function `Invoke-MalDoc` allows you to quickly develop malicious document
atomic tests. Instead of creating a new XLSM or DOCM file for each VBA macro,
this function allows you to specify all macro functionality from the test
itself, no file dependencies required.

```powershell
Invoke-MalDoc <macro code> <office version> <office product>
```

The arguments of `Invoke-MalDoc` are as follows:

- `<macro code>` String of PowerShell-escaped VBA subroutine code. For
  example:

  ```txt
  "   Open `"#{jse_path}`" For Output As #1`n   Write #1, `"WScript.Quit`"`n   Close #1`n   Shell`$ `"cscript.exe #{jse_path}`"`n"
  ```

  We recommend using the [CyberChef macro-to-string converter](http://icyberchef.com/#recipe=Find_/_Replace(%7B'option':'Regex','string':'Sub.*?()%5C%5Cn'%7D,'',true,false,true)Find_/_Replace(%7B'option':'Regex','string':'End%20Sub'%7D,'',true,false,true)Find_/_Replace(%7B'option':'Simple%20string','string':'%22'%7D,'%60%22',true,false,true)Find_/_Replace(%7B'option':'Simple%20string','string':'%24'%7D,'%60%24',true,false,true)Find_/_Replace(%7B'option':'Extended%20(%5C%5Cn,%20%5C%5Ct,%20%5C%5Cx...)','string':'%5C%5Cn'%7D,'%60n',true,false,true)Find_/_Replace(%7B'option':'Extended%20(%5C%5Cn,%20%5C%5Ct,%20%5C%5Cx...)','string':'%5C%5Ct'%7D,'%60t',true,false,true)&input=U3ViIFRlc3QoKQogICBPcGVuICIkanNlX3BhdGgiIEZvciBPdXRwdXQgQXMgIzEKICAgV3JpdGUgIzEsICJXU2NyaXB0LlF1aXQiCiAgIENsb3NlICMxCiAgIFNoZWxsJCAiY3NjcmlwdC5leGUgJGpzZV9wYXRoIgpFbmQgU3Vi)
  to produce the correct input.

- `<office version>` String containing the Microsoft Office version number.
  To find this value, run

  ```powershell
  Get-ChildItem Registry::HKEY_CURRENT_USER\Software\Microsoft\Office
  ```

- `<office product>` String containing the name of the associated
  Microsoft Office product. Currently supports `"Excel"` and `"Word"`.
