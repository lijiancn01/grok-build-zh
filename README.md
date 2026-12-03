# Grok Build 简体中文补充语言包

这是一个 Cursor 扩展。它在微软「简体中文语言包」已经译好的句子之外，补上 Grok Build 自己界面里还是英文的部分。安装它不会修改 Cursor 安装目录里的程序文件。

当前安装包按 **Cursor 3.32.25** 制作。扩展标识是 `zzlocal.grok-build-zh`，版本 `0.1.0`。安装文件是本仓库里的 `grok-build-zh-0.1.0.vsix`。

本仓库与 Cursor（Anysphere）、Grok Build 的权利人没有官方关系。Cursor、Grok、Grok Build 是各自权利人的名称，说明里保持原文。

## 它翻译哪些字

Cursor 的界面句子放在两个地方。

**语言目录。** 程序启动时按目录逐条查译文：目录里有中文就显示中文，没有就继续显示英文。微软简体中文语言包覆盖的是 VS Code 原有界面。Grok Build 后来加的句子多数不在那份语言包里。这个补充包针对 Cursor 3.32.25 的语言目录，补了 **2828** 条简体中文，并改了一处过时译文：欢迎页上的 “New Agent” 原来被译成「打开聊天」，现为「新建智能体」。

下面这些是已经补上的例子：

| 英文 | 中文 |
| --- | --- |
| New Agent | 新建智能体 |
| Open Agents Window | 打开智能体窗口 |
| Private Inference | 私有推理 |
| Archive Agent with Running Subagents? | 归档仍有子智能体在运行的智能体？ |

**写死在程序里的句子。** 有些按钮和标题没有登记进语言目录，而是直接写在界面脚本里。扩展替换不了它们。Cursor 3.32.25 上仍会看到英文的例子包括：

- Rules, Skills, Subagents
- Wait for MCP Authentication
- Cloud Agents
- Plan & Usage

对话内容、模型生成的文字、代码和文件名都不会被翻译。

## 安装前要知道的限制

- 请用在 **Cursor 3.32.25**。版本不同的话，两边都有的句子会变成中文；这一版没有的新句子仍是英文。如果同一条句子的英文改过，可能对上旧的中文。
- 请先安装微软的简体中文语言包，扩展标识是 `MS-CEINTL.vscode-language-pack-zh-hans`。这个补充包只接管主界面那一份译文。Git、调试等内置功能的中文仍由微软语言包提供。
- 不要在这个补充包之后再安装或更新微软语言包。后装的那一个会把主界面译文指回微软的文件，补上的 2828 条就不再显示。遇到这种情况，完全退出 Cursor 后再安装一次本补充包。
- 只重载窗口不够。语言缓存在完全退出并重新打开后才会按新译文生成。

## 安装

1. 在 Cursor 扩展里安装 **Chinese (Simplified) Language Pack**（微软简体中文语言包）。
2. 打开命令面板，运行 “Configure Display Language”，选择 **中文(简体)**。
3. **完全退出 Cursor。** 确认进程已经结束，不要只关闭当前窗口。
4. 安装本仓库的 `grok-build-zh-0.1.0.vsix`。任选一种方式：
   - 重新打开 Cursor，在扩展页面的菜单里选 “Install from VSIX...”，选中这个文件。装完后再次完全退出并重新打开。
   - 或者在 Cursor 已完全退出时，于安装包所在目录执行：

```text
cursor --install-extension grok-build-zh-0.1.0.vsix
```

5. 再次完全退出并重新打开 Cursor。

如果第 4 步是在 Cursor 开着的时候装的，语言包登记有时不会立刻改过来，主界面补上的中文不会出现。这时再完全退出，然后重新执行一次上面的安装命令。

## 怎样确认已经生效

扩展列表里能看到「Grok Build 简体中文补充」。

Windows 上打开 `%APPDATA%\Cursor\languagepacks.json`。`zh-cn` 这一段里应同时满足：

- `translations.vscode` 指向本扩展目录下的 `translations\main.i18n.json`，目录名类似 `zzlocal.grok-build-zh-0.1.0`。
- `extensions` 里既有 `ms-ceintl.vscode-language-pack-zh-hans`，也有 `zzlocal.grok-build-zh`。

如果 `translations.vscode` 仍指向微软语言包的 `main.i18n.json`，补上的句子不会显示。完全退出后重新安装本补充包。

macOS 与 Linux 的语言包登记不在 `%APPDATA%`，而在 Cursor 的用户配置目录里，文件名仍是 `languagepacks.json`。看的字段相同。

## 卸载

在扩展里卸载 `zzlocal.grok-build-zh`，然后完全退出并重新打开 Cursor。主界面译文回到微软语言包。微软语言包可以继续留着。

## 译名约定

界面里反复出现的说法按下面翻译。产品名、协议名和模型名不译。

| 英文 | 中文 |
| --- | --- |
| Agent、Agents | 智能体 |
| Subagent | 子智能体 |
| Cloud Agent | 云端智能体 |
| Agents Window | 智能体窗口 |
| Private Inference | 私有推理 |
| Plan（作为模式名） | 规划 |
| Ask（作为模式名） | 询问 |
| Debug（作为模式名） | 调试 |
| Rules | 规则 |
| Skills | 技能 |
| Worktree | 工作树 |

保持原文的包括：Grok Build、Cursor、MCP、SSH、WSL、Git、GitHub，以及 Claude、GPT、Grok、Composer、Bugbot 等模型或功能专名。

## 它是怎样接上 Cursor 的

Cursor 沿用 VS Code 的语言包机制。扩展在 `package.json` 里声明 `contributes.localizations`，语言标识是 `zh-cn`，译文标识是 `vscode`，文件是扩展内的 `translations/main.i18n.json`。

同一个语言、同一个译文标识只保留一个文件，后扫描到的扩展盖住先扫描到的，不会按句子合并。所以这份 `main.i18n.json` 里先放进微软简体中文语言包的全部现有译文，再追加上面说的 2828 条。扩展标识用 `zzlocal` 开头，按名称排在 `ms-ceintl.vscode-language-pack-zh-hans` 后面，避免被微软语言包盖住。

`vscode.git` 这类内置扩展的译文标识没有占用，仍由微软语言包提供。

Cursor 启动时读取 `languagepacks.json`，按语言目录生成缓存，目录名里带有一份由扩展标识和版本算出的校验值。校验值不变时，已有缓存不会重建。因此改译文之后必须完全退出再打开，不能只重载窗口。

## Cursor 升级之后

升级到不是 3.32.25 的版本后，不要假定这个安装包仍然对齐。新版本的语言目录变了，就要按新版本重新对照缺的句子。直接沿用旧包时，对不上的句子会留英文。

## 许可

补充包以 MIT 许可发布，见仓库中的 `LICENSE`。

安装包里的 `translations/main.i18n.json` 含有微软 VS Code 简体中文语言包的译文。该部分版权归 Microsoft Corporation，使用 MIT 许可。文件开头的版权声明请保留，不要删掉后再转发。
