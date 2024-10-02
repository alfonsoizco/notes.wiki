# Powershell

### grep -liR "bla"
`dir -recurse *.* | sls -pattern "bla" | select -unique path`

### grep -liR "bla" c/inetpub/wwwroot
`Get-ChildItem -Recurse -Path "C:/inetpub/wwwroot/*" | Select-String -Pattern "bla" -List | ForEach-Object { $_.Path }`

### Curl a URL:
`Invoke-WebRequest -URI http://url`

### Print route table
`route PRINT`

ipconfig

### Ver NAT
`Get-NetNatSession`

Ver dispositivos de red, incluye vswitches:
```
Get-NetAdapter

Name                      InterfaceDescription                    ifIndex Status       MacAddress             LinkSpeed
----                      --------------------                    ------- ------       ----------             ---------
Ethernet 3                PANGP Virtual Ethernet Adapter Secure        17 Disabled     02-**************         2 Gbps
vEthernet (Default Swi... Hyper-V Virtual Ethernet Adapter             50 Up           02-**************        10 Gbps
vEthernet (InternalSwi... Hyper-V Virtual Ethernet Adapter #2          56 Up           02-**************        10 Gbps
Ethernet 2                Realtek USB GbE Family Controller #2          7 Up           02-**************         1 Gbps
Wi-Fi 2                   Realtek dfgsdfgdf WiFi 6 802.11ax PC...       2 Disconnected 02-**************     144.4 Mbps
```

### TELNET

```
Test-NetConnection
    [[-ComputerName] <String>]
    [-TraceRoute]
    [-Hops <Int32>]
    [-InformationLevel <String>]
    [<CommonParameters>]
Test-NetConnection -ComputerName 192.168.xxx.xxx -InformationLevel "Detailed" -Port 80
```

### SHOW INTERFACES

```
netsh interface show interface

Admin State    State          Type             Interface Name
-------------------------------------------------------------------------
Enabled        Connected      Dedicated        Ethernet 2
Disabled       Disconnected   Dedicated        Ethernet 3
Enabled        Disconnected   Dedicated        Wi-Fi 2
Enabled        Connected      Dedicated        vEthernet (Default Switch)
Enabled        Connected      Dedicated        vEthernet (InternalSwitch)
Enabled        Connected      Dedicated        vEthernet (InternalSwitch2)
```

### NETSTAT
```
Get-NetTCPConnection
netstat -a
```

### GET DHCP IP

`ipconfig /release`

### WHICH COMMAND

`Get-Command MicrosoftEdge.exe | Select-Object -Property 'Source'  | % { $_.Source }`

### ENV

`Get-ChildItem env:  

`Test-NetConnection -TraceRoute "destination"`

### Make loop to execute command and export to file

```
$List = "google.com","pdq.com","yahoo.com"

$output = ForEach ($Destination in $List){
    Test-NetConnection -ComputerName $Destination -TraceRoute
    }
$output | Out-File -FilePath "C:\Logs\trace_route.txt"
```

