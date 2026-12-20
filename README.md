# ai2e-auth

DeepSeek Harness（DSH）的 AI4A 账号插件：用 AI4A 账号登录并授权 ai2e，侧栏账号菜单显示昵称、邮箱、余额，输入框下显示 AI2E 余额，「AI2E 账户」页管理套餐、用量与密钥，创建密钥时自动写入模型线路。

AI4A account sign-in for DeepSeek Harness (DSH): the sidebar account menu shows your nickname, email and AI2E balance, the composer shows the balance, and the AI2E account page manages plans, usage and API keys; a new key becomes a model route automatically.

需要其余 AI2E 插件（审核、Linear 委托、架构图、技能、记忆等）时安装 [ai2e](https://github.com/AI4Alpha/ai2e)，它已包含本插件，两者不要同时安装。

## 安装

需要 DSH 0.2.1-rc.4 或更高、低于 0.4。

- **插件市场**：在 DSH 插件市场搜索 `ai2e-auth` 安装。
- **npm**：运行 `dsh plugin add @ai4a/ai2e-auth`，或在 DSH「插件 → 添加插件」填入 `@ai4a/ai2e-auth`。
- **Release 安装包**：在 DSH「插件 → 添加插件」填入下面的地址，或运行：

  ```bash
  dsh plugin add https://github.com/AI4Alpha/ai2e-auth/releases/download/v0.1.3/ai2e-auth-0.1.3.tgz
  ```

- **从源码链接**（开发用）：在「插件 → 添加插件」选择本仓库的 `plugins/account` 目录。

## 使用

1. 打开侧栏底部账号菜单，点「登录」，在浏览器用 AI4A 账号登录。
2. ai2e 授权时操作权限选「读写」，之后菜单显示昵称、邮箱和余额。
3. 账号菜单「API 管理」打开「AI2E 账户」页：「套餐」看余额与订阅用量、充值；「用量」看明细；「密钥」选 Agent 协议创建 API Key，插件把 Key 存进 DSH 凭据并写入模型线路。

默认连接 `account.ai4a.dev` 与 `ai2e.ai4a.dev`，可在插件配置里修改。启用后接管侧栏账号菜单并停用官方账号模型路由；停用或移除插件即恢复。详细行为见 [plugins/account/README.md](plugins/account/README.md)。

## 开发

```bash
npm install        # 只装测试用的开发依赖
npm run check
npm test
npm run release    # 在 dist/ 生成 Release 用的安装包与 SHA256SUMS
```

推送 `v<版本>` 标签后，GitHub Actions 检查、打包，创建 Release 并发布到 npm（可信发布，不存令牌；同一版本重跑不会重复发布）。`plugins/account/client.js` 是提交在库里的构建产物，改了 `src/` 后运行 `npm --prefix plugins/account run build`。

## 许可

MIT，见 [LICENSE](LICENSE)。
