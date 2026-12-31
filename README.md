# dshgo-qq-share

把 **DSH Go（DSHGO）安装包**通过 QQ 发给指定好友，并附上一段软件作用说明的 DSH 技能。

已验证环境：Android 手机、QQ、ES 文件浏览器、DSH Go 手机操控。

## 触发方式

在 DSH 对话里直接说：

- 「把 DSHGO 安装包发给 QQ 里的某某」
- 「给某某发 DSH Go 安装包，并讲清楚这个软件的作用」

或输入命令：

```text
/dshgo-qq-share
```

## 安装

把本仓库克隆到 DSH 的用户技能目录：

```sh
git clone https://github.com/YutoriNatsu-one/dshgo-qq-share.git ~/.dsh/skills/dshgo-qq-share
```

DSH 会自动发现新技能，无需重启。

## 文件

- [`SKILL.md`](SKILL.md)：技能主流程
- [`references/qq-share-flow.md`](references/qq-share-flow.md)：QQ 分享与选择聊天细节
- [`references/dshgo-intro.md`](references/dshgo-intro.md)：给好友的软件说明模板

## 说明

- 优先通过 ES 文件浏览器把 APK 分享到「QQ · 发送给好友」，避开 QQ 搜索页的安全窗口限制。
- 发送前核对联系人和文件；区分好友与同名群。
- 移动网络发送大文件时先询问用户；发送后核对「已发送 / 对方已成功接收」。
- 技能不保存、不上传联系人、APK 或 GitHub 凭据。
