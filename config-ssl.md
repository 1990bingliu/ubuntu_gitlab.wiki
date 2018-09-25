# 开启ssl服务(手动配置)

1. step1 打开配置文件 `sudo gedit /etc/gitlab/gitlab.rb`
2. 启动nginx的ssl证书验证服务
```
nginx['enabled'] = true
nginx['redirect_http_to_https'] = true
nginx['ssl_certificate'] = "/etc/gitlab/ssl/you.gitlab.crt"
nginx['ssl_certificate'] = "/etc/gitlab/ssl/you.gitlab.key"
```
3. 配置生效 `sudo gitlab-ctl reconfigure`
