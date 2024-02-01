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

One managed service accounts only can use with one computer. When there are operation requirements which required to share same service account in multiple hosts, MSA do not support it.

 Group Managed Service Accounts (gMSA): -

#### MSA - Group Managed Service Account
Group Managed service accounts provides the same functionalities as managed service accounts, but it extends its capabilities to host the account in multiple servers. This feature has been introduced in windows server 2012. Although, gMSA is one of the Active Directory Account, the account has various feature which is currently does not have regular NETID account.

### References:
* [ad-read-only-account-for-authentication](https://serverfault.com/questions/591612/ad-read-only-account-for-authentication)
* [managed-service-accounts-and-group](http://sysadmindoc.blogspot.com/2019/12/managed-service-accounts-and-group.html)

#### See logins from a user

`Get-EventLog -LogName Security -InstanceId 4672 | Where-Object {$_.Message -like '*username*'} | Select-Object -First 20  ` 