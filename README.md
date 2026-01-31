# Docker

> 若只想了解如何使用请直接移步至第八章

## 1. Docker简介

### 1.1 为什么Docker会出现

![image-20260122114618879](assets/image-20260122114618879.png)

开发环境与测试、生产环境的**配置存在差异**。传统的环境配置方式非常麻烦，每换一台机器都需要重新配置，费时费力，且容易出现 **“在我的机器上能跑，换个环境就报错” **的版本或配置问题

Docker 提供了一种标准化的解决方案：**容器虚拟化技术**

**核心：**环境和代码一同打包，避免重新创建环境；在安装软件时，把原始环境一模一样地复制过来

![image-20260122114216757](assets/image-20260122114216757.png)

**镜像文件**就是一个 `.iso文件`，相当于一个**虚拟机**，小操作系统

### 1.2Docker理念

和**虚拟机**工作原理一样

Docker就是**解决运行环境和配置问题**的**软件容器**，方便做持续集成并有利于整体发布的**容器虚拟机**

![image-20260122115125465](assets/image-20260122115125465.png)

![image-20260122115240122](assets/image-20260122115240122.png)

### 1.3 容器和虚拟机比较

![image-20260122120705294](assets/image-20260122120705294.png)

![image-20260122120901343](assets/image-20260122120901343.png)

![image-20260122120828865](assets/image-20260122120828865.png)

![image-20260122120934293](assets/image-20260122120934293.png)

![image-20260122120948399](assets/image-20260122120948399.png)

### 1.4 Docker的基本组成

1. 镜像：**类模板**

2. 容器：类模板new出来的**类实例**

3. 仓库：存放镜像的地方

![image-20260122132854041](assets/image-20260122132854041.png) 

![image-20260122133125114](assets/image-20260122133125114.png)

![image-20260122133547241](assets/image-20260122133547241.png)

## 2. 本地 Docker 安装

如果**只在本地学习Docker**只需要在本机使用 `Docker Desktop` + `WSL 2`

如果需要把上线到云服务器，需要在服务器装 `Docker Engine` 和 `Docker Compose`

1. 按下键盘上的 **`Win`** 键，输入 **`PowerShell`**，右键选择 **“以管理员身份运行”**

2. 输入安装命令：`wsl --install`

3. 等待并重启，会看到几个进度条开始下载

![image-20260122174840600](assets/image-20260122174840600.png)

4. 如果重启后**没有自动弹出黑框**，就去**微软商店**搜索 `ubuntu` ，

![image-20260122201601210](assets/image-20260122201601210.png)

5. 下载右上角这个 `24.04.1 LTS`版本，下载完后点击**打开**，即可进入**黑框界面**，第一次需要设置**用户名和密码**

![image-20260122202202620](assets/image-20260122202202620.png)

5. 安装 `Docker Desktop` ：访问 Docker 官网下载页面： 👉 **https://www.docker.com/products/docker-desktop/** ，选择 **[Download for Windows - AMD64]** ，下载好后： **双击**下载好的 `Docker Desktop Installer.exe`

6. 然后**重启**，打开 `Docker Desktop` ，点击 `skip` **跳过**注册和问卷调查

7. 把 `Docker` 和 `Ubuntu` **连通**：点击右上角的 **⚙️ 齿轮图标 (Settings)**，在左侧菜单点 `Resources`，然后点击 `WSL Integration`               **检查两处开关：**

   - 确保 **"Enable integration with my default WSL distro"** 是勾选的。

   - 在下面的 "Enable integration with additional distros" 列表里，找到 **Ubuntu**，把后面的开关**打开 (变成蓝色)**。


​	然后点击右下角的 `Apply & Restart`

8. 打开 `ubuntu` 界面：按住 `win` ，搜索 `ubuntu` 打开即可，然后输入 `docker run hello-world` 

![image-20260122202853437](assets/image-20260122202853437.png)

![image-20260122202913120](assets/image-20260122202913120.png)

9. 进行一些**必要设置**：

**（1）配置国内镜像加速，解决下载慢**

打开 **Docker Desktop** 设置（右上角 ⚙️ 齿轮），左侧菜单选择 `Docker Engine`，看到右边是一个编辑框，将下面代码粘贴覆盖过去

粘贴完后点击右下角的 `Apply & restart`

```json
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://huecker.io",
    "https://docker.1panel.live"
  ]
}
```

**（2）关闭开机自启**

左侧菜单选择 `General`，**取消勾选**第一项：`Start Docker Desktop when you log in`，然后点击` Apply & restart`

## 3. Docker常用命令

### 3.1 镜像（images）

1.`docker search [镜像名]` ：去 Docker Hub **搜索有没有**这个软件

2.`docker pull [镜像名]` ：从云端仓库**拉取镜像**，不写版本号默认下载最新版 (`:latest`)

3.`docker images` ：列出本地所有**下载好**的镜像，默认只显示正常的
	`docker images -a` ：意思是 All，列出**所有**镜像，**包含中间层镜像**和**虚悬镜像
	`docker images -q` ：只显示 **镜像的 ID	

4.`docker rmi [-f] [镜像名] 或 [镜像ID]` ：删除镜像，**-f  表示强制删除**

5.`docker system df` ：查看 Docker 的 **磁盘占用概况**

6.`docker rmi -f $(docker images -qa)` ：**一键清空**所有镜像

### 3.2 容器(container)

1.`docker ps [可选参数OPTIONS]` ：
**可选参数说明**：默认只列出当前**正在运行**的容器

- `-a` ：(All)：列出**所有**容器，包括正在运行的 + **历史运行过已退出的**

- `-l` ：(Latest)：显示**最近创建**的那个容器

- `-n` ：(Number)：显示**最近创建的 n 个**容器。 *例子*：`docker ps -n 3`

- `-q` ：(Quiet)：只显示容器的 **ID**

2.`docker run [可选参数OPTIONS] [镜像名] [命令command][参数args]` ：创建并**启动**一个容器
  **可选参数说明：**

- `-i` ： (Interactive)：以**交互模式**运行容器，通常与 `-t` 同时使用

- `-t` ：(TTY)：为容器重新分配一个伪输入终端

- `-it` ：交互模式**在终端**启动，如进入 Ubuntu 终端：`docker run -it ubuntu /bin/bash`

- `--name` ：给容器起名字，否则系统会随机分配

- `-P` ：(大写)：**随机**端口映射

- `-p` ：(小写)：**指定端口映射**，*格式*：`-p 宿主机端口:容器端口`，*例子*：`-p 8080:80` (访问宿主机的8080，相当于访问容器的80)

- `-d` ：**后台运行**容器，并返回容器 ID、



![image-20260123110158410](assets/image-20260123110158410.png)

  3.`exit` ：**退出并停止**容器运行

  4.`ctrl + p + q` ：**退出**容器，但**继续在后台运行**

  5.`docker start [容器名] 或 [容器ID]` ：启动一个关机的容器

  6.`docker stop [容器名] 或 [容器ID]` ：正常停止容器

  7.`docker restart [容器名] 或 [容器ID]` ：重启容器

  8.`docker kill [容器名] 或 [容器ID]` ：强制停止容器

  9.`docker rm [-f] [容器名] 或 [容器ID]` ：删除容器，**`-f `**表示强制删除

10.`docker container prune` ：**一键删除**所有**已停止**的容器

11.`docker rm -f $(docker ps -a -q)` ：强制删除电脑里**所有**的容器

12.`docker exec [容器ID] /bin/bash` ：**新建一个终端**进入容器，输入 `exit` 退出时，**容器不会停止**，在后台继续运行（更推荐）

13.`docker attach [容器ID]` ： 进入容器**当前正在运行**的那个终端，输入 `exit`，会导致整个容器**停止运行**

![image-20260123112424549](assets/image-20260123112424549.png)

14.`docker logs [容器ID]` ：查看容器**运行日志**

15.`docker top [容器ID]` ：查看容器内部正在运行的进程信息

16.`docker inspect [容器ID]` ：获取容器（或镜像）的**详细信息**

17.`docker cp [容器ID]:/容器内路径 /本地电脑路径` ：在 容器和 宿主机 之间**复制文件或文件夹**

18.`docker cp /本地文件 [容器ID]:/容器路径` ：**双向支持**

19.`docker export [容器ID] > 文件名.tar` ：把一个容器的文件系统，打包成一个 **`.tar` 压缩包**

20.`docker import 文件名.tar [新镜像名]` ：配合 `export` 使用。把刚才导出的 `.tar` 包，**恢复成一个新的镜像**（注意路径）

21.`docker commit [容器ID] [新镜像名称:版本号]` : 将容器保存为**新的镜像**

![image-20260123115406353](assets/image-20260123115406353.png)

去 `此电脑/linux/ubuntu-24.04/home` 文件夹内的具体用户目录就能看到打包的.tar文件，找到后能拖到自己的windows系统

## 4. Docker容器数据卷

![image-20260123133941711](assets/image-20260123133941711.png)

### 4.1 是什么？

![image-20260123134551015](assets/image-20260123134551015.png)

![image-20260123134417162](assets/image-20260123134417162.png)

![image-20260123135338593](assets/image-20260123135338593.png)

![image-20260123135519198](assets/image-20260123135519198.png)

### 4.2 如何运行一个带有容器卷存储功能的容器实例

`docker run -it --privileged=true -v/宿主机绝对路径目录:/容器内目录 [镜像名]`

假设你想把电脑上的 `/home/luno/my-data` 文件夹，映射给 Ubuntu 容器里的 `/tmp/data`：`docker run -it --privileged=true -v /home/luno/my-data:/tmp/data ubuntu`，`--privileged=true` 专门用来解决“权限不足”的报错问题；**效果**是这两个文件夹会**实时同步**：本地改了文件，容器里立马变；容器里删了文件，本地也立马没；且如果路径目录不存在，Docker会**自动创建**

## 5. DockerfIle

### 5.1 简介

简单来说，**Dockerfile 就是把手动操作变成自动化清单的脚本文件**，是一种用来**构建镜像的方法**。

在没有 Dockerfile 之前，如果你想要一个包含 Vim 编辑器、网络工具 (ifconfig)、Tomcat8 和 Java8 的复杂环境，你需要启动一个基础容器，然后**一条一条输入命令去安装**，每安装好一个阶段可能还需要**手动 commit 保存**一次，一旦以后要升级 Java 版本，还得重新进容器折腾一遍，非常低效且容易遗忘步骤。

而 `Dockerfile` 把上述所有的需求——安装 Vim、配置网络工具、部署 Tomcat 和 Java 环境——全部**写在一个文本文件里**。Docker 读取这个文件后，会自动按照写的顺序，**一次性把这些软件全部安装配置好并生成最终的镜像。**

如果后续需要加入任何功能，不需要重新进入容器敲命令，**只需要在这个 Dockerfile 里多加一行代码，然后重新构建即可。**

![image-20260123142448286](assets/image-20260123142448286.png)

![image-20260123142110209](assets/image-20260123142110209.png)

![image-20260123142323997](assets/image-20260123142323997.png)

### 5.2 Dockerfile常用保留字指令

1.`FROM` ：必须是**第一条**指令，指定了当前镜像是基于哪个镜像创建的

2.`COPY` :  **拷贝**文件和目录到镜像中

3.`ADD` ：这是 `COPY` 的**增强版**，不仅能将宿主机目录下的文件拷贝进镜像，还拥有两个特异功能：

1. URL 下载
1. 自动**解压** tar 格式的压缩包。

4.`VOLUME` ：用于配置**容器数据卷**

5.`ENV` ：设置**环境变量**，在构建过程中设置一个键值对，后续的指令和运行时的容器都可以

6.`WORKDIR` ：设置容器启动后的**默认工作目录**

7.`EXPOSE` ：声明当前容器**打算**对外暴露出的端口，不会自动开启端口映射，还是需要在 `run` 时用 `-p` 参数指定

8.`RUN` ： **构建时运行**，这是在 `docker build` 制作镜像的过程中运行的命令

- Shell 格式 ：`RUN <命令行命令>`，如：`RUN yum -y install vim`
- Exec 格式 ：`RUN ["可执行文件", "参数1", "参数2"]`，如：`RUN ["./test.php", "dev", "offline"]`

9.`CMD` ：**容器启动时运行**，指定容器启动后要干什么事

- Dockerfile 中可以有多个 CMD，但**只有最后一个生效**
- 如果在 `docker run` 后面加了参数，CMD 的指令会被**覆盖**

10.`ENTRYPOINT` ：**容器启动时运行**，和 CMD 一样，都是指定容器启动程序

- 不会被 `docker run` 后面的参数覆盖，而是把这些参数**追加**到原命令后面

 11.`ENTRYPOINT` 和 `CMD` 一起**用：最终执行的命令 = 固定不动的命令头 (`ENTRYPOINT`) + 可替换的默认参数 (`CMD`)

### 5.2 如何操作

![image-20260123142012085](assets/image-20260123142012085.png)

1. 编写Dockerfile文件：在本机使用 `vim` 创建一个名为 `Dockerfile` 的文件，直接**使用ai写代码**

2. 构建镜像：构建之前**先把所有必要的文件准备好**，尽量放在一起

3. 执行：`docker build -t 镜像名:版本号 .` 不写版本号，默认是 `:latest` ，`.`  代表上下文路径 

   - 它告诉 Docker：构建镜像时，如果要 `COPY` 文件，请去**当前目录**下找。

   - 注意：这个点不是指 Dockerfile 的位置 ，而是指文件的查找范围

   - 不能省略这个 ` .` 


4. 运行镜像生成容器实例

## 6. Docker网络

### 6.1 基础知识

1.`ip addr` ：查看本机所有的网络接口及其 IP 地址
2.`docker network inspect [网络名]` ：查看这个网络的**元数据**
3.`docker network ls` ：列出 Docker 宿主机上**所有**已存在的网络
4.`docker network create [网络名]` ：创建一个新的、自定义的桥接网络
5.`docker network rm [网络名]` ：删除一个自定义网络，若这个网络里还有容器在运行则不能删
6.`docker run -d --name [取的容器名] --network [网络名] [镜像名]` ：自定义网络启动指令

![image-20260123163235335](assets/image-20260123163235335.png)

![image-20260123163540552](assets/image-20260123163540552.png)

![image-20260123163605066](assets/image-20260123163605066.png)

![image-20260123163932273](assets/image-20260123163932273.png)

### 6.2 网络模式详讲

#### （1）bridge模式

![image-20260123164351440](assets/image-20260123164351440.png)

![image-20260123164746677](assets/image-20260123164746677.png)

![image-20260123164710396](assets/image-20260123164710396.png)

#### （2）host模式

![image-20260123165731369](assets/image-20260123165731369.png)

#### （3）自定义网络模式与none模式

> 现在docker compose 能自动帮我们创建自定义桥接网络，而none模式根本不会用到，因此这里不做赘述

## 7. Docker-compose

###  7.1 compose 核心思想

![image-20260123194552164](assets/image-20260123194552164.png)

![image-20260123174901464](assets/image-20260123174901464.png)

![image-20260123175622996](assets/image-20260123175622996.png)

![image-20260123181326739](assets/image-20260123181326739.png)

![image-20260123181821448](assets/image-20260123181821448.png)

### 7.2 Compose常用命令

1.`docker compose up -d` : **一键启动**并后台运行整个项目，会自动构建镜像、创建网络、按顺序启动所有微服务

2.`docker compose down` : **一键停止并删除**容器、网络

3.`docker compose restart [服务名]` : 重启指定服务

4.`docker compose exec [服务名] /bin/bash` : 进入容器内部

5.`docker compose logs -f [服务名]` : 实时跟踪查看指定服务的控制台日志，不加 `-f` 只看一眼

6.`docker compose ps` : 列出当前工程下正在运行的所有容器状态

7.`docker compose config` : 检查 `docker-compose.yml` 文件的语法格式是否正确

### 7.4 具体使用步骤

> 见第八章，前置准备有点多


## 8. 实际项目做法（实战）

### 8.1 先在本地将代码开发好

先保证前后端项目能在本地能跑通，前端能访问到后端接口，整体业务没有大问题

### 8.2 构建后端镜像

1. **利用maven工具**，先点击`clean`，再点击`package`，在 `target文件夹` 下会生成一个 `.jar文件`

2. 编写 `Dockerfile文件`，在IDEA创建编辑即可：**直接让ai写**，告诉ai说 "我要你帮我写Dockerfile文件，你需要我提供什么信息"

3. 生成好后用 `xshell` 连接到 `云服务器`，在云服务器**创建好对应的目录**以存放项目（/opt/xx-system/前端项目 AND 后端项目）

4. 利用 `xftp` 把 `Dockerfile文件` 和 `.jar文件` 从本地传到云服务器对应路径下（其实传到云服务器之前也可以先用本地docker测试）

5. 然后**运行docker构建命令**：`docker build -t [镜像名]` ：将后端项目构建为镜像，用 `docker images` ：检查镜像是否构建成功

6. **让ai写 docker run 命令**，运行后，用  `docker ps`  检查容器实例是否创建成功

7. 利用**后端在线测试工具**进行测试，看是否能访问接口（注意访问**url是云服务器的公网ip不是localhost**）

### 8.3 构建前端镜像

1. **先修改后端访问地址**：因为ip从localhost变成了**云服务器的公网ip**（这一步不清楚可以直接**问ai需要改哪里**）

2. 修改后先启动前端项目看是否能访问到后端接口

3. 在终端运行命令 `npm run build` 将前端项目打包，会生成一个 `dist文件夹`

4. 编写 `nginx.conf` 文件，实现代理，这一步也**直接让ai写**就行

5. 编写 `Dockerfile文件` ，也**直接让ai写**，告诉ai说 "我要你帮我写Dockerfile文件，你需要我提供什么信息" 然乎喂给他让他生成就行

6. 都编写好后，利用 `xftp` 将 `dist文件夹` ，`Dokcerfile文件`，`nginx.conf` 传到云服务器相应路径下

7. 然后**运行docker构建命令**：`docker build -t [镜像名]` 将前端项目构建为镜像，用 `docker images`  检查镜像是否构建成功

8. **让ai写 docker run 命令**，运行后，用 `docker ps` 检查容器实例是否创建成功

9. 然后访问路径测试前端页面能否访问到，以及能否通过前端访问后端接口（不清楚访问哪里也直接问ai即可）

### 8.4 利用docker compose将前后端一同部署

1. **让ai帮我们生成 `docker-compose.yml` 文件**（先在本地编辑）

2. 然后用 `xftp` 将 `docker-compose.yml` 文件上传到云服务器对应路径下（/opt/xx-system）

3. 执行命令 `docker compose up -d --build`  一键启动前后端容器实例（带不带--build参数参考后续分析）

4. 停止时执行 `docker compose down` 即可

### 8.5 一些注意事项

#### （1）云服务器目录结构及说明

![image-20260124161210377](assets/image-20260124161210377.png)

先在云服务器根目录下创建一个 `opt目录`：`mkdir opt`

1. `opt` 是 **Optional（可选）** 的缩写，它专门用于存放那些**不属于操作系统自带**、由**用户自行安装**的独立软件包

2. 每一个项目在 `/opt` 下创建一个 `xx-system文件夹`

3. 在项目文件夹再**分别创建前后端相应的文件夹**：前端目录加一个 `-web` 以示区分

4. 在**项目根目录下**放置 `docker-compose.yml文件` 

5. 启动时**在项目文件夹**运行 `docker compose up -d --build` 即可

#### （2）关于docker 网络的优化

1. 把 `request,js` 里的 `baseURL` 改为 `/api`
2. 把 `nginx.conf` 里面的IP改成`服务名`
3. `docker-compose.yml` 文件里`后端服务名`要和 `nginx.conf` 里填的服务名对应
4. 重新上传文件和文件夹到对应位置然后执行 `docker compose up -d --build`

#### （3）nginx的答疑解惑

##### 1.对前端来说，nginx是**静态资源服务器**

根据在 `nginx.conf` 里的配置：

```nginx
# 1. 静态资源托管（对应 dist 文件夹内容）
    location / {
        # 这里的路径必须与 Dockerfile 中 COPY 的目标路径一致
        root   /usr/share/nginx/html;
        index  index.html index.htm;
        
        # 由于地址没有 # 号，必须配置 try_files
        # 当用户刷新页面或直接输入 URL 时，Nginx 会尝试查找文件，找不到则返回 index.html
        try_files $uri $uri/ /index.html;
    }
```

当用户在浏览器输入云服务器的公网 IP 时：

1. Nginx 负责把 `/opt/campus-card-system/campus-web/dist` 目录下的 HTML、CSS 和 JS 文件发送给用户的浏览器

2. `location` 表示**相应的路径做相应的操作**

#####2. 对后端来说，nginx是**反向代理服务器**

```nginx
# 2. 反向代理接口并自动删除 /api 前缀（因为后端没加/api前缀）
    location /api/ {
        
        # 💡 关键：使用 Docker Compose 中定义的后端服务名 campus-backend
        # 末尾的 / 表示转发时会自动去掉路径中的 /api
    	# 必须与docker-compose.yml 文件中，需要确保 services 层级下的命名一致
        proxy_pass http://campus-backend:8080/;
        
        # 传递客户端真实 IP 信息
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 跨域设置（以防万一，通常后端配了这里可以不配）
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods 'GET, POST, OPTIONS';
        add_header Access-Control-Allow-Headers 'DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Authorization';
    }
```

当用户的浏览器运行前端代码并 **发出带 `/api` 的请求时**，Nginx 负责**拦截**这个请求

根据 `nginx.conf` 里的配置，发现这个请求是 **找后端的**：

1. 看到 `/api`，知道该转交给后端容器 `campus-backend`
2. 请求转发时，`proxy_pass http://campus-backend:8080/;` 填的  `campus-backend` 要与 `docker-compose.yml` 中 `services 层级`下的命名一致，这是服务名不是容器名，但推荐的做法是把服务名和容器名起成完全一样的名字
3. 把 `/api` 去掉，变回后端认识的原始路径。
4. **内网转发**：通过 Docker 内部网络，把请求转给后端容器的 8080 端口

##### 3. 具体**怎么编写** `nginx.conf文件` 直接**ai**即可（但我们要能看得懂）

以下是完整代码：

```nginx
server {
    listen       80;
    server_name  localhost;

    # 1. 静态资源托管（对应 dist 文件夹内容）
    location / {
        # 这里的路径必须与 Dockerfile 中 COPY 的目标路径一致，即Nginx 默认的静态资源目录
        root   /usr/share/nginx/html;
        index  index.html index.htm;
        
        # 由于地址没有 # 号，必须配置 try_files
        # 当用户刷新页面或直接输入 URL 时，Nginx 会尝试查找文件，找不到则返回 index.html
        try_files $uri $uri/ /index.html;
    }

    # 2. 反向代理接口并自动删除 /api 前缀（因为后端没加/api前缀）
    location /api/ {
        
        # 💡 关键：与 docker-compose.yml 中services 层级下的命名一致 
        # 定义的后端服务名 campus-backend
        # 末尾的 / 表示转发时会自动去掉路径中的 /api
        proxy_pass http://campus-backend:8080/;
        
        # 传递客户端真实 IP 信息
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 跨域设置（以防万一，通常后端配了这里可以不配）
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods 'GET, POST, OPTIONS';
        add_header Access-Control-Allow-Headers 'DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Authorization';
    }

    # 错误页面处理
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
```

#### （4）docker compose 解惑

##### 1. 自动创建docker自定义网络

执行 `docker compose up -d` 后会自动创建名为 `项目名_default` 的docker 自定义网络

才使得我们可以**通过服务名进行通信**

![image-20260124175106532](assets/image-20260124175106532.png)

##### 2. 关于 带不带 --build 参数

当我们 **修改了代码时 **需要带上 `--build` 参数进行**重新构建**

![image-20260124175651800](assets/image-20260124175651800.png)

##### 3. 做的事

1. 包含了 `docker build -t [镜像名]` 做的事情
2. 自动创建了 `docker自定义网络`  并让用到的微服务使用该网络
3. 将 `docker-compose.yml文件` 中声明的服务部署到了一起

#### （5）docker-compose.yml 文件编写

```yml
version: '3.8' # Docker Compose 文件版本，3.8 是目前最稳定且支持广泛的版本

services: # 开始定义服务（即一个个容器）

  # ---------------------------------------------------------
  # 1. 后端服务 (Spring Boot)
  # ---------------------------------------------------------
  campus-backend: 
    build: ./campuscard     # 指向后端代码目录，Docker 会去那里找 Dockerfile 进行构建
    image: campuscard-img   # 构建成功后，镜像会被命名为 campuscard-img
    container_name: campus-backend # 容器启动后的名称，方便用 docker ps 识别
    
    # 🛡️ 安全核心：
    # 删除了 ports 映射，现在 8080 端口只在 Docker 内部网络开放
    # 外部用户尝试访问 http://IP:8080 会直接连接失败，有效防御针对后端的扫描
    
    restart: always         # 策略：如果后端程序崩溃，Docker 会自动重启它（可选）

  # ---------------------------------------------------------
  # 2. 前端服务 (Nginx + Vue)
  # ---------------------------------------------------------
  campus-frontend:
    build: ./campus-web     # 指向前端目录，Dockerfile 会把 dist 和 nginx.conf 打包进去
    image: campus-web-img   # 镜像名称
    container_name: campus-frontend	# 容器启动后的名称，方便用 docker ps 识别
    
    ports:
      - "80:80"             # 【唯一大门】：把服务器的 80 端口映射到 Nginx 的 80 端口
    
    depends_on:             # 启动顺序控制
      - campus-backend      # 告诉 Docker：先启动后端，等后端容器跑起来了再启动前端
                            # 这样可以避免前端 Nginx 启动时因为找不到后端地址而报错
    
    restart: always         # 策略：保证前端服务永远在线
```

1. **build项**：告诉 Docker 去这个目录下找 `Dockerfile文件` 进行构建
2. 后端**不需要**把端口暴露给公网，因为有 `nginx` 的反向代理，**只需要暴露出80端口**即可
3. 我们的 `docker-compose.yml 文件` 应该放在 **项目的根目录下**（与前后端目录同级）

![image-20260124181355925](assets/image-20260124181355925.png)

#### （6）Dockerfile 文件编写

docker执行的过程是：

1. 先找 `docker-compose.yml文件`

2. 根据里面的 `build项` 去找各自微服务的 `Dockerfile文件`

3. 根据 `Dockerfile文件` 去对`其他文件（夹）`进行操作

##### 1. 后端Dockerfile

```dockerfile
# 1. 基础镜像：匹配项目的 Java 17 配置
FROM openjdk:17-jdk-slim

# 2. 设置时区为上海 (非常重要，否则日志时间和数据库时间会错乱)
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 3. 设置容器内的工作目录
WORKDIR /app

# 4. 复制 Jar 包到容器内
COPY CampusCard_DB-0.0.1-SNAPSHOT.jar app.jar

# 暴露端口 这一步可以不写，因为 nginx的原因
# EXPOSE 8080

# 5. 启动命令
ENTRYPOINT ["java", "-jar", "app.jar"]
```

##### 5. 前端Dockerfile

```dockerfile
# 1. 使用轻量级的 Nginx 镜像作为基础
FROM nginx:stable-alpine

# 2. 删除 Nginx 镜像中默认的配置文件，防止冲突
RUN rm /etc/nginx/conf.d/default.conf

# 3. 将编写好的 nginx.conf 复制到 Nginx 的配置目录
COPY nginx.conf /etc/nginx/conf.d/

# 4. 将本地打包好的 dist 文件夹内容复制到 Nginx 默认的静态资源目录
COPY dist/ /usr/share/nginx/html/

# 5. 声明容器内部监听 80 端口
EXPOSE 80

# 6. 启动 Nginx，并让它在前台运行
CMD ["nginx", "-g", "daemon off;"]
```





