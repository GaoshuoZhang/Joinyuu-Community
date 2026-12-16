<div align="center">
  <a href="https://www.joinyuu.cn/">
    <img src="https://www.joinyuu.cn/assets/joinyuu-logo.png" width="84" alt="聚屿 Logo">
  </a>

  <h1>聚屿社区 · Joinyuu Community</h1>
  <p><strong>面向创业社区与空间运营团队的私有化管理系统</strong></p>
  <p>成员在手机上办理入驻、报名、预约和合作，运营团队在后台集中审核并跟进结果。</p>

  <p>
    <a href="https://github.com/GaoshuoZhang/Joinyuu-Community/releases/latest"><img alt="GitHub 最新发行版" src="https://img.shields.io/github/v/release/GaoshuoZhang/Joinyuu-Community?style=flat-square&amp;logo=github&amp;label=GitHub&amp;color=2457e7"></a>
    <a href="https://gitee.com/zhanggaoshuo/Joinyuu-Community/releases"><img alt="Gitee 发行页" src="https://img.shields.io/badge/Gitee-发行-c71d23?style=flat-square&amp;logo=gitee&amp;logoColor=white"></a>
    <a href="https://www.joinyuu.cn/wiki-deploy.html#delivery"><img alt="Docker Compose 2.35.0 或更新版本" src="https://img.shields.io/badge/Compose-2.35.0%2B-2496ed?style=flat-square&amp;logo=docker&amp;logoColor=white"></a>
    <a href="https://www.joinyuu.cn/wiki-deploy.html#configure-services"><img alt="首装试用 30 天" src="https://img.shields.io/badge/首装试用-30%20天-147d64?style=flat-square"></a>
  </p>

  <p>
    <strong><a href="https://www.joinyuu.cn/demo.html">体验演示版</a></strong>
    · <a href="https://www.joinyuu.cn/product.html">产品全景</a>
    · <a href="https://www.joinyuu.cn/wiki.html">使用文档</a>
    · <a href="https://www.joinyuu.cn/pricing.html">价格与交付</a>
  </p>
</div>

本仓提供产品介绍、[版本更新日志](CHANGELOG.md)、公开发行附件和实例更新索引。部署请从发行页下载项目 ZIP，应用源码交付按官网方案约定。 [价格与交付](https://www.joinyuu.cn/pricing.html)

[快速体验](#快速体验) · [产品能力](#产品能力) · [自托管安装](#自托管安装) · [升级与回滚](#升级与回滚) · [文档与反馈](#文档与反馈)

## 快速体验

| 入口 | 可以体验 |
| --- | --- |
| 📱 **成员端** | 浏览社区首页，查看活动、合作需求和空间。参与个人业务时可使用演示账户快捷登录。 [移动 Web 演示](https://m.demo.joinyuu.cn/) · [小程序入口](https://www.joinyuu.cn/demo.html#demo-members) |
| 🖥️ **管理后台** | 按演示导览预填登录信息，进入只读后台，查看运营工作台、成员、活动报名和空间预约。 [后台体验指引](https://www.joinyuu.cn/demo.html#demo-operators) |

> [!NOTE]
> 演示环境使用虚构数据，每天北京时间 00:00 重置。体验时请使用示例资料。

[![聚屿管理后台工作台，展示审核待办、近期活动和运营趋势](https://www.joinyuu.cn/assets/product-admin-1440.webp)](https://www.joinyuu.cn/demo.html)

## 产品能力

| 能力 | 成员与运营团队如何配合 |
| --- | --- |
| **成员与企业** | 成员登记人才名片、申请入驻或维护企业资料。后台审核申请、配置服务包，并按角色管理资料的可见范围。 |
| **需求与项目** | 成员发布或响应合作需求，合作达成后用项目记录跟进进度和交付。 |
| **活动与内容** | 后台发布活动、公告、资讯和问卷。成员报名、查看电子票、现场签到并提交反馈。 |
| **空间与租赁** | 运营团队管理工位、办公室、租约及账单。成员查看公共空间的开放时段并提交预约。 |
| **企业代办与交易** | 运营团队受理企业服务、补件、积分兑换和退款。成员可查看办理进度、订单与账单。 |
| **社区 AI 网关** | 社区接入模型并配置开户规则后，符合条件的成员可开通 AI 服务、自主管理 API 密钥并查看用量。运营人员在后台管理账户、额度和接入配置。 |

**以企业入驻为例。** 运营人员先设好服务包、材料和费用。申请人选包并提交资料，后台审核材料。免费服务包审核通过后开通，付费服务包在审核通过并确认到账后开通。成员可在客户端查看结果。 [入驻说明](https://www.joinyuu.cn/wiki-admin.html#members)

聚屿也可用于 OPC 社区的人才合作、孵化基地的企业服务，以及共享办公空间的租赁和预约。 [OPC 社区](https://www.joinyuu.cn/opc-community.html) · [创业孵化器与基地](https://www.joinyuu.cn/incubator.html) · [共享办公](https://www.joinyuu.cn/product.html#coworking)

## 自托管安装

先查看所下载 ZIP 的 `init.env`。1.9.11 等内置网关包包含 `JOINYUU_GATEWAY_ORIGIN`，仍按该包说明配置网关。含 `JOINYUU_GATEWAY_TRUSTED_ORIGINS` 的拆分版可单独安装社区，按需接入独立 AI 网关。适用版本以实际发行包为准。

### 1. 准备主机并下载发行包

1.9.0 正式镜像适用于 Linux x86-64（`linux/amd64`）主机。请安装本机 Docker Engine 和 Docker Compose v2.35.0 或更新版本。部署用户应具备 Docker 管理权限，主机应能访问发行站和 Docker Hub。准备后台、移动 Web 的域名及 HTTPS 证书。内置网关包或需要 AI 服务的实例还需网关域名和证书。 [主机与域名要求](https://www.joinyuu.cn/wiki-deploy.html#delivery)

下载 `joinyuu-community-<版本号>.zip` 发行附件。首装和升级使用同一份 ZIP，两条下载线路的文件内容一致。以下命令以 1.9.0 内置版为例，部署时请替换为实际下载的版本号。

| 线路 | 下载 |
| --- | --- |
| **GitHub** | [浏览发行页](https://github.com/GaoshuoZhang/Joinyuu-Community/releases) · [下载 1.9.0](https://github.com/GaoshuoZhang/Joinyuu-Community/releases/download/v1.9.0/joinyuu-community-1.9.0.zip) |
| **Gitee** | [浏览发行页](https://gitee.com/zhanggaoshuo/Joinyuu-Community/releases) · [下载 1.9.0](https://gitee.com/zhanggaoshuo/Joinyuu-Community/releases/download/v1.9.0/joinyuu-community-1.9.0.zip) |

```sh
uname -m
docker info
docker compose version
sha256sum joinyuu-community-1.9.0.zip
unzip joinyuu-community-1.9.0.zip -d joinyuu-community-1.9.0
cd joinyuu-community-1.9.0
chmod 600 init.env
```

如需核对下载完整性，用上面的 SHA-256 输出对照发行页或本仓的 [index-shared-image.json](index-shared-image.json)。安装服务会在启动业务前自动核验包内签名。

### 2. 填写首装配置

在解压目录编辑 `init.env`。地址填写协议、域名和可选端口，不加路径。其余选项可按包内注释保留默认值。

| 参数 | 必填与默认值 | 如何填写 |
| --- | --- | --- |
| **`JOINYUU_PUBLIC_API_ORIGIN`** | 拆分版可选 | 聚屿 API 公网 HTTPS 地址，供接入表单预填。 |
| **`JOINYUU_GATEWAY_TRUSTED_ORIGINS`** | 拆分版可选 | 仅内网网关需要预先登记完整服务地址，多个地址用逗号分隔。 |
| **`JOINYUU_GATEWAY_ORIGIN`** | 仅内置版必填 | AI 网关的公网 HTTPS 地址，例如 `https://ai.example.com`。让该域名反代到下表的网关端口。 |
| **`JOINYUU_DEPLOYMENT_MODE`** | `production` | 生产版初始化基础配置，使用 `joinyuu` 库。选择 `demo` 时使用独立 `joinyuu_demo` 库，填充样例并每天北京时间 00:00 重置。 |
| **`INIT_ADMIN_PASSWORD`** | 自动生成 | 空库首装的后台超管账号为 `admin`。可留空，或自设至少 12 个字符且不超过 72 个 UTF-8 字节的密码。 |
| **`JOINYUU_POSTGRES_MODE`** | `local` | 使用包内 PostgreSQL。已有数据库选 `external`，预建社区库和同名角色，填写 `CORE_DATABASE_URL`。内置版还需预建网关库和角色，填写 `GATEWAY_SQL_DSN`。 |
| **`JOINYUU_INSTANCE_DIR`** | `instance` | 实例配置及更新状态的目录。多实例还须分别配置项目名、容器前缀、宿主端口和专用网段。 |

外部 PostgreSQL 需要从容器网络可访问，角色需要对应库的迁移权限。生产连接启用 TLS。内置版演示网关接入外部库时使用独立的 PostgreSQL 实例和专用空库。 [外部数据库与私有 CA 配置](https://www.joinyuu.cn/wiki-deploy.html#configuration)

### 3. 启动并验收

在**首次解压目录**启动安装服务，并查看安装日志。

```sh
docker compose up -d
docker compose logs -f installer
```

日志提示安装完成后，按 `Ctrl+C` 结束日志跟踪，容器继续运行。用以下命令查看已登记批次和业务容器。

```sh
docker compose exec -T installer /usr/local/lib/joinyuu/run-installer maintenance status
docker ps --filter label=com.docker.compose.project=joinyuu
```

最后一条使用默认业务项目名。安装服务拉取 Docker Hub 的 `gaoshuonz/joinyuu-community` 镜像，生成实例配置并管理独立的业务 Compose 项目。拆分版运行社区应用、Redis 和可选的本机 PostgreSQL。内置版还包括网关及其专用 Redis。

| 入口 | 默认同机反代地址 | 验收 |
| --- | --- | --- |
| **管理后台** | `127.0.0.1:7758` | 通过 HTTPS 后台以 `admin` 登录。自动生成的初始密码见 `instance/config/core.env`，首次登录后修改密码。 |
| **移动 Web 与 API** | `127.0.0.1:7759` | 打开首页和业务详情。通过 HTTPS 请求 `/api/health`。 |
| **独立 AI 网关** | 由网关部署者指定 | 在「AI 网关 → 运维 → AI 网关配置」填写服务地址、网关公网地址、聚屿 API 公网地址与 Root 用户名、PAT 和登录密码，检测后预览并一键初始化。 |
| **内置版 AI 网关** | `127.0.0.1:7760` | 通过配置的网关域名请求 `/api/status`。启用 AI 后，再用成员账号验证开户、密钥管理和模型调用。 |

默认端口绑定在宿主机回环地址。代理运行在容器中时，确认它能访问宿主机端口。小程序的 AppID、合法域名及微信审核发布按小程序流程单独配置。 [HTTPS 反代示例](https://www.joinyuu.cn/wiki-deploy.html#https) · [上线验收](https://www.joinyuu.cn/wiki-deploy.html#acceptance)

> [!IMPORTANT]
> 首装登记后，升级和回滚读取已登记的实例配置，沿用原部署模式。保留首次解压目录、其中的 `.joinyuu-instance.json`、实例配置、密钥和备份。首装成功后可离线保管 `init.env`。

**空库首装可免注册试用 30 天。** 到期后，在「系统设置 → 站点与功能 → 系统授权」点「自助续期」。续期顺序为 15 天、7 天、3 天，之后可重复续期，每次 1 天。每次续期需等当前期限结束。 [试用与启用业务](https://www.joinyuu.cn/wiki-deploy.html#configure-services)

<details>
<summary>查看发行包内的文件</summary>

| 文件 | 用途 |
| --- | --- |
| `init.env` | 首装填写域名、数据库、端口、初始密码和维护参数。 |
| `compose.yaml`、`templates/` | 定义安装服务与运行拓扑。镜像摘要随发行批次固定。 |
| `joinyuu-release.json` | 记录发行批次、直接前置版本和镜像摘要等信息。 |
| `release.sig`、`release.pub` | 自动验签所需的签名和首装公钥。已有实例使用先前保存的公钥验证。 |
| `README.md`、`scripts/` | 包内说明与首装、更新、回滚、恢复工具。 |

</details>

## 升级与回滚

从内置版首次切换到拆分版请按目标发行包 README 的「首次从内置网关切换」步骤使用新版安装器手动维护，先按旧版布局备份。旧网关账号和余额不会自动迁移。独立 AI 网关的升级、备份和回滚由网关维护者另行处理。

### 后台更新（推荐）

1. 登录管理后台，打开「系统设置 → 站点与功能 → 版本信息」。
2. 按主机连通性选择发行线路。中国大陆线路使用 Gitee，港澳台及海外线路使用 GitHub。点「检查更新」。系统核对下载摘要、发行签名和直接前置版本。
3. 后台提示可安装时，先准备维护窗口和可恢复的备份，再按页面提示安装并检查版本和已启用的服务。安装和回滚需要配置维护钩子，使用外部 PostgreSQL 时还需要外部数据库备份钩子。 [后台更新](https://www.joinyuu.cn/wiki-update.html#admin) · [钩子配置](https://www.joinyuu.cn/wiki-update.html#hooks)

### 手动更新

1. 下载目标批次的完整 ZIP，放入**已登记实例**的 `packages/` 目录，默认是 `instance/packages/`。
2. 在首次解压目录执行预检。下例将「目标版本」替换为实际版本号，传给维护工具的路径从实例目录算起。

   ```sh
   docker compose exec -T installer /usr/local/lib/joinyuu/run-installer \
     maintenance check packages/joinyuu-community-目标版本.zip
   ```

3. 根据预检结果，确认直接前置批次、维护钩子与数据库兼容性。备份当前批次使用的数据库、Redis、上传文件、实例配置和密钥。停流并排空后，按更新指南执行应用，验收历史数据、登录、上传和已接入的业务渠道。 [手动应用与验收](https://www.joinyuu.cn/wiki-update.html#apply)

更新保留原有实例目录、部署模式和配置。中断后先查看 `maintenance status`，再按指南执行恢复。回滚前核对上一批次能否读取当前数据库，以及如何保全切换后的写入。从 1.8.x 直装迁移至共享镜像时，先在独立实例验证备份恢复和回切。 [恢复与回滚](https://www.joinyuu.cn/wiki-update.html#rollback) · [1.8.x 迁移](https://www.joinyuu.cn/wiki-update.html#legacy)

## 文档与反馈

| 目的 | 文档 |
| --- | --- |
| 使用成员端或管理后台 | [成员端手册](https://www.joinyuu.cn/wiki-member.html) · [管理后台手册](https://www.joinyuu.cn/wiki-admin.html) · [常用业务流程](https://www.joinyuu.cn/wiki-workflows.html) |
| 自行部署和更新 | [安装部署](https://www.joinyuu.cn/wiki-deploy.html) · [更新指南](https://www.joinyuu.cn/wiki-update.html) · [查看版本变更](https://www.joinyuu.cn/wiki-changelog.html) |
| 排查使用问题 | [常见问题](https://www.joinyuu.cn/wiki-faq.html) · [首装排查](https://www.joinyuu.cn/wiki-deploy.html#troubleshooting) |
| 咨询部署、定制或源码交付 | [价格与交付](https://www.joinyuu.cn/pricing.html) · [联系聚屿团队](https://www.joinyuu.cn/about.html#contact-team) |

反馈时请附上**聚屿版本、使用端、复现步骤、实际结果与期望结果**。如需附日志或截图，先隐去账号、个人资料、密钥和连接串。 [GitHub Issues](https://github.com/GaoshuoZhang/Joinyuu-Community/issues)
