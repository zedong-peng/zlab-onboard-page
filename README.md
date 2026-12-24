# ZLab Onboarding Page

上海交通大学 **EPCC（新兴并行计算研究中心）· 赵杰茹课题组（ZLab）** 新人入组自助门户（纯静态单页，零构建依赖，支持直接部署到 GitHub Pages 并移交给后来的同学维护）。

## 包含内容

一篇单页指南，样式沿用个人主页的暖纸色排版，但全部内联在 `index.html` 里，不加载任何外部字体、CSS 或脚本（校园网下也不会被 CDN 卡住）。七节：

1. **人与地点**：赵杰茹老师、过敏意老师、学生工位。
2. **算力**：本组 4×4090（含 `/home` 与 `/hdata` 的分工、共享 HF 缓存用法）/ 4×U280 / 闲置主机的注意事项，EPCC 公共 GPU 池端口表。
3. **连接服务器**：VPN、`ssh-keygen`、开户方式（本组找张弛，4090 也可找陈文昊；EPCC 公共池找徐奥，附 `crypt-sha512` 密码哈希与个人信息及公钥）、`ssh -p`。
4. **AI 工具**：ZLab 中转站、梯子、T3 Code（附一段换模型的短视频 `t3code-models.mp4` 和它的封面帧 `t3code-models.jpg`）、CC Switch、组会 PPT 模板（附 PDF 预览）。
5. **投稿**：投稿前、Camera Ready 前都先问赵老师（要加基金号）。
6. **选课**：学术英语免修；课程表来自彭则栋 2024 年爬选课社区得到的统计（评分、签到、考试、备注），全部放在一个折叠表格里。
7. **常用网站**：选课社区、交大 LaTeX、正版软件、交大 VI、水源社区、传承·交大。

## 安全约定

- 仓库**绝不提交**校园网真实入口 IP、个人微信号、密码、私钥或学号等敏感信息；端口号公开，IP 只在群置顶。
- `index.html` 默认带 `<meta name="robots" content="noindex, nofollow">`，方便仅凭链接在组内分享。

## 部署到 GitHub Pages & 交接维护

1. 推送到任意 GitHub 仓库（个人账号或实验室 Organization 均可），例如 `zlab-onboard-page`。
2. 在仓库 `Settings → Pages → Build and deployment` 中选择 **GitHub Actions**（本仓库已自带 `.github/workflows/pages.yml`），推到 `main` 即自动发布到 `https://<owner>.github.io/zlab-onboard-page/`。如果 owner 的主页仓库绑了自定义域名，项目页面也会跟着走那个域名：目前地址是 `https://zedongpeng.com/zlab-onboard-page/`，该域名过期时需把仓库转到实验室组织。
3. **日常更新**：所有内容都是 `index.html` 里的普通 HTML（课程、端口都是表格行），直接改即可，无需安装 Node / Ruby。`slides-template.pdf` 是 [zedong-html-slides](https://github.com/zedong-peng/zedong-skill/tree/main/zedong-html-slides) 里 `assets/deck.html` 用浏览器打印成的 PDF（页面尺寸 1600×900），模板更新后重新打印一份覆盖即可。
4. **交接给下一届**：在 GitHub 仓库 `Settings → Collaborators` 添加学弟学妹，或直接 `Transfer ownership` 移交整个仓库。
