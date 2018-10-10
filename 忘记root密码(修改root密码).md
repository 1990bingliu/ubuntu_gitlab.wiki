# 忘记root密码，重置root密码
使用rails工具打开终端
```
sudo gitlab-rails console production
```
完整的修改root密码操作ruby脚本
```
user = User.where(id: 1).first
user.password = '新密码'
user.password_confirmation = '新密码'
user.save!
```