# 配置ssh私钥
1. step.1 查看是否已创建过私钥
```
$ cd ~/.ssh 
$ ls
id_rsa  id_rsa.pub  known_hosts
```
存在 `id_rsa` 及 `id_rsa.pub`,则可直接使用该ssh秘钥，不存在，则需要进行step.2步，创建ssh秘钥

2. step.2 
```
$ ssh-keygen -t rsa -C "abc@ex.com"
```

