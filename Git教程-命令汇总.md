# Git 教程（廖雪峰）命令汇总

> **来源**：《Git 教程》，作者廖雪峰，2025-06-16 版
> **在线阅读**：https://liaoxuefeng.com/books/git/
> **说明**：本文把教程中出现的全部 Git 命令按章节整理，每条命令附一行说明；后半部分是分类速查表、常见报错对照表与典型工作流。命令中 `<file>`、`<branch>`、`<commit>` 等尖括号内容需替换为实际名称。

---

## 目录

- [一、安装与全局配置](#一安装与全局配置)
- [二、创建版本库](#二创建版本库)
- [三、提交：add / commit / status / diff](#三提交add--commit--status--diff)
- [四、查看历史与版本回退](#四查看历史与版本回退)
- [五、撤销修改与删除文件](#五撤销修改与删除文件)
- [六、远程仓库](#六远程仓库)
- [七、分支管理](#七分支管理)
- [八、工作现场：stash](#八工作现场stash)
- [九、标签管理](#九标签管理)
- [十、忽略文件 .gitignore](#十忽略文件-gitignore)
- [十一、配置别名](#十一配置别名)
- [十二、搭建私有 Git 服务器](#十二搭建私有-git-服务器)
- [十三、多远程库（GitHub + Gitee）](#十三多远程库github--gitee)
- [十四、命令速查表](#十四命令速查表)
- [十五、常见报错对照表](#十五常见报错对照表)
- [十六、完整工作流示例](#十六完整工作流示例)

---

## 一、安装与全局配置

Git 是分布式版本控制系统，每台机器都必须自报家门，因此安装后要先配置用户名和邮箱。

```bash
# 检查是否已安装（未安装时 Linux 会提示安装方法）
git

# 安装 Git
sudo apt install git          # Debian / Ubuntu
sudo yum install git          # RedHat 系
brew install git              # macOS（需先装 Homebrew）
scoop install git             # Windows（PowerShell 中，需先装 Scoop）

# 查看 Git 版本
git -v

# 配置全局用户名和邮箱（--global 表示对本机所有仓库生效；去掉则只对当前仓库生效）
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

# 让命令输出带颜色
git config --global color.ui true

# 包管理器升级 Git（原文写作 "update"，实际升级应为 upgrade / update）
sudo apt upgrade git
brew upgrade git
scoop update git
```

> 配置文件位置：全局配置在用户主目录的 `~/.gitconfig`（Windows 为 `%USERPROFILE%\.gitconfig`）；单个仓库的配置在 `.git/config`。

---

## 二、创建版本库

版本库（Repository，仓库）就是一个被 Git 管理的目录，其中的文件增删改都能被跟踪。

```bash
# 创建并进入一个空目录（普通 shell 命令，非 git 命令）
mkdir learngit
cd learngit
pwd                           # 显示当前目录

# 把当前目录变成 Git 仓库，会生成隐藏的 .git 目录
git init

# 查看隐藏的 .git 目录（-a 显示隐藏文件）
ls -ah
```

> 注意：`.git` 目录是 Git 管理版本库的核心，不要手动修改；Windows 下目录名（含父目录）不要用中文。

---

## 三、提交：add / commit / status / diff

Git 提交分两步：`git add` 把修改放入暂存区（stage），`git commit` 把暂存区内容提交到当前分支。

```bash
# 把文件添加到暂存区（可反复多次，添加多个文件）
git add readme.txt
git add file1.txt file2.txt file3.txt
git add .                     # 添加当前目录全部改动

# 把暂存区内容提交到仓库，-m 后跟本次提交说明
git commit -m "wrote a readme file"

# 查看仓库当前状态（工作区是否干净、哪些文件被修改/待提交）
git status

# 查看工作区与暂存区（或版本库）的差异
git diff                      # 工作区 vs 暂存区
git diff readme.txt           # 只看某个文件
git diff HEAD -- readme.txt   # 工作区 vs 版本库最新版本
```

> **为什么第二次修改没被提交？** 因为 `git commit` 只提交暂存区的内容。流程是「第一次修改 → add → 第二次修改 → commit」，第二次修改没 add 就不会被提交。想合并提交就再 `git add` 一次再 commit。
> `git add` 无任何输出就代表成功（Unix 哲学：没有消息就是好消息）。

---

## 四、查看历史与版本回退

`HEAD` 指向当前版本；`HEAD^` 是上一个版本，`HEAD^^` 是上上一个，`HEAD~100` 是往上 100 个版本。

```bash
# 查看提交日志（从最近到最远）
git log

# 每个提交只显示一行，输出更简洁
git log --pretty=oneline

# 查看命令历史（含 reset 记录），用于找回"未来"的版本
git reflog

# 回退到上一个版本
git reset --hard HEAD^

# 回退/前进到指定 commit（版本号写前几位即可）
git reset --hard 1094a

# reset 的三种模式
# --hard  回退到上个版本的已提交状态（工作区和暂存区都回退）
# --soft  回退到上个版本的未提交状态
# --mixed 回退到上个版本已添加但未提交的状态（默认）
```

> 回退后再想回到新版本：用 `git reflog` 找到原 commit id，再 `git reset --hard <id>`。Git 内部只是移动 `HEAD` 指针，所以版本穿梭非常快。

---

## 五、撤销修改与删除文件

按"错误处在哪个阶段"选择命令：工作区改乱 → `checkout --`；已 add 进暂存区 → `reset HEAD`；已 commit → 版本回退。

```bash
# 场景1：丢弃工作区中对某文件的修改，回到最近一次 commit 或 add 的状态
git checkout -- readme.txt

# 场景2：把已 add 到暂存区的修改撤销回工作区（unstage）
git reset HEAD readme.txt

# 删除文件（从工作区删除，属于普通 shell 命令）
rm test.txt

# 从版本库删除文件（等价于先 rm 再 git add）
git rm test.txt
git commit -m "remove test.txt"

# 误删后从版本库恢复文件到最新版本
git checkout -- test.txt
```

> `git checkout -- <file>` 中的 `--` 很重要：没有 `--` 就变成"切换分支"了。
> 注意：从未被添加到版本库就被删除的文件无法恢复。
> 场景3（已经 commit 到本地库）：用 `git reset --hard` 回退版本，前提是还没推送到远程。

---

## 六、远程仓库

本地与远程通过 SSH 加密传输，需要先生成 SSH Key 并把公钥添加到托管平台。

```bash
# 生成 SSH Key（一路回车使用默认值）
ssh-keygen -t rsa -C "youremail@example.com"

# 关联远程库，origin 是默认习惯命名
git remote add origin git@github.com:username/learngit.git

# 查看远程库信息（-v 显示详细地址）
git remote
git remote -v

# 删除/解除远程库关联（只是解除绑定，不删除远程服务器上的库）
git remote rm origin

# 第一次推送 master 分支所有内容，-u 同时建立本地与远程分支的关联
git push -u origin master

# 之后每次推送最新修改
git push origin master

# 从远程库克隆到本地（会得到完整版本库，并自动关联 origin）
git clone git@github.com:username/gitskills.git

# 拉取并合并远程更新
git pull

# 本地分支与远程分支建立跟踪关系
git branch --set-upstream-to=origin/dev dev
```

> 首次连接 GitHub 会出现 `The authenticity of host ... can't be established` 警告，输入 `yes` 确认即可，之后不再出现。
> SSH 地址（`git@...`）速度最快；HTTPS 地址每次推送要输口令，适合只开放 http 端口的环境。

---

## 七、分支管理

分支是 Git 的核心能力：创建、切换、删除分支都只是移动指针，瞬间完成。

```bash
# 查看所有分支（当前分支前有 * 号）
git branch

# 创建分支
git branch dev

# 切换分支（旧写法，与"撤销修改"共用 checkout，容易混淆）
git checkout master

# 创建并切换分支（旧写法，等价于 git branch dev + git checkout dev）
git checkout -b dev

# 创建并切换分支（新写法，推荐，语义更清晰）
git switch -c dev

# 直接切换到已有分支（新写法，推荐）
git switch master

# 把指定分支合并到当前分支
git merge dev

# 禁用快进模式合并，会生成一个 merge commit，历史中能看出分支痕迹
git merge --no-ff -m "merge with no-ff" dev

# 删除已合并的分支
git branch -d dev

# 强制删除未合并的分支（会丢失修改，慎用）
git branch -D feature-vulcan

# 查看分支合并图
git log --graph --pretty=oneline --abbrev-commit

# 把指定 commit 的修改"复制"到当前分支（修复 bug 复用）
git cherry-pick 4c805e2

# 变基：把本地未推送的分叉提交整理成一条直线
git rebase
```

> **解决冲突**：`git merge` 出现 `CONFLICT` 时，打开冲突文件，按 `<<<<<<<`、`=======`、`>>>>>>>` 标记手动改成想要的内容，然后 `git add` + `git commit` 即完成合并。用 `git merge --abort` 可放弃本次合并。
> **Fast-forward vs --no-ff**：快进模式删除分支后看不出曾经做过合并；`--no-ff` 会保留分支历史。
> **分支策略**：`master` 保持稳定、只用于发布；日常开发在 `dev` 上，各人再建自己的分支，定期合并回 `dev`。
> 本地新建的分支不推送到远程，对其他人是不可见的。

---

## 八、工作现场：stash

手头工作没写完却要临时切分支修 bug 时，用 `stash` 把工作现场"储藏"起来。

```bash
# 储藏当前工作现场（工作区和暂存区内容）
git stash

# 查看已储藏的列表
git stash list

# 恢复现场，但保留 stash 记录（需再手动 drop 清理）
git stash apply

# 恢复指定的 stash
git stash apply stash@{0}

# 恢复现场并同时删除该 stash 记录（推荐）
git stash pop

# 删除某条 stash 记录
git stash drop
```

> 典型用法：`git stash` → 切到 master 建 `issue-101` 修 bug → 合并 → 切回 dev → `git stash pop`。

---

## 九、标签管理

标签是指向某个 commit 的"不能移动的指针"，用于标记发布版本（如 v1.0）。

```bash
# 查看所有标签（按字母排序，不是时间顺序）
git tag

# 在当前最新提交上打标签
git tag v1.0

# 给指定 commit 补打标签
git tag v0.9 f52c633

# 创建带说明的标签（-a 指定标签名，-m 指定说明）
git tag -a v0.1 -m "version 0.1 released" 1094adb

# 查看标签详细信息
git show v0.9

# 删除本地标签（标签默认只在本地，可安全删除）
git tag -d v0.1

# 推送单个标签到远程
git push origin v1.0

# 一次性推送全部未推送的本地标签
git push origin --tags

# 删除远程标签（先删本地，再用 push 删除远程）
git tag -d v0.9
git push origin :refs/tags/v0.9
```

---

## 十、忽略文件 .gitignore

把不需要进版本库的文件写进仓库根目录的 `.gitignore`，Git 就会自动忽略。

```bash
# 强制添加被 .gitignore 忽略的文件
git add -f App.class

# 检查某文件被 .gitignore 的哪条规则忽略了（-v 显示行号）
git check-ignore -v App.class
```

`.gitignore` 示例：

```gitignore
# Windows 自动生成的文件
Thumbs.db
ehthumbs.db
Desktop.ini

# Python 编译产物
*.py[cod]
*.so
*.egg
*.egg-info
dist
build

# 自己的敏感配置
db.ini
deploy_key_rsa

# 例外规则：! 表示不排除
!.gitignore
!App.class
```

> `.gitignore` 本身应提交进版本库；它可以放在仓库任意目录，放在哪个目录就对哪个目录（含子目录）生效。

---

## 十一、配置别名

给常用命令起短名字，减少敲键盘。

```bash
# 常用简写
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.ci commit
git config --global alias.br branch

# 组合命令别名：git unstage <file> 等价于 git reset HEAD <file>
git config --global alias.unstage 'reset HEAD'

# 显示最后一次提交
git config --global alias.last 'log -1'

# 彩色图形化日志
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

> 别名写在配置文件的 `[alias]` 段；删除别名直接删掉对应行即可。`--global` 对所有仓库生效，不加则只对当前仓库生效。

---

## 十二、搭建私有 Git 服务器

在 Linux（推荐 Ubuntu/Debian）上搭建私有裸仓库，供团队内部使用。

```bash
# 1. 安装 git
sudo apt install git

# 2. 创建运行 git 服务的专用用户
sudo adduser git

# 3. 收集所有成员公钥（id_rsa.pub）导入 /home/git/.ssh/authorized_keys，一行一个

# 4. 在 /srv 下初始化裸仓库（--bare 表示无工作区）
sudo git init --bare sample.git

# 5. 把仓库所有者改为 git 用户
sudo chown -R git:git sample.git

# 6. 禁用 git 用户的 shell 登录（编辑 /etc/passwd，把 /bin/bash 改为 /usr/bin/git-shell）

# 7. 在各自电脑上克隆
git clone git@server:/srv/sample.git
```

> 裸仓库没有工作区，服务器端只用于共享，通常以 `.git` 结尾。
> 公钥管理人多时用 Gitosis；需要像 SVN 那样精细控制权限时用 Gitolite。

---

## 十三、多远程库（GitHub + Gitee）

一个本地库可以同时关联多个远程库，用不同名称区分（`origin` 只是默认名）。

```bash
# 关联到 Gitee
git remote add origin git@gitee.com:username/learngit.git

# 同时关联 GitHub 和 Gitee（名称分别用 github / gitee）
git remote rm origin
git remote add github git@github.com:username/learngit.git
git remote add gitee git@gitee.com:username/learngit.git

# 分别推送
git push github master
git push gitee master
```

> 参与开源项目：先在网页上 Fork 到自己的账号，再 clone 自己账号下的仓库（否则没有推送权限），改完后发起 Pull Request。

---

## 十四、命令速查表

### 14.1 按对象分类

| 分类 | 命令 | 简要说明 |
| --- | --- | --- |
| 配置 | `git config --global user.name/user.email` | 设置全局用户信息 |
| 配置 | `git config --global color.ui true` | 彩色输出 |
| 配置 | `git config --global alias.st status` | 设置命令别名 |
| 仓库 | `git init` | 当前目录初始化为 Git 仓库 |
| 仓库 | `git clone <url>` | 克隆远程仓库到本地 |
| 提交 | `git add <file>` | 添加修改到暂存区 |
| 提交 | `git add -f <file>` | 强制添加被忽略的文件 |
| 提交 | `git commit -m "<msg>"` | 提交暂存区内容 |
| 状态 | `git status` | 查看仓库状态 |
| 状态 | `git diff` / `git diff HEAD -- <file>` | 查看差异 |
| 历史 | `git log` / `git log --pretty=oneline` | 查看提交历史 |
| 历史 | `git log --graph --pretty=oneline --abbrev-commit` | 图形化分支历史 |
| 历史 | `git reflog` | 查看命令历史（找回版本） |
| 回退 | `git reset --hard <commit>` | 回退到指定版本 |
| 撤销 | `git checkout -- <file>` | 丢弃工作区修改 |
| 撤销 | `git reset HEAD <file>` | 取消暂存（unstage） |
| 删除 | `git rm <file>` | 删除文件并加入暂存区 |
| 分支 | `git branch` | 查看分支 |
| 分支 | `git branch <name>` | 创建分支 |
| 分支 | `git switch <name>` / `git checkout <name>` | 切换分支 |
| 分支 | `git switch -c <name>` / `git checkout -b <name>` | 创建并切换分支 |
| 分支 | `git merge <name>` | 合并分支到当前分支 |
| 分支 | `git merge --no-ff -m "<msg>" <name>` | 禁用快进的合并 |
| 分支 | `git branch -d <name>` | 删除已合并分支 |
| 分支 | `git branch -D <name>` | 强制删除未合并分支 |
| 分支 | `git cherry-pick <commit>` | 复制指定提交到当前分支 |
| 分支 | `git rebase` | 变基，整理提交历史为直线 |
| 现场 | `git stash` | 储藏当前工作现场 |
| 现场 | `git stash list` | 查看储藏列表 |
| 现场 | `git stash pop` / `git stash apply` | 恢复现场（pop 会删除记录） |
| 现场 | `git stash drop` | 删除储藏记录 |
| 远程 | `git remote add <name> <url>` | 关联远程库 |
| 远程 | `git remote -v` | 查看远程库地址 |
| 远程 | `git remote rm <name>` | 解除远程库关联 |
| 远程 | `git push -u origin master` | 首次推送并建立跟踪 |
| 远程 | `git push origin <branch>` | 推送分支 |
| 远程 | `git pull` | 拉取并合并远程更新 |
| 远程 | `git branch --set-upstream-to=origin/<branch> <branch>` | 建立本地与远程分支跟踪 |
| 标签 | `git tag` | 查看标签 |
| 标签 | `git tag <name> [<commit>]` | 打标签 |
| 标签 | `git tag -a <name> -m "<msg>"` | 打带说明的标签 |
| 标签 | `git show <tagname>` | 查看标签详情 |
| 标签 | `git tag -d <name>` | 删除本地标签 |
| 标签 | `git push origin <tag>` / `--tags` | 推送标签 |
| 标签 | `git push origin :refs/tags/<tag>` | 删除远程标签 |
| 忽略 | `git check-ignore -v <file>` | 查看被哪条忽略规则命中 |
| 服务器 | `sudo git init --bare <repo>.git` | 初始化裸仓库 |

### 14.2 高频命令 TOP 10

```bash
git status                 # 我现在处于什么状态？
git add <file>             # 把改动放进暂存区
git commit -m "msg"        # 提交
git log --graph --oneline  # 看历史
git diff                   # 看改了什么
git checkout -- <file>     # 后悔：丢弃工作区修改
git switch -c <branch>     # 开新分支
git merge <branch>         # 合并分支
git push origin <branch>   # 推送
git pull                   # 拉取
```

---

## 十五、常见报错对照表

| 报错信息 | 原因 | 解决办法 |
| --- | --- | --- |
| `fatal: not a git repository` | 在 Git 仓库目录外执行了 git 命令 | `cd` 进入仓库目录（`git init` 除外） |
| `fatal: pathspec 'xxx' did not match any files` | 文件不存在或文件名写错 | 用 `ls` / `dir` 确认当前目录文件 |
| `error: The branch 'xxx' is not fully merged` | 删除未合并分支被拒 | 确认要丢弃就改用 `git branch -D` |
| `! [rejected] ... (non-fast-forward)` | 远程有你没有的提交 | 先 `git pull` 合并，解决冲突后再 push |
| `! [rejected] ... (fetch first)` | 别人先推送了，远程领先 | 先 `git pull` 再 push |
| `There is no tracking information for the current branch` | 本地分支未与远程分支建立跟踪 | `git branch --set-upstream-to=origin/<branch> <branch>` |
| `fatal: remote origin already exists` | 已关联过名为 origin 的远程库 | `git remote rm origin` 后重新 add |
| `The following paths are ignored by one of your .gitignore files` | 文件被忽略规则命中 | 用 `git add -f` 强制添加，或改规则 |
| `CONFLICT (content): Merge conflict in xxx` | 合并冲突 | 手动编辑冲突标记后 `git add` + `git commit` |
| `error: failed to push some refs` | 推送被拒（通常远程更新） | 先 `git pull`，再 push |
| `warning: You appear to have cloned an empty repository` | 克隆的是空裸仓库 | 正常现象，推送内容后即可 |

---

## 十六、完整工作流示例

### 16.1 从零开始：本地仓库 → 远程

```bash
mkdir learngit && cd learngit
git init
# 写文件 readme.txt
git add readme.txt
git commit -m "wrote a readme file"
ssh-keygen -t rsa -C "you@example.com"        # 生成 SSH Key 并添加到 GitHub
git remote add origin git@github.com:you/learngit.git
git push -u origin master
```

### 16.2 日常开发：分支 → 合并 → 推送

```bash
git switch -c feature1                # 从当前分支开新分支
# 改代码
git add .
git commit -m "add feature"
git switch master
git merge --no-ff -m "merge feature1" feature1
git branch -d feature1
git push origin master
```

### 16.3 多人协作：推送失败后的标准流程

```bash
git push origin dev                   # 1. 先尝试推送
git pull                              # 2. 失败则拉取合并（必要时先设置 upstream）
# 3. 有冲突则手动解决并 git add + git commit
git push origin dev                   # 4. 再次推送
```

### 16.4 修 Bug 时手头工作没完成

```bash
git stash                             # 储藏现场
git switch master
git switch -c issue-101
# 修复并提交
git switch master
git merge --no-ff -m "merged bug fix 101" issue-101
git branch -d issue-101
git switch dev
git stash pop                         # 恢复现场
git cherry-pick <fix-commit>          # 若 dev 也需要该修复
```

### 16.5 发布版本：打标签

```bash
git switch master
git tag -a v1.0 -m "version 1.0 released"
git push origin v1.0
```

---

## 附：概念速记

- **工作区（Working Directory）**：你能看到的目录。
- **暂存区（Stage / index）**：`.git` 里的一块区域，`git add` 把修改放进去。
- **版本库（Repository）**：`.git` 目录，保存所有提交历史。
- **HEAD**：指向当前分支的指针，`HEAD^` 上一个版本。
- **commit id**：SHA1 算出的十六进制字符串，不是递增数字。
- **master / dev**：主分支 / 开发分支；`origin` 是默认远程库名。
- **Fast-forward**：快进合并，直接移动分支指针。
- **裸仓库（bare）**：没有工作区，仅用于共享的服务器仓库。
