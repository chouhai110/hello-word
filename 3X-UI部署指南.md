# 3X-UI 部署指南（Debian / Ubuntu / CentOS）

> 适用：MHSanaei/3x-ui 面板 + Xray 内核，单机部署。
> 全部命令可直接复制执行，`<尖括号>` 为需替换的占位符。
> 默认以 root 执行；非 root 请在每个命令前加 `sudo`。

---

## 0. 前置条件

| 项 | 要求 |
|---|---|
| 系统 | Debian 11/12、Ubuntu 20.04/22.04/24.04、CentOS 7+/Rocky/Alma |
| 架构 | x86_64 / arm64 |
| 内存 | ≥ 512MB（128MB 小鸡需先加 swap） |
| 磁盘 | ≥ 2GB 可用 |
| 网络 | 有公网 IP，能出网拉 GitHub |
| 端口 | 面板端口（默认 2053）、入站端口（建议 443）、订阅端口（默认 2096） |

### 0.1 基础环境（先做，省后面一堆坑）

```bash
# 时间同步（Reality/TLS 对时间敏感，误差 >2 分钟会握手失败）
apt update && apt install -y curl wget unzip chrony
systemctl enable --now chrony
timedatectl set-timezone Asia/Shanghai

# 开启 BBR（可选但强烈建议）
cat >/etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_slow_start_after_idle = 0
fs.file-max = 1000000
EOF
sysctl --system
sysctl net.ipv4.tcp_congestion_control   # 应输出 bbr

# 低内存机器加 1G swap（内存 ≥1G 可跳过）
fallocate -l 1G /swapfile && chmod 600 /swapfile
mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
free -h
```

---

## 1. 安装 3X-UI

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

安装过程中会依次提示：

1. **是否自定义端口**（默认 2053，回车跳过）
2. **是否自定义 Web Base Path**（默认随机生成，回车跳过）
3. **是否自定义用户名 / 密码**（默认 admin + 随机密码，**务必截屏保存**）

装完会打印面板地址，形如：

```
Panel: https://<公网IP>:2053/<webBasePath>
Username: admin
Password: xxxxxxxx
```

> 拉不到 GitHub 时：先把 `install.sh` 下载到本地，用 `scp` 传到服务器再 `bash install.sh`；或给服务器挂代理后再安装。

### 1.1 安装后必做的三件事

```bash
# ① 确认服务状态
x-ui status
systemctl status x-ui --no-pager

# ② 改端口 / 路径 / 账号密码（随时可改，改完自动重启）
x-ui setting -port 2053 -webBasePath /Xk9pQ2mTvB -username admin -password 'StrongPass@2026'

# ③ 开机自启
systemctl enable x-ui
```

### 1.2 常用管理命令

```bash
x-ui                # 交互菜单（启停、改配置、看日志、重置、备份）
x-ui start|stop|restart|status
x-ui log            # 查看面板日志（/var/log/x-ui/x-ui.log? 实际为 journal 输出）
x-ui uninstall      # 卸载
journalctl -u x-ui -f -n 100     # 实时日志
ls -l /etc/x-ui/                  # 数据目录：x-ui.db 为全部配置与账号
```

---

## 2. 放行端口（最常见的“连不上”原因）

面板端口和入站端口，**云安全组 + 系统防火墙两层都要开**。

```bash
# UFW（Debian/Ubuntu）
ufw allow 22/tcp
ufw allow 2053/tcp      # 面板
ufw allow 443/tcp       # 入站
ufw allow 2096/tcp      # 订阅（不用订阅可不放）
ufw --force enable && ufw status verbose

# firewalld（CentOS/Rocky/Alma）
firewall-cmd --permanent --add-port=22/tcp
firewall-cmd --permanent --add-port=2053/tcp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --permanent --add-port=2096/tcp
firewall-cmd --reload
firewall-cmd --list-ports
```

自检：

```bash
ss -lntp | grep -E '2053|443|2096'          # 本机是否在监听
nc -vz <公网IP> 2053                         # 从外部机器测试端口是否通
```

---

## 3. 登录面板并选方案

浏览器打开 `https://<公网IP>:2053/<webBasePath>`，自签证书会提示不安全，选“继续访问”即可。

两条典型路线，按是否有域名选：

| 方案 | 需要域名 | 需要证书 | 抗封锁 | 说明 |
|---|---|---|---|---|
| **A. VLESS + Reality** | 不需要 | 不需要 | 较强 | 推荐首选，直接复用大厂站点的 TLS 指纹 |
| **B. VLESS/VMess + WS + TLS** | 需要 | 需要（ACME 或已有） | 一般 | 能挂 CDN，适合有域名/要走 Cloudflare 的场景 |

---

## 4. 方案 A：VLESS + Reality（推荐）

面板 → **入站列表 → 添加入站**：

| 字段 | 填什么 |
|---|---|
| 备注 | `reality-443` |
| 协议 | `vless` |
| 监听 IP | 留空（= 全部） |
| 端口 | `443` |
| 传输（network） | `tcp`（raw） |
| 安全（security） | `reality` |
| 目标 Dest | `www.microsoft.com:443`（必须是支持 TLS1.3 的站点，如 `www.bing.com:443`、`dl.google.com:443`） |
| SNI / serverNames | 与 Dest 域名一致，如 `www.microsoft.com` |
| 公钥/私钥 | 点“Get New Cert / 生成”自动成对生成，**保存公钥，客户端要用** |
| ShortIds | 自动生成，或手填 8~16 位十六进制，如 `6ba85179e30d4fc2` |
| 流控 flow | `xtls-rprx-vision`（服务端与客户端必须一致） |
| sniffing | 开，destOverride 勾 `http`、`tls`、`quic` |

保存后在入站列表里点该入站的 **二维码 / 复制链接**，即为客户端链接：

```
vless://<uuid>@<IP>:443?type=tcp&security=reality&pbk=<公钥>&fp=chrome&sni=www.microsoft.com&sid=<shortId>&spx=%2F&flow=xtls-rprx-vision#reality-443
```

**Reality 三个必须对齐的点**（错一个就是连不上）：

1. `pbk`（公钥）为服务端私钥对应的那一把，不能拿错；
2. 客户端 `sni` 必须出现在服务端 `serverNames` 列表里；
3. `sid` 必须在服务端 `shortIds` 里，或服务端保留了空 shortId。

---

## 5. 订阅（可选）

面板 → **设置 → 订阅设置**：

| 项 | 值 |
|---|---|
| 启用订阅 | 开 |
| 订阅端口 | `2096` |
| 订阅路径 | `/sub/` |
| 每个客户端独立订阅 | 开（推荐） |
| 订阅到期/流量提示 | 按需 |

保存后，客户端详情里会出现订阅地址：

```
https://node.example.com:2096/sub/<subId>
```

验证：

```bash
curl -s "https://<IP>:2096/sub/<subId>" -k | base64 -d
```

返回每行一条分享链接即为正常。想让订阅本身也走 443/域名（避免多开端口），可用 Nginx 反代订阅端口。

---

## 6 常见故障排查

| 现象 | 排查顺序 |
|---|---|
| 面板打不开 | ① `systemctl status x-ui` 是否 running ② `ss -lntp \| grep 2053` 是否监听 ③ 安全组/防火墙是否放行 ④ 地址是否漏了 `/<webBasePath>` ⑤ 浏览器强制 https |
| 面板能开、节点连不上 | ① 入站端口是否放行 ② 该入站是否“启用” ③ 客户端 UUID/公钥/SNI/sid/flow 是否与服务端一致 ④ `journalctl -u x-ui -n 200` 看 Xray 报错 |
| Reality 握手失败 | ① 服务器时间偏移（`chronyc tracking`）② Dest 站点不支持 TLS1.3 ③ 客户端 `fp`（fingerprint）与服务端要求不符，换 `chrome` 试 ④ 运营商对 443 的干扰，换 8443 |
| TLS 证书无效 | ① 域名解析是否指向本机 ② 证书路径是否存在且可读 ③ 80 端口是否被 Nginx/宝塔占用导致 HTTP 验证失败 |
| 订阅 404 | 订阅端口/路径是否与地址一致，末尾 `/` 是否带上；`subId` 是否对应该客户端 |
| 流量统计不涨 | 时间不同步、或 Xray 内核版本过低，升级内核后重启 |
| 能连不能用（DNS 污染） | 入站 sniffing 开启；出站/路由里 DNS 用 `1.1.1.1` 或 DoH；客户端路由规则检查 |
| 速度慢 | 开 BBR、检查是否为 CN2/优化线路、单核 CPU 是否跑满（`top`）、是否被 QoS 限速 |
