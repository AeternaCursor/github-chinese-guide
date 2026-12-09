# GitHub 网页汉化傻瓜式教程

> 让 GitHub 的菜单、按钮、提示自动变成中文的完整安装指南（Edge / Chrome 通用）

适用系统：Windows 为主，macOS / Linux 流程一致。

## 能实现什么

装好后，GitHub 网页的**界面元素**会自动变成中文，例如：

- Issues → 议题
- Pull requests → 拉取请求
- Dashboard → 仪表板
- Top repositories → 置顶仓库
- 时间显示 → 「4小时前」「2天前」

注意：README 正文、代码、commit 信息、讨论内容**保持原文**——脚本只翻译界面固定元素，不翻译动态内容。

## 整体思路（就 3 件事）

1. 装一个「用户脚本管理器」浏览器扩展
2. 打开扩展的「允许用户脚本」开关（**最容易漏的一步！**）
3. 安装 GitHub 汉化脚本

全程约 5 分钟。

---

## 第 1 步：安装脚本管理器（二选一）

任选其一即可，**不要同时装多个**（功能重叠，可能互相干扰）：

| 浏览器 | 扩展 | 安装地址 |
|---|---|---|
| Edge | Tampermonkey（篡改猴） | [Edge 应用商店](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepetoaloiklapi) |
| Edge | Violentmonkey（暴力猴） | [Edge 应用商店](https://microsoftedge.microsoft.com/addons/detail/violentmonkey/eeagobfjdenkkddmbclomhiblgggliao) |
| Chrome | Tampermonkey（篡改猴） | [Chrome 应用商店](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) |
| Chrome | Violentmonkey（暴力猴） | [Chrome 应用商店](https://chromewebstore.google.com/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag) |

操作：点开对应链接 → 点「获取」/「添加至 Chrome」→ 确认安装。

---

## 第 2 步：开启「允许用户脚本」⚠️ 最关键、最容易被忽略

新版浏览器（Manifest V3 时代）出于安全考虑，**默认禁止脚本管理器向网页注入脚本**。
不开这个开关，脚本装了也完全不生效——这是大部分人「装了没反应」的原因。

**Edge 操作：**

1. 地址栏输入 `edge://extensions` 回车
2. 找到刚装的脚本管理器（Tampermonkey / Violentmonkey），进入它的详情页
3. 打开「**允许用户脚本**」开关
4. 页面会提示「此扩展能运行未经评审的代码，可能有风险」——确认开启（脚本管理器是知名开源扩展，正常使用没问题）

**Chrome 操作：**

1. 地址栏输入 `chrome://extensions` 回车
2. 先打开页面右上角的「**开发者模式**」总开关
3. 进入脚本管理器详情页，打开「**允许用户脚本**」开关

> 补充：如果用的是 Tampermonkey 官方版，它一般会主动引导你完成这一步；跟着提示走即可。

---

## 第 3 步：安装汉化脚本

点下面任意一个链接，浏览器会自动弹出脚本管理器的确认页，点「**安装**」（已装过则显示「重新安装」）即可。

三个源内容相同，按你的网络情况选：

| 安装源 | 特点 | 链接 |
|---|---|---|
| 南大镜像源（**国内推荐**） | 教育网直连，无需代理 | [main(nju.edu).user.js](https://mirror.nju.edu.cn/github-chinese/main%28nju.edu%29.user.js) |
| GreasyFork 稳定版 | 国内一般可直连 | [GitHub 中文化插件.user.js](https://greasyfork.org/scripts/435208-github-%E4%B8%AD%E6%96%87%E5%8C%96%E6%8F%92%E4%BB%B6/code/GitHub%20%E4%B8%AD%E6%96%87%E5%8C%96%E6%8F%92%E4%BB%B6.user.js) |
| GitHub 官方源（开发版） | 需要代理 / 网络良好 | [main.user.js](https://github.com/maboloshi/github-chinese/raw/gh-pages/main.user.js) |

> 提示：如果某个源点开后报「Failed to fetch / 无法连接」，换下一个源再试即可。

---

## 第 4 步：刷新 GitHub 验证

1. 打开 [github.com](https://github.com)
2. 按 `F5` 刷新页面（**安装前就打开的旧标签页，必须刷新一次才生效**）
3. 看到导航栏变成「议题」「拉取请求」「星标」等中文 —— 成功 ✅

---

## 常见问题（FAQ）

### Q1：装完了还是英文，怎么办？

按顺序检查 3 点：

1. 「允许用户脚本」开关开了吗？→ 回看[第 2 步](#第-2-步开启允许用户脚本-️-最关键最容易被忽略)
2. 旧标签页刷新了吗？→ 按 `F5`
3. 脚本词库加载失败（GitHub 直连源常见）→ 换[南大镜像源](https://mirror.nju.edu.cn/github-chinese/main%28nju.edu%29.user.js)重装

### Q2：GitHub 本身都打不开 / 一直超时？

这是网络问题，和脚本无关。先解决 GitHub 的访问（代理、加速等），能打开页面后再做本教程。

### Q3：哪些内容不会被翻译？

README 等文档正文、源代码、commit 提交信息、Issue/PR 里的讨论内容。汉化只覆盖界面固定文案。

### Q4：想临时关闭怎么办？

点浏览器工具栏的脚本管理器图标 → 找到「GitHub 中文化插件」→ 一键停用/启用。不用卸载。

### Q5：脚本怎么更新？

词库每周自动更新。镜像源版本更新频率略低于 GitHub 源，介意的话在脚本管理器里手动「检查更新」即可。

### Q6：换电脑 / 重装浏览器后要重做吗？

要。重新走一遍第 1～3 步。**尤其记得第 2 步的开关**——新环境里它默认是关闭的。

---

## 卸载方法

脚本管理器面板 → 找到「GitHub 中文化插件」→ 删除。
（可选：顺手卸载脚本管理器扩展本身。）

---

## 版权与致谢

- 本仓库只是一份**原创安装指引**，不包含、也不分发任何汉化脚本的代码或词库内容
- 汉化功能来自开源项目 [maboloshi/github-chinese](https://github.com/maboloshi/github-chinese)（GPL-3.0 许可；作者「沙漠之子」，原作者「楼教主」），谨致谢意
- 文中各安装源、扩展商店页面内容归其权利人所有
- 本教程文本以 [MIT](./LICENSE) 许可发布，转载请注明出处
