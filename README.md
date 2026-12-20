<p align="center">
  <a href="https://skill.urdeer.top/KunStyle"><img src="kun-style/assets/kunstyle.png" width="100" alt="KunStyle对话气泡"></a>
</p>

<h1 align="center">KunStyle｜困困风格</h1>

<p align="center">一个给Codex用的中文写作Skill。把话说短，把意思说清，熟人群里还能接个梗。</p>

<p align="center">
  <a href="https://github.com/Deer603/KunStyle/releases/tag/V1.0.0"><img src="https://img.shields.io/badge/version-V1.0.0-316649?style=flat-square" alt="KunStyle V1.0.0"></a>
  <a href="kun-style/SKILL.md"><img src="https://img.shields.io/badge/Codex-Skill-181713?style=flat-square" alt="Codex Skill"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-7355AA?style=flat-square" alt="GPL-3.0-only"></a>
  <a href="https://github.com/Deer603/KunStyle/stargazers"><img src="https://img.shields.io/github/stars/Deer603/KunStyle?style=flat-square" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="https://skill.urdeer.top/KunStyle">技能主页</a> ·
  <a href="#快速使用">快速使用</a> ·
  <a href="#手动安装">手动安装</a> ·
  <a href="#五种写法">五种写法</a> ·
  <a href="https://github.com/Deer603/KunStyle/releases/tag/V1.0.0">发行说明</a> ·
  <a href="https://github.com/Deer603/KunStyle/releases/download/V1.0.0/KunStyle-1.0.0.zip">下载技能包</a>
</p>

## 快速使用

在能访问GitHub的Codex会话中发送下面的提示词。换成你自己的场景时，说清楚发给谁、想表达什么、哪些细节不能改。

```text
使用GitHub上的Deer603/KunStyle skill，帮我回朋友群里这句话：“说好七点出门，现在七点了，咱去哪儿？”
用两条短消息，轻松调侃一下，别替大家定地点。
```

一种可能的回复

> 七点倒是挺准时的
>
> 准时开始选地方

如果大家已经在赶时间，接着说“别调侃了，认真问清楚在哪儿集合”，回复就可以换成“先定集合点吧，大家现在都在哪儿？”

## 手动安装

1. [下载KunStyle-1.0.0.zip](https://github.com/Deer603/KunStyle/releases/download/V1.0.0/KunStyle-1.0.0.zip)并解压。如果你下载的是[完整源码](https://github.com/Deer603/KunStyle/archive/refs/heads/main.zip)，打开解压后的项目目录即可找到同一个技能文件夹。
2. 把`kun-style`文件夹放到`~/.codex/skills/`。如果设置了`CODEX_HOME`，就放到`$CODEX_HOME/skills/`。已有同名文件夹时先备份自定义内容。
3. 确认安装后的入口是`~/.codex/skills/kun-style/SKILL.md`，同级保留`agents/`、`assets/`和`references/`。打开新会话，用`$kun-style`调用。

```text
$kun-style 把“请大家在周五下午三点前把最终文件发到群里”改得自然一点。保留截止时间和发送位置，只给一句。
```

仓库名为`KunStyle`，技能目录名和调用名沿用`kun-style`。使用这个Skill无需额外安装Python包，也无需单独配置模型密钥。

## 五种写法

| 写法 | 适合的场景 | 可以这样提要求 |
|---|---|---|
| chat | 聊天、评论、接梗 | 回一句就好，语气放松点 |
| rewrite | 忠实改写 | 把这段通知改成群消息，时间和地点别动 |
| explain | 解释、建议 | 先告诉我该怎么选，再说理由 |
| coach | 困教练式安排 | 给三个人分工，最后补一句玩笑 |
| longform | 复盘、演讲、长文 | 写成一段完整复盘，保留论据，收尾短一点 |

普通熟人可以从轻度开始。朋友间想开玩笑可以调高强度，正式场合则直接说明事情。还可以要求只改语气、限制消息条数或明确禁止某种称呼。

## 示例与规则

- [9个虚构场景](kun-style/references/source-examples.md)与[回复校准](kun-style/references/calibration.md)
- [聊天语气](kun-style/references/voice.md)、[情境判断](kun-style/references/simulation.md)与[工作模式](kun-style/references/modes.md)
- [群聊语境](kun-style/references/group-lore.md)、[反串用词](kun-style/references/buzzwords.md)与[判断方法](kun-style/references/worldview.md)
- [技能入口](kun-style/SKILL.md)与[事实和隐私边界](kun-style/references/evidence-boundaries.md)

“困困”和“困教练”是风格名称。示例为虚构对话，生成的文字不代表真实人物的发言、观点或授权。反馈问题时请用虚构场景复现，避免提交私人聊天记录。

## 许可

KunStyle采用[GNU通用公共许可证第3版](LICENSE)（`GPL-3.0-only`）。
