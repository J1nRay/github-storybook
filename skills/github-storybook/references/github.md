# 发布与仓库展示

## Pages 和 Actions

1. 先查远端、目标分支、已有 Pages 来源、自定义域、工作流和仓库发布说明。已有部署优先修改原流程，保留域名与环境保护。检查生成物公开范围，排除私有文档、本机路径和密钥。项目用独立公开快照时从最新公开提交延续历史，核对公开文件清单与差异，禁止直接推送私有历史或顺带推送标签。
2. 对独立 npm 站点可用 [website.yml.tmpl](../assets/website.yml.tmpl) 生成 .github/workflows/website.yml。替换 OWNER/REPO 与两处 BRANCH，调整 Node 版本、包管理器、锁文件、构建命令、输出路径和所有构建输入。示例假定 website/package-lock.json 存在且安装不需要生命周期脚本。构建依赖 README、截图、版本文件等时将它们全部纳入 push.paths，并保留手动触发。检查分支和路径过滤不会令必需检查一直等待。
3. 模板中 Action 提交是已用过的版本。使用前核对官方仓库的发行记录、运行时和权限，按项目惯例固定受支持版本。出现弃用警告时从日志定位具体 Action，包括间接调用。setup-node 只设置构建环境，无法替换 Action 自带运行时。仅上传构建输出，部署任务单独授予 pages: write 与 id-token: write。
4. 本地复现 CI 构建，检查暂存差异、远端是否前移和分支保护。按授权推送或开 PR。启用自动部署时将 Pages 来源设为 GitHub Actions，兼顾已有线上站点切换时机。只在没有对应运行时手动触发，避免重复部署。按目标提交跟踪 build 和 deploy，检查日志、annotations、部署地址、首页内容和真实入口。失败时定位后修复，避免无变化反复重跑。

## About 与 Topics

先读取现有 description、homepage、topics。简介用项目语言说明面向谁、支持的平台和最重要的功能。网站字段用实测可达的正式地址。Topics 用准确的英文小写检索词，覆盖产品类型、格式、平台和主要技术，保留已有相关标签并去重。GitHub Topics 的 PUT 会替换整个列表。仅改获准字段，写后回读。可用 gh api repos/OWNER/REPO 查看仓库信息。

## Social Preview

- 从站点取主题原画、标志、主色和字体。用独立构图突出项目名、关键道具和简短卖点，给边缘留白。页面已有美术可用 HTML/CSS 排版，在字体和图像加载完成后用浏览器截取卡片。新增插画按环境的图像工具要求制作。检查素材使用权，避免个人数据或不宜公开的内容。
- 推荐 1280 × 640，导出 JPEG 或 PNG，保守控制在 1 MB 以内。核对 GitHub 当前上传要求。检查全尺寸、缩略图和中心裁切，多个项目给出并排或纵向预览。成图可独立交付，无需为上传改仓库代码。
- 获准上传时，在对应仓库 Settings → General → Social preview 上传。回读设置或使用下列 GraphQL 查询，替换仓库参数。已有自定义图时还要对比上传前后的 URL 或实际图片。第三方分享缓存可能延迟。

```graphql
query {
  repository(owner: "OWNER", name: "REPO") {
    usesCustomOpenGraphImage
    openGraphImageUrl
  }
}
```
