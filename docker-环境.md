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