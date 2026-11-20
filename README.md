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

聚屿支持年度订阅与源码购买。确认交付方案后，在自己的 Linux 服务器上按包内指南验签并解压，在安装目录填写 `.env`，然后使用 Docker Compose 启动。

```bash
docker compose up -d --wait
```

社区 API、管理后台和移动 Web 使用同一份签名包部署和更新。微信小程序通过微信平台单独发布。 [查看交付范围](https://www.joinyuu.cn/pricing.html) · [联系项目团队](https://www.joinyuu.cn/contact.html)

## 反馈与建议

遇到使用问题或有功能建议，可以说明使用端、操作步骤和期望结果。发截图前请隐去个人和企业信息。 [提交反馈](https://github.com/GaoshuoZhang/Joinyuu-Community/issues)
