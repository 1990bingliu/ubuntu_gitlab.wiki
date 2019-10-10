```
# 在root下执行
# 删除服务
gitlab-runner uninstall
# 添加服务
gitlab-runner install --working-directory /home/jack --user jack
# 重启服务
gitlab-runner restart
# 查看状态
gitlab-runner status
输出：gitlab-runner: Service is running!
# 查看是否生效
ps -ef | grep gitlab-runner
输出：root     17454     1  0 Mar23 ?        01:18:03 /usr/bin/gitlab-runner run --working-directory /home/jack --config /etc/gitlab-runner/config.toml --service gitlab-runner --syslog --user jack
# 默认的 如下
# root       790     1  0 12:32 ?        00:00:04 /usr/lib/gitlab-runner/gitlab-runner run --working-directory /home/gitlab-runner --config /etc/gitlab-runner/config.toml --service gitlab-runner --syslog --user gitlab-runner
```

* 删除注册信息 `sudo gitlab-runner unregister --name "名称" `
* 查看注册列表 `sudo gitlab-runner list`