# AI 时代的第二大脑

[在线精华课 · 32 页](https://aha-lab.ai/course/personal-knowledge-base/) · [动手练习](syllabus.md) · [飞书协作模板](materials/feishu-template.md) · [只读 CLI 练习](materials/cli.md) · [English](README.en.md)

同学甲想买第 6 版教材，搜到的却大多是第 4 版。半小时过去，他买了本新书。这个**虚构例子**里，哪一步值得先改？用一条有出处的笔记，和同学约定一次能观察到结果的小实验。

## 下载与打开

| 适用场景 | 资料 | 打开方式 |
| --- | --- | --- |
| 初次接触 Obsidian，或网络条件有限 | [旧书台离线练习库](https://github.com/AHALabAI/open-course/releases/download/personal-knowledge-base-v1.0.0/Obsidian-Book-Desk.zip) | 解压，在 Obsidian 选择「打开文件夹作为仓库」，选「我的创业验证库」，读「00-从这里开始」。无需插件或账号，也可用文本编辑器打开 Markdown。 |
| 想从公开订阅建立工作台、在右侧连续问 AI | [创业观察报创建包 · Windows](https://github.com/AHALabAI/open-course/releases/download/personal-knowledge-base-v1.0.0/Gazette-Starter.zip) | 全部解压到新目录，保留 .obsidian 和 .press，先读「请先读我.txt」。脚本、订阅采集、社区插件及 AI 设置都需要你自行确认。 |
| 和小组一起复核 | [飞书工作纸](materials/feishu-template.md) | 只复制允许共享的部分到小组可见页面。可以在纸上完成相同练习。 |

完整附件见 [GitHub Release](https://github.com/AHALabAI/open-course/releases/tag/personal-knowledge-base-v1.0.0)。校验用的 [SHA256SUMS.txt](https://github.com/AHALabAI/open-course/releases/download/personal-knowledge-base-v1.0.0/SHA256SUMS.txt) 与压缩包一起发布。GitHub 自动生成的 Source code 属于整个仓库。

## 进阶工作台

独立练习库适合 Windows 桌面版 Obsidian、Python 3.10 或更新版本。先核对脚本，在练习库根目录按搭建指南第 03 至 05 节操作。安装脚本会在库内创建 Python 虚拟环境，安装网络采集依赖，若检测到 npm 还会尝试安装 OpenCLI。只在检查并信任的库中开启 Dataview 的 JavaScript 查询。头版排版需要 Dataview 和 press 样式片段，右侧对话需要启用随包的「创业观察报 · 报务台」。Terminal 只在需要内置终端时安装。

初次采集会请求公开来源。没有新稿时读「报务记录」，区分已收录、空源和连接失败。AI 服务默认没有个人凭据，首次练习只用虚构记录。切换到局域网或云端时，先核对所选材料和可能随问答传出的上下文。不要把真实聊天、设备地址或密钥提交到仓库。

[如何复核](assessment.md) · [署名及许可](ATTRIBUTION.md) · [版本记录](CHANGELOG.md)
