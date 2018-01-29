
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

## 四、 提交信息的格式    

每次提交，Commit message 都包括三个部分：header，body 和 footer。    
其中，header 是必需的，body 和 footer 可以省略。    
不管是哪一个部分，任何一行都不得超过72个字符（或100个字符）。这是为了避免自动换行影响美观。    
```
# header(标题行)：建议50个字符以内，描述主要变更内容
#
# body(主体内容)：更详细的说明文本，建议72个字符以内。 需要描述的信息包括:
# * 为什么这个变更是必须的? 它可能是用来修复一个bug，增加一个feature，提升性能、可靠性、稳定性等等
# * 他如何解决这个问题? 具体描述解决问题的步骤
# * 是否存在副作用、风险? 
#
# footer(尾部)：如果需要的化可以添加一个链接到issue地址或者其它文档，或者关闭某个issue。
```

### header    

Header部分只有一行，包括三个字段：type（必需）、scope（可选）和subject（必需）。     

* type: 用于说明 commit 的类别，只允许使用下面7个标识。     
> - feat：新功能（feature）    
> - fix：修补bug   
> - docs：文档（documentation）   
> - style： 格式（不影响代码运行的变动）   
> - refactor：重构（即不是新增功能，也不是修改bug的代码变动）   
> - test：增加测试   
> - chore：构建过程或辅助工具的变动   
> 如果type为feat和fix，则该 commit 将肯定出现在 Change log 之中。其他情况（docs、chore、style、refactor、test）由你决定，要不要放入 Change log，建议是不要。     

* scope: scope用于说明 commit 影响的范围，比如数据层、控制层、视图层等等，视项目不同而不同。   
> 如果你的修改影响了不止一个scope，你可以使用*代替。     

* subject: commit 目的的简短描述，不超过50个字符。       

### body    

Body 部分是对本次 commit 的详细描述，可以分成多行。       
> - 使用第一人称现在时，比如使用change而不是changed或changes。   
> - 应该说明代码变动的动机，以及与以前行为的对比。    

### footer   

Footer 部分只用于以下情况：     
> - 不兼容变动: 如果当前代码与上一个版本不兼容，则 Footer 部分以BREAKING CHANGE开头，后面是对变动的描述、以及变动理由和迁移方法。   
> - 关闭 Issue: 如果当前 commit 针对某个issue，那么可以在 Footer 部分关闭这个 issue 。    
> - Revert: 还有一种特殊情况，如果当前 commit 用于撤销以前的 commit，则必须以revert:开头，后面跟着被撤销 Commit 的 Header。   

***[提交信息规范参考](https://segmentfault.com/a/1190000009048911)*** 

## 五、 拉取代码     

由于是多人协作开发代码，有的时候产生无用的提交信息（合并信息），如果合并没有冲突，则没有必要保留合并记录，可使用如下命令取消合并。    

```
//如果冲突了，可取消拉取，然后使用git pull 命令拉取代码，提交合并信息。    
git pull --rebase    
```