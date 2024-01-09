# windows

#### Comprobar un host y puerto via tcp (telnet)

`TNC 192.168.1.1 -port 3306`

#### Telnet a un servidor relay

`Send-MailMessage -SmtpServer mysmtp.com -Port 25 -From user@domain.com -To user@domain.com -Subject test -Body test `

https://www.mssqltips.com/sqlservertip/6681/smtp-test-from-powershell/#:~:text=Testing%20SMTP%20with%20PowerShell&text=Simply%20edit%20the%20line%20with,and%20message%20body%20as%20follows.

#### Tracert

`tracert <hostname/ip address>`

In powershell

`Test-NetConnection -TraceRoute "destination"`

#### Check host details and domain policies applied

`gpresult /R`