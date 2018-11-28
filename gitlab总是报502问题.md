# 进入gitlab 总是报502错

# 解决办法
网上查了很多，都是说端口号被占用unicorn的端口号被占，修改`/etc/gitlab/gitlab.rb`配置(修改为8089)，重启动`$sudo gitlab-ctl reconfigure`即可

* 然而，修改过了，发现还有会出现502这个错.使用`$ gitlab-ctl status` 查看了一下状态，发现`unicorn`的 pid号一直在变，貌似并没有解决问题

* 再使用 `$ sudo lsof -i:8089` 发现并没有任何进程在使用该端口号啊

1.修改/etc/gitlab/gitlab.rb 
unicorn[‘port’] = 9090 
再gitlab-ctl reconfigure 重启配置，这样GitLab服务器就可以正常运行了。

2.官方建议 
sudo gitlab-ctl restart sidekiq  
sudo gitlab-ctl hup unicorn
