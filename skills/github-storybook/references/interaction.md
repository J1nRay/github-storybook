# README 到网站

## 最小联动示例

将示例域名、资源路径、动作和文字换成当前项目内容。仓库内图片用相对路径，跨到网站用实际 Pages 地址或自定义域。未发布时让本地预览把目标重写到本地页面，保留片段。不要把预览地址提交到 README。

```html
[重新点灯](#user-content-lamp-off) · [直接看阅读指南](https://example.org/project/#reading)

<pre><span id="user-content-lamp-off">&emsp;<a href="#user-content-lamp-on"><img width="100%" align="top" src="website/assets/off.svg" alt="点击点亮台灯"></a>&emsp;</span> <span id="user-content-lamp-on">&emsp;<a href="https://example.org/project/#reading"><img width="100%" align="top" src="website/assets/on.svg" alt="灯亮了，打开阅读指南"></a>&emsp;</span></pre>

<details>
<summary>阅读指南</summary>

<!-- tour -->
### [灯下阅读](https://example.org/project/#reading)

灯光落在刚才读到的那一页。

从书架打开上次阅读的书，继续阅读。
<!-- /tour -->

</details>
```

- GitHub 内只依赖链接、图片和可折叠文本。横向分镜让所有 span 处于同一物理行，用片段定位滚动到下一张，图片自带静止时也能读懂的画面。该效果依赖 GitHub 渲染和容器宽度。检查实际锚点前缀与点击结果，失效时改用独立缩略图直达各场景。不要用 README 脚本、外部 CSS 或 SVG 内部按钮承载必要功能。
- 每个选择都要有明确结果。选座可直接链接 #seat-B05，网站读取允许的座位列表并渲染 B05 票根。处理首次加载、hashchange、返回、刷新、未知值和重置。只传公开状态，避免把文件、个人信息或凭据写进 URL。模拟传输等演示不发送真实数据。

## 让文档和站点一起更新

- 用项目已有 Markdown 解析器读取唯一的 tour 标记区，按三级标题链接片段取稳定 ID，正文作为讲解，渲染菜单与场景。已有章节可直接复用。拒绝缺失、重复、空章节和找不到目标的链接。标题改名或顺序调整不应破坏旧链接。只渲染可信仓库内容，转义模板变量，不把 URL 输入当作 HTML。
- 本地预览可额外生成 readme.html 模拟 GitHub 宽度与溢出行为。处理相对图片、下载、文档链接和项目子路径。仅将公开资源复制到独立输出目录。需要离线双击时避免依赖 fetch，画布导出使用内嵌或同源素材，否则给出已启动的本地 HTTP 入口。
- 网站沿用封面角色、色彩和场景道具，提供直接导航、键盘焦点、替代文本和减少动效模式。正文与下载始终可达。

## 验收

1. 对比编辑前工作区，确认原文和用户修改仍在。跑站点构建和既有相关测试。在临时副本改一处章节文字，确认构建结果同步，用故意重复的 ID 验证失败路径。
2. 用桌面和窄屏浏览器从 README 点击至网站，覆盖每个分支、深链刷新、后退、重置和文字入口。检查页面横向溢出、资源错误、控制台和动效关闭状态。有纪念品时实际下载，打开检查非空、字形、尺寸及选择是否对应。
3. 发布后从真实 GitHub 仓库页面重走关键路径，检查 SVG 代理、浅深色可读性和 Pages 子目录。无法实测时明确本地预览的局限。
