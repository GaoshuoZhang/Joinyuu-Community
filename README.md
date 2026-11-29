<div align="center">
  <a href="https://www.joinyuu.cn/">
    <img src="https://www.joinyuu.cn/assets/joinyuu-logo.png" width="88" alt="聚屿标志" />
  </a>
  <h1>聚屿社区 · Joinyuu Community</h1>
  <p>面向 OPC 社区、创业孵化器、产业园区和共享办公空间的运营管理系统。</p>
  <p>
    <strong><a href="https://www.joinyuu.cn/demo.html">体验演示版</a></strong>
    · <a href="https://www.joinyuu.cn/product.html">产品全景</a>
    · <a href="https://www.joinyuu.cn/pricing.html">价格与交付</a>
  </p>
</div>

成员用手机申请入驻、预约空间、报名活动和发起合作。运营团队在同一个后台接收申请、管理资源和跟进办理，成员可以随时查看进度。

## 快速体验

1. 在**成员端**浏览社区首页，查看活动、空间和合作需求。 [打开移动端演示](https://m.demo.joinyuu.cn/)
2. 在**管理后台**查看工作台、成员管理、活动报名及空间预约记录。登录方式见官网演示导览。 [查看演示账号与导览](https://www.joinyuu.cn/demo.html)

> [!NOTE]
> 演示环境使用示例数据。体验时请勿填写真实个人资料、企业证件或支付信息。

[![聚屿社区演示后台的运营工作台，展示待办、成员概览和近期活动](https://www.joinyuu.cn/assets/product-admin.webp)](https://www.joinyuu.cn/demo.html)

## 社区可以怎么用

| 你在运营什么 | 可以用聚屿做什么 |
| --- | --- |
| **OPC 社区** | 组织人才和企业名片，发布合作需求，把响应推进到项目和里程碑。 |
| **创业孵化器与产业园区** | 管理成员和企业入驻、服务包、企业代办与活动。成员在线提交资料并查看进度。 |
| **共享办公空间** | 管理工位、办公室、租约和账单，按时段开放公共空间预约。 |

以**企业入驻**为例，运营团队先配置服务内容和费用。申请人选服务包、提交材料，运营人员在线核对资料并审核。免费服务包审核通过后开通，付费服务包在审核通过并确认到账后开通。申请人可以在成员端查看结果。 [了解入驻服务包](https://www.joinyuu.cn/product.html#admission-packages)

## 日常运营能力

- **成员与企业**。支持人才登记、企业入驻、合作申请和名片展示，个人与企业可分别配置公开字段。
- **活动与内容**。支持资讯、公告、报名、候补、电子票、签到和反馈。可发布调查问卷、测评与 AI 访谈。
- **合作与服务**。支持需求响应、项目跟进、空间预约和企业代办，展示提交、审核与办理记录。
- **积分与交易**。支持签到、等级权益、兑换、支付、退款及账单查询。社区启用 AI 服务后，成员可申请 AI 账户并自主管理 API Key。
- **运营配置**。支持配置品牌、移动端首页与业务规则，按角色和数据范围授权，关键操作保留审计记录。

## 私有化部署

在装有 Docker Engine 和 Compose 的 Linux 服务器上，从官方发行页下载 `joinyuu-community-<版本号>.zip`。以能运行 Docker 的普通用户解压，在 `init.env` 填实际网关 HTTPS 地址，再运行以下命令。首次安装可免注册试用 30 天。 [GitHub 发行页](https://github.com/GaoshuoZhang/Joinyuu-Community/releases) · [Gitee 发行页](https://gitee.com/zhanggaoshuo/Joinyuu-Community/releases)

```bash
chmod 600 init.env
docker compose up -d
docker compose logs -f installer
```

安装服务通过本机 Docker 套接字管理容器，并在启动业务前验证发行签名。后台默认在 `127.0.0.1:7758`，移动 Web 在 `7759`，AI 网关在 `7760`。后台超管账号为 `admin`，初始密码可在 `init.env` 指定，留空自动生成并写入 `instance/config/core.env`。其他设置和维护命令见 ZIP 内的 README。

后台「系统设置 → 站点与功能 → 版本信息」可从两个公开仓检查更新并下载同一份 ZIP 自动验签。试用到期后，在「系统授权」可依次自助续期 15 天、7 天、3 天，之后每次续期 1 天。微信小程序通过微信平台单独发布。 [查看交付范围](https://www.joinyuu.cn/pricing.html) · [联系项目团队](https://www.joinyuu.cn/contact.html)

`init.env` 的 `JOINYUU_DEPLOYMENT_MODE` 默认是 `production`。选择 `demo` 会使用独立的 `joinyuu_demo` 库，首装填充样例并每天北京时间 00:00 重置。完成首装后保留实例配置和登记文件即可。升级沿用原部署模式。

## 反馈与建议

遇到使用问题或有功能建议，可以说明使用端、操作步骤和期望结果。发截图前请隐去个人和企业信息。 [提交反馈](https://github.com/GaoshuoZhang/Joinyuu-Community/issues)
