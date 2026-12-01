# website-navigation 项目约定

个人网址导航站（Vite + 原生 ESM，无框架、无测试套件）。改动与验证见 README.md。

## 数据与渲染
- 导航数据唯一来源：`navigation/navigation-data.js`（`NAVIGATION_GROUPS`）。分组顺序 = 数组顺序；条目顺序 = 组内顺序。注释掉的条目用 `//` 保留，不删除。
- 渲染层 `navigation/url.js` 直接读该结构；无其他数据源。
- 用户口中的“工作台”指分组 `工作`。

## 图标
- `icon` 字段支持 SVG sprite 引用（`icon-xxx`，`xlink:href="#icon-xxx"`）或图片 URL（http/https/绝对路径）。
- sprite 由 `navigation/index.html` 加载的外部 iconfont 提供：`https://at.alicdn.com/t/font_1230786_ewprpwrczvj.js` + `https://at.alicdn.com/t/c/font_4380032_ya9rp5m19fb.js`。可用 `icon-*` 名以运行时加载的 sprite 为准；本环境可下载该 JS 离线核对符号 id。
- 已实测存在：`icon-bili`（bilibili）、`icon-gouwuche`、`icon-self-xhs`、`icon-self-xiaohongshu`、`icon-self-XXGL_HZXXB`、`icon-self-openchamber-logo-light`、`icon-self-a-daimakaifadiannao`、`icon-self-weixinwenjian`、`icon-self-iCloudyunpan`、`icon-self-miaoshoulogo`（妙手，font_4380032_ya9rp5m19fb）等。1688 用 `icon-gouwuche`。bilibili 图标名是 `icon-bili`（无 `icon-bilibili`）。
- 千帆用图片 URL 图标（`https://fe-platform.xhscdn.com/platform/104101l031gld7c1b3o067m6e4lrrpno0074v4c7ee3ga8`，image/png，已实测 200 且加载成功）。
- 已知预存问题：`https://lixiaolai.com/icon.svg`（笑来）在本环境 `ERR_CONNECTION_CLOSED`，与本地改动无关。

## 局域网（公网/局域网切换）
- `navigation/lan-config.js` `LAN_ORIGIN_MAP`：key=公网 origin，value=空/纯端口号/完整 origin；按 origin 匹配，**与条目所在分组无关**，移动分组无需改表。外链条目无需配置。
- `localStorage` 键 `website-navigation:lan-mode`，值 `lan`/`wan`。
- 已实测：Chamber `https://chamber.nas.yq59.top:31000`→`http://192.168.31.64:35623`；E450 `https://e450.nas.yq59.top:31000`→`http://192.168.31.13:31010`。

## 验证（本环境已实测）
- `npm run build`（产物 `dist/`，内容 hash 文件名）。
- 运行时冒烟：`npm run preview -- --port 4173` + 无头 Chromium（`/usr/bin/chromium`；playwright 包来自 npx 缓存）核对 `#urlContainer` 渲染、sprite symbol、console 错误、LAN 模式改写。本环境无 GUI 构建工具链要求。
