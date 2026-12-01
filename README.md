# VPS 避坑笔记

VPS / Cloudflare / 代理运维里真实踩过的坑，只写已验证的，不写猜的。

每篇都是同一个格式：现象 → 根因 → 怎么办 → 教训。时间是踩坑当天的时间，方便以后查“这个问题是不是又来了”。

> 原则：这里不贴密码、Token、订阅链接、节点链接、客户数据。只写思路和排查方法，照着做不会把生产搞坏的那种。

## 目录

| # | 笔记 | 一句话 |
|---|------|--------|
| 01 | [Cloudflare Pages 8000119：项目被滥用检测封了](docs/01-cloudflare-pages-8000119.md) | 上传编译都过，创建部署才拦；删旧项目、随机中性名重建 |
| 02 | [Cloudflare Token 的 DNS 权限坑](docs/02-cloudflare-token-dns.md) | 界面显示“DNS & Zones 10/10”不等于能读写 DNS；单条策略最多 300 组 |
| 03 | [Cloudflare Pages 绑域名：8000015 与 1014](docs/03-cloudflare-pages-domain.md) | 绑域名 body 要用 `{"name": ...}`；1014 先查 DNS 残留记录 |
| 04 | [Cloudflare Workers CPU 超量：长连接 WebSocket 的锅](docs/04-cloudflare-workers-cpu.md) | 一个长连接算一次调用，重下载会把 CPU 累积爆掉 |
| 05 | [ipv64 域名 NS 委托没生效](docs/05-ipv64-dns-delegation.md) | CF 记录全对也没用，NS 没接管就等于没生效；登录静默失败是服务端问题 |
| 06 | [Altare 平台级 SSH 断连（2026-11-30）](docs/06-altare-outage-20261130.md) | 控制台和 API 通、SSH 全挂 = 服务商的问题，别怪自己的网络 |
| 07 | [SSH 铁律：连不上先查自己](docs/07-ssh-iron-rules.md) | 裸 `ssh` 禁用；167 只用 `ubuntu` + `sudo`；加钥匙先补换行 |
| 08 | [3x-ui 订阅不更新的几个坑](docs/08-3x-ui-subscription.md) | 只改 settings JSON 不进订阅；改完要重启面板；排序要在远端节点本机改 |
| 09 | [甲骨文免费机：到顶的是硬盘，不是核数](docs/09-oracle-free-disk.md) | 免费总共 200G，三台启动盘已占 193G，只剩 7G |

## 下一批（已踩坑、待整理）

- Box 唤醒：Mac 上两个 Chrome 绝不能混为一谈
- 订阅域名迁移与 SNI 排查
- 免费机子扫描：到货就抢、只报新变化

## 说明

- 所有记录来自 2026 年 11 月的真实运维，机器代号（167 / 192 / 170 等）是内部叫法，IP、域名原文已脱敏。
- 欢迎提 Issue 补充你踩过的同类坑，贴报错原文和时间最有用，猜测就不用了。
