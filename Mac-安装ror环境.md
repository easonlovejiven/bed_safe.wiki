# 开发环境搭建
## Mac下搭建ruby on rails环境

### 一，搭建ruby,rails环境（搭建环境之前先安装Xcode）

***（进入Mac终端）
#### 步骤1:安装RVM

curl -L https://get.rvm.io | bash -s stable

#### 步骤2:载入rvm环境

source ~/.rvm/scripts/rvm    注：检查rvm是否安装正确rvm －v

#### 步骤3:用 RVM 安装 Ruby 环境

rvm install ruby版本    注：在这个过程ruby和rubygems就安装好了,执行ruby -v和gem -v是否安装成功

#### 步骤4:设置默认使用哪Ruby版本

rvm 2.0.0 --default

#### 步骤5:由于国内网络的原因给sources设置为淘宝的

gem sources --remove https://rubygems.org/ 删除默认的源

gem sources -a https://ruby.taobao.org/ 使用淘宝的源

gem sources -l

#### 步骤6:安装rails环境

gem install rails  注：查看版本号是否正确 rails -v

### 二，安装mysql

#### 步骤1:官网下载mysql安装包（mysql-5.6.25-osx10.9-x86_64.dmg）

#### 步骤2:双击dmg包安装映像中的两个安装包文件

#### 步骤3:启动服务

### 三，安装redis

#### 步骤1:到官网下载redis安装包(http://www.redis.io/)

#### 步骤2:解压tar包

#### 步骤3:进入解压后的redis包

#### 步骤4:执行make命令搭建安装搭建redis环境

#### 步骤5:执行src/redis-server开启redis服务

# 项目搭建步骤

#### 步骤1:(生成本机的sshkey)设置Git的user name和email

git config --global user.name "xuhaiyan"

git config --global user.email "haiyan.xu.vip@gmail.com" 

#### 步骤2:生成密钥

ssh-keygen -t rsa -C “haiyan.xu.vip@gmail.com” 按3个回车，密码为空

#### 步骤3:进入ssh文件夹(cd ~/.ssh)将id_rsa.pub发给管理员来获取有clone源码的权限

#### 步骤4:在ssh文件夹下设置config文件

host caishuo

hostname office.caishuo.com

port 2002

identityfile ~/.ssh/id_rsa

#### 步骤5:执行git clone 命令来获取caishuo和html两个版本库

#### 步骤6:执行bundle install 命令来安装项目所需要的环境

#### 步骤7:把html版本库下的images,javascript,stylesheets,zt文件夹软链接到caishuo版本库的public文件夹里

#### 步骤8:执行rails s启动项目