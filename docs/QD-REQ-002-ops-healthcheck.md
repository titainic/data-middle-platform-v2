# qData 运维健康巡检说明（QD-REQ-002）

- **全局标识**：`QD-REQ-002`（`QDATA-4`）
- **文档基线**：`main@6a5ee41`
- **事实来源**：`docs/DEPLOYMENT.md`、`deploy/install.py`、相关服务端源码与各服务 `application*.example.yml` 模板。

## 1. 默认服务端口与访问边界

| 服务组件 | 安装器默认端口 | 源码模板默认端口 | 监听与访问边界 |
| --- | --- | --- | --- |
| 访问代理（Nginx 网关） | `--web-port 8080` | —（由安装器生成 `nginx.conf`） | 浏览器 / API 入口及 `/prod-ai/` 同源代理；HTTPS 由现场网关负责 |
| Java 主平台（`qdata-server`） | `--backend-port 18080` | `8080`（未设回环） | 安装器写入 `server.address=127.0.0.1`，默认仅监听 Linux 回环，由代理转发 |
| 质量执行器（`qdata-service-quality`） | `--quality-port 8083` | `8083`（未设回环） | 安装器与模板未设回环，防火墙仅放行可信 DS Worker 与运维来源 |
| 可选 AI（`qdata-ai-server`） | `--ai-port 8087` | `8087`（未设回环） | `--with-ai` 启用；安装器与模板均未写入回环地址（默认监听全部接口），部署教程 §7 要求限制回环，须在现场运行配置与防火墙落实 |

- 本实例 Docker 基础依赖默认回环绑定：`MySQL 13306`、`Redis 16379`、`RabbitMQ AMQP 25672`、`Neo4j Bolt 17687`；使用 `--existing-dependencies` 时以部署方实际配置为准。
- 多实例部署时，全部端口与服务名前缀均以实际安装参数（`--instance`、`--web-port`、`--backend-port`、`--quality-port`、`--ai-port` 及基础依赖 `--mysql-port`、`--redis-port`、`--rabbitmq-port`、`--neo4j-port`）为准；安装脚本默认 `--instance qdata-new`，文档示例常用 `qdata`。

## 2. systemd 服务名与网关查看方式

- **systemd 服务名**（前缀来自 `--instance`）：`qdata-web.service`（Java 主平台）、`qdata-quality.service`（质量执行器）、`qdata-ai.service`（仅 `--with-ai` 启用时存在）。
- **访问代理网关**：Docker 模式下为 `<instance>-gateway` 容器（Linux `host` 网络），使用 `docker ps` 查看；原生 Nginx fallback 模式下为本实例 `qdata-gateway.service`（`<instance>-gateway.service`），使用 `systemctl status` 查看，不触碰宿主机既有系统默认 Nginx。

## 3. 只读健康巡检命令

> 以下 9 条命令均经源码核对为**只读且无写入副作用**，示例按 `--instance qdata` 与默认端口编写；多实例或自定义端口请按现场参数替换，未安装 AI 时去掉 `qdata-ai`。

```bash
# 1) 查看 systemd 服务与网关状态
sudo systemctl status qdata-web qdata-quality qdata-ai --no-pager
docker ps --filter "name=qdata-gateway"            # Docker 网关模式（或执行 docker ps）
sudo systemctl status qdata-gateway --no-pager     # 原生 Nginx fallback 网关模式

# 2) 查看最近 100 行运行日志
sudo journalctl -u qdata-web -n 100 --no-pager
sudo journalctl -u qdata-quality -n 100 --no-pager
sudo journalctl -u qdata-ai -n 100 --no-pager

# 3) 只读 HTTP 健康与存活检查
# 质量执行器（QualityHealthController 只读执行 SELECT 1；同时校验 HTTP 2xx 与 JSON "status":"UP"）
curl -fsS http://127.0.0.1:8083/actuator/health | grep -E '"status"[[:space:]]*:[[:space:]]*"UP"'
# 主平台与访问代理存活（SpaForwardController -> admin/index.html，无 Redis/DB 写入；校验 HTTP 2xx 且含 id="app"，不替代安装器 check_frontend 资源校验）
curl -fsS -H 'Accept: text/html' http://127.0.0.1:8080/login | grep -F 'id="app"'
# 可选 AI 代理路由探测（未登录无写入；--with-ai 启用时须同时核对 HTTP 401 与 JSON "code":401，未启用时网关返回 HTTP 503）
curl -sS -H 'Accept: application/json' -w '\nHTTP %{http_code}\n' http://127.0.0.1:8080/prod-ai/chat/conversation/myList
```

- **不作为只读巡检的端点与假通过风险**：
  - `http://127.0.0.1:8080/actuator/health`（见 `docs/DEPLOYMENT.md` §7）：`qdata-server` 默认未引入 Actuator，未登录请求经 `AuthenticationEntryPointImpl` 返回 HTTP 200 与 `code: 401` 认证失败 JSON，单纯 `curl -f` 会以退出码 `0` 假通过。
  - `/captchaImage`（`deploy/install.py` `check_web` 用于安装阶段就绪校验）：安装器会解析 JSON 并要求 `code == 200`，单纯 `curl -f` 仅校验 HTTP 状态，二者校验强度不等价；且验证码启用时 `CaptchaController` 会生成验证码并写入 Redis，具有写入副作用，故不纳入本文档只读巡检命令。任何返回业务 JSON 的检查均须同时校验对应业务成功码。

## 4. 源码默认配置与现场配置区分及巡检红线

- **模板与现场区分**：源码中 `qdata-work/.../application*.example.yml` 仅作公开默认模板参考；现场实际端口、监听地址、外部集群依赖与健康端点以 `<install-dir>/installation.json`、`<install-dir>/runtime/application-*.properties`、`external.properties`、`nginx.conf` 及安装日志为准。
- **巡检红线**：不虚构仓库未定义的健康端点、账号、密钥或集群地址；本文档仅用于只读巡检，不包含任何服务重启、部署、数据库变更或 Hive/HDFS 删除、清空、覆盖命令。
