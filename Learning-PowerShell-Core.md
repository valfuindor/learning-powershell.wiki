LinkedIn learning video: https://www.linkedin.com/learning/learning-powershell-core?u=2056946 

# PS syntax 

 
## Command structure 
Verb-Noun 
(DoSomething-ToSomething) 

`Get-Verb`

Returns a list of approved verbs, in alphabetical list 

`Get-Verb -Verb R*`

Returns a list of all the verbs starting with R

`Get-Command`

Returns a list of all the commands available on the system

`Get-Command -Name "commandname"`

`Get-Command -Name ping`

Returns details regarding PING.EXE, as PS can be used to run CMD commands

### Aliases

`Get-Alias -Name cls`

Returns the full command name