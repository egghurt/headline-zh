# Headline-ZH

基于 Ghost 官方开源主题 [Headline](https://github.com/TryGhost/Headline) 改造的中文资讯与媒体出版物主题（支持 Ghost >= 5.0）。去除了外部私有接口依赖，开箱即用。

A Chinese-optimized Ghost theme derived from Ghost's official Headline theme, built for newsrooms, newsletters, and independent media.

---

## 特性 | Features

- **中文字体栈优化**：内置 `PingFang SC` / `Hiragino Sans GB` / `Microsoft YaHei` / `Noto Sans SC` 系统字体回落与清晰排版行距，无需依赖外部字体 CDN。
- **首页快讯时间线（可开关）**：双栏快讯流 + 实时呼吸点指示，后台主题设置中可配置展示开关与标签 Slug（默认 `flash`）。
- **首页结构化内容流**：精选头条（1 主卡片 + 2 侧栏，无置顶文章时自动回落最新文章）、自动 3 栏热门分类专栏、最新文章分页流。
- **快讯单页模板（`custom-flash.hbs`）**：适合短资讯、快讯卡片阅读体验。
- **每日简报模板（`custom-briefing.hbs`）**：报头 + 导语摘要 + 分节排版，适合早报、周报、专题摘要发布。
- **多语言支持**：内置 `zh` / `en` 及上游多语种翻译配置。

---

## 安装 | Installation

1. 下载发布压缩包 `headline-zh.zip`（或本地执行 `npm run zip` 生成到 `dist/headline-zh.zip`）。
2. 登录 Ghost 管理后台 → **Settings → Design & branding → Change theme → Upload theme**，上传压缩包并启用。
3. 在站点导航后台将语言设为 `zh`（Settings → General → Publication language）。

---

## 主题设置 | Design Settings

可在 Ghost 后台 **Design & branding → Theme** 中直接配置：

| 设置项 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `show_flash_timeline` | Boolean | `true` | 是否在首页顶部显示快讯时间线 |
| `flash_tag_slug` | Text | `flash` | 首页快讯时间线抓取的标签 Slug（无对应文章时自动隐藏） |
| `subscribe_heading` | Text | *(空)* | 底部订阅栏主标题（留空则使用默认多语言文案） |
| `subscribe_description` | Text | *(空)* | 底部订阅栏副标题（留空则读取站点简介 `@site.description`） |
| `briefing_kicker` | Text | *(空)* | 「简报模板」报头角标文案（留空则依次读取主标签或站点标题） |

以及上游继承的版式选项：`navigation_layout`、`header_style`、`title_font`、`body_font`、`white_publication_logo_for_transparent_header`、`footer_text`。

---

## 文章模板 | Custom Post Templates

在 Ghost 编辑器右侧 **Post settings → Template** 中选择：

- **Flash**（`custom-flash.hbs`）：卡片式短讯排版，带标签与时间线返回链接。
- **Briefing**（`custom-briefing.hbs`）：适合每日简报 / 资讯汇总的报头与分节排版。
- **Full Feature Image** / **Wide Feature Image**：继承自 Headline 的大图文章版式。

---

## 本地开发 | Development

```bash
npm install
npm run build   # 编译 CSS/JS 到 assets/built/ 并合并多语言文件
npm test        # 使用 gscan 校验 Ghost 主题规范
npm run zip     # 打包可上传主题到 dist/headline-zh.zip
```

---

## 开源协议 | License

基于 Ghost Foundation 官方主题 [Headline](https://github.com/TryGhost/Headline) 按 [MIT License](LICENSE) 开源发布。
