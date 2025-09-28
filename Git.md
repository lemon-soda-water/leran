# Git

## 概述

  Git 是一个免费的、开源的==分布式版本控制系统==，可以快速高效地处理从小型到大型的各种项目。 

  Git 易于学习，占地面积小，性能极快。 它具有廉价的本地库，方便的暂存区域和多个工作 流分支等特性。其性能优于 Subversion、CVS、Perforce 和 ClearCase 等版本控制工具。

### 何为版本控制

  版本控制是一种记录文件内容变化，以便将来查阅特定版本修订情况的系统。

  版本控制其实最重要的是可以记录文件修改历史记录，从而让用户能够查看历史版本， 方便版本切换。

### 为什么需要版本控制

  个人开发过渡到团队协作。

### 版本控制工具

#### 集中式版本控制工具

  CVS、SVN(Subversion)、VSS…… 

  集中化的版本控制系统诸如 CVS、SVN 等，都有一个单一的集中管理的服务器，保存 所有文件的修订版本，而协同工作的人们都通过客户端连到这台服务器，取出最新的文件或者提交更新。多年以来，这已成为版本控制系统的标准做法。 

  这种做法带来了许多好处，每个人都可以在一定程度上看到项目中的其他人正在做些什么。而管理员也可以轻松掌控每个开发者的权限，并且管理一个集中化的版本控制系统，要远比在各个客户端上维护本地数据库来得轻松容易。 

  事分两面，有好有坏。这么做显而易见的缺点是中央服务器的单点故障。如果服务器宕 机一小时，那么在这一小时内，谁都无法提交更新，也就无法协同工作。

![image-20220921140557084](D:/typora复制的图片/image-20220921140557084.png)

#### 分布式版本控制工具

  Git、Mercurial、Bazaar、Darcs…… 

  像 Git 这种分布式版本控制工具，客户端提取的不是最新版本的文件快照，而是把代码 仓库完整地镜像下来（本地库）。这样任何一处协同工作用的文件发生故障，事后都可以用 其他客户端的本地仓库进行恢复。因为每个客户端的每一次文件提取操作，实际上都是一次 对整个文件仓库的完整备份。 

  分布式的版本控制系统出现之后,解决了集中式版本控制系统的缺陷: 

1.  服务器断网的情况下也可以进行开发（因为版本控制是在本地进行的） 
2.  每个客户端保存的也都是整个完整的项目（包含历史记录，更加安全）

![image-20220921140730335](D:/typora复制的图片/image-20220921140730335.png)

### Git 简史

![image-20220921140827699](D:/typora复制的图片/image-20220921140827699.png)

### Git 工作机制

![image-20220921140855148](D:/typora复制的图片/image-20220921140855148.png)

### Git 和代码托管中心

  代码托管中心是基于网络服务器的远程代码仓库，一般我们简单称为远程库。

#### 局域网

  GitLab

#### 互联网

  GitHub（外网） 

  Gitee 码云（国内网站）



## Git 安装

  如果已经安装git，那么在Windows系统中，可以使用`git update-git-for-windows`

  官网地址： https://git-scm.com/ 查看 GNU 协议，可以直接点击下一步

  选择 Git 安装位置，要求是非中文并且没有空格的目录，然后下一步。

![image-20220921141940234](D:/typora复制的图片/image-20220921141940234.png)

  Git 选项配置，推荐默认设置，然后下一步。

![image-20220921141101410](D:/typora复制的图片/image-20220921141101410.png)

  Git 安装目录名，不用修改，直接点击下一步。

  Git 的默认编辑器，建议使用默认的 Vim 编辑器，然后点击下一步。

![image-20220921142041852](D:/typora复制的图片/image-20220921142041852.png)

  默认分支名设置，选择让 Git 决定，分支名默认为 master，下一步。

![image-20220921142057091](D:/typora复制的图片/image-20220921142057091.png)

  修改 Git 的环境变量，选第一个，不修改环境变量，只在 Git Bash 里使用 Git。

![image-20220921142115978](D:/typora复制的图片/image-20220921142115978.png)

  选择后台客户端连接协议，选默认值 OpenSSL，然后下一步。

![image-20220921142133182](D:/typora复制的图片/image-20220921142133182.png)

  配置 Git 文件的行末换行符，Windows 使用 CRLF，Linux 使用 LF，选择第一个自动 转换，然后继续下一步。

![image-20220921142149777](D:/typora复制的图片/image-20220921142149777.png)

  选择 Git 终端类型，选择默认的 Git Bash 终端，然后继续下一步。

![image-20220921142204998](D:/typora复制的图片/image-20220921142204998.png)

  选择 Git pull 合并的模式，选择默认，然后下一步。

![image-20220921142221935](D:/typora复制的图片/image-20220921142221935.png)

  选择 Git 的凭据管理器，选择默认的跨平台的凭据管理器，然后下一步。

![image-20220921142237255](D:/typora复制的图片/image-20220921142237255.png)

  其他配置，选择默认设置，然后下一步。

![image-20220921142253797](D:/typora复制的图片/image-20220921142253797.png)

  实验室功能，技术还不成熟，有已知的 bug，不要勾选，然后点击右下角的 Install 按钮，开始安装 Git。

  右键任意位置，在右键菜单里选择 Git Bash Here 即可打开 Git Bash 命令行终端。

  在 Git Bash 终端里输入 git --version 查看 git 版本，说明 Git 安装成功。

## Git 常用命令

| 命令名称                            | 作用                 |
| ----------------------------------- | -------------------- |
| git config --global user.nme 用户名 | 设置用户签名         |
| git config --global user.email 邮箱 | 设置用户签名         |
| git init                            | 初始化本地仓库       |
| git status                          | 查看本地仓库状态     |
| git add 文件名                      | 添加某个文件在暂存区 |
| git commit -m “日志信息” 文件名     | 提交本地仓库         |
| git reflog                          | 查看历史记录         |
| git reset --hard 版本号             | 版本穿梭             |

#### 设置用户签名

##### 基本语法

  git config --global user.name 用户名 

  git config --global user.email 邮箱

##### 案例实操

```bash
git config --global user.name soda
git config --global user.email soda@123.com
```

  签名的作用是区分不同操作者身份。用户的签名信息在每一个版本的提交信息中能够看 到，以此确认本次提交是谁做的。Git 首次安装必须设置一下用户签名，否则无法提交代码（git 不会去验证邮箱的真实性）。 

  **注意**：这里设置用户签名和将来登录 GitHub（或其他代码托管中心）的账号没有任何关系。

  在Windows系统中，可以在C盘下的用户文件夹下的用户名文件夹下找到`.gitconfig`文件，打开该文件，可以看到用户签名。

#### 初始化本地库

  git init

#### 查看本地库状态

  git status

  on branch master 表示当前在主分支

  no commits yet 表示目前没有commit信息

#### 添加暂存区

  git add 文件名

```bash
git add hello.text
```

  git status，再次查看本地库状态

#### 提交本地库

  git commit -m "日志信息" 文件名

```bash
git commit -m "first commit" hello.text
```

#### 历史版本

  git reflog 查看版本信息

```bash
git reflog
```

  git log 查看版本详细信息

```bash
git log
```

#### 版本穿梭

  git reset --hard 版本号

```bash
git reset --hard 版本号
```

## Git 分支操作

### 什么是分支

  在版本控制过程中，同时推进多个任务，为每个任务，我们就可以创建每个任务的单独 分支。使用分支意味着程序员可以把自己的工作从开发主线上分离开来，开发自己分支的时 候，不会影响主线分支的运行。对于初学者而言，分支可以简单理解为副本，一个分支就是 一个单独的副本。（分支底层其实也是指针的引用）。

### 分支的好处

  同时并行推进多个功能开发，提高开发效率。 

  各个分支在开发过程中，如果某一个分支开发失败，不会对其他分支有任何影响。失败 的分支删除重新开始即可。

### 分支的操作

| 分支名称            | 作用                         |
| ------------------- | ---------------------------- |
| git branch 分支名   | 创建分支                     |
| git branch -v       | 查看分支                     |
| git checkout 分支名 | 切换分支                     |
| git merge 分支名    | 把指定的分支合并到当前分支上 |

#### 查看分支

  git branch -v

```bash
git branch -v
```

#### 创建分支

  git branch 分支名

```bash
git branch dev
```

  可以再次查看分支

```bash
git branch -v
```

  除了master分支，还有dev分支。

#### 切换分支

  git checkout 分支名

```bash
git checkout dev
```

  查看当前使用的分支

```bash
git branch -vv 
```

#### 合并分支

  在master分支进行合并，git merge 分支名

```bash
git merge dev
```

  如果是冲突合并

  冲突产生的原因： 合并分支时，两个分支在同一个文件的同一个位置有两套完全不同的修改。Git 无法替 我们决定使用哪一个。必须人为决定新代码内容。

  需要手动手动修改，打开冲突文件，修改冲突部分（直到把特殊符号修改掉）

  修改完冲突文件需要重新提交，不需要文件名

```bash
git commit -m "merge test"
```

## Git 团队协作机制

  团队内合作和跨团队合作

## GitHub 操作

  GitHub 网址：https://github.com

#### 创建远程仓库

![image-20220921171107406](D:/typora复制的图片/image-20220921171107406.png)

  点击New repository

  选择仓库名称和仓库的是否私有的。创建完成之后会有两种不同的协议HTTPS和SSH

#### 远程仓库操作

| 命令名称                           | 作用                                                      |
| ---------------------------------- | --------------------------------------------------------- |
| git remote -v                      | 查看当前所有远程地址别名                                  |
| git remote add 别名 远程地址       | 起别名                                                    |
| git push 别名 分支                 | 推送本地分支上的内容到远程仓库                            |
| git clone 远程地址                 | 将远程仓库的内容克隆到本地                                |
| git pull 远程库地址别名 远程分支名 | 将远程仓库对于分支最新内容拉下来后与 当前本地分支直接合并 |

##### 创建远程仓库别名

  git remote -v 查看当前所有远程地址别名

```bash
git remote -v
```

  创建别名：git remote add 别名 远程地址

```bash
git remote add git-demo https://github.com/xxx/xxx
```

##### 推送本地分支到远程仓库

  git push 别名 分支

```bash
git push git-demo master
```

##### 克隆远程仓库到本地

  git clone 远程地址

```bash
git clone git-demo https://github.com/xxx/xxx
```

##### 拉取远程仓库到本地

  git pull 远程库地址别名 远程分支名 

```bash
git pull https://github.com/xxx/xxx dev
```

### 邀请加入团队

  点击库的setting，点击Collaboorators，再点击中间的Add people，输入账号，添加人物

![image-20220921173742750](D:/typora复制的图片/image-20220921173742750.png)

  被加入的人需要同意加入。

### 跨团队协作

  将远程仓库的地址复制发给邀请跨团队协作的人，在其他团队的 GitHub 账号里的地址栏复制收到的链接，然后点击 Fork 将项目叉到自己的本地仓库。

### SSH 免密登录

  我们可以看到远程仓库中还有一个 SSH 的地址，因此我们也可以使用 SSH 进行访问。

  进入当前用户的家目录，右键打开git bash here。

```bash
# 注意：这里-C 这个参数是大写的 C
# rsa 是非对称加密
ssh-keygen -t rsa -C 邮箱
```

  敲击3次回车键

  在文件.ssh文件下有两个文件。id_rsa为私钥，id_rsa为公钥。

```bash
cd .ssh
```

  打开文件`id_rsa.pub`

```bash
cat id_rsa.pub
```

  打开后，复制公钥，点击用户头像→Settings→SSH and GPG keys，添加公钥。

  

```javascript
// 导入依赖包
//PORT = 5000
//MONGO_URL="mongodb://localhost:27017/chat"
const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');

// 创建服务器
const app = express();
// 导入环境变量到process对象上
require('dotenv').config();

// 解决跨域问题
app.use(cors());
// 将请求体转换为json对象
app.use(express.json());

// 连接数据库
mongoose.connect(process.env.MONGO_URL, {
  useNewUrlParser: true,
  useUnifiedTopology: true
}).then(() => {
  console.log("数据库连接成功");
}).catch(() => {
  console.log("数据库连接失败");
})

// 监听端口
app.listen(process.env.PORT,() => {
  console.log(`服务器启动成功，监听端口号为${process.env.PORT}`);
})
```













