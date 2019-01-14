# 　　　　　　　　**操作文档**


---

*书写人：孙志强*

*软件环境准备：Git-2.20.1-64-bit* 

安装步骤：按照正常的步骤点击正常往下执行即可。


---

## **1.首先 要设置一下自己的邮箱和用户名**
```
sequenceDiagram
用户->>gitbash:git config --global user.email
用户->>gitbash:git config --global user.name
```

---


## **2.本地的仓库和远程仓库建立链接：**


```
sequenceDiagram
本地仓库->>本地.ssh目录下:gitbash下，ssh-keygen -t rsa -C "邮箱"
本地.ssh目录->>远程仓库:id_rsa和id_rsa.pub两个文件
```




id_rsa是私钥，不能泄露出去，id_rsa.pub是公钥
公钥设置在远程仓库的KEY下。


```
git remote add origin
git@github.com:mppmys/skrui01.git
---让本地识别远程库

ssh -T git@github.com ---失败说明生成的秘钥有问题，需要重新配置。

```

---


## **3.链接建立后，就可以从远程仓库拉取文件。**


```
git pull origin master ---就是从远程仓库的主分支拉取文件

git pull origin 分支名 ---其他分支拉去文件
```

## **4.更新文件步骤**

### **a.主分支文件更新**


```
git add 文件名 ---在更新完文件之后，把更改添加到临时缓冲区中

git commit -m '自定义名称' ---生成版本名称，名字体现更新时间和更新人最好

git pull  origin master ---同步最新的远程仓库更新

git push -u origin master 
---把更新同步到远程仓库

```
### **b.自定义分支更新**
*在自己的分支更新自己的文件，然后再把文件合并到主分支中*

```
 git checkout -b dev ---创建dev分支并且切换 
 
 git branch dev 
 git checkout dev---等价于上面两个命令

 git branch ---查看当前分支
 
 更新步骤：
 git add readme.txt

 git commit -m "branch test"
 
 git checkout master ---切换回主分支
 
 git merge dev ---合并dev分支的成果到master分支上
 git branch -d dev ---合并完成后就可以删除dev分支了
 
 git branch ---查看就只看到master主分支了

 ```
## **5.常用的指令**
### **a.版本回退相关**
 ```
 git reset --hard HEAD^/HEAD~1 ---回退到上一个版本
 git reflog ---查看之前的操作记录 用于恢复文件
git reset --hard 版本序列号 ---根据查看操作记录自定义回退到某一个版本
```

### **b.工作区 暂存区**
**git add**  *就是把文件修改添加到暂存区，不add，git没办法管理文件的文件的内容*

**git commit** *就是一次性把暂存区的修改记录都给上传成为一个版本号*

**git status** *查看文件的改动*

**git reset HEAD  file** *可以把暂存区的修改撤销掉，重新放回工作区*
**git  checkout -- code.txt ** *没有放到暂存区，来丢弃文件的改动*


**git diff HEAD -- code.txt**
*--对应是前面版本的文件
++是工作区的文件*
**git diff HEAD HEAD^ --  code.txt**
**git log --pretty=oneline** *日志简短的显示*


一般改动先是在工作区，然后再把改动放到暂存区


```
git rm code2.txt --删除改动放到了暂存区
git status
git commit -m
'删除文件code2.txt'
```