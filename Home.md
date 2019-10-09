# Install Gitlab
`sudo apt-get update`
* 1安装必要依赖
`sudo apt-get install -y curl openssh-server ca-certificates postfix`

* 2添加gitlab的安装包及库
`curl -s https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash`

* 3安装gitlab (or: sudo apt-get install gitlab-ce)
`sudo EXTERNAL_URL="http://gitlab.example.com" apt-get install gitlab-ce`

* 4 配置文件修改
`sudo gedit /etc/gitlab/gitlab.rb`

#EXTERNAL_URL="http://your.host.local"  #gitlab上面使用的http或者ssh地址的域名或者ip地址，可包含端口号

* 5 重置所有配置
`sudo gitlab-ctl reconfigure`

* 6 重启gitlabr
`gitlab-ctl restart`

* 备忘
查看一gitlab状态 `sudo gitlab-ctl status`

```
run: alertmanager: (pid 25902) 1913s; run: log: (pid 25997) 1912s
run: gitaly: (pid 25706) 1916s; run: log: (pid 25734) 1916s
run: gitlab-monitor: (pid 25741) 1916s; run: log: (pid 25757) 1916s
run: gitlab-workhorse: (pid 25681) 1917s; run: log: (pid 25697) 1916s
run: logrotate: (pid 24198) 1963s; run: log: (pid 25699) 1916s
run: nginx: (pid 8647) 1423s; run: log: (pid 25768) 1915s
run: node-exporter: (pid 24634) 1950s; run: log: (pid 25733) 1916s
run: postgres-exporter: (pid 25926) 1913s; run: log: (pid 26008) 1912s
run: postgresql: (pid 22612) 2023s; run: log: (pid 25670) 1917s
run: prometheus: (pid 21180) 0s; run: log: (pid 25898) 1913s
run: redis: (pid 22415) 2029s; run: log: (pid 25743) 1916s
run: redis-exporter: (pid 24934) 1938s; run: log: (pid 25758) 1916s
run: sidekiq: (pid 19613) 1110s; run: log: (pid 25672) 1917s
run: unicorn: (pid 20690) 1077s; run: log: (pid 25671) 1917s
```

### 备忘
一般自动安装比较慢，很可能安装不成功
所以需要直接把安装包下载下来

安装包：https://packages.gitlab.com/gitlab/gitlab-ce

中文包：https://gitlab.com/xhang/gitlab/tree/12-3-stable-zh


### 使用国内镜像
```
Gitlab CE

curl https://packages.gitlab.com/gpg.key 2> /dev/null | sudo apt-key add - &>/dev/null
add below to file /etc/apt/sources.list.d/gitlab-ce.list
deb https://mirrors.tuna.tsinghua.edu.cn/gitlab-ce/ubuntu xenial main
sudo apt-get update
sudo apt-get install EXTERNAL_URL="http://ip or hostname" gitlab-ce
Gitlab CI Multi Runner

curl https://packages.gitlab.com/gpg.key 2> /dev/null | sudo apt-key add - &>/dev/null
add below to file /etc/apt/sources.list.d/gitlab-ce.list
deb https://mirrors.tuna.tsinghua.edu.cn/gitlab-ci-multi-runner/ubuntu xenial main
sudo apt-get update
sudo apt-get install gitlab-ci-multi-runner
Gitlab Runner

curl https://packages.gitlab.com/gpg.key 2> /dev/null | sudo apt-key add - &>/dev/null
add below to file /etc/apt/sources.list.d/gitlab-ce.list
deb https://mirrors.tuna.tsinghua.edu.cn/gitlab-runner/ubuntu xenial main
sudo apt-get update
sudo apt-get install gitlab-runner

```