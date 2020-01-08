# 基础环境
- docker
- docker-compose

# 使用帮助
## 下载最新代码
```
马云 Gitee：https://gitee.com/qianxunclub/ticket
GitHub：https://github.com/qianxunclub/ticket
```

## 修改配置文件

启动容器前，需要修改对应的配置文件：[配置文件](https://github.com/qianxunclub/ticket/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

## 运行 docker 容器
注册账号：https://hub.docker.com/  
登录 docker：  
```
docker login
xxxxx
xxxxx
```
下载镜像：  
```
cd ticket/docker

docker-compose up
或者

docker-compose up -d
```

## 查看日志
```
cd ticket/docker

docker-compose logs -f ticket
```
# 远程 debug 调试
容器启动成功后，使用 idea 远程调试功能：
![](https://raw.githubusercontent.com/qianxunclub/storage.io/master/blog/%E5%9B%BE%E7%89%87.png)