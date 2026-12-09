git教程
git init 初始化本地仓库
git remote add origin   +远程仓地支 添加远程主仓地支 fetch/pull and push 
git remote add upstream +远程仓地支 添加fork仓地支   fetch/pull 
git remote -v  所有查看远程

git fetch 远程仓 [远程仓分支] 获取远程仓最新提交，不更改本地
git merge 远程仓 [远程仓分支] 合并远程代码到本地 

git pull origin main 下载并合并到本地等价于 git fetch + git merge 


git reset --hard  origin/main 以远程仓main分支覆盖本地 必须先git fetch

git rebase -i HEAD~ n   合并commit  pick保留commit， s是合并到上一条， d删除commit
git rebase --abort 若rebase出错，第二次前先执行 

git rebase origin/main  同步远程仓+将要提交的feature 前提 git fetch 远程仓

git push 远程仓  本地分支：远程分支

git checkout -b 切换分支 新版本：git switch -c 

git branch 创建分支  -d 删除本地分支   -a 查看现存分支
git push origin --delete 删除远程分支

#################
远程仓与本地仓两个分支相互隔离
git switch --orphan master
git rm --cached -r .        # 把已经跟踪的全部从暂存区撤掉，磁盘文件不动
git add 修仙传相关的文件     # 只加你想要的那部分
git commit -m "新增修仙传"
git push --force-with-lease origin 
################

