# qData 构建与目录结构说明（QD-REQ-001）

- **全局标识**：`QD-REQ-001`（`QDATA-2`）
- **文档基线**：`main@54d88ad`
- **适用范围**：本仓库目录结构、模块分层、JDK 21 / Maven 3.9.15 / Node 22 本地构建命令、`deploy/build.sh` 完整源码构建流程，以及自托管 GitHub Actions CI 触发规则。

---

## 1. 仓库根目录结构

仓库采用“源码工程 + Linux 部署工具 + 文档与治理记录”分离布局：

| 路径 | 类型 | 用途说明 |
| --- | --- | --- |
| `qdata-work/` | 目录 | qData 应用主源码（Java 后端多模块、Vue 3 前端、独立 AI 服务、增量 SQL 迁移脚本） |
| `deploy/` | 目录 | Linux 源码构建、清洁安装、离线依赖导出与验收探测脚本 |
| `docs/` | 目录 | 部署指南（`DEPLOYMENT.md`）、验收记录、安全与运维交接文档 |
| `implementation/` | 目录 | 历史专项实施交付物留存 |
| `.github/workflows/ci.yml` | 文件 | `QData CI (Self-Hosted)` 持续集成流水线定义 |
| `README.md` | 文件 | 仓库总览、五层数仓业务链与快速部署入口 |
| `PRODUCT.md` | 文件 | 产品定位、目标用户与设计原则 |
| `AGENTS.md` | 文件 | 项目操作红线（Hive/HDFS 数据删除仅允许用户手工操作） |
| `.gitignore` | 文件 | 忽略构建产物、运行配置、私有密钥与本地临时目录 |
| `.gitleaks.toml` | 文件 | 源码敏感凭据扫描配置与白名单规则 |

### 1.1 `deploy/` 目录明细

| 路径 | 用途说明 |
| --- | --- |
| `deploy/build.sh` | 完整源码构建入口脚本（Shell 薄封装，直接转发参数至 `deploy/tools/build.py`） |
| `deploy/tools/build.py` | Linux / JDK 21 隔离源码构建主程序（校验工具链与前端加密参数、编译前后端与各执行器、生成 `deploy/artifacts/` 与 `build-manifest.json`） |
| `deploy/tools/prepare_frontend.py` | 校验 `package-lock.json` 与 `deploy/frontend-install-scripts.json` 钉住的 SHA-256 后，运行受控 Vue 3 依赖适配脚本 |
| `deploy/tools/verify_browser_crypto.cjs` | 校验浏览器“记住密码”独立 RSA 密钥对配对关系及 `src/utils/jsencrypt.js` 加解密往返 |
| `deploy/tools/make_dependency_kit.py` | 从已成功构建的联网 Linux 机器导出离线第三方依赖包（`maven/`、`node_modules/`、`manifest.json`） |
| `deploy/tools/PasswordHash.java` | 用于生成管理员 BCrypt 密码哈希的辅助工具源码（由 `build.py` 编译至 `deploy/artifacts/PasswordHash.class`） |
| `deploy/tools/fetch-image.py` | 按 `deploy/image-digests.json` 锁定摘要拉取并校验基础服务镜像 |
| `deploy/database/` | 全新空库初始化 SQL（`schema.sql`、`reference.sql`、`bootstrap.sql`、`five-layers.sql`、`manifest.json`） |
| `deploy/install.py` | Linux 新实例自动化安装器（systemd 服务、基础依赖与数据库清洁初始化） |
| `deploy/prepare-datax.sh` | DataX 及 MySQL / Hive JDBC 驱动准备脚本 |
| `deploy/prepare-font-runtime.py` | 独立 Fontconfig / DejaVu 字体运行时准备工具 |
| `deploy/frontend-install-scripts.json` | 前端依赖安装脚本 SHA-256 锁定清单 |
| `deploy/image-digests.json` | 基础服务与服务 Dockerfile 镜像摘要锁定清单 |
| `deploy/tests/` | 可选构建/安装/接口/浏览器探测脚本（常规部署不会自动调用） |

---

## 2. `qdata-work/` 源码目录结构

`qdata-work/` 下共包含 **52 个 Maven POM**，拆分为两组独立聚合工程：

1. **主聚合工程**：`qdata-work/pom.xml`（`groupId: tech.qiantong`，`artifactId: qData`，`qdata.version: 1.6.1`，声明 JDK `21`、Spring Boot `3.5.16`、Spark `4.0.2`、Hadoop `3.4.3`、Kafka `3.9.2`、Sa-Token `1.40.0`），包含 15 个一级 `<module>`，展开共 **49 个 Maven POM**。
2. **独立 AI 聚合工程**：`qdata-work/qdata-service-ai/pom.xml`（未纳入 `qdata-work/pom.xml` 的 `<modules>`，需单独构建；声明 JDK `21`、Spring Boot `3.5.16`、Spring AI `1.1.2`、Spring AI Alibaba `1.1.2.2`），包含 2 个子模块，共 **3 个 Maven POM**。

### 2.1 服务入口与执行器模块

| 目录 | 所属聚合 | 打包产物（`<finalName>`） | 职责说明 |
| --- | --- | --- | --- |
| `qdata-work/qdata-server` | 主聚合 | `qdata-server.jar` | 后端主服务入口；完整源码构建时同时打入前端静态资源（`BOOT-INF/classes/dist/admin/` 与 `BOOT-INF/classes/static/`） |
| `qdata-work/qdata-service-quality` | 主聚合 | `qdata-service-quality.jar` | 数据质量执行器服务入口 |
| `qdata-work/qdata-executor-etl` | 主聚合 | `qdata-executor-etl.jar` | Spark ETL 执行器入口（主类 `tech.qiantong.qdata.spark.etl.EtlApplication`） |
| `qdata-work/qdata-service-ai` | 独立聚合 | `qdata-ai-server.jar` | 独立 AI 推理服务聚合目录，包含 `qdata-ai-core`（核心逻辑）与 `qdata-ai-server`（服务入口） |

### 2.2 公共组件层（`qdata-work/qdata-framework/`）

`qdata-framework` 为聚合父模块，统一沉淀 11 个基础框架子模块：

| 子模块 | 职责说明 |
| --- | --- |
| `qdata-common` | 通用工具类、常量、响应封装与基础能力 |
| `qdata-config` | 框架核心配置与属性绑定 |
| `qdata-auth` | 认证体系与鉴权适配 |
| `qdata-security` | Spring Security 安全与访问控制 |
| `qdata-mybatis` | MyBatis / MyBatis-Plus 持久层集成与分页 |
| `qdata-redis` | Redis 缓存与分布式协调封装 |
| `qdata-quartz` | Quartz 本地定时任务调度封装 |
| `qdata-websocket` | WebSocket 实时通信基础能力 |
| `qdata-file` | 文件存储与上传下载抽象 |
| `qdata-neo4j` | Neo4j 图数据库访问（数据血缘等能力） |
| `qdata-generator` | 基于 Velocity 模板的代码生成组件 |

### 2.3 业务模块与调度接口（`qdata-module-*` 与 `qdata-api-ds`）

以下 11 个业务/集成模块均采用 `<module>-api`（对外契约、实体、接口定义）与 `<module>-biz`（控制器、服务实现、持久化逻辑）双子模块结构：

| 目录 | 子模块 | 业务职责 |
| --- | --- | --- |
| `qdata-module-system` | `-api` / `-biz` | 系统管理（登录认证、用户、角色、菜单、日志、缓存与运行监控） |
| `qdata-module-att` | `-api` / `-biz` | 基础管理（项目空间、项目成员关系、源系统、清洗与稽查规则） |
| `qdata-module-dm` | `-api` / `-biz` | 数据建模（数据域、主题域、数仓分层规范与业务分类） |
| `qdata-module-dp` | `-api` / `-biz` | 数仓架构与五层批次管理（五层数仓、架构画布、批次调度、质量门禁、服务发布） |
| `qdata-module-dpp` | `-api` / `-biz` | 数据集成与开发任务执行（ETL 任务实例、节点、执行日志、质量与评测日志） |
| `qdata-module-da` | `-api` / `-biz` | 数据资产管理（资产编目、敏感级别、资产申请与操作审计） |
| `qdata-module-ds` | `-api` / `-biz` | 数据服务（API 发布、OAuth/客户端鉴权与调用日志） |
| `qdata-module-mc` | `-api` / `-biz` | 元数据管理（采集任务范围、表/字段及关联关系变更日志） |
| `qdata-module-dg` | `-api` / `-biz` | 数据治理（数据标准、数据元分类、数据分级与脱敏清单） |
| `qdata-module-ai` | `-api` / `-biz` | 主平台 AI 业务模块（模型登记、对话会话与消息管理） |
| `qdata-api-ds` | `-api` / `-biz` | DolphinScheduler 调度接口适配（项目、工作流、任务节点与执行器服务） |

### 2.4 前端工程（`qdata-work/qdata-ui/`）

前端基于 Vue 3 (`3.5.21`) + Element Plus (`2.7.6`) + Vite (`5.3.2`) + ESLint (`9.15.0`)，依赖版本由 `package-lock.json` 锁定：

| 路径 | 说明 |
| --- | --- |
| `package.json` / `package-lock.json` | 前端脚本定义与锁定依赖树 |
| `vite.config.js` / `vite/` | Vite 构建配置与插件集合 |
| `eslint.config.js` / `.eslintignore` | ESLint v9 扁平配置与忽略规则 |
| `.env.*.example` | 环境配置示例模板（`.env.development.example`、`.env.production.example`、`.env.staging.example`、`.env.local.example`） |
| `src/` | 业务源码目录，含 `api/`、`assets/`、`components/`、`composables/`、`directive/`、`layout/`、`locales/`、`plugins/`、`router/`、`store/`、`utils/`、`vendor/`、`views/` |
| `public/` / `html/` / `index.html` | 静态公共资源与入口页面 |
| `tests/` | 前端单元测试用例目录 |

### 2.5 增量数据库迁移目录（`qdata-work/sql/`）

- `qdata-work/sql/mysql/migration/`：用于**已有运行环境升级**的按日期命名增量 SQL 迁移脚本。
- 全新空库初始化请使用仓库根目录的 `deploy/database/`（而非重放全部 migration 脚本）。

---

## 3. 工具链要求与环境核对

当前工程及 CI 运行器标准工具链为 **JDK 21**、**Maven 3.9.15**、**Node 22**（`deploy/tools/build.py` 强制校验 Linux 环境、JDK 21 与 Node.js 20+；Maven 要求 3.9+；完整构建另需 Python 3）：

```bash
export JAVA_HOME=/path/to/jdk-21
export PATH="$JAVA_HOME/bin:/path/to/maven-3.9.15/bin:/path/to/node-22/bin:$PATH"

java -version
javac -version
mvn -version
node -v
npm -v
python3 --version
```

确认输出要点：

- `java -version` 与 `mvn -version` 中的 Java runtime 均为 **21.x**（JDK 8 / 17 无法编译本工程）。
- `mvn -version` 为 **Apache Maven 3.9.15**（或 3.9.x）。
- `node -v` 为 **v22.x**（最低校验门槛为 Node.js 20+）。

---

## 4. 本地后端构建与单测命令

以下命令与 `qdata-work/pom.xml`、`qdata-work/qdata-service-ai/pom.xml` 及 `.github/workflows/ci.yml` 保持一致。

### 4.1 编译并运行单元测试（对齐 CI `backend-build-test`）

```bash
cd qdata-work
mvn -B -T 1C test-compile test -DfailIfNoTests=false
```

### 4.2 主聚合工程打包与本地仓库安装

```bash
cd qdata-work
# 仅编译打包并安装至本地 Maven 仓库（跳过测试，与 build.py 参数一致）
mvn -B -Dmaven.test.skip=true clean install

# 若需同时执行单元测试后安装
mvn -B clean install
```

完成后主要可执行 JAR 位于各自模块的 `target/` 目录：

- `qdata-work/qdata-server/target/qdata-server.jar`
- `qdata-work/qdata-service-quality/target/qdata-service-quality.jar`
- `qdata-work/qdata-executor-etl/target/qdata-executor-etl.jar`

### 4.3 独立 AI 服务构建

`qdata-service-ai` 不在 `qdata-work/pom.xml` 的 `<modules>` 中，需进入子目录单独执行：

```bash
cd qdata-work/qdata-service-ai
# 编译打包（与 build.py 参数一致）
mvn -B -Dmaven.test.skip=true clean package

# 仅编译并运行单测
mvn -B test-compile test -DfailIfNoTests=false
```

主要产物位于 `qdata-work/qdata-service-ai/qdata-ai-server/target/qdata-ai-server.jar`。

> **说明**：主工程与 AI 工程均配置了 `flatten-maven-plugin`（`process-resources` 阶段生成 `.flattened-pom.xml`，`clean` 阶段自动删除，且已在 `.gitignore` 中忽略）；`maven-compiler-plugin` 使用 `<release>21</release>` 与 `<parameters>true</parameters>`。Maven 仓库配置见对应 `pom.xml`（主工程声明 `aliyun-public` 与 `central`，`qdata-service-ai` 额外声明 `spring-milestones`）。

---

## 5. 本地前端开发、校验与构建命令

以下命令与 `qdata-work/qdata-ui/package.json`、`.github/workflows/ci.yml` 及 `deploy/tools/build.py` 保持一致。

### 5.1 依赖安装

常规 CI / 本地快速安装（对齐 `.github/workflows/ci.yml`）：

```bash
cd qdata-work/qdata-ui
npm ci --prefer-offline --no-audit
```

供应链加固安装（对齐 `deploy/tools/build.py`，禁用第三方任意生命周期脚本，仅在校验 `package-lock.json` 与 `deploy/frontend-install-scripts.json` SHA-256 通过后执行受控 Vue 3 适配脚本）：

```bash
cd qdata-work/qdata-ui
npm ci --ignore-scripts --no-audit --no-fund
python3 ../../deploy/tools/prepare_frontend.py . --node "$(which node)"
```

### 5.2 `package.json` 脚本对照

在 `qdata-work/qdata-ui/` 目录下执行：

| 命令 | 实际执行脚本 | 用途 |
| --- | --- | --- |
| `npm run dev` | `vite` | 启动本地前端开发服务器（同 `qdata-work/qdata-ui/run-dev.sh`） |
| `npm run build:prod` | `vite build` | 生产环境构建，输出至 `qdata-work/qdata-ui/dist/` |
| `npm run build:stage` | `vite build --mode staging` | 预发（staging）模式构建 |
| `npm run preview` | `vite preview` | 本地预览生产构建产物 |
| `npm run eslint:lint` | `eslint src` | 检查 `src/` 代码规范 |
| `npm run eslint:fix` | `eslint src --fix` | 检查并自动修复可修复的 ESLint 问题 |

如构建时出现内存不足，可按 `deploy/tools/build.py` 默认配置增大 Node 堆上限：

```bash
cd qdata-work/qdata-ui
NODE_OPTIONS=--max-old-space-size=6144 npm run build:prod
```

> **本地环境文件提示**：可参考 `.env.development.example`、`.env.production.example`、`.env.staging.example` 与 `.env.local.example` 在本地准备未跟踪的 `.env*` 文件；`.gitignore` 已忽略实际 `.env` / `.env.*` 文件，严禁将包含真实密钥的文件提交到 Git。

---

## 6. 完整源码构建命令（`deploy/build.sh` 与 `deploy/tools/build.py`）

`deploy/build.sh` 是面向 Linux 交付物打包的统一入口，内部执行 `python3 deploy/tools/build.py "$@"`。该流程会将 `qdata-work/` 复制到独立的临时源码目录 `deploy/build/<YYYYMMDD-HHMMSS>/source/` 中执行清洁构建，不直接污染工作区下的 `qdata-work/*/target` 与 `qdata-ui/dist`。

### 6.1 私有前端加密环境变量要求（禁止写入真实密钥）

`deploy/tools/build.py` 在构建前强制校验以下三个私有前端加密变量，缺失或不符合约束时直接中止构建：

| 变量名 | 必填与格式要求 | 安全约束 |
| --- | --- | --- |
| `VITE_APP_AES_KEY` | 必填（若未设置则回退读取 `QDATA_AES_KEY`）；必须为 **16 字节 UTF-8** 字符串，且不得为模板占位值 `replace-at-build-time` | 须与后端运行时 `QDATA_AES_KEY` 保持一致；仅由部署方在构建机本地注入，不得入 Git |
| `VITE_APP_RSA_PUBLIC_KEY` | 必填；PEM 格式标准公钥（含 `PUBLIC KEY` 头尾标记，在 `--env-file` 中多行换行可用 `\n` 转义） | 专用于前端浏览器“记住密码”独立 RSA 密钥对 |
| `VITE_APP_RSA_PRIVATE_KEY` | 必填；PEM 格式标准私钥（含 `PRIVATE KEY` 头尾标记，支持 `\n` 转义），且须与 `VITE_APP_RSA_PUBLIC_KEY` 严格配对 | 仅限浏览器端独立密钥对，由 `verify_browser_crypto.cjs` 执行配对及加解密往返验证；**严禁传入后端服务端 RSA 私钥** |

变量可通过以下任一方式提供（二选一或组合，`--env-file` 中的键值会覆盖同名进程环境变量）：

1. **私有环境变量文件（推荐）**：通过 `--env-file <path>` 传入权限受限（如 `chmod 600`）且位于 Git 仓库之外的文件；文件每行须为 `VITE_<UPPER_SNAKE_CASE>=<value>` 格式（支持 `#` 注释行与首尾单/双引号包裹）。
2. **当前 Shell 环境变量**：直接在执行命令的 Shell 中导出上述变量。

### 6.2 完整构建命令与常用参数

在仓库根目录执行（仅限 Linux）：

```bash
# 查看全部命令行选项
bash deploy/build.sh --help

# 1. 标准联网完整构建（含前端、主服务、质量执行器、Spark ETL 执行器与独立 AI 服务）
bash deploy/build.sh --env-file /path/to/private-frontend.env

# 2. 跳过独立 AI 服务构建（显式精简选项）
bash deploy/build.sh --env-file /path/to/private-frontend.env --skip-ai

# 3. 指定自定义 Maven settings.xml（如内网制品库镜像）
bash deploy/build.sh \
  --env-file /path/to/private-frontend.env \
  --maven-settings /path/to/settings.xml

# 4. 纯离线构建（必须配合同架构 Linux 第三方依赖目录，目录含 maven/、node_modules/、manifest.json）
bash deploy/build.sh \
  --offline \
  --dependency-dir /path/to/qdata-dependencies \
  --env-file /path/to/private-frontend.env
```

参数对照（来自 `deploy/tools/build.py`）：

- `--env-file <path>`：私有前端 `VITE_*` 环境变量文件路径。
- `--offline`：纯离线模式（对 Maven 追加 `-o`，跳过 `npm ci` 并复制依赖包中的 `node_modules/`），必须与 `--dependency-dir` 同时使用。
- `--dependency-dir <dir>`：第三方依赖包目录；脚本会校验 `manifest.json` 的 `os=Linux`、`arch` 与 `npmLockSha256`，并拒绝包含 `maven/tech/qiantong` 的依赖包（qData 自身模块强制从源码编译）。
- `--skip-ai`：显式跳过 `qdata-service-ai` 构建。
- `--maven-settings <path>`：可选自定义 Maven `settings.xml`。

### 6.3 完整构建执行阶段与预期产物

`deploy/tools/build.py` 按以下顺序自动执行：

1. 校验 Linux 平台、私有前端加密变量、JDK 21 与 Node 20+ 工具链。
2. 拷贝 `qdata-work/` 至 `deploy/build/<时间戳>/source/`，展开 `application*.example.yml` 与 `.env.production.example` 模板。
3. 执行前端构建与校验：`npm ci --ignore-scripts --no-audit --no-fund`（联网模式）→ `prepare_frontend.py` → `verify_browser_crypto.cjs` → `npm run build:prod`。
4. 将 `qdata-ui/dist/` 同步至 `qdata-server/src/main/resources/static/` 与 `qdata-server/src/main/resources/dist/admin/`（及 `favicon.ico`）。
5. 使用独立本地仓库 `deploy/build/<时间戳>/maven` 执行主工程 `mvn -B -Dmaven.test.skip=true clean install`，并在未指定 `--skip-ai` 时执行 `qdata-service-ai` 的 `mvn -B -Dmaven.test.skip=true clean package`。
6. 校验主 JAR 内含 `BOOT-INF/classes/dist/admin/index.html` 与前端 JS 资源，提取 `spring-security-crypto` / `spring-jcl` 并编译 `PasswordHash.class`，最终写出产物清单。

最终稳定产物输出在仓库根目录 `deploy/artifacts/`（已被 `.gitignore` 忽略）：

```text
deploy/artifacts/qdata-server.jar
deploy/artifacts/qdata-service-quality.jar
deploy/artifacts/qdata-executor-etl.jar
deploy/artifacts/qdata-ai-server.jar        # 未指定 --skip-ai 时生成
deploy/artifacts/PasswordHash.class
deploy/artifacts/tools/security-jars/       # spring-security-crypto-*.jar 与 spring-jcl-*.jar
deploy/artifacts/build-manifest.json        # 构建环境、前端密钥 SHA-256 指纹与全部产物摘要
```

---

## 7. 自托管 CI 触发规则（`.github/workflows/ci.yml`）

仓库通过 `.github/workflows/ci.yml` 定义 `QData CI (Self-Hosted)`，运行在 `[self-hosted, linux, x64, binend-t]` 标签的 Runner 上：

- **触发条件**：
  - `push`：`main` 与 `paperclip/**` 分支。
  - `pull_request`：目标分支为 `main`。
  - `workflow_dispatch`：手动触发，`inputs.run_all` 默认为 `true`（强制运行前后端全量检查）。
- **变更检测（`detect-changes`）**：
  - 当变更文件命中 `qdata-work/` 且排除 `qdata-work/qdata-ui/` 后仍包含 `qdata-work/` 路径时，输出 `backend=true`，运行 `backend-build-test`（`mvn -B -T 1C test-compile test -DfailIfNoTests=false`）。
  - 当变更文件命中 `qdata-work/qdata-ui/` 时，输出 `frontend=true`，运行 `frontend-build-lint`（`npm ci --prefer-offline --no-audit` 与 `npm run build:prod`）。
  - 对于**纯文档或非 `qdata-work/` 变更**（例如仅新增/修改 `docs/` 下文档），`backend-build-test` 与 `frontend-build-lint` 按预期跳过，最终由 `ci-summary` 汇总状态并输出 `CI PASSED`。

---

## 8. 约束与注意事项

1. **凭据与配置隔离**：禁止在文档、源码、配置文件或提交历史中写入真实密钥、Token 或生产密码。
2. **构建与验收边界**：`deploy/build.sh` 默认带 `-Dmaven.test.skip=true`，构建成功仅证明源码可编译打包，不替代单元测试、独立功能验收或集群联调验证。
3. **数据安全红线**：遵循仓库根目录 `AGENTS.md` 规定，任何 Hive/HDFS 数据、表、数据库或分区的删除、清空与覆盖操作仅允许用户手工执行。
