# lnmp安装教程

## 1. 安装环境、程序包
* linux centos 6.5 x64
* nginx 1.8
* php 
* mysql 

## 2. nginx安装
### pcre-8.37
> tar xvf pcre-8.37.tar.gz -C /usr/src  
> ./configure --prefix=/usr  
> make && make install  
> ldconfig  

### nginx-1.8.0
> usradd nginx -s /sbin/nologin  
> tar xvf nginx-1.8.0.tar.gz -C /usr/src  
> ./configure --prefix=/usr/local/nginx --with-http_stub_status_module --user=nginx --group=nginx  
> make && make install  

#### 测试配置文件
> /usr/local/nginx/sbin/nginx -t -c /usr/local/nginx/conf/nginx.conf  

#### 启动nginx
> /usr/local/nginx/sbin/nginx  

