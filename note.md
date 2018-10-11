# 关闭命令如下
`sudo gitlab-ctl stop unicorn`

`sudo gitlab-ctl stop sidekiq`

`sudo gitlab-ctl stop nginx`
# 启动命令如下
`sudo gitlab-ctl start unicorn`

`sudo gitlab-ctl start sidekiq`

`sudo gitlab-ctl start nginx`

# 备份指令
`gitlab-rake gitlab:backup:create`

# 重置gitlab数据（清空数据库及仓库） 
`gitlab-rake gitlab:setup`

# 备忘路径

gitlab的配置文件路径 `/etc/gitlab/gitlab.rb`

gitlab集成的nginx的配置路径 `/var/opt/gitlab/nginx/conf/gitlab-http.conf`

gitlab仓库的默认目录：/var/opt/gitlab/git-data/repositories

gitlab默认备份目录： /var/opt/gitlab/backups

gitlab版本查看 : cat /opt/gitlab/embedded/service/gitlab-rails/VERSION