LinkedIn learning video: https://www.linkedin.com/learning/learning-powershell-core?u=2056946 

# PS syntax 

 
## Command structure 
Verb-Noun 
(DoSomething-ToSomething) 

```powershell
Get-Verb
```

Returns a list of approved verbs, in alphabetical list 

```powershell
Get-Verb -Verb R*
```

Returns a list of all the verbs starting with R

```powershell
Get-Command
```

Returns a list of all the commands available on the system

```powershell
Get-Command -Name 'commandname'

Get-Command -Name ping
```

Returns details regarding PING.EXE, as PS can be used to run CMD commands

### Aliases

```powershell
Get-Alias -Name cls
```

Returns the full command name

## Help System

```powershell
Get-Help

Get-Help -Name Get-Content -Parameter Tail
```
The following command will open the relevant help page
```powershell
Get-Help -Name Get-Content -Online
```

Help content can be displayed locally on the powershell terminal

```powershell
Update-Help

Get-Help -Name Get-Content -Detailed

Get-Help -Name Get-Content -Full
```

## The Pipeline

A pipeline is a series of commands connected by pipeline operators. Each pipeline operator sends the results of the preceding command to the next command.

```powershell
$service = Get-Service -DisplayName 'Windows Update'

$service | Get-Member
````
(**Get-Member allows to see all the methods and properties of every single object in PowerShell**)

```powershell
PS C:\lab\ps $service | Select-Object -Property *


Name                : wuauserv
RequiredServices    : {rpcss}
CanPauseAndContinue : False
CanShutdown         : False
CanStop             : True
DisplayName         : Windows Update
DependentServices   : {}
MachineName         : .
ServiceName         : wuauserv
ServicesDependedOn  : {rpcss}
ServiceHandle       : SafeServiceHandle
Status              : Running
ServiceType         : Win32OwnProcess, Win32ShareProcess
StartType           : Manual
Site                : 
Container           : 
```

The -PassThru parameter can be added to output the object the command is working with

```powershell
PS C:\lab\ps> Get-Service -DisplayName 'Windows Update' | Start-Service -PassThru

Status   Name               DisplayName                           
------   ----               -----------                           
Running  wuauserv           Windows Update         
```
