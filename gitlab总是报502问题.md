1.修改/etc/gitlab/gitlab.rb 
unicorn[‘port’] = 9090 
再gitlab-ctl reconfigure 重启配置，这样GitLab服务器就可以正常运行了。

2.官方建议 
sudo gitlab-ctl restart sidekiq  
sudo gitlab-ctl hup unicorn
