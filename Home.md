redis及redis cluster在linux上部署（centOS）# 
一、redis安装## 
1.安装包下载### 
     http://download.redis.io/releases/ 下载redis的压缩包，并放在/usr/soft文件夹下
  使用wget直接下载
     _wget http://download.redis.io/releases/redis-x.x.x.tar.gz
2.解压安装包### 
     _tar -zxf redis-x.x.x.tar.gz** _
3.安装tcl### 
     _wget http://downloads.sourceforge.net/tcl/tcl8.6.1-src.tar.gz_
     _sudo tar xzvf tcl8.6.1-src.tar.gz  -C /usr/local/_
     _cd  /usr/local/tcl8.6.1/unix/_
     _sudo ./configure_
     _sudo make_
     _sudo make install_
  没有安装tcl会报错，redis编译会报错
  You need tcl 8.5 or newer in order to run the Redis test
  Leaving directory /usr/soft/redis-x.x.x/src
4.编译redis###
    _cd /usr/soft/redis-x.x.x/_
    _make MALLOC=libc_
5.测试是否编译成功###
  _make test_
  成功会提示 All tests passed without errors!
6.安装Redis
   _make install_
  或者
    _make PREFIX=/usr/local/redis/ install_
  如果提示 Permission denied 错误提示
  则切换到root用户，重新安装即可
7.进入bin文件夹
  ./redis-server 运行服务
