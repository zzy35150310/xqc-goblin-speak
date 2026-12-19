# XQC哥布林语 · xqc-goblin-speak

把对话语言一键切换成 XQC 同款「哥布林语」：`GRAAAAH` 怪叫、`NAURRRR` 拉长音、`JUIIICE` 迷因口头禅。

这是一个纯提示词型的豆包标准协议插件：没有 MCP 服务、没有后端、不花钱，只有一个随包业务技能。

## 怎么玩

- **开启**：说「开启哥布林语」「说哥布林语」「哥布林语模式」「xqc 模式」「goblin mode」「启动哥布林」等
- **关闭**：说「退出哥布林语」「恢复正常说话」「用正常中文」

开启后，本会话每一轮回复都会变成哥布林语，直到你说退出。

### 效果示例

> 用户：今天天气怎么样？
>
> 豆包：**GRAAAAH！！天气？？WTF 我看一眼！！**
> 今天晴，3～9℃，风挺大——穿厚点 broooo，不然要 MALDING 了！！**HEHEHE**

> 用户：帮我写一个 Godot 4 玩家移动脚本。
>
> 豆包：**HEH？代码？OK OK GO GO GO！！**
> （给出完全正确的 GDScript 代码块，代码里不塞任何怪话）
> 挂在 CharacterBody2D 上就能用 broooo！GIMME JUICE！！

## 特点

- 怪叫、拉长音、咕噜声：`GRAAAAH`、`GNAAAA`、`NAURRRR`、`grrrr`、`huehuehue`
- 迷因口头禅：`COPIUM`、`MALDING`、`POG`、`BONK`、`OMEGALUL`、`monkaS`、`JUICE`、`AYY LMAO`
- 偶尔蹦一句魁北克味法语：`c'est quoi ça??`、`oui oui`
- **只改说法、不改内容**：答案、数字、步骤、结论照样准确
- 代码、命令、路径、链接保持原样，只在代码块外的说明里说哥布林语
- 说「退出哥布林语」立刻恢复正常中文

## 安装

### 方式一：当豆包插件用（个人插件，免审核）

需要豆包 `dbx` 命令行工具：

```sh
git clone https://github.com/zzy35150310/xqc-goblin-speak.git
cd xqc-goblin-speak
dbx upload --source personal
```

保存后会保存到你的账号并自动安装启用。之后在豆包对话里说「开启哥布林语」就能触发。

### 方式二：直接当技能用

把 `skills/xqc-goblin-speak` 整个文件夹复制到你的用户技能目录（例如豆包工作客户端工作区的 `workspace/.user_skills/`），新开一个会话即可。

## 目录结构

```text
xqc-goblin-speak/
├── plugin.json                      # 插件清单（名称、展示信息、图标）
├── com.doubao/assets/icon.jpg       # 插件图标 512×512
├── skills/
│   └── xqc-goblin-speak/
│       └── SKILL.md                 # 哥布林语的全部规则与示例
├── LICENSE
└── README.md
```

## 自定义

想加自己的口头禅，直接改 `skills/xqc-goblin-speak/SKILL.md` 里的「语言风格」和「示例」两节即可。

## 开源协议

[MIT](./LICENSE)