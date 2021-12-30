The Account Lockouts web page displays the most recent daily user lockouts.

PHP web page: A web url https://URL/AccountLockouts.php  will trigger a php script which will make a SQL connection and pull the information from Server1.

SQL Data: The data is pulled by a triggered job on DC02. The event ID 4740, will trigger a powershell script to pull the latest 4740 entry and write it to a table on Server1.

Passwords: Passwords can be found in LP.

Source code: In the repo section of this project

PHP Script: SchedulerSvr1 (inetpub\wwwroot)

Scheduled Triggered Task: DC02 for event 4740

Powershell Script: DC02 (c:\Scripts\AccountLockout.ps1)
