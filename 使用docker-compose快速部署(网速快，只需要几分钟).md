# 根据本指南操作，你将会得到...

* 可以直接通过IP的80端口访问的发卡的网站

**优点**

- 配置只需要几分钟(特指对docker熟悉的人)
- 不用通过lnmp脚本花太多时间来编译安装所需的软件
- 不用手动去配置yaf

**缺点**
- 如果需要上证书或者上域名，需要进行反代 或者 对容器内的Nginx配置文件进行重新编辑

## 安装Docker和Docker-Compose

[国内镜像源安装指南](http://get.daocloud.io/)

[docker官方指南](https://docs.docker.com/install/)

[docker-compose官方指南](https://docs.docker.com/compose/install/)

## 下载配置文件

[docker-compose.yml](https://github.com/zsnmwy/zfaka/raw/master/docker-compose.yml)

`wget https://github.com/zsnmwy/zfaka/raw/master/docker-compose.yml`

[.env](https://github.com/zsnmwy/zfaka/raw/master/.env)

`wget https://github.com/zsnmwy/zfaka/raw/master/.env`

>注：两个都要下

## 编辑文件

>根据需求进行改动，如果没啥特殊需求就默认。

>默认配置  
数据库地址 mysql-zfaka  
数据库名称 faka  
数据库帐户 root  
数据库密码 zsnmwyzsnmwyzsnmwy  
发卡站登陆地址 IP:80 （自行放行端口）  
phpmyadmin登陆地址 IP:8080（自行放行端口）


.env
```
MYSQL_DATABASE_NAME=faka #mysql数据库名称
MYSQL_ROOT_PASSWORD=zsnmwyzsnmwyzsnmwy #mysql数据库的root密码
```

docker-composer.yml

```
    nginx:
        image: "zsnmwy/zfaka:nginx"
        restart: always
        container_name: nginx-zfaka
        ports:
            - "80:80"
        networks:
            - frontend
        depends_on:
            - php
            - mysql
```

```
        ports:
            - "80:80"
```

默认映射的是80端口。

如果你想要其他的端口，例如 `6666`，那就这样子改`"6666:80"`。

访问网页的时候就是，`IP:6666`

下面的`phpmyadmin`同理

```
    phpmyadmin:
      image: phpmyadmin/phpmyadmin
      container_name: phpmyadmin-zfaka
      environment:
        - PMA_ARBITRARY=1
      restart: always
      ports:
        - 8080:80
      volumes:
        - /sessions
      networks:
        - backend
```

数据库文件位置

```
    mysql:
        image: "mysql:5.5"
        restart: always
        container_name: mysql-zfaka
        environment:
          TZ: 'Asia/Shanghai'
          MYSQL_DATABASE: ${MYSQL_DATABASE_NAME}
          MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
        volumes:
          - /opt/zfaka/mysql:/var/lib/mysql
        networks:
            - backend
```

```
        volumes:
          - /opt/zfaka/mysql:/var/lib/mysql
```

默认位置`/opt/zfaka/mysql`,如果你想要放到其他位置，就改这个就好了。

## 启动

`docker-compose up -d`

`-d` 为后台参数

这时候就会从[dockerhub](https://hub.docker.com/r/zsnmwy/zfaka/)拉取镜像，如果你网络不好的话，拉镜像可能会久一点。

```
Creating network "zfaka_frontend" with the default driver
Creating network "zfaka_backend" with the default driver
Creating mysql-zfaka      ... done
Creating php-zfaka        ... done
Creating phpmyadmin-zfaka ... done
Creating nginx-zfaka      ... done
```

有这样子的提示的时候就说明启动完成了。



## 网站管理员问题

直接登陆`IP:8080`,访问`phpmyadmin`。

连接数据库，改表。[具体参考主项目的wiki](https://github.com/zlkbdotnet/zfaka/wiki/%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE%E6%8C%87%E5%8D%97)。

## 反代问题

1. 设置好域名解析
1. 修改Nginx的默认端口，这里修改为`4444`
1. 安装caddy
1. 配置反代
  ```
  https://domian {
       gzip
       tls xxxx@xxx.com #邮箱
       proxy / http://127.0.0.1:4444 #反代地址
      }
  http://domain {
       redir https://domain{url}
    }
  ```
然后启动caddy，就会自动申请证书，并且反代了网站。