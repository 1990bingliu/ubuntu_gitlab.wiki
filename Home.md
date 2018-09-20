# Install Gitlab
`sudo apt-get update`
* 1安装必要依赖
`sudo apt-get install -y curl openssh-server ca-certificates postfix`

* 2添加gitlab的安装包及库
`curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash`

* 3安装gitlab (or: sudo apt-get install gitlab-ce)
`sudo EXTERNAL_URL="http://gitlab.example.com" apt-get install gitlab-ce`

* 4 配置文件修改
`sudo gedit /etc/gitlab/gitlab.rb`

#EXTERNAL_URL="http://your.host.local"  #gitlab上面使用的http或者ssh地址的域名或者ip地址，可包含端口号

* 5 重置所有配置
`sudo gitlab-ctl reconfigure`

* 6 重启gitlab
`gitlab-ctl restart`
