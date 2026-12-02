# Docker Images Pusher

使用Github Action将国外的Docker镜像转存到阿里云私有仓库，供国内服务器使用，免费易用<br>
- 支持DockerHub, gcr.io, k8s.io, ghcr.io等任意仓库<br>
- 支持最大40GB的大型镜像<br>
- 使用阿里云 image-syncer 做仓库间直接复制，不落地本地 Docker 镜像，无需 Docker daemon/大磁盘<br>
- 使用阿里云的官方线路，速度快<br>

视频教程：https://www.bilibili.com/video/BV1Zn4y19743/

作者：**[技术爬爬虾](https://github.com/tech-shrimp/me)**<br>
B站，抖音，Youtube全网同名，转载请注明作者<br>

## 使用方式


### 配置阿里云
登录阿里云容器镜像服务<br>
https://cr.console.aliyun.com/<br>
启用个人实例，创建一个命名空间（**ALIYUN_NAME_SPACE**）
![](/doc/命名空间.png)

访问凭证–>获取环境变量<br>
用户名（**ALIYUN_REGISTRY_USER**)<br>
密码（**ALIYUN_REGISTRY_PASSWORD**)<br>
仓库地址（**ALIYUN_REGISTRY**）<br>

![](/doc/用户名密码.png)


### Fork本项目
Fork本项目<br>
#### 启动Action
进入您自己的项目，点击Action，启用Github Action功能<br>
#### 配置环境变量
进入Settings->Secret and variables->Actions->New Repository secret
![](doc/配置环境变量.png)
将上一步的**四个值**<br>
ALIYUN_NAME_SPACE,ALIYUN_REGISTRY_USER，ALIYUN_REGISTRY_PASSWORD，ALIYUN_REGISTRY<br>
配置成环境变量

### （可选）Docker Hub 认证
Docker Hub 对匿名拉取有频率限制，超过会报 `toomanyrequests`（`docker.getcollate.io` 背后也是 Docker Hub）。
如需同步 Docker Hub / docker.getcollate.io 的镜像，建议再加两个仓库 Secret：
- `DOCKERHUB_USERNAME`：Docker Hub 用户名
- `DOCKERHUB_TOKEN`：Docker Hub 的 Personal Access Token（只读权限即可）

### 添加镜像
打开images.txt文件，添加你想要的镜像 
可以加tag，也可以不用(默认latest)<br>
可添加 --platform=xxxxx 的参数指定镜像架构<br>
可使用 k8s.gcr.io/kube-state-metrics/kube-state-metrics 格式指定私库<br>
可使用 #开头作为注释<br>
同步成功后，程序会在该行末尾自动追加最终镜像名（第二个非注释字段），请不要在行尾手动添加其它内容<br>
![](doc/images.png)
文件提交后，自动进入Github Action构建

### 使用镜像
回到阿里云，镜像仓库，点击任意镜像，可查看镜像状态。(可以改成公开，拉取镜像免登录)
![](doc/开始使用.png)

在国内服务器pull镜像, 例如：<br>
```
docker pull registry.cn-hangzhou.aliyuncs.com/shrimp-images/alpine
```
registry.cn-hangzhou.aliyuncs.com 即 ALIYUN_REGISTRY(阿里云仓库地址)<br>
shrimp-images 即 ALIYUN_NAME_SPACE(阿里云命名空间)<br>
alpine 即 阿里云中显示的镜像名<br>

### 多架构
需要在images.txt中用 --platform=xxxxx指定镜像架构
指定后只同步该架构（image-syncer 的 --os/--arch 过滤）；不指定时默认 linux/amd64（避免整个多架构 index 里的 OCI attestation 被阿里云 ACR 拒绝）
--platform 不会改变镜像名字

### 镜像命名
所有镜像都推送到同一个 ALIYUN_NAME_SPACE 命名空间下。
程序会把上游镜像地址里的命名空间作为前缀加到镜像名前（前缀与镜像名相同、或为 library 时省略）。
例如:
```
docker.getcollate.io/openmetadata/ingestion:2.1.0  ->  openmetadata_ingestion:2.1.0
certbot/certbot                                     ->  certbot
nginx                                               ->  nginx
```

### 同步结果回写
每个镜像同步成功后，程序会在该行前加 `#` 注释掉，并在行末记录最终镜像名，然后自动提交回 main；失败的镜像保持未注释以便下次重试。例如:
```
# docker.getcollate.io/openmetadata/ingestion:2.1.0      openmetadata_ingestion:2.1.0
```

### 定时执行
修改/.github/workflows/docker.yaml文件
添加 schedule即可定时执行(此处cron使用UTC时区)
![](doc/定时执行.png)
