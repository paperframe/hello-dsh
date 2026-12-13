# hello-dsh

这个仓库由 **DeepSeek Harness** 从零搭起来，用来验证一条完整链路：
装 git → 注册账号 → SSH 认证 → 建仓库 → 推送。

## 这次打通的东西

- **Git** `2.56.1.windows.2`，装在 `C:\Program Files\Git`
- **SSH 密钥** `ed25519`，已添加到 GitHub 账号 `paperframe`
- **提交身份** `paperframe <368431719+paperframe@users.noreply.github.com>`
- **默认分支** `main`

## 为什么记这些

一开始这台机器上**根本没有 git**，GitHub 的注册页还被 IP 风控挡住（403）。
中间换过手机热点、试过镜像、最后靠换网络完成了注册。

把过程写下来，是因为下次换机器还会踩同样的坑。

## 同一天做的其它事

| 东西 | 位置 |
|---|---|
| AI 视频提示词技能（11 个模型公式 + 审美判据） | DSH 技能 `ai-video-prompts` |
| 审片技能（五维判据） | DSH 技能 `video-taste-review` |
| 纸感排版宣传片 · 30 秒 | `claude-promo.drawai` |
| DSH 宣传片 · 45 秒 · 蓝色 | `dsh-promo.drawai` |
