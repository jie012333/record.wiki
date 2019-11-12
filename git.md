# Git快捷键



### git基础快捷键

初始化：创建一个git仓库，创建之后就会在当前目录生成一个.git的文件

```
git init 
```

查看git库的状态，未提交的文件分为两种: add过已经在缓冲区的，未add过的

```
git status			--红色为未add的，绿色的是缓冲区的
```

把文件添加到缓冲区

```
git add filename	--单文件
git add .			--所有文件
git add --all		--所有文件(包括手动删除的文件)
```

删除文件

```
git rm filename
```

提交缓冲区的所有修改到仓库

```
git commit -m "说明"
```

比较：如果文件修改了，还没有提交，就可以比较文件修改前后的差异

```
git diff filename
```

查看日志

```
git log
```

版本回退：可以将当前仓库回退到历史的某个版本

```
git reset
 ~git reset --hard HEAD^   --回退到上一个版本(HEAD代表当前版本，有一个^代表上一个版本，以此类推)
 ~git reset --hard a121	   --回退到指定版本(其中d7b5是想回退的指定版本号的前几位)
```

查看命令历史：查看仓库的操作历史

```
git reflog
```

查看已经被提交的

```
git ls-files
```



### git分支管理

查看分支的情况，前面带*号的就是当前分支

```
git branch
```

创建分支

```
git branch 分支名
```

切换分支

```
git checkout 分支名
```

创建分支并切换到创建的分支

```
git checkout -b 分支名
```

合并某分支的内容到当前分支

```
git merge 分支名
```

删除分支

```
git branch -d 分支名
```

查看分支合并

```
git log --graph
```

注：如果两个分支同时进行了同一个文件的修改和提交，在merge时就会产生冲突，先要手动打开文件解决冲突，再提交，就相当于进行了merge。



### 标签

新建标签，默认为最新版本，后面加上版本号参数则可指定版本增加标签

```
git tag 标签名 版本号
```

查看所有标签

```
git tag
```

查看标签的详细信息

```
git show 标签名
```

将tag提交到远端仓库

```
git push origin --tags		--推送所有tag
git push origin v1.0		--推送某个tag
```



### git远程仓库相关命令

拷贝远程仓库到本地

```
git clone https://github.com/jie012333/record.wiki.git
```

查看远程仓库

```
git romote -v
```

添加远程仓库

```
git remote add [name] [url]
```

删除远程仓库

```
git remote rm [name]
```

修改远程仓库

```
git remote set-url push [name] [url]
```

从远端库更新内容到本地

```
git pull
```

将本地仓库内容推送到远端仓库

```
git push origin master
```



### 常见问题

1、git提交被拒绝，提示（non-fast-forward）

解决方法：

```
git fetch origin [远程分支名]   --获取远程分支的修改
git merge origin [远程分支名]   --合并远程分支
git pull origin  [远程分支名]   --更新本地分支
```

