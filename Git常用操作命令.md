#### submodule相关

**初始化和更新该项目引用的其他项目代码**（需要切换到项目的根目录）：

git submodule init

git submodule update



#### push相关

**提交代码**：

git add .

git commit -m "first commit"

git push origin HEAD:refs/for/分支名



#### reset相关

**保存修改在缓存区并回归**

git reset --soft commit-id

**清除回归之前的修改并回归**

git reset --hard commit-id



#### commit相关

**将当前的缓存区修改添加到上一次本地提交中**

git commit --amend

**拉取远程所有分支的最新提交**

git  remote update origin



#### branch相关

**查看所有分支**（本地+远程）

git branch -a

**查看所有分支的最新提交**

git branch -a -v

**查看当前分支的所有修改记录**

git log --oneline --graph

**创建并切换到本地分支**

 git checkout -b 分支名

**删除本地分支**temp

先切换到其他分支，然后执行

git checkout -d temp

**删除远程分支**

git push origin :feature



#### stash相关

**缓存修改文件到堆栈**

git stash save "备注信息"

**默认删除栈顶**，+id则删除指定的stash

git stash drop + id

**清除所有**stash

git stash clear 



#### clean相关

**清除Untracked files**

git clean -f -d



#### rebase相关

**将本地的多次提交合并为一个**，以简化提交历史

git rebase -i [start] [end]

或者使用 git rebase -i HEAD~4 合并最后4次提交为一个

start为合并分支c1 c2 c3为一次commit的前一次commit-id，end为想要合并多个成一个commit的最后一个commit-id

**实现步骤**：

- step1：切换到dev开发分支，创建一个本地分支temp，用于合并多条dev的commit数据

命令：git checout -b temp

- step2：合并多条dev的commit提交记录

命令：git rebase -i HEAD~number，之后在界面中操作commit记录，保留&删除。

- step3：之后会留在临时分支，需要rebase到temp分支。

- step4：切回到temp本地分支，执行git rebase 目标release分支

- step5：切到目标release分支，执行git merge temp分支，完成代码合并。[线rebase能保证merge记录为1条]

> p, pick: 保留该 commit。
>
> r, reword: 保留该 commit，可以修改 commit 的注释。
>
> e, eidt: 保留该 commit，但停下来修改该 commit （不仅仅是注释），可以用来解决 merge 冲突。
>
> s, squash: 将该 commit 和 前面一个 commit 合并。
>
> f, fixup: 将该 commit 和 前面一个 commit 合并，但不保留该提交的注释信息。
>
> x, exec: 执行 shell 命令。
>
> d, drop: 丢弃该 commit。