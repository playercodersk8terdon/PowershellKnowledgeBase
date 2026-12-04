# PowershellKnowledgeBase
# Knowledge base for powershell



```powershell
Get-Help Update-Help -Online

$chars = @(
    "test",
    "test2"
)

$chars | Where-Object { $_ -like "t*"}
```


## get command
```powershell
Get-Command -Name *Service*
```


## utilize a profile
```powershell
$PROFILE | Select-Object *
```
#typing ifconfig now will run Get-NetIPConfiguration
`New-Alias -Name ifconfig -Value Get-NetIPConfiguration #save as "profile" and paste ps1 in sys32/windowspowershell root`


## arrays
```powershell
$zelda = @("link", "kokiri")
$zelda[0]
```
## hashtables
```powershell
$ht = @{
    "hash" = "table";
    "table" = "hash"
}
$ht['hash']
```

## if then else elsif
```powershell
if ($x -gt 20){
    write-host "x is greater than 20"
} elseif ($x -eq 20){
    write-host "x is the same as 20"
} else {
    write-host "x is less than 20"
}
```

## for loop
```powershell
for ($i = 1; $i -lt 10; $i++){
    write-host $i
}
```
## for each
```powershell
$test = @('t1','t2')
foreach ($t in $test){
    write-host $t "is a test"
}
```

## while loop
```powershell
$arrtest = @("zero","one","two","three","four","five")
$wtest = 0
while($wtest -ne 6){
    write-host $arrtest[$wtest]
    $wtest++
}
```

## do while loop
```powershell
$arrtest = @("zero","one","two","three","four","five")
$counter = 0
Do {
    write-host $arrtest[$counter]
    $counter++
} while ($counter -ne 6)
```

## switch statement
```powershell
$work = "GrandCasino"
Switch($work) {
    "GrandCasino" {write-host "You work at the $($work)"; break}
    "Gracksino" {write-host "This is the wrong place of work."; break}
    Default: { write-host "This is the default switch option. "}
}
```


## create a scheduled task
```powershell
$trigger = New-ScheduledTaskTrigger -At 3pm -Daily
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-File `C:\Scripts\test.ps1`""
$settings = New-ScheduledTaskSettingsSet
Register-ScheduledTask -Action $action -Trigger $trigger -TaskName "test" -Description "runs a test" -Settings $settings

## view scheduled task
Get-ScheduledTask
Get-ScheduledTask -TaskName ""
Get-ScheduledTask -TaskName "" | Get-ScheduledTaskInfo
```

## remove scheduled task
`Unregister-ScheduledTask -TaskName "taskname" -Confirm $false`


## scheduled jobs
```powershell
$Trigger = New-JobTrigger -Daily -At 3pm
$Scriptblock = { C:\Scripts\test.ps1 }
Register-ScheduledJob -Name "test job" -ScriptBlock $Scriptblock -Trigger $Trigger

# view job
Get-ScheduledJob
Get-ScheduledJob -Name "test job"
Get-ScheduledJob -Name "test job" | select Name, State

## remove scheduled job
Unregister-ScheduledJob -Name "test job"
```
## windows forms
## app.poshgui.com to create forms


## convert ps to exe file
```powershell
Install-Module -Name ps2exe
Invoke-PS2EXE .\sourcepath.ps1 .\sourcepath.exe
```
