# Product

## Register

product

## Users
中国「系统架构设计师」（软考高级）考生。场景：在浏览器（多为手机或桌面）快速找到某类备考资源
（真题 / 教材 / 视频 / 论文）并跳转到外部网盘链接。访问目的明确、停留时间短。

## Product Purpose
把仓库里的资源目录变成一个**可快速浏览、直达文件**的导航页（GitHub Pages）。
成功 = 读者 10 秒内定位到目标分类并点开具体文件，不再点到 404。

## Brand Personality
清晰、朴素、可信。工具型页面，不做营销感。

## Anti-references
- 落地页式大图横幅 / 营销 hero 区（原 cayman 主题的大横幅）
- 任何装饰性动效、渐变文字、卡片堆砌
- 指向目录（会 404）的链接

## Design Principles
- 阅读优先：排版服务中文长文阅读，行宽、行高、对比度先对
- 直达文件：所有链接指向具体文件，目录类入口只指向 GitHub 仓库树
- 结构即导航：标题层级生成目录，读者随时知道自己在哪
- 零构建：只用 GitHub Pages 原生 Jekyll 能力，不引入构建步骤

## Accessibility & Inclusion
- 正文对比度 ≥ 4.5:1（浅色与深色模式均需满足）
- `prefers-color-scheme` 自动深色模式；`prefers-reduced-motion` 下禁用过渡动画
- 纯 HTML/CSS 可用，JS 仅增强（目录、滚动高亮），禁用 JS 不影响阅读
