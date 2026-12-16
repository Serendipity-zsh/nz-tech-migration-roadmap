# 南向 Southbound

澳大利亚与新西兰技术工作者的准备工作台，发布于 [nz.yusenleo.top](https://nz.yusenleo.top)。

## 内容与交互

- 独立国家指南：两国各四条工作、留学及居民路径，附课程预算、伴侣签证、SEEK 搜索入口与 offer 核验清单。
- 雇主雷达：国家、技术关键词、证据类型筛选与本地收藏。NZ 记录列出法律实体、NZBN 和核验快照；AU 区分岗位签证承诺、搬迁支持及历史资质。
- 澳新对比：相同维度并列规则，每行连接对应官方原文。
- 两国生活导航：求职、租房权益、税务、医疗、公共服务及论坛。
- 准备清单：稳定任务 ID、进度统计、按国家筛选、Markdown 导出，兼容旧版清单记录。
- 全站搜索：点击搜索或按 Cmd/Ctrl+K，支持方向键、回车和 Escape。

## 文件

`index.html` 提供静态外壳与首页；`content.js` 管理内容及来源；`app.js` 管理导航和本地交互；`styles.css` 与 `tokens.css` 提供响应式设计。无生产依赖、构建步骤、第三方字体或统计脚本。

保留旧入口 `#nz`、`#au`、`#compare`、`#resources`、`#checklist`，以及 `#job`、`#visa`、`#family` 的兼容映射。国家主题支持 `#nz/english`、`#au/routes` 等直接链接。

## 来源维护

最近政策复核：2026-12-16。关键规则以 INZ、Home Affairs、联邦法规、NZQA、ACS 与相关政府机构为依据。每次更新同时修改来源说明、适用日期和页面核验记录，并区分已生效规则和未来变动。雇主雷达保留 2026-10-22 的证据核验日期。

- 新西兰 [Green List 现行附录](https://opmanual.immigration.govt.nz/content/en/77204.html) 将 Software Engineer 和 Developer Programmer 列为 Tier 1，普通雇员最低 NZD 72.80/小时，按每周 40 小时折合 NZD 151,424/年。数据库管理员及系统管理员最低 NZD 70/小时。
- 新西兰 SMC 的审理优先顺序在 11 月 30 日调整。11 月 23 日起扩大毕业工签资格并开放六个月短期毕业工签。父母居民首轮混合 EOI 选取已结束。2027 年 3 月 8 日起调整部分 Green List 职业。
- 澳洲 2026–27 新提名 CSIT 为 AUD 79,423，SSIT 为 AUD 146,576，另审市场工资。189、190、491 的 [新打分表](https://immi.homeaffairs.gov.au/news-media/archive/article?itemId=1470) 将于 2027 年 7 月 1 日适用，4 月 2 日起可更新新制 EOI 信息。
- 新西兰路线依次为 Tier 1 直居、工程师读 IT 硕士、AEWV 转 SMC、设计师读硕士。澳洲路线覆盖 186 Direct Entry、482 转 186 TRT、189／190／491、IT 或交互设计硕士转 485。澳洲留学路线须按 [500 家属规则](https://immi.homeaffairs.gov.au/visas/getting-a-visa/visa-listing/changes-to-student-visa-application-rules-500-590/family-members)和 [485 家属规则](https://immi.homeaffairs.gov.au/visas/getting-a-visa/visa-listing/changes-to-temporary-graduate-visa-subclass-485-family-member-rules)分别确认两人的签证。

政府名录查询、公司官方声明和历史名录不是同等级的担保证据。具体签约法律实体、认证状态及岗位支持需再次确认。

## 隐私

不发布个人姓名、当前雇主、学校、职业年限、收入、家庭身份等履历资料。清单和公司收藏只保存在访问者浏览器；不向本站服务器发送。托管服务与外部网站各有其隐私规则。

## 验证与发布

`node --check app.js`、`node --check content.js`、`git diff --check` 可运行静态检查。交互验收应覆盖国家主题、旧链接、搜索、筛选、收藏、清单导出、旧版迁移及本地存储不可用的情况；响应式检查覆盖 320、375、414、768 和桌面宽度。

`.github/workflows/pages.yml` 在推送 `main` 后部署。内容和交互已准备好后推送，核实 Actions 发布结果，并验证域名 HTTPS 与实际页面。不要把提交、推送或 Actions 成功单独等同于浏览器验收完成。
