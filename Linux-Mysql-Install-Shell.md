## 前言
上文提到了mysql自动化安装部署问题，通过`shell脚本`执行安装，省去手敲`shell`、`SQL`脚本步骤。


## 具体思路
>	1.解压安装包
2.移至`/usr/local/mysql`路径下
3.授权mysql...
4.执行安装命令
5.从安装日志获取初始密码，登陆Mysql
6.执行更改mysql密码，增加用户等Sql
7.重启

------------

##登陆`mysql`方式
###方式一
> 1.前面安装步骤配置`/etc/my.cnf`配置文件：`skip-grant-tables`;
2.执行绵密登陆，然后更新密码即可！

###方式二
> 1.直接从mysql.log日志文件中获取初始密码
2.登陆Mysql执行sql即可

以上两种方式否可。

------------

## shell脚本
```
#!/bin/bash
#description: mysql server driver
cd $(dirname $0)
SHELL_PATH=$(pwd)
cd $(dirname $0)/..
cur_dir=$(pwd)
echo ${cur_dir}
cd $(dirname $0)/..
package_path=$(pwd)
echo ${package_path}

echo "init start"
MySQL_PATH=/usr/local/mysql
##停止mysql服务
if [ -n "$(ps -ef |grep mysql/[bin/mysqld] |grep mysql[/data] | grep 'mysql')" ]; then
     cd $MySQL_PATH
	 sh ./support-files/mysql.server stop &
fi;
# MySQL 安装日志信息
# 后续会从此日志文件获取mysql初始密码
log=$MySQL_PATH/mysql.log
# MySQL压缩包路径
MySQLPath=$package_path/Mysql/mysql-5.7.33-linux-glibc2.12-x86_64.tar.gz
# sql 文件
sqlfile=$SHELL_PATH/updatPassword.sql
echo "$sqlfile"

# 卸载系统⾃带的MARIADB
# rpm -qa|grep mariadb |xargs yum remove -y > /dev/null

# 解压MYSQL安装包
echo '===================================='
echo 'unzip mysql...'

tar -zxf $MySQLPath -C /usr/local/
mv /usr/local/mysql-5.7.33-linux-glibc2.12-x86_64 $MySQL_PATH
if [ $? -ne 0 ];then
echo 'MySQL unzip failed!!!'
exit
else
echo '===================================='
echo 'Unpack the success!'
fi

# 创建MYSQL⽤户和⽤户组
groupadd mysql
useradd -g mysql mysql
mkdir  $MySQL_PATH/data
chown -R mysql:mysql $MySQL_PATH
chmod 750 $MySQL_PATH/data
echo '===================================='
echo 'User created successfully!'

# MYSQL的配置文件
# 注意选择的方式,选择是否配置#skip-grant-tables
cat > /etc/my.cnf << EOF
[mysql]
# 设置mysql客户端默认字符集
default-character-set=utf8mb4
[client]
port       = 3310
socket     = /tmp/mysql.sock
[mysqld]
port       = 3310
server-id  = 3310
user       = mysql
socket     = /tmp/mysql.sock
# 设置mysql的安装目录
basedir    = /usr/local/mysql
# 设置mysql数据库的数据的存放目录
datadir    = /usr/local/mysql/data
innodb_data_home_dir =/usr/local/mysql/data
innodb_log_group_home_dir =/usr/local/mysql/data
#设置mysql数据库的日志及进程数据的存放目录
log-error =/usr/local/mysql/mysql.log
pid-file  =/usr/local/mysql/mysql.pid
# 服务端使用的字符集默认为8比特编码
character-set-server=utf8mb4
lower_case_table_names=1
autocommit =1
default_authentication_plugin = mysql_native_password
##################以上要修改的########################
skip-external-locking
sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
#skip-grant-tables
EOF
chmod 644 /etc/my.cnf

if [ $? -ne 0 ];then
echo 'Failed to write the my.cnf configuration file!!!'
exit
else
echo '===================================='
echo 'my.cnf configuration success!'
echo '===================================='
fi

# 开始安装 MYSQL
cd /usr/local/mysql
./bin/mysqld --initialize --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data 2>&1 | tee $log

# 获取 root 初始密码
InitialPassword=`tail -1 $log |awk '{print $NF}'`
echo "$InitialPassword"
# 复制启动脚本到资源⽬录，并修改 basedir 和 datadir 为对应⽬录
cp ./support-files/mysql.server /etc/init.d/mysqld
sed -i '46s/basedir=/basedir=\/usr\/local\/mysql/g' /etc/init.d/mysqld
sed -i '47s/datadir=/datadir=\/usr\/local\/mysql\/data/g' /etc/init.d/mysqld
if [ $? -ne 0 ];then
echo 'Failed to replace /etc/init.d/mysqld!!!'
exit
else
echo '===================================='
echo '/etc/init.d/mysqld successfully modified!'
echo '===================================='
fi

# 设置MYSQL系统服务并开启自启
chmod +x /etc/init.d/mysqld
# chkconfig --add mysqld

# 启动MYSQLD
#service mysqld restart
/etc/init.d/mysqld restart

# 检查 MySQL 服务是否启动成功
netstat -ntlp | grep 3310
if [ $? -ne 0 ];then
echo 'MySQL Boot failure!!!'
exit
else
echo '===================================='
echo 'start MySQL successfully!'
fi

# 将 MYSQL 的 BIN 目录加入 PATH 环境变量
echo "export PATH=\$PATH:/usr/local/mysql/bin" >> ~/.bash_profile
echo "export PATH=\$PATH:/usr/local/mysql/bin" >> ~/.profile
source ~/.bash_profile
source ~/.profile

if [ $? -ne 0 ];then
echo 'Variable write failed!!!'
exit
else
echo '===================================='
echo 'Variable write successful!'
echo '===================================='
fi

# 登陆MYSQL，并执行SQL命令
##方法一 初始密码登陆 通过获取文件sql执行
#mysql -u root  -D mysql-p"$InitialPassword" --connect-expired-password < $sqlfile 2> /dev/null

##方法二 免密登陆 通过EOF执行
#mysql -u root -p'' -D mysql --connect-expired-password <<EOF
mysql -u root -p''  -D mysql <<EOF
flush privileges;
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '123456';
CREATE USER 'admin'@'%' IDENTIFIED with mysql_native_password  BY '123456';
grant all privileges on *.* to 'admin'@'%' with grant option;
select user,host,plugin,authentication_string from user;
flush privileges;
EOF

##更新配置去掉绵密登陆
/etc/init.d/mysqld stop
sudo sed -i 's/skip-grant-tables/#skip-grant-tables/g' /etc/my.cnf
chmod 644 /etc/my.cnf
if [ $? -ne 0 ];then
echo 'Failed to update the my.cnf configuration file!!!'
exit
else
echo '===================================='
echo 'my.cnf configuration update success!'
echo '===================================='
fi
##重启服务
/etc/init.d/mysqld restart

if [ $? -ne 0 ];then
echo 'fail to perform MySQL operation!!!'
exit
else
echo -e "install mysql-------------------------------------------------\033[32m[success]\033[0m"
echo '===================================='
echo 'All operations were successful and can be connected through Navicat!!!'
echo '===================================='
fi
```


------------

## UpdatPassword.sql 文件如下
```
flush privileges;
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '123456';
CREATE USER 'admin'@'%' IDENTIFIED with mysql_native_password  BY '123456';
grant all privileges on *.* to 'admin'@'%' with grant option;
select user,host,plugin,authentication_string from user;
flush privileges;
```

------------

