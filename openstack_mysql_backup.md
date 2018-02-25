## MySQL 备份

## 准备

> * [MySQL toos](https://github.com/BillWang139967/mysql_tools)
> * 需要备份数据的服务器上安装 MySQL client
>   * yum -y install mysql
> * Controller 服务器上创建 MySQL 普通用户访问权限(在 MySQL 中执行)
>   * `GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'%' IDENTIFIED BY 'mypasswd' WITH GRANT OPTION;`
>   * `mysql -uroot -p123456 -e "GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'127.0.0.1' IDENTIFIED BY 'mypasswd' WITH GRANT OPTION;"`
>   * `flush privileges;`
