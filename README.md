# GitHub 互动项目手册

一个给 Codex 使用的技能。把项目最有代表性的操作做成 README 里的互动入口，让读者带着刚才的选择进入配套网站。比如在 README 里选了 B05，打开网站就能领到 B05 的电影票。

<a name="examples"></a>

## 看看实际效果

从仓库 README 开始体验，或直接打开网站。

| 项目 | README 交互 | 网站 |
| --- | --- | --- |
| [OfflineReaderPC](https://github.com/J1nRay/OfflineReaderPC#readme) | 翻书、点亮台灯 | [深夜图书馆 · 收集藏书票](https://j1nray.github.io/OfflineReaderPC/) |
| [OfflineComicsPC](https://github.com/J1nRay/OfflineComicsPC#readme) | 点击分镜追逐纸飞机 | [漫画世界 · 收藏完整漫画](https://j1nray.github.io/OfflineComicsPC/) |
| [Hanime1Server](https://github.com/J1nRay/Hanime1Server#readme) | 选择座位 | [像素电影院 · 领取票根](https://j1nray.github.io/Hanime1Server/) |

## 安装

在 Codex 中发送以下指令。

```text
用 $skill-installer 安装 https://github.com/J1nRay/github-storybook/tree/main/skills/github-storybook
```

也可以将 [skills/github-storybook](skills/github-storybook) 整个目录复制到 ~/.codex/skills/ 下。安装完成后重启 Codex，在目标项目中调用。

## 分阶段使用

**先看效果**

> 用 $github-storybook 根据当前项目的主要功能设计一个主题，做出可点击的 README 和网站 Demo。只在本地预览。

**整合到项目**

> 用 $github-storybook 把确认过的 Demo 整合进项目，保留 README 原文，让网站章节随 README 更新。验证桌面和手机布局，先别推送。

**发布与展示**

> 用 $github-storybook 把已确认的修改推送到目标仓库，配置 GitHub Pages 自动部署，更新 About 和 Topics，制作并上传同主题 Social Preview。

发布需要对应仓库权限。安装技能本身不会部署网站。随附的 [Actions 模板](skills/github-storybook/assets/website.yml.tmpl) 适用于独立 npm 站点，使用前须替换仓库名、分支并核对构建路径。

[技能说明](skills/github-storybook/SKILL.md) · [交互与验收](skills/github-storybook/references/interaction.md) · [发布指南](skills/github-storybook/references/github.md) · [MIT License](LICENSE)
