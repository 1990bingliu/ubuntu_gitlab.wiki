# 查看gitlab 数据库(postgresql)配置文件路径
```
cat /var/opt/gitlab/gitlab-rails/etc/database.yml
production:
  adapter: postgresql
  encoding: unicode
  collation:
  database: gitlabhq_production  //数据库名
  pool: 10
  username: 'gitlab'  //用户名
  password:
  host: '/var/opt/gitlab/postgresql'  //主机
  port: 5432
  socket:
  sslmode:
  sslrootcert:
  sslca:
```

# 查看运行postgresql的ubuntu用户名
```
[root@localhost ~]# cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
gitlab-www:x:496:493::/var/opt/gitlab/nginx:/bin/false
git:x:495:492::/var/opt/gitlab:/bin/sh
gitlab-redis:x:494:491::/var/opt/gitlab/redis:/bin/false
gitlab-psql:x:493:490::/var/opt/gitlab/postgresql:/bin/sh  //gitlab的postgresql用户
```

# 登录 postgresql数据库
```
$ sudo su
$ su gitlab-psql  #切换用户到gitlab-psql用户

$ psql -h /var/opt/gitlab/postgresql -d gitlabhq_production #登录到postgresql
```

# postgresql 常用操作命令
```
$ \l                #查看所有数据库 =mysql, show databases
$ \dt               #查看多表
$ \d [table name]   #查看表结构,无参数时表当前所有的数据表
$ \d+ [table name]  #查看表信息
$ \q                #退出
```
# 常用postgresql维护操作命令
```
#备份数据库dbname
pg_dump dbname > /usr/local/pgsql/backup/pg.dmp 
#删除数据库dbname 
dropdb dbname  
#创建新数据库（恢复之前需创建数据库） 
createdb dbname 
#恢复数据 
psql dbname < /usr/local/pgsql/backup/pg.dmp 
```