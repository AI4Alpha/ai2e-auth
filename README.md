# ai2e-auth

DeepSeek Harness（DSH）插件 ai2e-auth：用 AI4A 账号登录并授权 ai2e，侧栏账号菜单显示昵称、邮箱、余额，输入框下显示 AI2E 余额，「AI2E 账户」页管理套餐、用量与密钥，创建密钥时自动写入模型线路。

ai2e-auth for DeepSeek Harness (DSH): AI4A account sign-in; the sidebar account menu shows your nickname, email and AI2E balance, the composer shows the balance, and the AI2E account page manages plans, usage and API keys; a new key becomes a model route automatically.

需要其余 AI2E 插件（审核、Linear 委托、架构图、技能等）时安装 [ai2e](https://github.com/AI4Alpha/ai2e)，它已包含本插件，两者不要同时安装。

## 安装

需要 DSH 0.2.1-rc.4 或更高、低于 0.4。

- **在 DSH 里安装（桌面版用这个）**：打开「插件 → 添加插件」，填入 npm 包名 `@ai4a/ai2e-auth`。
- **插件市场**：在 DSH 插件市场搜索 `ai2e-auth` 安装。
- **命令行**：`--profile` 写在 `add` 前面（`add` 之后的参数会原样交给 pnpm）。桌面版的 desktop profile 由应用管理，命令行装不进去，请用上面的「添加插件」。

  ```bash
  dsh plugin --profile <profile 名称> add @ai4a/ai2e-auth
  ```

- **Release 安装包**：在「插件 → 添加插件」填入 `https://github.com/AI4Alpha/ai2e-auth/releases/download/v0.1.7/ai2e-auth-0.1.7.tgz`（或把它放在上面命令里的 `@ai4a/ai2e-auth` 位置）。
- **从源码链接**（开发用）：在「插件 → 添加插件」选择本仓库的 `plugins/ai2e-auth` 目录。

## 注册与登录

1. 首次使用时 DSH 左下角的账号菜单会自动展开（之后可随时点开），点「登录」。桌面版在 DSH 右侧打开 AI4A 账号登录页，网页版在系统浏览器打开；请在 5 分钟内完成登录。

   ![在 DSH 账号菜单点「登录」](plugins/ai2e-auth/assets/guide-1-login.webp)

2. 已有账号：输入用户名或邮箱和密码，点「登录」。登录后回到 DSH，账号菜单显示昵称、邮箱和余额。如果打开的是 ai2e 授权页，操作权限选「读写」再确认。

   ![AI4A 账号登录页](plugins/ai2e-auth/assets/guide-2-signin.webp)

3. 还没有账号：在登录页点「立即注册」，填写用户名、显示名称、密码和邮箱（QQ、Gmail、iCloud 或 edu.cn 邮箱），获取邮箱验证码后点「注册」。

   ![AI4A 账号注册页](plugins/ai2e-auth/assets/guide-3-signup.webp)

## AI2E 账户页

账号菜单「API 管理」打开「AI2E 账户」页：「套餐」看余额与订阅用量、充值；「用量」看明细；「密钥」选 Agent 协议创建 API Key，插件把 Key 存进 DSH 凭据并写入模型线路。

![套餐](plugins/ai2e-auth/assets/screenshot-plan.webp)

![用量](plugins/ai2e-auth/assets/screenshot-usage.webp)

![密钥](plugins/ai2e-auth/assets/screenshot-keys.webp)

默认连接 `account.ai4a.dev` 与 `ai2e.ai4a.dev`，可在插件配置里修改。启用后接管侧栏账号菜单并停用官方账号模型路由；停用或移除插件即恢复。详细行为见 [plugins/ai2e-auth/README.md](plugins/ai2e-auth/README.md)。

## 开发

```bash
npm install        # 只装测试用的开发依赖
npm run check
npm test
npm run release    # 在 dist/ 生成 Release 用的安装包与 SHA256SUMS
```

推送 `v<版本>` 标签后，GitHub Actions 检查、打包，创建 Release 并发布到 npm（可信发布，不存令牌；同一版本重跑不会重复发布）。`plugins/ai2e-auth/client.js` 是提交在库里的构建产物，改了 `src/` 后运行 `npm --prefix plugins/ai2e-auth run build`。

## 许可

MIT，见 [LICENSE](LICENSE)。
