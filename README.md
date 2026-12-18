# wechat-cover-designer V1.2

通用微信公众号视觉编辑与封面设计 Skill。适用任意主题、语言、行业及受众。默认三种创意方案，确认后生成一张 2.35:1 封面。

## 设计流程
提供文章标题、正文或选题，要求使用 wechat-cover-designer。选择 A/B/C 或提出修改，确认后生成。明确要求直接生成可跳过确认。

## 在 Codex 中使用

安装后，在对话中输入下面的任一示例。

```text
$wechat-cover-designer 为《AI 时代，普通人的机会在哪里》设计一张微信公众号封面。
```

```text
$wechat-cover-designer 直接为一篇介绍城市夜骑路线的文章生成无字封面，不用确认。用深蓝色和暖黄灯光，主体放在中央，方便裁成方图。
```

也可以附上文章正文或参考图，说明哪些元素必须保留。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 将这个 Skill 安装到当前用户的 Codex 环境。

```sh
npx skills add GOODLIFEZW/wechat-cover-designer --skill wechat-cover-designer -a codex -g
```

也可以下载仓库 ZIP，解压后将 [skills/wechat-cover-designer](skills/wechat-cover-designer) 整个文件夹复制到 `~/.agents/skills/`。如果已有同名目录，请先检查版本和本地修改。

安装完成后，确认文件位于 `~/.agents/skills/wechat-cover-designer/SKILL.md`。打开新的 Codex 对话并输入 `$wechat-cover-designer` 即可调用。

## 从 V1.1 升级

手动安装的 Codex 用户可以在原目录中替换 `SKILL.md`，避免同时保留两个同名 Skill。新对话中，默认流程会先给出三个方案。如果你想沿用 V1.1 的流程，请在请求中加上“直接生成”。

如使用另行提供的 ChatGPT 插件版，请在支持导入插件的环境中使用对应的插件 ZIP。确认新版可用后再停用旧版，避免同名冲突。

## 生成与交付

- 根据主题和读者选择视觉风格，自动决定是否加字。指定了封面文字时，优先使用原文。
- 确认方案后默认生成一张独立封面，推荐尺寸为 1880 × 800 或 940 × 400 像素。
- Skill 不自带图像模型。参考图展示、图像生成及精确裁切取决于运行环境；无工具时应明确说明。

[查看完整的 SKILL.md](skills/wechat-cover-designer/SKILL.md) · [版本记录](CHANGELOG.md)
