# 惠报雷达（HuiBao Radar）

惠报雷达把来自多个渠道的优惠线报清洗、去重，整理成一个**持续更新的优惠线报库**。装上 Skill，你可以直接看今日精选和专题，也可以让 AI 助手按关键词找活动，核对谁能参加、能省多少、从哪儿领。

[快速安装](#快速安装) · [下载 Skill 1.0](https://hbradar.ran9lab.com/downloads/agent-deals-assistant-1.0.zip) · [安装指南](https://hbradar.ran9lab.com/install/) · [今日精选](https://hbradar.ran9lab.com/) · [Skill 介绍](https://hbradar.ran9lab.com/skills/)

## 试试这样问

- 最近咖啡奶茶有什么值得领的优惠？先挑 3 条，讲清条件和领取办法。
- 最近哪些 AI 工具送免费额度？我已经注册过了，还能领吗？
- 我在杭州，今天喝瑞幸有什么优惠？只看不用抽奖的。
- 帮我在美团找上海的双人火锅套餐，把到店和外卖分开列。

### 一次购票查询示例

> **你**　我用邮储信用卡在 12306 买张 98 元的火车票，能减 10 元吗？
>
> **助手**　98 元没达到「满 100 减 10」的门槛。另一档实付满 10 元就有机会随机减 1～66 元，具体能减多少要看收银台。
>
> 先确认你的邮储银联信用卡以 62 开头，且已绑定云闪付。在「铁路 12306」App 付款时选「中国银联」，再到云闪付收银台选这张卡，核对优惠金额后付款。
>
> 活动截至 2027 年 3 月 31 日，两档优惠各限每人每月一次，不能叠加。每天名额有限，暂时无法确认还剩多少。

示例根据 2026 年 12 月 23 日的[惠报雷达活动详情](https://hbradar.ran9lab.com/deals/1181295/)和<a href="https://www.psbc.com/cn/grfw/yhhd/202606/t20260601_427724.html" rel="noopener noreferrer">邮储银行活动规则</a>整理。

## 快速安装

如果助手能下载、解压并安装 Skill，把下面这段话发给它。

```text
请帮我安装惠报雷达 Skill。下载并解压下面的 ZIP，
把 agent-deals-assistant 文件夹放入你的技能目录，加载后告诉我。
https://hbradar.ran9lab.com/downloads/agent-deals-assistant-1.0.zip
```

也可以自己[下载 ZIP](https://hbradar.ran9lab.com/downloads/agent-deals-assistant-1.0.zip)，在助手的技能管理里导入。

装好后新建对话，试着问「今天有什么值得领的？」看到感兴趣的活动，可以追问「第 2 条我能参加吗？给我具体步骤和入口。」

**运行要求**　助手能加载 Skill、联网读取网页，就可以看精选和专题。按品牌或城市搜活动、找商品、查券还需要允许运行 `curl`（Windows 用 `curl.exe`）。单文件版无需安装 Python、Node.js 或独立客户端。

<details>
<summary>手动安装、更新与文件校验</summary>

如果助手只支持从文件夹加载，解压 ZIP 后，把整个 `agent-deals-assistant/` 文件夹放进技能目录，刷新技能列表。也可以直接复制仓库里的 `skills/agent-deals-assistant/`，或把[单文件版](https://hbradar.ran9lab.com/downloads/agent-deals-assistant-1.0/SKILL.md)保存为 `agent-deals-assistant/SKILL.md`。

更新时先备份旧目录，再用新目录替换并重新加载。不要同时启用两个同名 Skill。

本次 1.0 版的 ZIP 只含一份 `SKILL.md`，与单文件下载、仓库内的文件内容一致。下面是这份文件的 SHA-256，在仓库根目录运行命令即可核对。

```sh
shasum -a 256 skills/agent-deals-assistant/SKILL.md
# b0db7012243ceba6d124dc7856483a19ebaac435d8f212a9dc8fab4a8c5369bc
```

Windows 用户可以在 PowerShell 中运行 `Get-FileHash skills/agent-deals-assistant/SKILL.md -Algorithm SHA256`，核对时忽略字母大小写。

</details>

## 可以查什么

| 你想做什么 | 怎么查 |
| --- | --- |
| 看今天值得领的优惠 | 可以随便逛逛，也可以只看会员权益、城市消费券、话费流量、支付红包、AI 免费 Token 或 API 积分。 |
| 按关键词找活动 | 说出品牌或活动名称，也可以补充所在城市、银行名称或卡种。点名一条线报，助手会核对适用地区、门槛、期限和领取步骤，分清哪些能直接领、哪些限量或需要抽奖。 |
| 找商品或套餐 | 可以指定淘宝、京东或美团，带上关键词和规格。找美团餐饮、外卖、门票或酒店时要给城市。看完展示价和限制，选中一条再要购买链接或口令。 |
| 下单前查券 | 发一条淘宝或京东商品链接或口令，惠报雷达帮你检索并领取商品隐藏券。有可用的领券入口时，按页面提示确认领取即可。 |

查到的展示价和券后价仅供参考。规格、运费、库存、门店和个人资格都会影响能否使用优惠以及最终实付金额。

## 一条线报怎么入库

同一活动被多个渠道转发，惠报雷达会尽量合并重复内容。同一品牌在不同城市、时段或面向不同人群的活动，则分开保留各自的条件。

整理时会提取优惠金额、参与门槛、领取时间和使用期限，把链接和口令放在对应的步骤里。名额、地区或资格没写清时，助手会标明待确认。

官网每 15 分钟尝试更新一次精选。没在精选里看到想找的活动，可以按品牌或活动名称搜索线报库。

<details>
<summary>查看公开清单和搜索方式</summary>

| 公开清单 | 直达 Markdown |
| --- | --- |
| 综合 | [今日精选](https://hbradar.ran9lab.com/today.md) · [电商线报与凑单领券](https://hbradar.ran9lab.com/shopping.md) |
| 权益 | [AI 羊毛](https://hbradar.ran9lab.com/ai-wool.md) · [银行支付](https://hbradar.ran9lab.com/topics/bank.md) · [平台红包](https://hbradar.ran9lab.com/topics/platform-redpackets.md) |
| 日常消费 | [咖啡奶茶](https://hbradar.ran9lab.com/topics/coffee.md) · [话费流量](https://hbradar.ran9lab.com/topics/telecom.md) · [城市消费券](https://hbradar.ran9lab.com/topics/local-coupons.md) |

浏览精选或专题时，助手先读对应的一页，首次回答最多列 3 条。电商线报选 3～5 条，不足时按实际数量列出。超过页面标注的展示时间，助手会提醒你再核实时效。

按关键词搜活动时，助手先看第一页。还有更多结果时，你可以说「看下一页」，助手会沿用原来的搜索条件继续查。

平台商品只查第一页。指定平台时直接查该平台。没指定平台时，先搜站内线报。只有站内查询结果完整、没有匹配项也没有下一页时，才逐个平台补查。实物先查淘宝再查京东，本地生活优先查美团。有结果就停，查询失败时也会停下并说明原因。

</details>

## 隐私与使用范围

- 查银行优惠只需说银行名称和卡种，**不要发送卡号、密码或验证码**。查询不需要电商账号或 Cookie。
- 浏览公开清单时，助手不会把你的提问加进网址。定向查询只发送需要的关键词、活动编号、城市或单件商品信息。美团附近搜索还可能发送你明确提供的公开地标坐标，不读取设备定位。
- 查券时，Skill 要求助手先从分享文案里提取你选中的链接或口令，去掉无关追踪参数，再发给惠报雷达。如果文案里有多件商品，助手会先请你选一件，不发送整段分享文案或聊天记录。
- 助手不会自动打开活动链接、领券或下单，也不处理售后、跟踪历史价格或定时推送。网络故障、服务限流和查不到匹配活动会分开说明。

## 许可

本仓库的[开源许可](LICENSE)仅涵盖自有 Skill 和文档，使用者可任选 [MIT](LICENSES/MIT.txt) 或 [MIT-0](LICENSES/MIT-0.txt)。授权范围不包括惠报雷达的后端服务、线报库和商品数据。活动内容、商标和外部链接的权利归各自权利人所有。
