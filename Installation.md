Installing NorthStar C2 Web GUI is fairly easy.All you need is a web server capable of running PHP7 and MySQL along with it.The **install.sh** script has been tested and confirmed working on the following operating systems:

1. Ubuntu Server 14.04
2. Ubuntu Server 16.04
3. Ubuntu Server 20.04
4. Kali Linux 2019.4
5. Kali Linux 2020.2
6. Parrot OS Security 4.9.1

If you'd like to install NorthStar C2 on Microsoft Windows, please see [Windows Installation](https://github.com/EnginDemirbilek/NorthStarC2/wiki/Installation#windows-installation)

# Manual Installation
Should you encounter any problems during auto installation or your UNIX operating system is not currently supported for auto installation, manual installation is just like installing any other web application with a database.
<br>
<br>
Install the necessary packages
<br>
`apt-get install apache2 php libapache2-mod-php php-mysql mysql-server`
<br>
<br>
Clone the repo
<br>
`git clone https://github.com/EnginDemirbilek/NorthStarC2.git`
<br>
<br>
Create a database and import northstar.sql 
<br>
` cd /NorthStarC2 `
<br>
` sudo mysql -h localhost -u root -p `
<br>
<br>
If you're using MariaDB, you need to execute the following query:
<br>
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';`
<br>
<br>
If you're using MySQL, you need to execute the following query:
<br>
`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';`
<br>
<br>
After that, just go ahead as instructed below:
<br>
` CREATE DATABASE databasename; `
<br>
` USE databasename; `
<br>
` SOURCE northstar.sql ` (Specify full path!)
<br>
`INSERT INTO users(username,password) values('usernamehere',MD5('NorthyBoiPASSWORDHERENorthyBoi'));`
<br>
<br>
Edit the **conn.php** file
``` 
username = "root"
password = "password"
dbname = "databasename"
``` 
Copy the php files into the web server directory.
<br>
If you have any other web application running, please remove them from /var/www/html/ dir.
<br>
` cp -r /home/user/NorthStarC2/* /var/www/html/ `
<br>
<br>
Change owner of the web server directory
<br>
` chown -R www-data:www-data /var/www/html `
<br>
<br>
**For security reasons**, you should edit the /etc/mysql/my.cnf file accordingly:
<br>
Under the [mysql] line
<br>
bind-address = 127.0.0.1
<br>
skip-networking
<br>
<br>
**For security reasons**, you should edit the /etc/apache2/apache2.conf file accordingly:
<br>
```
<Directory /var/www/>
        Options -Indexes
        AllowOverride None
        Require all granted
</Directory>
```

**In case directory listing remains enabled, Do not delete index.html files under /files/ and /sfiles/!**


Start the services

``` 
systemctl start mysql 
systemctl start apache2
```

You can also enable them if you want NorthStar C2 to start on boot

``` 
systemctl enable mysql
systemctl enable apache2
``` 
<br>
If you've done everything right, you should be able to navigate to http://127.0.0.1/getin.php and login with the credentials you specified during the install 

# Windows Installation
We have tested and confirmed that NorthStar C2 server is operating as expected on
1. Windows Server 2019
2. Windows Server 2016
3. Windows Server 2012
4. Windows 10 1909
5. Windows 8


Download & install : [XAMP](https://www.apachefriends.org/index.html)
<br>
After the installation, start **Apache** and **MySQL**
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/xamp1.PNG">
<br>
<br>
Once they start up, download zip file from here and extract it under
<br>
**C:\XAMPP\htdocs**
<br>
<br>
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/xamp2.PNG">
<br>
<br>
After the extraction, go back to XAMPP Control Panel and click **Shell**
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/xamp3.PNG">
<br>
<br>
Log into mysql service
<br>
`mysql -h localhost -u root -p`
<br>
MariaDB does not have a default root password so we have to assign one:
<br>
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';`
<br>
<br>
After that, we need to create a database and import **northstar.sql** into it
<br>
`CREATE DATABASE northstar;`
<br>
`USE northstar;`
<br>
`SOURCE C:\xampp\htdocs\northstar.sql`
<br>
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/xamp4.PNG">
<br>
<br>
Execute the following query to create a user for web GUI : 
<br>
`INSERT INTO users(username,password) values('usernamehere',MD5('NorthyBoiPASSWORDHERENorthyBoi'));`
<br>
<br>
Edit the C:\xampp\conn.php 
<br>
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/xamp5.PNG">
<br>
<br>
Thats it! If you've done everything right, you should be able to navigate to http://127.0.0.1/getin.php and login with the credentials you specified during the install