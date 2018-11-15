```
启动MySQL
systemctl start mysqld
```
- 遇到这种问题先看系统日志是怎么描述的`cat /var/log/mysqld.log`

- 我遇到的问题是预设的内存太大了，我的虚拟服务器只有1G，但是那个预设的的有1G多，所以我需要改`innodb_buffer_pool_size = `

- ERROR 1819 (HY000): Your password does not satisfy the current policy requirements  
- 加密方式变化Mysql8和mysql5.7不一样
```
   set global validate_password.policy=0;
   set global validate_password.length=8;
   mysql_secure_installation
```
- 注意查看防火墙是否开启，端口是否授权

