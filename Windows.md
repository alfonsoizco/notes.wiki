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


## AD

#### Admin Security Groups

open the groups:
* **Domain Admin**
* **Enterprise Admin**
* **Schema Admin groups**

Opening these groups up will let you select a tab called Members to truly see how many people are in each group. The three I named (domain admin, enterprise admin, and schema admin) are the most important and allow the most control over your domain/forest so you want to make sure that only you as a sysadmin and maybe a select FEW others that are either admins themselves or that you trust have these rights. I'd say only you, 

#### MSA - Managed Service Account

Different from user account. Better for applications that need authentication. 

### References:
[ad-read-only-account-for-authentication](https://serverfault.com/questions/591612/ad-read-only-account-for-authentication)
