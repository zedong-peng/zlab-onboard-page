# ZLab Onboarding Page

上海交通大学 **EPCC（新兴并行计算研究中心）· 赵杰茹课题组（ZLab）** 新人入组自助门户（纯静态单页，零构建依赖，支持直接部署到 GitHub Pages 并移交给历届学长维护）。

## 包含内容

- **概览与入组 Checklist**：Day 1 / Week 1 / 选课季三阶段打卡，进度自动保存在浏览器 `localStorage`。
- **导师与实验室地图**：赵杰茹副教授、过敏意教授、组内资源对接人、两栋楼坐标（软件大楼 2 楼工位 / 电院群楼 3 号楼办公室）及 EPCC 教师速览。
- **算力池与 SSH 指南**：本组 4×4090 / 4×U280 红线、EPCC 微信大群 19 卡公共 GPU 端口表，以及纯前端交互式 `~/.ssh/config` 生成器与开户申请模板。
- **选课攻略与学长推荐**：官方选课入口 + `course.sjtu.plus` 选课社区 + 6 条避坑铁律 + 30+ 门计算机学院研课可筛选推荐表。
- **科研日常、培养节点与交大常用网站导航**。

## 安全约定

- 仓库**绝不提交**校园网真实入口 IP、个人微信号、密码、私钥或学号等敏感信息；端口号配合群置顶 IP 在浏览器本地拼接。
- `index.html` 默认带 `<meta name="robots" content="noindex, nofollow">`，方便仅凭链接在组内分享。

## 部署到 GitHub Pages & 交接维护

1. 推送到任意 GitHub 仓库（个人账号或实验室 Organization 均可），例如 `zlab-onboard-page`。
2. 在仓库 `Settings → Pages → Build and deployment` 中选择 **GitHub Actions**（本仓库已自带 `.github/workflows/pages.yml`），推到 `main` 即自动发布到 `https://<owner>.github.io/zlab-onboard-page/`。
3. **日常更新**：所有内容（Checklist、课程列表、算力节点）均集中在 `index.html` 单文件内，直接改对应表格或 JS 数组即可，无需安装 Node / Ruby。
4. **交接给下一届**：在 GitHub 仓库 `Settings → Collaborators` 添加学弟学妹，或直接 `Transfer ownership` 移交整个仓库。
