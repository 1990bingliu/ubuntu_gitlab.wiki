# 使用rails工具打开终端
```
sudo gitlab-rails console production
user = User.where(id: 1).first
user.password = '新密码'
user.password_confirmation = '新密码'
user.save!
```