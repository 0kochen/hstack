# hstack

[English](README.md)

一组面向软件开发的 [Agent Skills](https://agentskills.io/)。每项技能都可以单独安装，也可以将整个集合用作插件。

## 技能

| 技能 | 用途 |
| --- | --- |
| [vis-e2e](skills/vis-e2e/SKILL.md) | 用自然语言编写和执行界面测试。Agent 看实时截图、模拟用户操作，并根据画面验证结果。 |

## 安装

在需要使用技能的项目中运行以下命令。

```sh
npx skills add 0kochen/hstack --skill vis-e2e
```

按提示选择 Agent 和安装范围。可先执行 `npx skills add 0kochen/hstack --list` 查看技能列表。

**手动安装**时，将 [vis-e2e 整个目录](skills/vis-e2e) 复制到 Agent 的技能目录，保留 `SKILL.md`、Schema、参考文档和示例的相对位置。

**使用整包插件**时，Antigravity 可执行 `agy plugin install https://github.com/0kochen/hstack`。Claude Code 可通过 `claude --plugin-dir /path/to/hstack` 加载本地副本。插件形式的技能名可能带有 `hstack:` 前缀。

## 试用 vis-e2e

**Use the UI like a user.** 让 Agent 像用户一样，通过真实界面完成端到端测试。

> 用 vis-e2e 检查手机商城的筛选面板。在应用筛选前，检查底部导航有没有遮住按钮，并保留截图。

需要反复验证的场景可以保存为 YAML。

```yaml
environment: 在 Chrome 中打开商城测试站点，优先使用 Playwright 截图和输入。
cases:
  - name: 应用库存筛选
    steps:
      - act: 打开筛选面板，选中“仅看有货”，暂不应用。
      - assert: “应用筛选”按钮的边界和文字完整显示在底部导航上方。
      - act: 点击一次“应用筛选”。
      - assert: 面板关闭，列表上方显示“仅看有货”标签。
```

Agent 根据画面定位控件。即使按钮露出的一角可以点击，只要边界被遮挡，视觉断言就会失败。实测需要 Agent 能读取截图，并有工具可以发送用户输入。环境不满足时，Agent 会说明哪些场景被阻塞，以及如何恢复。

参考[应用级配置](skills/vis-e2e/examples/config.yaml)、[商品搜索与筛选用例](skills/vis-e2e/examples/cases/search.yaml)、[编写指南](skills/vis-e2e/references/authoring.md)和[执行指南](skills/vis-e2e/references/execution.md)。

## 扩展 hstack

在 `skills/` 下为每个技能建立独立目录。参见[新增技能与本地验证](CONTRIBUTING.md)。

项目的技能组织和按需安装方式参考了 [pstack](https://github.com/backnotprop/pstack)。
