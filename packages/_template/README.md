# 插件包模板

复制本目录为 `packages/<你的插件名>`，然后：

- 改 `package.json` 的 `name` 为 `@yuanwentao/dsh-<name>`
- `main`（`lib/index.js`）= Host 半身，等价于动态插件的 `code.host`
- `exports["./client"]`（`lib/client.js`）= Client 半身，等价于 `code.client`；
  纯 Host 插件删掉 `./client` 导出和 `dsh.client` 块
- `dsh.client` 块声明 Client 半身的平台与依赖（约定见 DSH 官方插件包）
