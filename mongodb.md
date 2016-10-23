## 1. introduction 

MongoDB is one of the nosql database. It`s easy to work with nodejs.

MongoDB 是一种 nosql 形式的数据库，他可以非常简单的和nodejs共同工作。

## 2. installation

I use mac os only,so there is installation for homebrew,if you want to install with any other system, following URL can help you much :[https://docs.mongodb.com/master/administration/install-community/](https://docs.mongodb.com/master/administration/install-community/)

我仅仅使用mac os，所以这里只介绍关于homebrew的安装方式，如果你需要的话前往以下站点将会帮助你：[https://docs.mongodb.com/master/administration/install-community/](https://docs.mongodb.com/master/administration/install-community/)

```bash
# you may not need to run this,if your brew database is up to date
brew update
# then mongodb will currectly install by brew.
brew install mongodb
# there is an optional installation for it
brew install mongodb --devel
brew install mongodb --with-openssl
```

## 3. how to run 

Before starting database,you should make an directory what mongoDB use **/data/db** as. If you create a directory other than this one, you must specify that directory in the dbpath option when starting the procedure.

在你开始使用数据之前，你应该创建一个 **/data/db** 目录来供mongoDB使用，如果你创建了其他的目录，那么你必须在开始程序后在 __dbpath__ 选项中声明一下。

```bash
mkdir -p /data/db
```
	
Next，you should ensure that mongoDB have write and read permissions,so you should set permissions for the data directory.

下面一步，你应当确保mongoDB用于目录的读写权限，所以，你应当为他设置一下读写权限。

Of cause， the step over don`t prefer to those installed by homebrew . Homebrew use other option to setup.

当然以上步骤不完全适用于homebrew，它使用一些别的设置。

Following configuration is used in homebrew.If homebrew is currectly installed ,you may do nothing but run command ``mongod --config /usr/local/etc/mongod.conf`` .Later,mongoDB will end itself after pressing ``ctrl+c`` in the terminal where the mongod instance is running.

下面是homebrew使用的配置文件，如果你的homebrew是正确安装的，那么你可能只需要运行  ``mongod --config /usr/local/etc/mongod.conf`` 即可,在运行mongoDB的命令行窗口按下 ``ctrl+c`` 即可结束运行。
```
systemLog:
  destination: file
  path: /usr/local/var/log/mongodb/mongo.log
  logAppend: true
storage:
  dbPath: /usr/local/var/mongodb
net:
  bindIp: 127.0.0.1
```

however it should be unawesome~,I prefer to run a server for it.

然而这种实现实在太不优雅了，我倾向于直接运行一个守护线程给他。

```
brew services restart  mongodb --config /usr/local/etc/mongod.conf
```


