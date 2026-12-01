# Cloudflare Pages 绑域名：8000015 与 1014

时间：2026-11-06 实测

## 现象 1：绑域名报 8000015 invalid TLD

- Pages 绑自定义域名 API 调不通，报 `8000015 invalid TLD`。

### 根因 / 怎么办

body 必须用 `{"name": "子域名"}`，用 `{"domain": ...}` 就会报这个错。已验证。

## 现象 2：域名卡 pending / 报 1014

- 域名绑上了但一直 pending，或者访问报 1014。

### 根因 / 怎么办

1. **不要手动加 proxied CNAME 指到 `<项目>.pages.dev`。**同账号 zone 时 Pages 本应自动建 DNS，跨账号 CNAME 正是报 1014 的原因。跨账号 zone 才用 DNS-only CNAME。
2. 先查 zone 的 DNS 里有没有旧项目留下的残留 A / CNAME 记录，删干净再重新绑域名、让 Pages 重建记录。
3. 重建项目后，必须把 DNS 里指向旧项目 `pages.dev` 的 CNAME 改成新项目名。实测：4 条记录还指着已删的旧项目，导致 1014，改成新项目名才通。
4. 若仍 pending，等证书签发，一般几分钟，偶尔更久。

## 其他已验证的细节

- Pages 项目列表 API 不接受 `per_page` 参数，不带 query 参数直接调。
- `PATCH deployment_configs` 时 `fail_open` 必须 production 和 preview 两边设成一样，否则报 `8000066`；同时把 ADMIN 环境变量和 KV 绑定两边都写上。
- 密码、订阅 token、完整节点链接绝不在聊天和公开记录里复述。

## 教训

- 1014 先查 DNS 残留，别先怀疑域名本身。
- 删旧项目、建新项目、改 DNS 是同一件事，做完一步就核对一步，别攒到最后一起查。
