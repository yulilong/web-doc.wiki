
## 一、git的配置规范   

### 1. 必要配置   

```
git config --global core.editor vim                      # 使用VIM编辑器编辑作为GIT的默认编辑器
git config --global credential.helper store              # 存储credential(凭证)，自动保存远程仓库账号密码
git config --global core.quotepath false                 # 关闭对0x80以上的字符进行quote， 解决git的中文乱码问题。
git config --global core.autocrlf true                   # 自动转换LF和CRLF(不同操作系统换行不同问题)。
git config --list                                        # 查看上面的配置
```   

2. 推荐配置(建议)    

这里推荐的配置是为了Git操作方便的。    
```
// git命令使用别名简化
git config --global alias.co checkout                    # GIT命令别名 方便操作快捷
git config --global alias.ci commit                      # GIT命令别名 方便操作快捷
git config --global alias.st status                      # GIT命令别名 方便操作快捷
git config --global alias.br branch                      # GIT命令别名 方便操作快捷
```

## 二、clone克隆仓库的方式   

### 推荐使用