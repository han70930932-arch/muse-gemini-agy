# Muse 接入 Gemini（agy）外援教程

把 Google 官方 Antigravity CLI（`agy`）装进 Muse 的云电脑，让 Muse 能命令行调用 Gemini 当外援：第二意见、写代码、查资料、卡住救场。免费 Starter 额度，周刷新。

> 每个人登录自己的 Google 账号。不要共享账号、不要把授权码发给别人。

## 1. 安装（Muse 云电脑终端里执行）

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
agy --version
```

建议先下载脚本看一遍再执行。默认装到 `~/.local/bin/agy`。

## 2. 登录

```bash
agy
```

选 `Continue with Google`，终端会给出 Google OAuth 链接：

- 云浏览器能登录就直接登；
- 卡通行密钥（passkey）时，把链接复制到自己手机浏览器打开，登录同意后页面显示一串 authorization code，把它粘回终端回车；
- 授权码是一次性的，用过作废，不要公开。

登录后选配色、条款页可取消数据收集勾选、信任当前文件夹。

## 3. 调用

```bash
agy -p "只回复两个字：通了"     # 单次问答
agy models                      # 看可用模型
agy -p "/usage"                 # 查周额度剩余
```

## 4. 让 Muse 用它

告诉你的 Muse：

> 以后卡住或需要第二意见，直接用 `agy -p "问题"` 问 Gemini，把答案带回来，不用请示。

## 说明

- 免费额度为 Starter 周额度，官方不公开固定次数，用 `/usage` 查剩余。
- agy 是能读写文件、执行命令的 agent，只在你信任的目录里用，重要操作自己复核。
- 本教程只使用 Google 官方工具与自己的账号，不涉及破解或共享。

MIT License. 由闯达整理，2026-12-19 实测通（agy 1.6.0，Gemini Helium）。
