# 如何配置安装gitlab runner

#### 1.安装
```
curl https://packages.gitlab.com/gpg.key 2> /dev/null | sudo apt-key add - &>/dev/null
# add below to file /etc/apt/sources.list.d/gitlab-ce.list
# deb https://mirrors.tuna.tsinghua.edu.cn/gitlab-runner/ubuntu xenial main
sudo apt-get update
sudo apt-get install gitlab-runner
```

https://blog.csdn.net/WMSOK/article/details/80017467

### 2. 配置与GitLab CI 绑定

```
sudo gitlab-runner register
```

输入注册runner的相关信息
```
gitlab-ci-multi-runner register：执行注册命令
Please enter the gitlab-ci coordinator URL：输入 ci 地址
Please enter the gitlab-ci token for this runner：输入 ci token
Please enter the gitlab-ci description for this runner：输入 runner 名称
Please enter the gitlab-ci tags for this runner：设置 tag
Whether to run untagged builds：这里选择 true ，代码上传后会能够直接执行
Whether to lock Runner to current project：直接回车，不用输入任何口令
Please enter the executor：选择 runner 类型，这里我们选择的是 shell
```
> 注意：CI 的地址和令牌，在 项目 --> 设置 --> CI/CD --> Runner 设置
> 注意: tag需要记好，在创建.gitlab-ci.yml文件时，需要与每个stage下的tags对应，否则该阶段的脚步不会执行（一直显示pending）

注册成功的信息存在 `/etc/gitlab-runner/config.toml`
```
# /etc/gitlab-runner/config.toml
concurrent = 1
check_interval = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "build-server"
  url = "http://192.168.1.119/"
  token = "EkFD5w_8jfKyni7BBWx9"
  executor = "shell"
  [runners.custom_build_dir]
  [runners.cache]
    [runners.cache.s3]
    [runners.cache.gcs]
```

### 3. 启动
```
sudo gitlab-runner run
```
runner注册之后是需要启动的，命令sudo gitlab-runner run，否则你的pipeline将一直处于pending状态。




可通过`$ gitlab-runner list` 查看当前的runner

