# Hermes 接中转站 API 踩坑清单：xxapi 配置 + 自动 fallback（真实使用记录）

> 本文含个人邀请链接：https://xxapi.ai/sign-up?aff=7QoH
> 我是真在用 xxapi 的用户，下面是我在 Hermes（开源 AI agent）里配中转站、做多模型 fallback 时实际踩过的坑，配置步骤和报错都是自己机器上验证过的。

## 为什么用中转站

我同时跑几个 Hermes 实例（家里 NAS 记忆库 + 飞书机器人 + 几个 profile 分工：默认、开发、家庭运维），直接订官方订阅额度经常不够用、几个 profile 抢同一份额度。中转站按量付费、一个 Key 能调多个模型，适合做主力或 fallback。xxapi 是我账单里一直在走的一家（人民币结算，注意看账单时别按美元算）。

## 配置步骤（Hermes 里加 xxapi）

1. 在 xxapi 后台创建 API Key，复制保存好（只显示一次的要当场存密码管理器，不要发聊天软件）。
2. Hermes 里跑模型配置向导，选 Custom endpoint，填 xxapi 给的接口地址和 Key，模型名填后台模型列表里的准确名字（差一个后缀就报 model not found，我在这上面耗过时间）。
3. 配完先发一条最短的纯文本消息测试（比如"回一个字：好"），通了再上长任务。长请求超时时先用短消息分清是接口挂了还是请求太重。

![Hermes 配置向导示意图，Key 已打码](xxapi-config-shot.png)

## 踩坑 1：每个 profile 配置是隔离的

这是最大的坑：默认 profile 里配好的中转站，不会自动出现在其他 profile 里。每个 profile 都要单独跑一遍配置、单独填 Key。我一开始以为配一次全通，结果另外两个机器人还在吃官方订阅额度，很快撞限额才发现。

## 踩坑 2：fallback 链里 custom provider 要补两行

Hermes 支持 fallback_providers：主力模型挂了/额度用完自动切下一个。但 custom 类型（中转站就是 custom）在 fallback 列表里光写 provider 和 model 不够，必须补：

```yaml
    key_env: "你的中转站 Key 对应的环境变量名"
    api_mode: "codex_responses"
```

少了 key_env，fallback 时拿不到密钥、切不过去，会直接跳到链尾的官方订阅，悄悄烧你自己的额度。补完别靠发消息验证（回消息只能证明主力通），跑静态检查：

```
hermes -p <profile名> fallback check
```

两条都显示 ready 才算配好，不发请求、不烧额度。

![我机器上 hermes fallback check 的真实输出，ready (static)](xxapi-fallback-check.png)

## 踩坑 3：分清现在烧的是谁的额度

几个来源模型名长得像，很容易搞混。我的办法是看 provider 名：custom = 中转站，openai-codex = 自己的官方订阅。fallback 切换时 Hermes 界面会弹提示写明切到哪个 provider，留意那行字。

## 踩坑 4："Key 无效"不一定是 Key 的问题

遇到过报错像 Key 被吊销，实际是当日额度用完了。先去后台看余额/额度，再怀疑 Key。反过来，接口本身通不通可以这样测（不带 Key 时返回 401 是正常的，说明服务活着；超时才是网络问题）：

```
curl -o /dev/null -s -w "%{http_code} %{time_total}s" <接口地址>/v1/models
```

## 我的最终配置形状

主力走中转站大模型 → 中转站/其他来源的备用模型 → 官方订阅兜底。每个 profile 一条链，配完逐个 fallback check。日常短任务和长任务都稳，额度焦虑小很多。

## 缺点也说一下

中转站毕竟是第三方：高峰期偶尔慢、模型列表会变（用之前确认模型还在）、重要任务我还是留官方订阅兜底。介意数据经过第三方的，敏感内容别走中转。

---
想试的可以用我的邀请链接注册：https://xxapi.ai/sign-up?aff=7QoH（含个人邀请链接，你付费我有少量返利，介意可以自己去官网注册。）
