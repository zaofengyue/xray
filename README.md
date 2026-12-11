# Xray 一体化综合服务调度引擎 (Xray-Core Universal Proxy)

基于 **XTLS/Xray-core** 与 **Cloudflare Argo 穿透** 的全协议轻量级综合代理系统。全面支持 **VLESS-Reality (Vision 原生流控)**、**VLESS-xhttp (SplitHTTP 现代流传输)**、**VLESS-WS**、**VMess-WS**、**Trojan-WS**、**Shadowsocks 2022** 与 **Socks5** 协议。

---

## 🚀 部署方式

### 方式一：Docker 部署（推荐容器化部署）

支持 `linux/amd64` 与 `linux/arm64` 双架构，镜像基于 Node 22 LTS，权限加固至 `/opt/xray-core`，完美兼容各类受限 PaaS 容器云：

```bash
docker run -d \
  --name xray \
  --restart always \
  -p 3000:3000 \
  -e UUID=你的UUID \
  -e ARGO_DOMAIN=你的固定隧道域名 \
  -e ARGO_AUTH=你的固定隧道Token \
  -e REALITY_PORT=443 \
  -p 443:443 \
  zaofengyue/xray:latest
# 或使用 GitHub 镜像源：ghcr.io/zaofengyue/xray:latest
```

---

### 方式二：Node.js 上传部署

适用于各类 Node.js PaaS 平台（如 Render、Koyeb、Zeabur、Railway、HuggingFace 等）或本地 VPS：

上传 `nodejs/` 目录下的文件：
```text
nodejs/
├── index.js          # 核心调度、多进程保活与单端口分流
├── package.json      # 项目元数据与启动配置
└── index.html        # 高质量 Web 伪装网页
```

启动命令：
```bash
npm start
# 或直接执行：node index.js
```

---

### 方式三：Python 部署（纯标准库，零 pip 依赖）

适用于 Python 运行时环境，无需安装 Node.js，内存占用极低：

上传 `python/` 目录下的文件：
```text
python/
├── app.py            # 纯 Python 异步服务与 Xray 调度引擎
├── requirements.txt  # 依赖占位项
└── index.html        # 伪装网页
```

启动命令：
```bash
python app.py
```

---

### 方式四：Linux 一键脚本（含完整交互管理面板）

适用于裸机 VPS，支持纯 IPv4、纯 IPv6 及双栈环境，内置自动后台守护、开机自启与快捷命令：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/zaofengyue/xray/main/xray.sh)
```

安装完成后可随时在终端中使用以下快捷指令：
| 快捷命令 | 功能说明 |
| :--- | :--- |
| `xray` | 打开交互式综合管理面板（启停、修改端口、配置 Reality、Argo 隧道等） |
| `xray-sub` | 查看当前生成的 Base64 订阅内容与明文节点链接 |
| `xray-log` | 实时查看 Xray 核心、Argo 隧道或 Komari 探针日志 |
| `xray-del` | 一键彻底卸载清理相关服务、数据与软链接 |

---

## ⚙️ 环境变量与参数配置表

可通过环境变量或脚本配置项进行自定义，留空则自动按最优默认逻辑运行：

### 1. 基础配置
| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `UUID` | 自动生成标准 UUID | 全局用户核心鉴权凭证 |
| `PORT` | 自动分配空闲端口 (如 3000) | 对外 HTTP 伪装站与订阅端口 |
| `NAME` / `NODE_NAME` | 自动识别 (如 JP-IIJ) | 节点名称前缀 |
| `PUBLIC_IP` / `IP` | 自动并发探测 | 自定义入站公网 IP (NAT 机或弹性 IP 时手动指定) |
| `SUB` | `sub` | 订阅路径后缀 (即对应 `http://IP:PORT/sub`) |
| `SUB_TOKEN` | 自动生成 16 字节随机 Token | 订阅访问安全鉴权 Token。留空自动生成随机 Token 并持久化；也可手动指定固定值。访问订阅需携带 `?token=xxx`，默认防爬虫扫描探测 |

### 2. Argo 隧道配置 (Cloudflare CDN 穿透)
| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `DISABLE_ARGO` | 空 (启用) | 填 `true` 彻底禁用 Argo 隧道 |
| `ARGO_DOMAIN` | 空 (启用临时隧道) | 固定隧道域名 |
| `ARGO_AUTH` | 空 | 固定隧道 Token 凭证 |
| `ARGO_PORT` | `8001` | Argo 内部多协议智能聚合分流端口 (容器内部回环端口) |
| `ARGO_PROTOCOL` | `auto` | cloudflared 回源协议 (可选 `auto`、`http2` 或 `quic`) |
| `CF_PREFER_HOST` | `www.visa.com.tw` (内置池首节点) | Cloudflare 优选 IP 或优选域名 |

### 3. PaaS 直连与 xhttp CDN 加速配置
| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `ENABLE_DIRECT_WS` | `false` (禁用) | 主 HTTP 端口直连分流开关。若使用 PaaS 自带 HTTPS 域名直连，或使用 AWS CloudFront 回源主端口，设为 `true` 即可在主端口对外分流 xhttp（默认 `/api/v1/stream`）与 WS（默认 `/api/v1/sync`、`/api/v1/events`、`/api/v1/push`，支持通过 `XHTTP_PATH` / `WS_PATH_VLESS` / `WS_PATH_VMESS` / `WS_PATH_TROJAN` 自定义） |
| `XHTTP_DOWN_DOMAIN` | 空 | xhttp 下行 CDN 域名 (例如配置 AWS CloudFront 域名 `xxxx.cloudfront.net` 进行下行大带宽回国加速) |
| `XHTTP_DOWN_HOST` | 留空同上 | xhttp 下行 SNI / Host 伪装头 |
| `XHTTP_DOWN_MODE` | 空 (同源走 Argo) | xhttp 下行分离策略：留空同源走 Cloudflare，填 `reality` 下行直连复用 Reality 端口（需配 `REALITY_PORT`），填 `cdn` 下行切换第三方 CDN |

### 4. 可选直连协议配置 (填写端口即开启，留空不开启)
| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `REALITY_PORT` | 空 | VLESS-Reality (Vision) 直连端口 (推荐 443 或面板 NAT 高位端口) |
| `REALITY_DOMAIN` | 地域智能匹配 | Reality 伪装域名 (如 JP 默认 `www.iij.ad.jp`，自动 TLS 1.3 探活) |
| `SS_PORT` | 空 | Shadowsocks 2022 端口 (TCP/UDP, `2022-blake3-aes-128-gcm`；Docker 需同时映射 `/udp`) |
| `SS_PASS` | 自动生成 16 字节 Base64 | Shadowsocks 2022 密码 (自动持久化至 `.ss-pass`) |
| `S5_PORT` | 空 | Socks5 代理端口 (TCP/UDP, 密码鉴权；Docker 需同时映射 `/udp`) |
| `S5_USER` / `S5_PASS` | 随机生成并持久化 | Socks5 用户名与密码 (自动随机生成并持久化至 `.s5-creds.json`) |

### 5. 探针监控与高级控制
| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `KOMARI_DOMAIN` | 空 | Komari 监控服务端域名 |
| `KOMARI_TOKEN` | 空 | Komari 探针密钥 Token |
| `TG_BOT_TOKEN` | 空 | Telegram Bot Token (用于推送部署就绪通知) |
| `TG_CHAT_ID` | 空 | Telegram Chat ID |
| `SHOW_LOG` | `true` | 是否打印运行与订阅日志；填 `false` 开启静默伪装日志模式（仅输出 `Service listening on port ...`） |
| `LOG_CLEAR_MINUTES` | `2` | 控制台敏感信息保留时间 (分钟)，`0` 为不清理 |
| `XRAY_IDLE_TIMEOUT` | `300` | 单连接无流量空闲断开超时时间 (秒)，`0` 表示不启用空闲断开 |
