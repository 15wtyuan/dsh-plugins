# dsh-plugins

个人 DeepSeek Harness 插件项目。每个插件一个 npm 包，统一放在 `packages/` 下。

## 目录结构

```
dsh-plugins/
├── packages/          # 每个插件一个包
│   └── _template/     # 新插件复制此模板起步
├── preset/            # 个人 agent preset 清单（版本管理）
└── pnpm-workspace.yaml
```

## 新增一个插件

1. 复制 `packages/_template` → `packages/<name>`
2. 改 `package.json` 的 `name` 为 `@yuanwentao/dsh-<name>`
3. 写 Host 半身 `src/index.ts`；需要浏览器 UI 时再写 Client 半身 `src/client.ts`
4. 在 `preset/agent.cordis.yml` 加一行引用该包

## 加载到 DSH

插件发布为 npm 包后，在 agent preset 的 `agent.cordis.yml` 里加一行即可：

```yaml
- id: <name>
  name: '@yuanwentao/dsh-<name>'
```
