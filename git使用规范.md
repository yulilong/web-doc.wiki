
## 一、git的配置规范   

### 1. 必要配置   

```
git config --global core.editor vim                      # 使用VIM编辑器编辑作为GIT的默认编辑器
git config --global credential.helper store              # 存储credential(凭证)，自动保存远程仓库账号密码
git config --global core.quotepath false                 # 关闭对0x80以上的字符进行quote， 解决git的中文乱码问题。
git config --global core.autocrlf true                   # 自动转换LF和CRLF(不同操作系统换行不同问题)。
git config --list                                        # 查看上面的配置
```   

### 2. 推荐配置(建议)    

这里推荐的配置是为了Git操作方便的。    
```
// git命令使用别名简化
git config --global alias.co checkout                    # GIT命令别名 方便操作快捷
git config --global alias.ci commit                      # GIT命令别名 方便操作快捷
git config --global alias.st status                      # GIT命令别名 方便操作快捷
git config --global alias.br branch                      # GIT命令别名 方便操作快捷
```

## 二、clone克隆仓库的方式   

### 推荐使用HTTP方式克隆仓库，简单方便。SSH需要配置公钥等操作麻烦。    

## 三、分支的使用   

### 1. master分支   

一般每个git仓库中都会有一个默认的`master`仓库，我们把master库认作为主分支，并且随时都是一个预备生产状态。   
master分支一般都是生产环境的代码，也就是release版本，tag标签也是在这个分支打。       

### 2. develop分支   

develop分支一般是主开发分支，develop分支源码始终体现下个发布版的最新软件变更。     
当develop分支的源码到达了一个稳定状态待发布，所有的代码变更需要以某种方式合并到master分支，然后标记一个版本号。      

### 3. 其他分支   

这里的分支不是必须的，是有需要才会创建的分支。    
- 辅助性分支      
> 分支类型包括:功能分支,布分支,热修复分支等。   
> 与关键分支不同，这些分支总是有一个有限的生命期，因为他们最终会被移除。     

***[分支规范参考](https://www.oschina.net/translate/a-successful-git-branching-model)***    

![](http://p1ibqa9uh.bkt.clouddn.com/18-1-29/38482669.jpg)      

