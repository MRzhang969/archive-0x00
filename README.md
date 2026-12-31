# ARCHIVE // 数字档案室

零构建的纯静态归档站。没有打包、没有框架、没有构建命令，文件放上去就能跑。

在线：https://archive-0x00.pages.dev

## 目录结构

```
index.html          首页，也是全站唯一的页面（文章靠前端读取数据渲染）
archive-data.js     全部文章内容，只需维护其中的 items 数组
guestbook-data.js   留言区的预置条目
editor.html         可视化编辑器，写完导出条目
mail.html           邮件回复模板，复制后贴进邮箱
_headers            Cloudflare Pages 的缓存规则
assets/
  fonts/            Noto Serif SC 子集，页面正文字体
  docs/             技术文档配图
  logs/             生活随笔配图
  rip/              项目废案配图
  og-cover.jpg      社交分享封面 1200×1200
```

配图按分区各放一个目录，图片路径写相对路径，例如 `assets/logs/xxx.jpg`。图片和 `archive-data.js` 必须**先传图、后传数据**，顺序反了会先出现破图，得再传一次才好。

## 三个分区

| type | 分区名 | 徽章 | 筛选标签 |
|---|---|---|---|
| `doc` | 技术文档 | `[DOC]` | DOCS |
| `rip` | 项目废案 | `[RIP]` | GRAVEYARD |
| `log` | 生活随笔 | `[LOG]` | NOTES |

## 新增一篇

1. 打开 `editor.html`，选分区、填标题、日期、标签
2. 正文用「可视化编辑」或「代码编辑」，右侧实时预览
3. 填完导出，把生成的条目粘进 `archive-data.js` 的 `items` 数组
4. 有配图就先传 `assets/<分区>/`，确认图片地址能打开，再覆盖 `archive-data.js`

字段含义写在 `archive-data.js` 顶部的 `_字段说明` 里，改数据前先看那段。正文语法是极简的：空行分段、`##` 小标题、`>` 引用、```` ``` ```` 代码块、`` ` `` 行内代码、`**` 加粗。

配图的 `caption` 有固定格式：`前缀 // 序号 · 简短说明`，前缀按分区取 FIG / RIP / NOTE，序号单篇内两位补零递增，说明 4~10 字不加句号。

## 部署

托管在 Cloudflare Pages，仓库 `MRzhang969/archive-0x00` 的 `main` 分支。直接覆盖式上传，不需要构建命令。

- **首页文件名必须是 `index.html`**。本地可以按版本叫 `index1.5.html`，但上传时要改名，Cloudflare 只认这个首页名
- 所有依赖文件必须和 `index.html` 同层，`assets/` 目录整体上传，缺一张字体整个页面字体会掉档
- Cloudflare Pages 对不存在的路径会**回退到首页**，返回 200 而不是 404。判断文件在不在，不能只看状态码，要对字节数

## 缓存

`_headers` 里的规则**按目录写死，彼此不重叠**。Cloudflare 会把同一路径命中的多条规则**合并**而不是覆盖，`max-age` 在响应头里会拼成 `max-age=31536000, ..., max-age=604800` 这样一串，浏览器取最后一个，等于短的那个生效。所以别加 `/assets/*` 这种通配规则去和 `/assets/fonts/*` 叠加。

现有规则：

- `/assets/fonts/*` — 一年，immutable
- `/assets/logs/*`、`/assets/docs/*`、`/assets/rip/*` — 七天
- `/assets/og-cover.jpg` — 一年，immutable

`index.html` 和 `archive-data.js` 走 Pages 默认的 `max-age=0, must-revalidate`，改完立刻生效，不用手动刷缓存。**换图请换文件名**，同名覆盖会因为缓存看不出变化。

## 两个附属页面

- `editor.html` — 只在本地用，页尾 `REMINISCE // MUSE · 编辑器` 是入口。顶栏的「信号回执 [MSG]」跳到邮件模板
- `mail.html` — 回信模板，写完后点复制按钮整段拷进邮箱

## 已知限制

`pages.dev` 是公共子域，微信内置浏览器对整个域做了拦截，点开链接会提示「已停止访问该网页」。这不是站点内容的问题，申诉也没有用。分享时让对方**长按复制链接、粘贴到浏览器打开**；iOS Safari、Chrome、桌面端都正常。

## 社交分享

`index.html` 头部有 og 标签。微信读的是 `<title>` 而不是 `og:title`，所以这两个要写成一样的短标题，保证在卡片里一行放得下；`og:description` 两行封顶、每行约 11 字，超过就被截断，长文案放 `meta name="description"`。

封面用 JPEG，不要用索引色（调色板）PNG —— 微信的抓图解析解不出来，卡片上会留一个破图占位。
