# 微信公众号封面设计师

**wechat-cover-designer · v1.1**

给 Codex 一篇文章、一个标题或一张参考图，生成一张适合微信公众号的横版封面。默认比例为 **2.35:1**，可指定文字、风格、配色和尺寸。

## 在 Codex 中使用

安装后，在对话中输入下面的任一示例。

```text
$wechat-cover-designer 为《AI 时代，普通人的机会在哪里》设计一张微信公众号封面。
```

```text
$wechat-cover-designer 为一篇介绍城市夜骑路线的文章生成无字封面。用深蓝色和暖黄灯光，主体放在中央，方便裁成方图。
```

也可以附上文章正文或参考图，说明哪些元素必须保留。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 将这个 Skill 安装到当前用户的 Codex 环境。

```sh
npx skills add GOODLIFEZW/wechat-cover-designer --skill wechat-cover-designer -a codex -g
```

也可以下载仓库 ZIP，解压后将 [skills/wechat-cover-designer](skills/wechat-cover-designer) 整个文件夹复制到 `~/.agents/skills/`。如果已有同名目录，请先检查版本和本地修改。

安装完成后，确认文件位于 `~/.agents/skills/wechat-cover-designer/SKILL.md`。打开新的 Codex 对话并输入 `$wechat-cover-designer` 即可调用。

## 生成与交付

- 根据主题和读者选择视觉风格，自动决定是否加字。指定了封面文字时，优先使用原文。
- 默认生成一张独立封面，推荐尺寸为 1880 × 800 或 940 × 400 像素。
- 生成图片需要当前环境提供图像生成工具。精确裁切还需要能读取和处理图片文件。Skill 本身不包含图像模型。

## 版本记录

v1.1 扩展了适用的题材、语言和品牌风格，移除了个人账号专属设置，补充了文字校对、裁切与图片真实性检查。

[查看完整的 SKILL.md](skills/wechat-cover-designer/SKILL.md)
