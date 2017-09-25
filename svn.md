# svn [官网](https://tortoisesvn.net)

## ubuntu 搭建svnserver
```
apt-get install subversion
```
## svnadmin --help
```
general usage: svnadmin SUBCOMMAND REPOS_PATH  [ARGS & OPTIONS ...]
Subversion repository administration tool.
Type 'svnadmin help <subcommand>' for help on a specific subcommand.
Type 'svnadmin --version' to see the program version and FS modules.

Available subcommands:
   crashtest
   create
   delrevprop
   deltify
   dump
   freeze
   help (?, h)
   hotcopy
   info
   list-dblogs
   list-unused-dblogs
   load
   lock
   lslocks
   lstxns
   pack
   recover
   rmlocks
   rmtxns
   setlog
   setrevprop
   setuuid
   unlock
   upgrade
   verify

```
## 新建文件夹作为svn的目录
```
mkdir /data0/svn
```

## 新建资源仓库
```
svnadmin create /data0/svn/repo
```
## 目录用途说明
```
ll /data0/svn/repo
conf db format hooks locks README.txt  
```
* hooks目录：放置hook脚本文件的目录
* locks目录：用来放置subversion的db锁文件和db_logs锁文件的目录，用来追踪存取文件库的客户端
* format文件：是一个文本文件，里面只放了一个整数，表示当前文件库配置的版本号
* conf目录：是这个仓库的配置文件（仓库的用户访问账号、权限等）

## conf 权限相关设置
* vim /data0/svn/repo/conf/svnserver.conf 
```
[general]   
anon-access = none    # 不可匿名访问
auth-access = write   # 认证可读写
password-db = /data0/svn/repo/conf/passwd   #用户名和密码
authz-db = /data0/svn/repo/conf/authz   # 权限配置
#realm = My Test Repository #这是个提示信息  
```
* vim /data0/svn/repo/conf/passwd   
[users]   
test = 123456   
test1 = 123456   
test2 = 123456 

* vim /data0/svn/repo/conf/authz 
```
[groups]
# 用户分组 
admin = test,test1
user = test2   
[/]   
# 给相应的权限   
@admin = rw   #读写
@user = r     #可读
* =  
```
## 访问测试
```
svn co svn://127.0.0.1/repo
```

## svn --help
```
 svn --help
usage: svn <subcommand> [options] [args]
Subversion command-line client.
Type 'svn help <subcommand>' for help on a specific subcommand.
Type 'svn --version' to see the program version and RA modules
  or 'svn --version --quiet' to see just the version number.

Most subcommands take file and/or directory arguments, recursing
on the directories.  If no arguments are supplied to such a
command, it recurses on the current directory (inclusive) by default.

Available subcommands:
   add
   auth
   blame (praise, annotate, ann)
   cat
   changelist (cl)
   checkout (co)
   cleanup
   commit (ci)
   copy (cp)
   delete (del, remove, rm)
   diff (di)
   export
   help (?, h)
   import
   info
   list (ls)
   lock
   log
   merge
   mergeinfo
   mkdir
   move (mv, rename, ren)
   patch
   propdel (pdel, pd)
   propedit (pedit, pe)
   propget (pget, pg)
   proplist (plist, pl)
   propset (pset, ps)
   relocate
   resolve
   resolved
   revert
   status (stat, st)
   switch (sw)
   unlock
   update (up)
   upgrade

```