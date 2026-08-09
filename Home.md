# Rule-Bot 用户文档

Rule-Bot 是一个自托管的 Telegram 机器人，用于查询域名、判断是否适合直连，并把确认后的规则写入 GitHub。

本 Wiki 面向实际使用者和部署者。项目介绍与快速开始见 [README](https://github.com/Aethersailor/Rule-Bot#readme)。

> [!TIP]
> [Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules) 用户可以直接使用配套机器人 [@asailor_rulebot](https://t.me/asailor_rulebot)，无需自行部署 Rule-Bot。

## 从这里开始

- [[部署与故障排查]]：第一次部署、更新容器或处理启动问题。
- [[配置说明]]：启用群组验证、群聊、管理员、播报或调整数据源。
- [[Rule-Bot Client 接入]]：接入私用或社区客户端入口。
- [隐私说明](https://github.com/Aethersailor/Rule-Bot/blob/master/PRIVACY.md)：了解社区 Token、网络元数据、数据保留和用户控制。

## 使用前须知

- Rule-Bot 不是网页应用。维护其他规则仓库或需要独立服务时，可以通过 [@BotFather](https://t.me/BotFather) 创建 Telegram Bot 并自行部署。
- 当前只管理直连规则。代理规则添加和规则删除尚未开放。
- Telegram 私聊添加需要用户确认；群聊和 Rule-Bot Client 使用各自的自动处理策略。
- 成功添加的域名会公开写入目标 GitHub 仓库及其提交历史。

## 项目链接

- [配套机器人 @asailor_rulebot](https://t.me/asailor_rulebot)
- [GitHub 仓库](https://github.com/Aethersailor/Rule-Bot)
- [Docker Hub](https://hub.docker.com/r/aethersailor/rule-bot)
- [Rule-Bot Client](https://github.com/Aethersailor/Rule-Bot-Client)
- [交流群](https://t.me/custom_openclash_rules_group)
