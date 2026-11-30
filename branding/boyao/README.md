# BOYAO 网盘登录页

`pnpm run fetch:frontend` 从 `scripts/fetch-frontend.mjs` 锁定的 OpenList-Frontend 提交构建登录页。构建会应用 `login.patch` 并复制 BOYAO Logo 和轮毂图，使用本目录的翻译包生成多语言资源。`pnpm run build` 还会构建 Worker 后端。

升级 OpenList-Frontend 时，更新脚本中的提交哈希，在该提交上重新生成 `login.patch`，然后运行 `pnpm run build`。登录组件沿用上游的账号验证和跳转逻辑。升级后应验证账号登录、已启用的二次验证和分享链接跳转。

`openlist-i18n.tar.gz` 来自 [OpenList-Frontend 官方语言包](https://github.com/OpenListTeam/OpenList-Frontend/releases/download/edge/i18n.tar.gz)。当前归档的 SHA-256 为 `f052d0c030db800670d972ae9b1260ac1f92abdc5f0f50f601d753eb6ab00de5`。OpenList-Frontend 的 MIT 许可见 `OPENLIST-FRONTEND-LICENSE`。

Cloudflare Workers Builds 可继续使用 `pnpm run build`。将 Deploy command 设置为 `npx wrangler versions upload`，构建完成后可在 Deployments 手动切换流量。发布到 `disk.boyao.net` 的现有 Worker 时，沿用生产 Worker 名称、D1 的 `DB` 绑定及数据库 ID，以及当前 `DB_FORMAT`。若曾配置 OpenList 官方静态资源 CDN，将这个 Worker 的 `ASSET_URLS` 设为空，以使用自身构建的前端。
