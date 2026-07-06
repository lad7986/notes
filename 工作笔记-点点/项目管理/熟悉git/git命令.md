**git笔记**：

1、git commit在head指针下新建一个节点

2、git switch把head指针指向某个节点或分支

3、git branch <name>在head指针处添加一个分支

3.1、git branch -f <name> <step>,例如git branch -f bugFix main~3，是移动分支bugFix为main的第三个父节点

4、git merge <name>,将<name>分支合并到head指向的分支，用于合并分支

5、git rebase <main> <branch>,将branch合并到main上

6、git reset <step>,head指针在本地回退到step的位置

6.1、git revert <step>，大家head指针回退到step的位置

7、git cherry-pick hashValue1 hashValue2，将两个节点依次放到head指针下面

7.1、git rebase -i <step>，step位置下面的所有节点都被列到可视化界面里，可以交互调整保留和删除



**不安全**git push --force不管远程是什么样，直接用本地的覆盖，“我这份代码才是真的，远程的都删掉。

**推荐**git push --force-with-lease,“如果这段时间没人动过远程分支，我才覆盖；否则不会覆盖。”



**想在已有分支上开新分支开发：**

git switch release/v47.0
git pull
git switch -c mybranch

之后开发的都是mybranch

**如果release/v47.0新加了功能，想同步到mybranch上，就把mybranch接到release/v47.0后面**

git rebase release/v47.0(先确保head指针是在mybranch上的)

**如果mybranch接在了错误位置上，或者想重置mybranch了**

git branch -f mybranch release/v47.0(丢弃对mybranch的一切修改，直接恢复到release/v47.0的状态)

git switch mybranch





## 没有写权限时的【正确、标准、公司级】流程

假设：

- 别人的分支：`origin/feature/login`
- 你 **没有 push 权限**

------

### 第一步：基于对方分支创建你自己的分支

```
git fetch origin
git checkout -b feature/login-fix-zhang origin/feature/login
```

此时：

```
你在本地分支：feature/login-fix-zhang
它的起点 = 别人的 feature/login
```

------

### 第二步：你修改、提交（完全正常）

```
git add .
git commit -m "Fix login UI scale issue"
```

------

### 第三步：推送你自己的分支（你有权限）

```
git push -u origin feature/login-fix-zhang
```

此时：

- GitLab 上出现 **你的新分支**
- **没有动任何别人的分支**

![image-20260109190232725](./git命令.assets/image-20260109190232725.png)

看看它的success和fail to load谁先，是不是先报错后success了



想看最近的提交然后回到过去

git log --oneline,最上面的的最近的提交，左侧是哈希值



rebase的时候遇到冲突，看具体情况是以谁为准，merge里的our是本地为准，there是远端为准

rebase里的there是本地为准，our是远端为准

完事之后再使用git push --force-with-lease,“如果这段时间没人动过远程分支，我才覆盖；否则不会覆盖。
