---
title: 1Panel 云服务器配置实战：安装、安全加固与建站
date: 2026-12-08 11:30:00
tags:
  - 1Panel
  - 云服务器
  - Linux
  - 运维
  - 教程
categories:
  - 教程
---

买完云服务器后，第一件事往往不是写代码，而是把环境搭好：装面板、配防火墙、建站点、上 HTTPS、做备份。1Panel 把这一套常用操作集中到了一个 Web 界面里，对不想长期泡在命令行里的开发者很友好。这篇文章按“从一台空服务器到网站上线”的顺序，记录 1Panel 在云服务器上的完整配置过程，也整理了一些容易踩的坑。

<!-- more -->

## 为什么选择 1Panel

1Panel 是一款开源的 Linux 服务器运维面板，主要能力包括：

- 应用商店一键部署常见服务（OpenResty、MySQL、Redis、WordPress、Halo 等）；
- 网站管理：静态站、反向代理、PHP/Node.js/Java/Go/Python 运行环境；
- SSL 证书申请、上传、续签；
- 防火墙、端口转发、IP 规则；
- 计划任务、备份、监控、日志；
- 容器与 Compose 管理。

它底层使用 Docker 运行应用，网站入口则交给 OpenResty。对个人博客、小型项目和测试环境来说，学习成本低，功能够用。

## 一、准备工作

### 1. 服务器配置

建议至少 1 核 1G、20G 磁盘；如果准备跑 MySQL、Redis 和多个容器，2 核 2G 会更从容。系统优先选 Ubuntu 22.04/24.04 或 Debian 12，CentOS/RHEL 系也可以。

登录服务器后先确认环境：

```bash
cat /etc/os-release
uname -m
free -h
df -h
```

1Panel 支持 x86_64、aarch64、armv7l、ppc64le、s390x、riscv64 等架构，常见云主机都没问题。

### 2. 设置时区并更新系统

```bash
timedatectl set-timezone Asia/Shanghai
apt update && apt upgrade -y   # Debian/Ubuntu
# yum update -y                # RHEL/CentOS
```

### 3. 放行端口

在云厂商控制台的**安全组**里至少放行：

| 端口 | 用途 | 建议来源 |
| --- | --- | --- |
| 22 | SSH | 你的固定 IP |
| 18080 | 1Panel 面板（示例） | 你的固定 IP |
| 80 / 443 | HTTP / HTTPS | 所有 IP |

数据库端口（3306、6379 等）不要对公网开放。

## 二、安装 1Panel

### 1. 交互式安装

国内服务器使用国内版安装脚本：

```bash
bash -c "$(curl -sSL https://resource.fit2cloud.com/1panel/package/v2/quick_start.sh)"
```

海外服务器可以用国际版：

```bash
bash -c "$(curl -sSL https://resource.1panel.pro/v2/quick_start.sh)"
```

安装过程会依次询问：

- 安装目录，默认 `/opt`；
- 面板端口，建议手动指定，例如 `18080`；
- 安全入口，3–30 位字母、数字或下划线；
- 面板用户名；
- 面板密码，8–30 位，特殊字符仅支持 `_ ! @ # $ % * , . ?`；
- 是否安装 Docker，建议选择安装，应用商店和多数运行环境都依赖它。

> 注意：如果端口留空，安装器会**随机生成**一个可用端口，不一定是 10086。安装完成后一定要记下终端输出的访问地址。

### 2. 非交互式安装

批量部署或脚本化安装时，可以用环境变量：

```bash
export PANEL_NON_INTERACTIVE=true
export PANEL_LANG=zh
export PANEL_INSTALL_DIR=/opt
export PANEL_PORT=18080
export PANEL_ENTRANCE=panel_8f3k2
export PANEL_USERNAME=admin
export PANEL_PASSWORD='ChangeMe_2026!'
export PANEL_INSTALL_DOCKER=y

bash -c "$(curl -sSL https://resource.fit2cloud.com/1panel/package/v2/quick_start.sh)"
```

密码含特殊字符时，建议用单引号包住。安全入口不要用 `admin`、`login` 这类容易被扫到的路径。

### 3. 验证安装

```bash
1pctl status
1pctl user-info
```

`user-info` 会显示面板地址、安全入口和用户名。浏览器访问：

```text
http://服务器IP:18080/安全入口
```

如果打不开，先检查安全组、系统防火墙和端口监听：

```bash
ss -lntp | grep 18080
```

## 三、首次登录后的安全加固

### 1. 修改默认配置

进入 **面板设置 → 面板**：

- 修改面板别名，避免暴露用途；
- 调整会话超时时间；
- 确认面板端口和安全入口；
- 如需通过域名访问，填写服务器地址。

### 2. 开启双因素认证

在 **面板设置 → 安全** 中开启 MFA，用 TOTP 应用（如 1Password、Bitwarden、Google Authenticator）扫码绑定。即使密码泄露，攻击者没有动态验证码也进不来。

同一页面还可以配置：

- 面板 SSL：绑定域名和证书后强制 HTTPS；
- IP 白名单：只允许自己的固定 IP 访问面板；
- 域名绑定：只允许通过指定域名访问；
- 密码过期时间与复杂度；
- Passkey 登录（需要 HTTPS 和可信域名）。

### 3. 配置防火墙

1Panel 集成了 firewalld（RHEL/CentOS）和 UFW（Debian/Ubuntu）。如果系统还没安装，先安装并启动：

```bash
# Debian/Ubuntu
apt install ufw -y

# RHEL/CentOS
yum install firewalld -y
systemctl start firewalld
```

**远程操作时，务必先放行 SSH 端口，再启用防火墙**，否则会把自己关在门外：

```bash
ufw allow 22/tcp
ufw allow 18080/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status verbose
```

然后在 1Panel 的 **主机 → 防火墙** 中：

- 只保留必要端口；
- 面板端口和 SSH 端口限制来源 IP；
- 按需开启禁 Ping；
- 需要时配置端口转发和 IP 黑名单。

> 云厂商安全组和系统防火墙是两层独立的防护，两边都要放行，缺一不可。

### 4. SSH 加固

在 **主机 → SSH 管理** 中建议：

- 使用密钥登录，关闭密码登录；
- 修改默认 22 端口（记得同步安全组和防火墙）；
- 限制登录用户；
- 配合 Fail2ban 自动封禁暴力破解 IP。

改 SSH 配置时，保留一个已登录的会话不要退出，另开窗口验证新配置能登录，再关闭旧会话。

## 四、面板基础配置

### 1. 应用商店

首次进入应用商店，先检查商店设置和镜像加速。常用应用：

- **OpenResty**：网站入口，1Panel 建站时会自动使用；
- **MySQL / PostgreSQL**：数据库；
- **Redis**：缓存；
- **phpMyAdmin**：数据库可视化管理；
- **Uptime Kuma**：站点可用性监控。

安装应用时注意：

- 数据库不要勾选“端口对外暴露”；
- 为每个应用设置独立密码；
- 数据目录放在磁盘空间充足的位置；
- 安装完成后在应用详情里确认运行状态。

### 2. 告警通知

在 **面板设置 → 面板告警** 中配置 SMTP：

- 服务器地址：如 `smtp.qq.com`；
- 端口：465（SSL）或 587（STARTTLS）；
- 发件账号和授权码；
- 收件人邮箱。

保存后发送测试邮件。建议至少开启：登录异常、备份失败、磁盘使用率过高、网站/应用异常。

### 3. 备份账号

在 **面板设置 → 备份账号** 中添加远端存储，支持本地磁盘、阿里云 OSS、腾讯云 COS、AWS S3、MinIO、WebDAV、SFTP、OneDrive、Google Drive、阿里云盘、七牛、又拍云等。

原则：**备份不要只放在服务器本机**。服务器磁盘损坏或误删时，本地备份会一起丢失。

### 4. 快照

1Panel 的快照备份的是面板自身数据，包括面板数据库、应用信息、本地备份和配置，不替代网站与业务数据库备份。重大升级前先做一次快照，出问题可以快速回滚。

## 五、部署第一个网站

### 1. 解析域名

在域名服务商处添加 A 记录，把域名指向服务器公网 IP。例如：

```text
blog.example.com  A  8.8.8.8
```

等待 DNS 生效，可以用 `ping` 或 `dig` 检查。

### 2. 创建静态网站

**网站 → 创建网站 → 静态网站**：

- 主域名：`blog.example.com`；
- 端口：80；
- 别名：站点目录名；
- 开启 HTTPS：选择证书（没有证书可以先创建，稍后再配）；
- 备注：写清用途。

创建后，把静态文件上传到网站根目录，或在 **网站 → 目录** 中管理文件。

### 3. 创建反向代理

假设应用在本机 `127.0.0.1:3000` 运行：

**网站 → 创建网站 → 反向代理**：

- 主域名：`app.example.com`；
- 代理地址：`http://127.0.0.1:3000`；
- 开启 HTTPS。

如果应用使用 WebSocket，在网站的反向代理配置中开启 WebSocket 支持。代理地址尽量写 `127.0.0.1`，不要写公网 IP，避免流量绕一圈。

### 4. 使用运行环境

Node.js 项目可以这样部署：

1. 在 **网站 → 运行环境** 中安装 Node.js 版本；
2. 创建运行环境，填写项目目录、启动命令（如 `npm run start`）和端口；
3. 创建网站时选择“运行环境”，绑定该环境；
4. 在网站目录中上传代码并安装依赖。

Java、Python、Go、PHP、.NET 的流程类似。更省事的方式是用应用商店一键部署 WordPress、Halo 等成熟应用。

### 5. 配置 SSL

**网站 → SSL → 申请证书**：

- Let's Encrypt：免费，HTTP 验证需要 80 端口可访问；DNS 验证支持泛域名；
- 上传证书：适合已有商业证书；
- 自签证书：仅测试用，浏览器会告警。

申请成功后，在网站设置中开启 HTTPS 并强制跳转。1Panel 会自动处理续签，但仍建议定期检查证书到期时间。

## 六、数据库与备份

### 1. 创建数据库

在 **数据库** 中创建库和独立用户：

- 不要用 root 连接业务；
- 只授予业务库所需权限；
- 数据库监听地址保持 `127.0.0.1`；
- 不对外暴露 3306/6379。

如果应用和数据库都在同一台服务器，直接用内网/本机地址连接即可。

### 2. 配置计划任务

在 **计划任务** 中创建：

- 网站备份：每天凌晨打包网站目录；
- 数据库备份：每天 `mysqldump`；
- 日志清理：定期删除旧日志；
- 证书续签检查。

备份任务要选择远端备份账号，并设置保留份数，避免把磁盘占满。

### 3. 验证恢复

备份的价值在于能恢复。建议至少做一次演练：把备份下载到本地，在测试环境还原，确认数据库和文件都完整。只看到“备份成功”不等于真的能恢复。

## 七、日常运维

### 1. 监控与日志

- **主机 → 监控**：观察 CPU、内存、磁盘、网络趋势；
- **主机 → 进程**：排查高占用进程；
- **网站 → 日志**：查看访问日志和错误日志；
- **面板 → 日志审计**：查看登录和操作记录。

磁盘使用率超过 80% 就该处理了。常见占用来自 Docker 镜像、容器日志和旧备份：

```bash
docker system df
docker image prune -a
journalctl --vacuum-time=7d
```

### 2. 升级

- 面板升级：**面板设置 → 关于 → 检查更新**；
- 应用升级：应用商店中逐个升级，先看更新说明；
- 系统升级：`apt upgrade` 前先做快照。

升级前做快照，升级后验证网站、数据库和计划任务。不要在生产环境直接追最新大版本。

### 3. 常用 1pctl 命令

| 命令 | 作用 |
| --- | --- |
| `1pctl status` | 查看服务状态 |
| `1pctl restart` | 重启面板 |
| `1pctl user-info` | 查看面板地址、入口、用户名 |
| `1pctl update password` | 修改面板密码 |
| `1pctl update port` | 修改面板端口 |
| `1pctl reset mfa` | 关闭双因素认证 |
| `1pctl reset entrance` | 关闭安全入口 |
| `1pctl reset ips` | 清除 IP 白名单 |
| `1pctl listen-ip ipv4` | 仅监听 IPv4 |
| `1pctl version` | 查看版本 |

`1pctl reset` 系列命令是“救命命令”，改错安全设置导致进不去面板时，用 SSH 执行即可恢复。操作前确认自己还有 SSH 权限。

## 八、常见问题

### 1. 面板打不开

按顺序排查：

1. 云安全组是否放行面板端口；
2. 系统防火墙是否放行；
3. 服务是否运行：`1pctl status`；
4. 端口是否监听：`ss -lntp | grep 端口`；
5. 访问地址是否包含安全入口；
6. 是否开启了只允许 HTTPS 或 IP 白名单。

### 2. 忘记面板密码或入口

```bash
1pctl update password
1pctl user-info
```

如果 MFA 丢失：

```bash
1pctl reset mfa
```

如果安全入口记错：

```bash
1pctl reset entrance
```

### 3. 网站 502

通常是应用没启动或代理地址不对：

```bash
ss -lntp | grep 3000
curl -I http://127.0.0.1:3000
```

确认应用监听的是 `127.0.0.1` 还是 `0.0.0.0`，以及反向代理地址、端口是否一致。

### 4. Docker 端口绕过了防火墙

Docker 发布端口时会直接写 iptables，可能绕过 UFW 规则。解决办法：

- 容器端口只绑定本机：`-p 127.0.0.1:3000:3000`；
- 必须对公网开放时，同时在云安全组限制来源；
- 不要用 `-p 3306:3306` 把数据库暴露出去。

### 5. 磁盘满了

```bash
df -h
du -sh /var/lib/docker /opt/1panel/backup /var/log
docker system prune -a
```

清理前确认没有正在使用的镜像和需要保留的备份。

## 九、上线检查清单

- [ ] 面板端口、安全入口、用户名、密码都已修改；
- [ ] 开启 MFA，限制面板访问 IP；
- [ ] SSH 使用密钥登录，关闭密码登录；
- [ ] 云安全组与系统防火墙只放行必要端口；
- [ ] 数据库和 Redis 未暴露公网；
- [ ] 网站已配置 HTTPS 并强制跳转；
- [ ] 网站、数据库备份到远端并验证过恢复；
- [ ] 配置了登录异常、备份失败、磁盘告警；
- [ ] 升级前会先做快照；
- [ ] 记录了 `1pctl` 救命命令和 SSH 登录方式。

## 小结

1Panel 把云服务器上分散的安装、建站、证书、防火墙和备份操作收拢到了一个界面里，适合个人开发者和小团队快速上线。真正决定安全性的，还是那几件“老生常谈”的事：面板不裸奔、SSH 用密钥、防火墙最小放行、数据库不暴露、备份放远端并定期演练。

把上面的流程走一遍，一台新服务器基本就能从“空系统”变成“可上线、可维护、可恢复”的状态。后续再按项目需要安装应用、调优性能即可。
