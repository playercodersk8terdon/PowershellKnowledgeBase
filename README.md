# Powershell Knowledge Base
## Get Help
```powershell
Get-Help Update-Help -Online
```
## Character array Example
```powershell
$chars = @(
    "test",
    "test2"
)

$chars | Where-Object { $_ -like "t*"}
```


## Get command
```powershell
Get-Command -Name *Service*
```


## Utilize a profile
```powershell
$PROFILE | Select-Object *
```
### Typing ifconfig now will run Get-NetIPConfiguration
`New-Alias -Name ifconfig -Value Get-NetIPConfiguration #save as "profile" and paste ps1 in sys32/windowspowershell root`


## Arrays
```powershell
$zelda = @("link", "kokiri")
$zelda[0]
```
## Hashtables
```powershell
$ht = @{
    "hash" = "table";
    "table" = "hash"
}
$ht['hash']
```

## If then else elsif
```powershell
if ($x -gt 20){
    write-host "x is greater than 20"
} elseif ($x -eq 20){
    write-host "x is the same as 20"
} else {
    write-host "x is less than 20"
}
```

## For loop
```powershell
for ($i = 1; $i -lt 10; $i++){
    write-host $i
}
```
## For each
```powershell
$test = @('t1','t2')
foreach ($t in $test){
    write-host $t "is a test"
}
```

## While loop
```powershell
$arrtest = @("zero","one","two","three","four","five")
$wtest = 0
while($wtest -ne 6){
    write-host $arrtest[$wtest]
    $wtest++
}
```

## Do while loop
```powershell
$arrtest = @("zero","one","two","three","four","five")
$counter = 0
Do {
    write-host $arrtest[$counter]
    $counter++
} while ($counter -ne 6)
```

## Switch statement
```powershell
$work = "GrandCasino"
Switch($work) {
    "GrandCasino" {write-host "You work at the $($work)"; break}
    "Gracksino" {write-host "This is the wrong place of work."; break}
    Default: { write-host "This is the default switch option. "}
}
```


## Create a scheduled task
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

## Remove scheduled task
`Unregister-ScheduledTask -TaskName "taskname" -Confirm $false`


## Scheduled jobs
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
## Windows forms
## app.poshgui.com to create forms


## Convert ps to exe file
```powershell
Install-Module -Name ps2exe
Invoke-PS2EXE .\sourcepath.ps1 .\sourcepath.exe
```
### File and Data management ############

# Get contents of current directory
```powershell
Get-ChildItem 
Get-ChildItem C:\
```

## Get permission with Get-ACL
```powershell
Get-Acl
Get-ACL "C:\text.txt" | Format-List
```

## Set permissions with Set-ACL
```powershell
$acl = Get-Acl "C:\text.txt"
$permission = "Administrator","FullControl","Allow"
$accessRule = New-Object System.Security.AccessControl.FileSystemAccessRule $permission
$acl.SetAccessRule($accessRule)
Set-Acl "C:\text.txt" $acl
```

## Get Size of Files and Directories

#File
```powershell
Get-ChildItem -Path "C:\text.txt" -Recurse -Force | Measure-Object -Property Length -Sum
$fileSizeget = Get-ChildItem -Path "C:\text.txt" -Recurse -Force | Measure-Object -Property Length -Sum
$fileSizeget.Sum/1MB
#Directory
$fileSizeget = Get-ChildItem -Path "C:\" -Recurse -Force | Measure-Object -Property Length -Sum
```
## Environment Variables
```powershell
$env:ProgramFiles
$env:ProgramData
$env:SystemDrive
```

## Matching and Replacing Strings
```powershell
$string = "Hello World!"
if($string -match "Hello"){
    Write-Output "The string matches the pattern!"
    $newString = $string -replace "Hello", "Hi"
    Write-Output $newString
}
```

## Working with text files
```powershell
Set-Content -Path "C:\text.txt" -Value "Ewoks"
Get-Content -Path "C:\text.txt"
$endor = Get-Content -Path "C:\text.text"
$endor.Length
Add-Content -Path "C:\text.txt" -Value "Jedi"
$firstLine = $endor[0]
$firstLine
```

## Importing and Exporting CSV Files
```powershell
$csv = Import-Csv -Path "C:\test.csv"
$csv
$csv[0]
$csv | ForEach-Object { Write-Output $_.Name }
Get-ComputerInfo | Export-Csv -Path "test.csv" -NoTypeInformation
```

## Importing and Exporting JSON Files
```powershell
$json = Get-Content -Path "c:\text.json" -Raw
$data = ConvertFrom-Json -InputObject $json
Get-NetAdapter | ConvertTo-Json | Out-File "c:\netadapter.json"
```

## Importing and Exporting XML Files
```powershell
[xml]$xml_file = Get-Content C:\test.xml
$xml_file.test.character[0]
$xml_file.Save("c:\test.xml")
```
## ImportExcel Module
```powershell
Install-Module ImportExcel
Get-Process | Export-Excel C:\test.xlsx -TableName "Processes" -AutoSize
```

## Get-ComputerInfo
```powershell
Get-ComputerInfo
$ServerInfo = Get-ComputerInfo
$ServerInfo.OsVersion
Get-ComputerInfo | Select-Object -Property 'TimeZone'
```

## Viewing System Processes
```powershell
Get-Process
Get-Process | Format-List
Get-Process -Name *
Get-Process -Id 540
Get-Process | Format-Table -Property Name,Id
```

## Starting & Stopping Processes
```powershell
Start-Process
Stop-Process
```

## Viewing System Services
```powershell
Start-Service
Stop-Service
```

## Getting Drive & Volume Information
```powershell
Get-Volume
Get-Volume -DriveLetter C
Get-Volume -DriveLetter C | Format-List
$drive = Get-Volume
$drive.DriveType
```

## Empty the Recycle Bin
```powershell
Clear-RecycleBin
Clear-RecycleBin -DriveLetter C -Force
```

## Test Connections with Hosts
```powershell
Test-Connection google.com
Test-Connection -ComputerName 8.8.8.8, 8.8.4.4 -Delay 2 -Count 2
Test-NetConnection google.com
Test-NetConnection google.com -InformationLevel "Detailed"
$testnet = Test-NetConnection google.com -InformationLevel "Detailed"
$testnet.ComputerName
$testnet.PingReplyDetails
```

## Traceroute hosts
```powershell
Test-NetConnection google.com -TraceRoute
Test-NetConnection google.com -TraceRoute -Hops 3
$tracer = Test-NetConnection google.com -TraceRoute
$tracer.RemoteAddress
$tracer.TraceRoute
$tracer.TraceRoute[0]
```

## Conduct a Portscan
```powershell
Test-NetConnection google.com -CommonTCPPort "http"
Test-NetConnection google.com -Port 80
$ports = 22,80
$ports | ForEach-Object { $port = $PSItem; if(Test-NetConnection google.com -Port $port -InformationLevel Quiet -WarningAction SilentlyContinue)
    {Write-Host "Hey, $port is open!"} else {Write-Host "Hey, $port is closed!"}}
```

## Getting Network Adapter & IP Configuration
```powershell
Get-NetAdapter
Get-NetAdapter | Format-List
$net = Get-NetAdapter
$net.MacAddress
$net[0].MacAddress #if there is more than one adapter defining the array you can select which adapter
```
Get-NetIPConfiguration
```powershell
$ipinfo = Get-NetIPConfiguration
$ipinfo.IPv4Address
$ipinfo[0].IPv4Address
$ipinfo[0].DNSServer
```

## DNS Diagnostics
```powershell
Resolve-DnsName google.com
Resolve-DnsName google.com | Format-List
Get-DnsClientServerAddress -InterfaceAlias Ethernet
$dnsserv = Get-DnsClientServerAddress -InterfaceAlias Ethernet
$dnsserv[0].ServerAddresses
Clear-DnsClientCache
```
