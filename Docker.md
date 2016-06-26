## 目录
### [Docker简介](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#Docker简介)
- [什么是容器？](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#什么是容器)
- [什么是docker？](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#什么是docker)
- [Docker目标](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#Docker目标)
- [Docker的使用场景](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#Docker的使用场景)

### [Docker的基本组成](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#Docker的基本组成)
- [Docker Client 客户端](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#docker-client-客户端)
- [Docker Daemon 守护进程](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#docker-daemon-守护进程)
- [Docker Image 镜像](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#docker-image-镜像)
- [Docker Container 容器](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#docker-container-容器)
- [Docker Registry 仓库](https://github.com/open-devops/DevOps-Survival-Bible/wiki/Docker/#docker-registry-仓库)


## Docker简介

### 什么是容器？
- 一种虚拟化的方案
- 操作系统级别的虚拟化
- 只能运行相同或相似内核的操作系统
- 依赖于Linux内核特性

### 什么是Docker？
- 将应用程序自动部署到容器
- Go语言开源引擎
- 2013年初 dotCloud
- 基于Apache 2.0开源授权协议发行

### Docker目标
- 提供简单轻量的建模方式
- 职责的逻辑分离
- 快速高效的开发生命周期
- 鼓励使用面向服务的架构

### Docker的使用场景
- 使用Docker容器开发，测试，部署服务
- 创建隔离的运行环境
- 搭建测试环境
- 构建多用户的平台即服务（PaaS）基础设施
- 提供软件即服务（SaaS）应用程序
- 高性能，超大规模的宿主机部署


## Docker的基本组成
### Docker Client 客户端
- C/S架构

### Docker Daemon 守护进程
- 本地／远程

### Docker Image 镜像
- 容器的基石
- 层叠的只读文件系统
- 联合加载（union mount）

### Docker Container 容器
- 通过镜像启动
- 启动和执行阶段
- 写时复制（copy on write）

### Docker Registry 仓库
- 公有
- 私有
- Docker Hub