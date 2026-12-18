# 服务器 Docker 部署

在 Ubuntu 服务器上把 Docker Engine 作为长期运行服务的底座：用 Ubuntu 源安装，配置日志与可选的镜像代理，用 Compose 描述服务、systemd 负责开机启动，并能按顺序还原本机状态。

> 实测环境：Ubuntu Server 26.04.1 LTS（x86_64，内核 `7.0.0-48-generic`），`docker.io 29.1.3`、`docker-compose-v2 2.40.3`、`docker-buildx 0.30.1`。数字与路径以 2026-12 为准。
>
> 本机实例取值见 [`local/instance.md`](local/instance.md)（不入库），约定见 [`local/README.md`](local/README.md)。正文一律使用占位符。

**范围**：Ubuntu 服务器上的 rootful Docker Engine、Ubuntu 源安装、基础运行配置、可选的镜像访问代理、Compose + systemd 服务托管、验收与干净还原。

**不包含**：Kubernetes、Docker Desktop、rootless 完整部署、镜像构建原理、自建 Registry、具体业务服务。主流程使用 Ubuntu 源；Docker 官方源只在边界中说明，不与主线混用。

**为什么手动执行**：仓库不提供“一键安装脚本”。每一步都对应明确的文件和可撤销的修改，便于理解、复现和还原。

---

## 目录

- [0. 前提](#0-前提)
- [1. 原理](#1-原理)
- [2. 占位符](#2-占位符)
- [3. 安装](#3-安装)
- [4. 基础配置](#4-基础配置)
- [5. 镜像与代理](#5-镜像与代理)
- [6. 服务托管](#6-服务托管)
- [7. 验收](#7-验收)
- [8. 排错](#8-排错)
- [9. 干净还原](#9-干净还原)
- [10. 边界与取舍](#10-边界与取舍)

---

## 0. 前提

- Ubuntu Server LTS，x86_64，有 sudo 权限。本文在 Ubuntu 26.04.1 实测；其他 LTS 先确认 `docker.io`、`docker-compose-v2`、`docker-buildx` 的包名和版本。
- 能访问 Ubuntu 软件源；如果还要拉取或构建镜像，需要能访问对应 Registry，或按第 5 节配置代理。
- 有一个可重启的维护窗口。验收阶段会重启一次，确认 Docker 和现有服务的开机顺序。
- 先检查是否存在互斥的安装方式：

  ```bash
  apt-cache policy docker.io docker-compose-v2 docker-buildx
  command -v docker || true
  snap list docker 2>/dev/null || true
  ```

  如果已经装着 `docker-ce`、Snap 版 Docker 或旧 Docker，先确认它们的来源和处理方式；**不要混装**。本文主线只用 Ubuntu 源，不使用 `get.docker.com`。
- **决定 Docker 的调用身份**：本文用 rootful Docker，并统一通过 `sudo docker` / `sudo docker compose` 调用，不把普通用户加入 `docker` 组（该组等价于 root）。如果团队选择加入 `docker` 组，必须统一 `~/.docker/config.json` 与 `/root/.docker/config.json` 的使用，不能一边用 sudo、一边用普通用户，否则容器和构建的代理配置会落到不同文件。
- **先决定是否需要代理**：如果服务器能稳定拉取 Docker Hub 镜像，可以跳过第 5 节；完整验证见第 7 节。代理只作为“按需使用”的可选通路，不改变全局网络。

---

## 1. 原理

### 1.1 组件与文件

```text
docker CLI / docker compose
        │  通过 /run/docker.sock 调用
        ▼
     dockerd ──> containerd ──> runc
        │
        └── 镜像、容器层、卷、网络等状态
```

- `docker` CLI 只是客户端；真正执行操作的是 root 运行的 `dockerd`。普通用户能调用它，代表能通过 Unix socket 获得 root 级能力。
- `containerd` 管理容器生命周期，`runc` 创建容器进程。Ubuntu 的 `docker.io` 会同时安装 `containerd` 和 `runc`。
- 镜像、容器层、卷和网络通常位于 `/var/lib/docker`；使用 containerd snapshotter 时，部分数据可能同时位于 `/var/lib/containerd`。删除容器不等于删除数据，删除镜像也不等于删除卷。
- 安装会产生三个主要 systemd 单元：`docker.service`、`docker.socket`、`containerd.service`。Docker 自己能开机启动，但 Compose 文件本身不是 systemd 服务。
- 默认配置在 `/etc/docker/daemon.json`（可不存在），客户端配置在 `/root/.docker/config.json` 或用户目录的 `~/.docker/config.json`，管理 socket 为 `/run/docker.sock`。

### 1.2 Docker 对宿主机网络做了什么

- 创建 `docker0` 网桥，默认网关为 `172.17.0.1/16`；Compose 项目默认还会创建自己的网桥和子网。
- Docker 会维护自己的 iptables/nftables 规则（如 `DOCKER`、`DOCKER-USER` 链），把发布的端口从宿主机转发到容器。
- **Docker 发布的端口会绕过 UFW 的默认入站规则**。这不代表 UFW 失效，而是 Docker 的 NAT 转发发生在 UFW 的 INPUT 规则之前。
- 因此安全边界不能只画在“UFW 有没有放行端口”上。要么把端口显式绑定到 `127.0.0.1`、局域网地址或 VPN 地址，要么用 `DOCKER-USER` 链另做限制。
- Docker 可能需要 IPv4 转发（`net.ipv4.ip_forward=1`）；如果机器上已经有 WireGuard 等转发需求，这个值可能早已是 1。Docker 的运行时网络规则会在启动容器时出现，不启动容器不代表防火墙规则不存在。

### 1.3 代理分三处，不是一处

```text
① dockerd 拉取/推送镜像 ──> 宿主机回环代理 127.0.0.1:<PROXY_PORT>
② 容器运行时、docker build RUN ──> Docker 网桥网关 <DOCKER_GATEWAY>:<PROXY_PORT>
③ 代理客户端本身 ──> 监听回环地址和 Docker 网关地址，按规则转发
```

- **daemon 代理**影响 `docker pull` / `docker push`，通过 `docker.service` 的 systemd 环境变量设置。shell 里的 `export HTTP_PROXY=...` 对 `dockerd` 无效。
- **CLI 代理**影响新创建的容器和 `docker build` 的 `RUN` 阶段，通过 `config.json` 的 `proxies` 注入。它不会改变已经运行的容器；容器内的 `127.0.0.1` 是容器自己，不能当宿主机代理地址。
- **代理客户端**（例如 mihomo）如果要从 Docker 网桥访问，必须监听 `<DOCKER_GATEWAY>:<PROXY_PORT>`；如果它监听的是 `docker0` 的地址，就必须晚于 Docker 启动。
- 不要让 `docker.service` 反过来依赖代理服务。Docker 启动本身不需要镜像或代理；需要代理的是拉镜像、构建和容器出网。正确方向是代理排在 Docker 之后，业务服务再按需排在代理之后。

### 1.4 Compose 与 systemd 的职责

- Compose 描述“一个服务由哪些容器、镜像、端口、卷和环境变量组成”，`docker compose up -d` 创建并启动它们。
- systemd 负责“开机时按顺序拉起这套 Compose 项目，并在关机时停止它”。Compose 本身没有开机自启能力。
- 容器的 `restart:` 是容器级策略，Docker 守护进程重启或开机时会自动拉起容器；它不负责 Compose 层的依赖顺序，也不保证等代理服务就绪。
- 因此长期服务采用 **Compose 定义 + 一个 systemd unit 托管启停**。如果服务启动阶段就需要代理，还要检查 Docker 自动拉起容器与代理服务启动之间的先后关系，见第 6 节。

---

## 2. 占位符

把下面这些值换成自己的取值；真实实例的取值记在 `local/instance.md`。

| 占位符 | 含义 | 示例 |
|---|---|---|
| `<ADMIN_USER>` | 登录服务器的管理员用户 | `ubuntu` |
| `<SERVER_HOST>` | SSH 别名或服务器地址 | `server.lan` |
| `<LAN_IP>` | 服务器的局域网地址 | `192.168.1.20` |
| `<LAN_SUBNET>` | 局域网网段 | `192.168.1.0/24` |
| `<DOCKER_GATEWAY>` | Docker 默认网桥网关 | `172.17.0.1` |
| `<DOCKER_BRIDGE_SUBNETS>` | Docker 网桥地址池（含 Compose 网络） | `172.16.0.0/12` |
| `<PROXY_PORT>` | 宿主机或代理客户端的监听端口 | `7897` |
| `<DIRECT_REGISTRY_HOSTS>` | 你确认可直连的镜像仓库域名 | `ghcr.io,quay.io` |
| `<REGISTRY>/<IMAGE>` | 镜像仓库和镜像名 | `docker.io/library/nginx` |
| `<PINNED_TAG>` | 固定版本或 digest，不用 `latest` | `1.27.3` |
| `<SERVICE>` | 服务名，同时用作 systemd 单元名 | `notes` |
| `<HOST_PORT>` / `<CONTAINER_PORT>` | 宿主机端口 / 容器端口 | `8080` / `8080` |

本仓库模板里的 `<...>` 都是待替换值；不要在服务器配置中留下未替换的占位符。

---

## 3. 安装

### 3.1 用 Ubuntu 源安装

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 docker-buildx
```

- 主线只用 Ubuntu 仓库。它不需要额外添加 Docker 的 apt key 和软件源，在无法访问 `download.docker.com` 或 `get.docker.com` 的网络里通常更省事；代价是版本跟随 Ubuntu，可能比 Docker 官方仓库旧。
- `docker.io` 会带入 `containerd`、`runc` 等依赖。它还可能推荐安装 `ubuntu-fan`，对单机 Docker 通常不需要。确认后可以移除：

  ```bash
  sudo apt-get purge -y ubuntu-fan
  ```

  不要在不确认依赖的情况下一键 `apt autoremove`，它可能列出与本次安装无关的旧库。
- Docker 官方 apt 源能获得更新的版本，但属于另一条路线：需要额外的软件源和 key，并且与 Ubuntu 源中的 `docker.io` 互斥。本文主流程不展开；如果改用官方源，先完整移除现有包，不要两套并存。

### 3.2 启动并检查基础状态

```bash
sudo systemctl status docker.service --no-pager
sudo docker version
sudo docker compose version
sudo docker buildx version
ip -4 addr show docker0
```

期望看到：

- `docker.service`、`docker.socket`、`containerd.service` 为 `active` / `enabled`；
- 客户端和服务端版本正常，`docker compose` 由插件提供；
- `docker0` 存在，地址通常是 `172.17.0.1/16`；没有容器运行时它处于 `DOWN` 是正常的。

安装和启动 Docker 本身不需要拉取镜像；真正需要网络的是后续的镜像拉取、构建和验收。

---

## 4. 基础配置

### 4.1 日志与守护进程重启行为

仓库模板：[`config/daemon.json.example`](config/daemon.json.example)。

```bash
sudo install -d /etc/docker
sudo install -m 0644 config/daemon.json.example /etc/docker/daemon.json
```

模板内容：

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true
}
```

- `max-size` / `max-file` 限制每个容器日志的大小和份数；不设的话，长期运行的容器可能把日志写到填满磁盘。
- `live-restore: true` 让 Docker 守护进程重启（例如 apt 更新后重启 `docker.service`）时尽量保持容器运行；它不能替代 systemd，也不保证覆盖所有网络或集群场景。
- 修改已有文件前先读一遍并保存原值；JSON 不允许注释。

应用并检查：

```bash
sudo systemctl restart docker.service
sudo docker info | grep -E 'Logging Driver|Live Restore|Storage Driver|Cgroup'
```

### 4.2 端口发布与 UFW

Docker 发布的端口不经过 UFW 的常规入站判断。后续写端口映射时必须明确绑定地址：

```text
127.0.0.1:<HOST_PORT>:<CONTAINER_PORT>   # 仅本机
<LAN_IP>:<HOST_PORT>:<CONTAINER_PORT>     # 局域网
```

只有确实需要所有接口时才写 `-p <HOST_PORT>:<CONTAINER_PORT>`，并用 `DOCKER-USER` 链另做来源限制。验证端口隔离的方法见第 7 节。

> 如果把 Docker 网桥的子网改到了 WireGuard 或局域网正在使用的网段，会发生路由冲突。安装后先用 `ip -4 addr show docker0` 和 `ip route` 对照已有网段；冲突时通过 `daemon.json` 的 `bip` / `default-address-pools` 调整，修改会要求重建相关网络和容器。

---

## 5. 镜像与代理

本节是可选的。如果服务器能直接稳定地拉取所需 Registry，直接跳到第 6 节；不要在不需要代理时引入额外依赖。

### 5.1 先判断是需要的是哪一层代理

| 流量 | 配置文件 | 代理地址 |
|---|---|---|
| `dockerd` 拉取、推送镜像 | `docker.service` 的 systemd drop-in | `http://127.0.0.1:<PROXY_PORT>` |
| 新容器、`docker build` 的 `RUN` | `/root/.docker/config.json`（sudo）或 `~/.docker/config.json` | `http://<DOCKER_GATEWAY>:<PROXY_PORT>` |
| 代理客户端自身 | 代理客户端配置 | 同时监听回环地址和 `<DOCKER_GATEWAY>:<PROXY_PORT>` |

只用 `docker pull` 时，改 daemon 层就够；要验证 `docker build` 的 `RUN` 和 Compose，则必须同时配置 CLI 层。`docker compose up` 拉镜像由 daemon 负责，构建和容器运行时由 CLI 配置负责。

### 5.2 配置 dockerd 代理

模板：[`config/docker-http-proxy.conf.example`](config/docker-http-proxy.conf.example)。先把占位符替换成实际值，再放到 systemd drop-in 目录：

```bash
sudo install -d /etc/systemd/system/docker.service.d
sudo install -m 0644 config/docker-http-proxy.conf.example \
  /etc/systemd/system/docker.service.d/http-proxy.conf
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```

drop-in 的结构是：

```ini
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:<PROXY_PORT>"
Environment="HTTPS_PROXY=http://127.0.0.1:<PROXY_PORT>"
Environment="NO_PROXY=localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.0.0/16,100.64.0.0/10,.local,.home.arpa,<DIRECT_REGISTRY_HOSTS>"
```

验证：

```bash
systemctl show docker.service -p Environment --no-pager
sudo docker info | grep -iE 'proxy'
```

`NO_PROXY` 里的 `<DIRECT_REGISTRY_HOSTS>` 应填你**确认可直连**的仓库域名。不要为了“保险”把所有域名都加进去，也不要只验证仓库的 `/v2/` 返回 401 就认为整个 pull 正常，镜像层可能由另一个域名提供，见第 8 节。

### 5.3 配置容器与构建代理

模板：[`config/docker-cli-proxy.json.example`](config/docker-cli-proxy.json.example)。root 调用方式（本文统一使用）：

```bash
sudo install -d -m 700 /root/.docker
sudo install -m 0600 config/docker-cli-proxy.json.example /root/.docker/config.json
```

结构：

```json
{
  "proxies": {
    "default": {
      "httpProxy": "http://<DOCKER_GATEWAY>:<PROXY_PORT>",
      "httpsProxy": "http://<DOCKER_GATEWAY>:<PROXY_PORT>",
      "noProxy": "localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.0.0/16,100.64.0.0/10,.local,.home.arpa,<DIRECT_REGISTRY_HOSTS>"
    }
  }
}
```

- 如果改用非 sudo 用户，文件应放在 `~/.docker/config.json`；两种身份不要混用。用 `sudo docker` 时，`/root/.docker/config.json` 才是生效的那一份。
- Docker CLI 会把这些代理变量注入新创建的容器和构建步骤；容器内程序仍要自己支持 `HTTP_PROXY` / `HTTPS_PROXY`，纯 UDP/QUIC 不保证经过 HTTP 代理。
- 容器内的 `127.0.0.1` 是容器自身，不能指向宿主机；所以这里必须是 `<DOCKER_GATEWAY>`，通常是 `172.17.0.1`。

### 5.4 代理客户端与防火墙

代理客户端（如 mihomo）的设置属于另一个项目；本仓库只负责 Docker 侧接入。Docker 侧的联动要求：

1. 代理客户端监听回环地址供宿主机工具使用，并监听 `<DOCKER_GATEWAY>:<PROXY_PORT>` 供容器和构建步骤使用。
2. 如果代理客户端要绑定 `docker0` 的地址，它必须排在 Docker 之后：

   ```ini
   # /etc/systemd/system/mihomo.service.d/10-after-docker.conf
   [Unit]
   After=docker.service
   ```

   同时不要给 `docker.service` 添加 `After=mihomo.service`，否则双方会形成启动依赖环。Docker 启动本身不需要代理。
3. 如果防火墙开启，允许 Docker 网桥到代理端口的流量，且只允许 Docker 网段：

   ```bash
   sudo ufw allow from <DOCKER_BRIDGE_SUBNETS> to <DOCKER_GATEWAY> \
     port <PROXY_PORT> proto tcp comment 'docker proxy'
   ```

   该规则必须与 Docker 实际使用的网桥子网匹配；默认网桥和 Compose 自定义网桥可能是不同子网，先查看 `ip -4 addr show type bridge`、`docker network inspect` 和 UFW 拦截日志。

4. 如果代理客户端是规则模式，注意它的默认路由：容器设置了 `HTTP_PROXY` 后，所有支持该变量的流量都会进入代理客户端，再由代理规则决定去向。只希望部分仓库走代理时，应同时配置 `NO_PROXY` 和代理规则，避免把本应直连的流量带到 VPS。容器内的 `NO_PROXY` 和容器外的 `NO_PROXY` 是两份独立配置。

### 5.5 代理不适用时

- 只访问 Docker Hub 且需要镜像加速时，可以了解 `daemon.json` 的 `registry-mirrors`；但公共镜像加速器可用性变化快，内容与信任边界也由第三方决定。本仓库不把它作为主线。
- 如果所有镜像都能直连，保持第 5 节全空即可；不要让代理成为 Docker 启动的依赖。

---

## 6. 服务托管

### 6.1 目录约定

本仓库建议每个长期服务占一个独立目录：

```text
/srv/<SERVICE>/
├── compose.yaml     # 从 config/compose.yaml.example 复制并修改
├── .env             # root:root 0600，服务密钥和本机配置
└── data/            # bind mount 数据；也可改用 named volume
```

仓库的 `config/` 只放通用模板；实际服务的 `compose.yaml`、`.env` 和真实数据留在服务器上。如果要把实际 Compose 文件纳入版本控制，只提交经过脱敏的模板或放入私有层，不要把 `.env`、密码、Token 或真实数据提交到公开仓库。

### 6.2 Compose 模板

模板：[`config/compose.yaml.example`](config/compose.yaml.example)。

```bash
sudo install -d /srv/<SERVICE> /srv/<SERVICE>/data
sudo install -m 0644 config/compose.yaml.example /srv/<SERVICE>/compose.yaml
sudo install -m 0600 /dev/null /srv/<SERVICE>/.env
# 编辑 compose.yaml 和 .env，替换占位符并填入服务配置
```

模板要点：

- 镜像固定到 `<PINNED_TAG>` 或 digest，不用 `latest` 作为长期服务版本；
- 端口显式绑定 `127.0.0.1` 或 `<LAN_IP>`，不要默认暴露到所有接口；
- 数据放 `/srv/<SERVICE>/data`，并在部署前确认属主和备份；
- 密钥放 `.env`（权限 600），不要写进 `compose.yaml` 或 Git；
- 日志轮转在 daemon 层已有默认值；需要更细的控制时再在服务里覆盖。

### 6.3 systemd unit

模板：[`config/compose.service.example`](config/compose.service.example)。

```bash
sudo install -m 0644 config/compose.service.example \
  /etc/systemd/system/<SERVICE>.service
# 编辑 unit，替换所有 <SERVICE>；按需取消代理依赖注释
sudo systemctl daemon-reload
sudo systemctl enable --now <SERVICE>.service
sudo systemctl status <SERVICE>.service --no-pager
```

unit 的核心是：

```ini
[Unit]
Description=<SERVICE> (Docker Compose)
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target
# 运行期需要宿主机代理服务时再启用：
# After=mihomo.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/srv/<SERVICE>
ExecStart=/usr/bin/docker compose up -d --remove-orphans
ExecStop=/usr/bin/docker compose down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

- `ExecStart` / `ExecStop` 只是执行 Compose 的启停命令；容器运行状态由 Docker 管理，systemd 负责顺序和开机触发。
- 如果服务在运行期需要代理，再把 `After=mihomo.service` 加进去；前提是代理服务已经按第 5.4 节排在 Docker 之后。
- `restart: unless-stopped` 可以在容器崩溃或守护进程重启后恢复，但 Docker 开机时可能早于 `mihomo.service` 拉起容器。**启动阶段就依赖代理的服务**需要应用自身重试或单独设计，不能只靠这个顺序。
- 如果服务名与现有 systemd 单元冲突，先查 `systemctl list-unit-files <SERVICE>.service`，不要覆盖已有单元。

### 6.4 更新、日志与备份

```bash
# 查看状态和日志
sudo docker compose -f /srv/<SERVICE>/compose.yaml ps
sudo docker compose -f /srv/<SERVICE>/compose.yaml logs --tail=100 -f
sudo journalctl -u <SERVICE>.service -n 50 --no-pager

# 更新镜像（先确认备份）
sudo docker compose -f /srv/<SERVICE>/compose.yaml pull
sudo docker compose -f /srv/<SERVICE>/compose.yaml up -d --remove-orphans
```

- 更新前备份 `/srv/<SERVICE>` 和实际使用的卷；回滚时把镜像 tag 改回原版本再 `up -d`。
- `docker compose down` 不会删除 named volume；**不要随手加 `-v`**，那会删除卷里的数据。
- 不启用自动更新工具（如 Watchtower）。镜像升级需要显式拉取、验证和保留回滚版本。
- 宿主机的 apt 安全更新可能重启 Docker；`live-restore` 能减少影响，但仍建议在维护窗口内验证服务。

---

## 7. 验收

按层验收，不要只看“`docker ps` 有进程”。

### 7.1 安装与基础配置

```bash
systemctl is-active docker.service docker.socket containerd.service
sudo docker version
sudo docker compose version
sudo docker info | grep -E 'Logging Driver|Live Restore|Storage Driver'
```

### 7.2 镜像拉取

```bash
sudo docker pull curlimages/curl:latest
sudo docker run --rm curlimages/curl:latest --version
```

如果配置了代理，同时检查：

```bash
curl -sS --max-time 10 -x http://127.0.0.1:<PROXY_PORT> \
  -o /dev/null -w 'docker_hub_via_proxy=%{http_code}\n' \
  https://registry-1.docker.io/v2/
# 401 表示网络和代理到达了 registry（未登录），不是登录成功
```

### 7.3 容器与构建代理（启用代理时）

先确认容器内拿到的是网关地址，而不是宿主机的 `127.0.0.1`：

```bash
sudo docker run --rm --entrypoint sh curlimages/curl:latest -c \
  'env | grep -iE "^(http|https|no)_proxy="'
```

然后用一个真实构建验证 `RUN` 阶段：

```bash
mkdir -p /tmp/docker-proxy-test
cat > /tmp/docker-proxy-test/Dockerfile <<'EOF'
FROM curlimages/curl:latest
RUN test "$HTTPS_PROXY" = "http://<DOCKER_GATEWAY>:<PROXY_PORT>" \
 && test "$(curl -sS --max-time 10 -o /dev/null -w '%{http_code}' https://registry-1.docker.io/v2/)" = "401"
EOF
sudo docker build --progress=plain -t docker-proxy-test /tmp/docker-proxy-test
```

再用 Compose 验证 CLI 代理注入（容器内 `$$` 在 Compose 中转义为 `$`）：

```bash
mkdir -p /tmp/docker-compose-test
cat > /tmp/docker-compose-test/compose.yaml <<'EOF'
services:
  probe:
    image: curlimages/curl:latest
    entrypoint: ["sh", "-c"]
    command:
      - |
        set -e
        test "$$HTTPS_PROXY" = "http://<DOCKER_GATEWAY>:<PROXY_PORT>"
        test "$$(curl -sS --max-time 10 -o /dev/null -w '%{http_code}' https://registry-1.docker.io/v2/)" = "401"
        echo compose-proxy-test-ok
EOF
sudo docker compose -f /tmp/docker-compose-test/compose.yaml \
  up --abort-on-container-exit --exit-code-from probe
```

如果未启用代理，至少用一个能联网的 `RUN` 验证构建阶段网络，不要只测试 `docker pull`。

另外验证你希望直连的仓库确实没有走代理。不要只看 API 返回 401；完整拉取一个小镜像，并结合代理日志、出口 IP 或流量计数判断。

### 7.4 端口发布与 UFW

用临时容器同时测试两种绑定：

```bash
sudo docker run -d --rm --name port-test \
  -p 127.0.0.1:18080:8080 \
  -p <LAN_IP>:18081:8080 \
  busybox:latest httpd -f -p 8080

sudo ss -lntp | grep -E ':1808[01]\b'
curl -sS --max-time 5 -o /dev/null -w 'loopback=%{http_code}\n' http://127.0.0.1:18080/
curl -sS --max-time 5 -o /dev/null -w 'lan=%{http_code}\n' http://<LAN_IP>:18081/
```

再从**另一台局域网主机**检查：

- `<LAN_IP>:18080` 不应可访问（只绑定了回环地址）；
- `<LAN_IP>:18081` 应可访问（显式绑定了局域网地址）。

这一步同时证明 Docker 端口发布不受 UFW 普通入站规则保护；如果要从 LAN 访问，必须显式绑定 `<LAN_IP>`，并接受它对该网段可见。

### 7.5 重启与开机顺序

```bash
sudo reboot
```

重新登录后：

```bash
systemctl is-active docker.service docker.socket containerd.service
systemctl --failed
ss -lnt | grep -E ':<PROXY_PORT>\b'
```

如果使用代理，确认 `mihomo`（或你的代理服务）在 Docker 之后启动，且两个监听地址恢复了；同时检查现有服务（SSH、DDNS、VPN、DNS、业务单元等）是否自启。查看启动顺序：

```bash
systemctl show docker.service mihomo.service -p Id -p ActiveEnterTimestampMonotonic --no-pager
journalctl -b -u docker.service -u mihomo.service -n 50 --no-pager
```

### 7.6 验证后清理

```bash
sudo docker rm -f port-test
sudo docker compose -f /tmp/docker-compose-test/compose.yaml down
sudo docker builder prune -af
rm -rf /tmp/docker-proxy-test /tmp/docker-compose-test
```

测试镜像按需删除；不要为了“清理”误删真实服务的卷。验证完成后用 `sudo docker system df` 确认临时构建缓存和测试容器已清除。

---

## 8. 排错

**Docker Hub 超时、连接重置**
先分清是宿主机网络、DNS 还是代理：直接 `curl -v https://registry-1.docker.io/v2/`、经代理 `curl -x`、查看 `systemctl show docker.service -p Environment` 和 `docker info` 的 Proxy 行。不要只在 shell 里 `export` 代理，`dockerd` 读不到。

**`docker pull` 正常，但 `docker build` 的 `RUN` 或 Compose 容器不通**
这是代理分层问题。检查 `/root/.docker/config.json`（sudo）或 `~/.docker/config.json` 是否配置了 `proxies.default`，容器内是否拿到了 `<DOCKER_GATEWAY>:<PROXY_PORT>`；确认代理客户端监听的是 Docker 网关地址，而不是只监听 `127.0.0.1`；检查 UFW 是否挡住了容器到宿主代理端口的流量（`journalctl -k | grep UFW`）。

**`sudo docker` 和普通 `docker` 行为不同**
两者读取不同的 `config.json`，也可能看到不同的环境。统一调用身份；不要把代理配置只放在其中一份里。

**容器里连接 `127.0.0.1:<PROXY_PORT>` 失败**
容器里的 `127.0.0.1` 是容器自己的回环地址。必须使用 Docker 网关地址（默认 `172.17.0.1`），并确认该地址上确实有监听。

**代理客户端启动失败：无法绑定 `172.17.0.1`**
该地址由 `docker0` 提供。先确保 Docker 已启动；让代理单元 `After=docker.service`。不要在 `docker.service` 上加 `After=代理服务`，否则可能形成启动环。

**`ghcr.io` 或别的 Registry API 能访问，但完整 pull 卡住**
API 域名和镜像层/CDN 域名可能不同。用代理日志和 DNS 查找卡住的域名，例如 GHCR 的镜像层可能来自 `pkg-containers.githubusercontent.com`。针对实际不通的域名调整 `NO_PROXY` 或代理规则；不要仅依据 `/v2/` 的 401 判断“整个仓库可直连”。

**从容器访问宿主机代理被 UFW 拦截**
查看内核日志：

```bash
sudo journalctl -k | grep -iE 'UFW|BLOCK' | tail -20
```

添加只针对 Docker 网桥的规则，而不是放开整个 LAN/公网：

```bash
sudo ufw allow from <DOCKER_BRIDGE_SUBNETS> to <DOCKER_GATEWAY> \
  port <PROXY_PORT> proto tcp comment 'docker proxy'
```

如果创建了 Compose 自定义网络，确认它的子网也在规则覆盖范围内；否则调整规则或为对应子网单独放行。

**设置了防火墙，但 Docker 发布端口仍然能被访问**
这是预期行为：发布端口经过 Docker 的 NAT 转发，不受 UFW 普通入站规则约束。用显式绑定地址，或在 `DOCKER-USER` 链中加限制。不要只依赖 `ufw status` 判断容器端口是否安全。

**`docker build` / Compose 占满磁盘**
先看：

```bash
sudo docker system df -v
```

有时是镜像层、BuildKit 缓存或容器日志。测试缓存可以用 `sudo docker builder prune -af` 清理；镜像/卷清理前先确认没有服务在用，尤其不要无脑加 `--volumes`。

**Docker 网络与局域网或 VPN 冲突**
检查 `ip -4 route`、`ip -4 addr show` 和 `docker network inspect`。通过 `daemon.json` 的 `bip` / `default-address-pools` 调整 Docker 网段，然后重建相关网络和容器；已运行的容器不会自动适配新网段。

**`ubuntu-fan` 或多余依赖被安装**
`docker.io` 的推荐依赖可能包括 `ubuntu-fan`。它不需要时可用 `sudo apt-get purge -y ubuntu-fan` 移除；不要顺手执行会删除其他无关库的 `autoremove`，除非你已经核对了软件包列表。

**Docker 升级或守护进程重启导致容器停机**
这不是 Compose 或 systemd 的启动顺序问题。确认 `daemon.json` 的 `live-restore` 已生效，并把升级安排在维护窗口；容器自身的 `restart` 策略决定它们是否被重新拉起。

---

## 9. 干净还原

先备份不再言过其实：**删除卷和 `/var/lib/docker` 不可恢复**。如果只做基础安装、还没有真实数据，按下面顺序操作；如果已有服务，先完成第 6.4 节的数据备份。

### 9.1 变更清单

| 对象 | 用途 | 还原动作 |
|---|---|---|
| `/srv/<SERVICE>/{compose.yaml,.env,data}` | 服务定义、密钥与数据 | 先备份，再按需保留或删除 |
| `/etc/systemd/system/<SERVICE>.service` | Compose 开机托管 | `disable --now` 后删除 |
| `/etc/docker/daemon.json` | 日志轮转、`live-restore` 等 | 删除或恢复原文件 |
| `/etc/systemd/system/docker.service.d/http-proxy.conf` | dockerd 代理 | 删除后 `daemon-reload` |
| `/root/.docker/config.json` | 容器和构建代理 | 删除；用户级配置同理 |
| 代理客户端监听与规则 | 宿主机代理接入 | 移除 Docker 相关监听、规则和 drop-in，重启代理 |
| UFW 规则 | 容器访问宿主机代理 | 找到对应规则并删除 |
| `/var/lib/docker`、`/var/lib/containerd` | 镜像、容器、卷、网络、缓存 | 确认无数据后删除 |
| `docker.io`、`docker-compose-v2`、`docker-buildx` | Docker 软件包 | purge；核对剩余依赖 |

### 9.2 停止并移除服务

对每个用本仓库托管的服务：

```bash
sudo systemctl disable --now <SERVICE>.service
sudo rm -f /etc/systemd/system/<SERVICE>.service
sudo systemctl daemon-reload
```

服务目录 `/srv/<SERVICE>` 是否需要删除由你决定；先确认数据备份可用。

### 9.3 清理 Docker 资源

如果确认没有任何真实容器/卷需要保留：

```bash
sudo docker container prune -f
sudo docker image prune -af
sudo docker builder prune -af
sudo docker network prune -f
sudo docker volume prune -f
```

`volume prune` 会删除未被容器使用的卷，`docker system prune -af --volumes` 还会删除所有未使用镜像和构建缓存；执行前确认数据已备份。更保守的做法是只停服务、保留数据，之后再单独处理。

### 9.4 移除配置与代理接入

```bash
sudo rm -f /etc/docker/daemon.json
sudo rm -rf /etc/systemd/system/docker.service.d
sudo rm -rf /root/.docker
```

如果为代理接入改过 mihomo（或其他代理客户端）：

- 删除代理配置里的 Docker 网桥监听；
- 删除 `mihomo.service` 中 Docker 相关的 `After=docker.service` drop-in；
- 恢复 Docker 需要之前添加的代理规则、`NO_PROXY` 条目；
- 重启代理服务并确认它仍只监听预期地址。

删除 UFW 规则时，用编号最直观：

```bash
sudo ufw status numbered
sudo ufw delete <NUMBER>
```

确认编号对应的是 Docker 代理规则，而不是 SSH 或其他现有规则。

### 9.5 卸载软件包与删除数据

```bash
sudo systemctl disable --now docker.service docker.socket containerd.service
sudo apt-get purge -y docker.io docker-compose-v2 docker-buildx
sudo apt-get autoremove -y
```

然后删除残留数据和服务配置：

```bash
sudo rm -rf /var/lib/docker /var/lib/containerd
sudo rm -rf /etc/docker /run/docker.sock
```

- `/var/lib/containerd` 如果还被其他 containerd 客户端使用，先确认来源，不要盲删。
- `docker.io` 推荐的 `ubuntu-fan` 如果还在，可单独 purge；它带来的 `bridge-utils` 等依赖是否删除由你确认。
- Docker 官方源如果先前配置过，还要删除 `/etc/apt/sources.list.d/` 下对应的源文件和 keyring；本文主线 Ubuntu 源没有这一步。

### 9.6 还原后验证

```bash
command -v docker || echo 'docker removed'
ip link show docker0 2>/dev/null || echo 'docker0 gone'
sudo ss -lntp | grep -E ':<PROXY_PORT>\b' || true
sudo ufw status verbose
systemctl --failed
```

重启后再确认一次 `docker0`、Docker iptables 链、代理监听和现有服务是否按预期存在。如果之前修改过 `net.ipv4.ip_forward`，检查它是否是其他服务（例如 WireGuard）仍需要的值；不要为了让 Docker 消失就随意关闭其他服务的转发。

### 9.7 不会自动消失的东西

- systemd journal 中的历史日志；
- shell 历史、`docker` 客户端留下的用户配置（如果不在上面清理路径中）；
- 备份文件、导出的镜像 tar、手动保存的 Compose 文件；
- 代理服务自身的节点配置、规则和日志。

这些不会影响服务运行，但可能包含敏感信息；公开分享前单独检查。

---

## 10. 边界与取舍

- **Ubuntu 源 vs Docker 官方源**：主线使用 Ubuntu 源，安装简单、无需额外 key/repo，适合受限网络；版本跟随发行版。需要更新版本时改用官方源或等待发行版更新，但不要和 `docker.io` 混装。
- **rootful + sudo**：容器和守护进程以 root 级别运行；`docker` 组等价于 root，所以本文不默认加入该组。需要更强隔离时再选 rootless，但它的端口、网络、systemd 用户服务等限制需要单独设计，不在本文范围。
- **代理是显式通路，不是全局代理**：只有读取 `HTTP_PROXY` / `HTTPS_PROXY` 的客户端和容器程序才会使用它；UDP/QUIC、非 HTTP 协议和忽略环境变量的程序不保证经过。只让必要的 Registry 域名走代理，其他流量直连，避免消耗 VPS 流量。
- **只测 `/v2/` 不够**：Registry API、认证、manifest 和镜像层可能由不同域名提供；验收必须做完整拉取、构建 `RUN` 和 Compose 测试。
- **Compose 不是守护进程**：`docker compose up -d` 完成后就退出；开机自启依赖容器 `restart` 和 systemd 单元。`restart` 策略可能让容器在 Docker 启动后立刻拉起，早于代理服务；启动期依赖代理的服务需额外处理。
- **`live-restore` 不是高可用**：它只缓解守护进程重启，不修复应用崩溃、节点故障或数据损坏；升级仍需维护窗口。
- **数据默认在服务器本地**：`/var/lib/docker` 和 `/srv` 不是自动备份。删除容器、卷或数据目录前先确认备份策略；不要把真实密钥和 `.env` 提交到公开仓库。
- **不包含**：Kubernetes、Swarm、rootless、镜像构建最佳实践、Registry 自建、多机编排和自动更新。需要这些能力时在本仓库基础上另行设计，不要为了“顺手”把复杂工具塞进同一套底座。

---

## 参考与许可

- Docker 官方文档：
  - [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
  - [Daemon proxy configuration](https://docs.docker.com/engine/daemon/proxy/)
  - [CLI proxy configuration](https://docs.docker.com/engine/cli/proxy/)
  - [Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
  - [Compose documentation](https://docs.docker.com/compose/)
- 配套实践：
  - [dorm-server](https://github.com/SiriLee/dorm-server)：宿主机底座、SSH、UFW、DDNS 与主机服务清单
  - [dorm-proxy](https://github.com/SiriLee/dorm-proxy)：本机显式代理客户端（mihomo）
  - [dorm-wireguard](https://github.com/SiriLee/dorm-wireguard)：局域网 VPN
- 许可：[MIT](LICENSE)。个人实例取值见 `local/`（不入库）。

---

## 变更日志

| 日期 | 内容 |
|---|---|
| 2026-12-18 | 初版：Ubuntu 源安装 Docker Engine、基础配置、代理分层、Compose + systemd 托管、验收、排错与干净还原 |
