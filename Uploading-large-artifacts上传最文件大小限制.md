Gitlba CI. Uploading large artifacts is failed.
默认最大是 100MB
```
# grep -r client_max_body_size  /etc/gitlab/gitlab.rb /var/opt/gitlab/nginx/conf/*
/etc/gitlab/gitlab.rb:nginx['client_max_body_size'] = '1024m'
/var/opt/gitlab/nginx/conf/gitlab-http.conf:  client_max_body_size 1024m;
```
Shouldn't this also be configurable in /etc/gitlab/gitlab.rb ... or is it

使用root登录到gitlab
> setting > CI/CD 配置 > 修改 Maxin artifacts size(MB)
