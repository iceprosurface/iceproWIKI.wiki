## 1. 介绍

gollum是一个基于git制作的wiki百科工具，通过github，你可以云端保存你的个人wiki信息，同时，通过安装ruby-gollum，同样的你也可以在本地直接访问wiki信息。

## 2. 安装

### 2.0 本机情况

mac os EI capitan (10.11)

### 2.1 依赖情况

gollum依赖ruby，以及一些通用类库。

### 2.2 安装必要的依赖

```bash
brew install libxml2 libxslt
#(你可能不需要执行这一步-从1.6.4版本开始mac os已经移除了gcc编译器的需求，即使不安装gcc的情况下你还是可以正确安装)
brew unlink gcc-4.2
#(检查是否安装了xcode)
xcode-select -p
# 以下步骤在你安装并正确配置ruby的情况下就不需要安装了
brew install ruby
gem install bundle
```

### 2.3 安装gollum 

推荐使用gem自动安装

```bash
gem install gollum
```

当然也可以选择从源下载

```bash
cd ~
mkdir gittmp
cd gittmp
git clone https://github.com/gollum/gollum.git
cd gollum
#你可能并不需要下面这一步
bundle install
bundle exec bin/gollum
```

### 2.4 可能碰到的问题

#### 2.4.1 编译失败

如果编译失败那么最大的可能是依赖没有正确安装，此外还有可能是xz的问题（尚未了解xz的使用机理）

```bash
brew unlink xz
gem install gollum
bew link xz
```

##### 2.4.2 permission deny

没有足够的权限通常出现在mac osx 10.11以及以上系统，由于mac os 更新了一项安全原则sip导致在这种情况下，会出现/user/bin/目录没有任何访问权限

这里推荐关闭sip（作为程序员我们应该知道我们对系统的所有命令改发生什么样的情况）

首先重启计算在，在apple界面出现前按住 command+r 知道出现苹果符号

进入实用工具-终端

```bash
#输入下列命令
csrutil disable
#如果你觉得有必要重新开启保护可以使用下列命令重新开启
csrutil enable
```
