# Write Sell｜写出说服力

2026-12-08 加入 **Write 系列**，调用名由 `copyflow` 统一为 `$write-sell`。历史测试记录保留测试时的名称。

## Write 系列｜写作三件套

| 调用名 | 中文名称 | 侧重点 | 来源书 |
| --- | --- | --- | --- |
| [`$write-clear`](https://github.com/janetariachen-netizen/clear-prose-skill) | 写清楚 | 读者理解、句子与篇章结构 | The Sense of Style |
| [`$write-style`](https://github.com/janetariachen-netizen/zinsser-write-skill) | 写出风格 | 自然表达、个人声音与非虚构写作 | On Writing Well |
| [`$write-sell`](https://github.com/janetariachen-netizen/copyflow-skill) | 写出说服力 | 广告、销售文案与行动引导 | The Adweek Copywriting Handbook |

可分别调用；处理同一篇稿时，按实际问题选用，不要求三者全部运行。

`$write-sell` 帮你起草、诊断、改写广告文案，并解释关键修改。适合广告、销售邮件、产品页、落地页与推广脚本；保留用户原意、事实和个人语气。

独立技能，基于 Joseph Sugarman 的 *The Adweek Copywriting Handbook* 全书正文制作。不是通用语法手册，也不包含《The Sense of Style》的方法。

## 安装

在已安装Codex的电脑上：

```sh
git clone https://github.com/janetariachen-netizen/copyflow-skill.git ~/.codex/skills/write-sell
```

如果目标目录已有该技能，先检查现有修改，再更新；不要覆盖其他内容。此路径沿用作者工作区现有的Codex技能目录习惯。新会话可用 `$write-sell` 调用；当前会话未刷新技能列表时可直接指定 `SKILL.md` 路径。其他兼容Agent可将本仓库目录放到它实际使用的Skills根目录下，文件夹名保留 `write-sell`。

## 三个可复制的调用

### 起草

```text
请用 $write-sell 写一封100字以内的产品咨询邮件。读者：[具体客户]；产品事实：[已确认信息]；希望对方：[一个动作]；语气：平实、直接。不要补造数据、案例或保证，缺失项放在稿外。
```

### 改稿并解释

```text
请用 $write-sell 改下面这段文案，保留原意、事实条件和我的个人语气。先给可用稿，再列3项关键修改及章节依据，并区分作者方法与编辑补充。原稿：[粘贴原稿]
```

### 只诊断

```text
请用 $write-sell 只诊断，不重写。目标读者：[谁]；希望他做：[动作]。找出最影响阅读、可信度和行动的3个问题，引用原句、给章节依据，说明还缺什么事实。原稿：[粘贴原稿]
```

## 内容与维护

- [SKILL.md](SKILL.md)：简短运行入口；自动发现默认启用。
- [methods](references/methods.md)、[triggers](references/triggers.md)、[formats](references/formats.md)：按问题选用的操作方法。
- [cases](references/cases.md)：失败、例外与归因限制。
- [source map](references/source-map.md)：36章出处、完整阅读范围、图像限制、方法比较、作者/编辑贡献区分。
- [validation](references/validation.md)：实际任务与压力测试、修改依据、局限、迭代记录。

维护时复跑行为任务及结构验证，不把输出措辞是否一模一样当质量标准。其他书先保留为独立技能，确认用途后再处理重叠；不无声混源。没有重复自动化需求，因此无scripts、外部依赖或API密钥。

原书文字、原广告、EPUB/PDF、提取全文均未上传。本仓库为原创说明、流程与示例，书名和章节名只作来源标识；原书版权归其权利人，不因本技能分发而转移。与作者、出版社和所比较的GitHub项目无隶属或背书关系。文案的发送/发布仍需具体任务授权；编辑检查不能证明真实转化提升。
