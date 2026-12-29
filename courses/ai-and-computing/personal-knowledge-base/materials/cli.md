# 用飞书 CLI 找回小组练习页

只操作自己的测试知识库。先把[飞书协作模板](feishu-template.md)的模拟材料放入一篇新版飞书文档，标题为「旧书台｜第 6 版验证」，确认仅限练习成员阅读。此流程用于查找和读取，不会自动同步 Obsidian。

安装 Node.js 后，参考[官方安装与登录说明](https://github.com/larksuite/cli/blob/main/README.zh.md)。命令示例按 lark-cli 1.0.101 的帮助核对。已有组织应用配置时跳过初始化。

```sh
npm install -g @larksuite/cli
lark-cli --version
lark-cli config init
lark-cli auth login --domain wiki,docs
lark-cli auth status
```

按组织要求在浏览器完成授权。按领域申请可能含写入能力，逐项核对；只获准读取时，向管理员确认最小权限清单后使用 auth login 的 --scope 选项。不要在群里分享授权链接、密钥或登录状态截图。

```sh
lark-cli wiki +space-list --as user --dry-run
lark-cli wiki +space-list --as user
lark-cli docs +search --as user --query "旧书台"
```

下面三行需要先替换引号里的说明文字。第一条读取空间根目录。可再加 --parent-node-token 下钻一层。第二条读取知识库节点信息。节点类型是 docx 时，把返回的 obj_token 填到第三条，核对「待验证」和「观察记录」。

```sh
lark-cli wiki +node-list --as user --space-id "空间ID"
lark-cli wiki +node-get --as user --node-token "知识库页面链接"
lark-cli docs +fetch --as user --doc "文档的obj_token" --doc-format markdown
```

搜索结果为空时先确认同一账号能在浏览器打开页面。空间列表、文件可见范围、应用 API 权限和用户授权都可能限制结果。用 --help 核对本机版本。避免把终端原始输出发布到公开仓库。

[知识库命令](https://github.com/larksuite/cli/blob/main/skills/lark-wiki/SKILL.md) · [文档读取](https://github.com/larksuite/cli/blob/main/skills/lark-doc/references/lark-doc-fetch.md)

## 在本地对照 Obsidian 里的原话

参照 [Obsidian CLI 官方说明](https://help.obsidian.md/cli) 更新桌面安装程序并在「设置 → 通用」中启用命令行接口。完成注册后重新打开终端，保持练习库在桌面端打开。若文件夹改过名，替换下方库名。

```sh
obsidian vault="我的创业验证库" search query="第 6 版"
obsidian vault="我的创业验证库" read file="版本核对卡"
```

对照飞书中的团队摘要，看看哪条有访谈依据，哪条仍然需要试验。没有 CLI 时用 Obsidian 搜索和快速切换也能完成练习。
