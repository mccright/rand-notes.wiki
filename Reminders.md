# Reminders of Important, Yet Infrequent Tasks
Reminders of How to Perform Tasks that are Important When I Need Them, But I Don't Need Them Very Often:

## Setting the initial root password for a new Windows xampp install ##

(0) Install xammp.

(1) Start up the xampp control panel.  Turn on Apache and MySQL.

(2) Open the xampp shell (over on the right column).  Use mysqladmin to set the root password [include the quotes around the password]

`Setting environment for using XAMPP for Windows.`  
`user@TOSHLP2 d:\xampp`  
`# mysqladmin.exe -u root -h localhost password "TheNewPasswordHere"`  
` `  
`user@TOSHLP2 d:\xampp`  
`#`  

(3) Open the MySQL ini file (D:\xampp\mysql\bin\my.ini) and put the password in:

`[client]`  
`password	=  "TheNewPasswordHere"`

(4) Go back to the control panel, stop and restart MySQL.

(5) Open the phpMyAdmin configuration file and put the password there as well.  My config file is at: D:\xampp\phpMyAdmin\config.inc.php.

`$cfg['Servers'][$i]['password'] = 'TheNewPasswordHere';`

