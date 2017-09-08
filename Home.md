第一节。如何在centos7上装mysql
1)下载包 
wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm;
2)安装包
安装mysql-community-release-el7-5.noarch.rpm包；
#sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm
3)安装mysql
#sudo yum install mysql-server
4)启动mysql服务
# service mysqld start
# lsof -i:3306
# service mysqld status
5）建密码
mysql -uroot -p
password:(默认空）
use mysql
UPDATE user SET Password=PASSWORD('123456') where USER='root';
flush privileges;
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root' WITH GRANT OPTION;
exit
systemctl stop firewalld
--OVER
