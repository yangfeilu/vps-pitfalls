# Cloudflare Token 的 DNS 权限坑

时间：2026-11-06 实测

## 现象

- Token 是新版权限组界面“全选”建的，界面显示“DNS & Zones 10/10”，调 DNS 接口却报 `403 code 10000`。
- 同一个 Token 部署 Pages 没问题，读写 DNS 就是不行。

## 根因

1. 新版界面“DNS & Zones 10/10”那 10 个全是**账号级** DNS 设置（Account DNS Settings、DNS Firewall 等），根本不含 Zone 级的 DNS / Zone 权限。
2. DNS 接口真正要的是 Zone 级权限：`Zone → DNS → Edit`（DNS Read / Write）+ `Zone → Zone → Read`，且策略里要有 zone 资源。
3. 查实办法：`GET /accounts/{id}/tokens/{token_id}`，看 policies 的 permission_groups 和 resources。实测那枚“全选”Token 共 290 个组，里面没有 DNS Read / Edit、Zone Read / Edit，且策略资源只有账号、没有 zone。
4. 这是新版界面按策略范围过滤权限的设计：账号范围的策略只显示账号级权限组，Zone 级的要先加一条 zone 范围的策略才会出现。

## 怎么办

**修旧 Token（不用重建）：**

1. 编辑那枚 Token，在权限策略里点“+ 添加策略”，新加一条策略。
2. 把新策略顶上的范围从“整个账户”改成 zone 范围（所有区域，或指定某个 zone）。范围改完权限组列表会变，搜 DNS 会出现就叫“DNS”的行（Zone → DNS），勾 Read + Edit，再搜 Zone 勾“Zone”的 Read，保存。
3. 原先那条账号策略别动（Pages / KV 靠它）。

**嫌麻烦就重建：**

Custom token，明确勾 `Zone → DNS → Edit`、`Zone → Zone → Read`、`Account → Cloudflare Pages → Edit`，只勾要用的组，别点全选。

**另外两个坑：**

- **单条策略最多 300 个权限组。**账号策略“全选”是 290 个账号组，再混进 zone 组的 12 个就成 302 个，保存报 `permission_groups must have a length between 1 and 300`。账号策略别点全选，zone 的组只放在 zone 策略里。
- **编辑保存报错 `Failed common permission check against resources. (Permission group: "Workers R2 Data Catalog Read")`：**保存时 Cloudflare 会把 Token 里所有权限组按编辑者角色重校验一遍，“全选”带进来的测试版 / 企业版组角色没资格授予，整个保存被拦，Token 实际未变。办法：编辑时先取消报错里点名的那个组再保存，若又弹出下一个组名同样取消，直到存上为止。
- **账号级 API Token（`cfat_` 开头）调 `/user/tokens/verify` 会报 401 Invalid API Token，即使 Token 有效。**别因此判定 Token 坏了，以 accounts / zones / pages 的实际调用为准。

## 教训

- 界面上的“全选”和“10/10”不可信，以 `GET /accounts/{id}/tokens/{token_id}` 返回的 permission_groups 和 resources 为准。
- 没有单个“全部权限”：Super Administrator 是成员角色，不是 Token 权限。一枚 Token 可以有多条策略，账号策略 + zone 策略分开写就是“全部”，别指望一把梭。Global API Key 官方建议淘汰，不用。
