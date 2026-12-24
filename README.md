<p align="center">
  <img src="site/brand/icon.png" width="88" alt="CVEHOT">
</p>

<h1 align="center">CVEHOT</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-176b75?style=flat-square" alt="MIT License"></a>
  <a href="https://github.com/KKKKhazix/AIHOT"><img src="https://img.shields.io/badge/based%20on-AIHOT-f0a93b?style=flat-square" alt="Based on AIHOT"></a>
  <img src="https://img.shields.io/badge/Node.js-24-176b75?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 24">
  <img src="https://img.shields.io/badge/PostgreSQL-17-176b75?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 17">
  <img src="https://img.shields.io/badge/Docker-Compose-176b75?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
</p>

<p align="center">
  盯住每天新出现的漏洞，把同一条漏洞的各家来源归到一个事件，出一份能读的简报。
</p>

<p align="center">
  <b>简体中文</b> · <a href="README.en.md">English</a>
</p>

<br>

## 这是什么

信源是 GitHub 安全公告库、CVE 官方记录、PoC 仓库、开源供应链投毒库和 CISA 在野利用清单。新出现的漏洞和攻击事件被挑出来，写成标题和摘要，按漏洞编号归到一个事件下，再排关注优先级、出日报。

它基于 [AIHOT](https://github.com/KKKKhazix/AIHOT) 修改。AIHOT 是数字生命卡兹克（[@KKKKhazix](https://github.com/KKKKhazix)）写的开源框架，一套自己找热点、自己写日报的引擎，换掉行业就能跑成另一个站。引擎是那套，行业从 AI 换成了漏洞情报。

- 上游仓库：<https://github.com/KKKKhazix/AIHOT>
- 上游线上站：<https://aihot.news>
- 许可证：MIT，版权归原作者「数字生命卡兹克」，见 [LICENSE](LICENSE)
- 品牌：上游 [NOTICE](NOTICE) 写明 AIHOT 的名字和 Logo 不在 MIT 许可范围内，所以这里用了自己的名字和图标

这个站不做资产比对，也不做秒级告警。要告警得另配 OSV-Scanner、Dependabot 这类工具。

## 看一眼

深浅两套主题都有，切换在侧边栏底部（桌面端）和「我的」页（手机端），主题色另有一套色板可选。

<p align="center"><sub>精选：把漏洞通告、PoC 复现、在野利用、供应链分开摆，同一条漏洞的多方来源归在一个事件下。</sub></p>

| 深色 | 浅色 |
| --- | --- |
| ![精选（深色）](docs/assets/shot-home-dark.png) | ![精选（浅色）](docs/assets/shot-home-light.png) |

<p align="center"><sub>漏洞日报：每天一条头条加几条看点，报眼是当天的事数量、来源数和权威源报道数。</sub></p>

| 深色 | 浅色 |
| --- | --- |
| ![漏洞日报（深色）](docs/assets/shot-daily-dark.png) | ![漏洞日报（浅色）](docs/assets/shot-daily-light.png) |

<p align="center"><sub>热点榜：过去 48 小时最该关注的漏洞，按在野利用、公开 PoC、权威源收录和新鲜度打分排序。</sub></p>

| 深色 | 浅色 |
| --- | --- |
| ![热点榜（深色）](docs/assets/shot-hot-dark.png) | ![热点榜（浅色）](docs/assets/shot-hot-light.png) |

## 改了什么

只动行业部分，引擎没改。

- `industry/sources.json` 11 个漏洞信源（GitHub 安全公告、CVE 官方记录、PoC 仓库、供应链投毒、CISA 在野利用清单、Tenable/Fortinet/Cisco/ZDI 公告等），加上 `modules/cve-repo-index/` 每小时推送的新 PoC 仓库，一共 12 个在用
- `industry/taxonomy.ts` 分类按漏洞视角：在野利用、公开 PoC、漏洞通告、供应链投毒、攻击事件
- `industry/topics.json` 主题换成厂商、组件和漏洞类型
- `industry/prompts/` 评分和事实抽取按漏洞视角重写，加了「不得由『高危』推断『在野利用』」这类硬规则
- `industry/selection.ts` 入选门槛按漏洞情报的分布重设
- `site/site.ts` 站名、行业词、首页和关于页文案，报眼多了一项「条在野利用」
- `site/brand/` 换成自己的图标
- `modules/cve-repo-index/` 一件事两用：扫 GitHub 上提到 CVE 的仓库建索引，同时接收新出现的 PoC 仓库作为推送源参与优先级加权，在条目页显示「N 个 PoC 仓库」
- 判断类的那四个步骤（预筛、评分、归组、归组复核）可以交给 [Jev](https://openrouter.ai/~typesafe/jev-latest)，它只回类型化答案和概率、不写文字；没配 key 时仍走默认模型

## 借鉴

`modules/cve-repo-index/` 参考 [unSafe.sh 的 CVE 页](https://unsafe.sh/cve)：它把 GitHub 上提到 CVE 的仓库整批收下来，能回答「某个编号到现在一共有多少个 PoC」。

这个项目原有的机制只看最近几天**新出现**的仓库，没有历史纵深。这个模块现在补的是两部分：
- **历史索引** — 按月切片扫描 GitHub，结果进自己的表 `cve_repos`，按编号查得到一个明确数字，不进精选、归组和日报，零模型调用
- **优先级信号** — 接收新出现的 PoC 仓库作为推送源，参与优先级加权，并在条目页显示该 CVE 的仓库总数

GitHub 搜索单查询最多返回 1000 条，按月切片在繁忙月份一样会截断。所以除了时间切片，还提供 `--lookup <编号> --live`，直接问 GitHub 要单个编号的权威数量。

命令都在容器里跑。

```bash
# 查索引，并实时问 GitHub 拿权威数量
docker compose exec -T worker node scripts/cve-repo-index.ts --lookup CVE-2026-21589 --live

# 只查本地索引：首次出现日期和 star 数（不联网）
docker compose exec -T worker node scripts/cve-repo-index.ts --lookup CVE-2026-21589

# 看覆盖了多少
docker compose exec -T worker node scripts/cve-repo-index.ts --stats

# 背填历史，按月切片逐月查
docker compose exec -T worker node scripts/cve-repo-index.ts --backfill --from-year 2024 --pages 3
```

每小时的新仓库扫描不用管，框架的排程已经挂好了（每小时整点，见 `modules/cve-repo-index/server.ts`）。它扫到的新仓库会同时进索引，所以索引也在跟着长。

## 跑起来

需要 Docker 和 Node.js 24（跑 init-env 要用），另外要有一个 OpenAI 兼容的模型 API Key。

```bash
git clone https://github.com/zseeu1/CVEHOT.git
cd CVEHOT
node scripts/init-env.ts --llm-key <你的模型 API Key>
docker compose up -d --build
```

打开 <http://localhost:3000>，后台在 `/admin`，密码在 `.env` 的 `ADMIN_PASSWORD` 里。

### 配 GITHUB_TOKEN

信源里有走 GitHub 的接口（安全公告库），CVE 仓库索引用的搜索接口未认证时每分钟只给 10 次请求，配个 token 会稳很多，背填 CVE 索引也快。

1. 打开 <https://github.com/settings/tokens/new>
2. Note 随便填，Expiration 选个期限，勾 **`public_repo`**（只需要读公开仓库）
3. 拉到底点 **Generate token**，复制 `ghp_` 开头的那一串
4. 打开项目里的 `.env`，加一行 `GITHUB_TOKEN=ghp_这里贴你复制的那串`
5. 重启：`docker compose up -d`

### 可选：判断步骤走 Jev

流水线里做判断的四个步骤（预筛、评分、归组、归组复核）不生成文字，可以交给 [Jev](https://openrouter.ai/~typesafe/jev-latest)，TypeSafe 的 System One 模型。它一次读完整篇材料，只回几个类型化答案和概率，不写任何文字。

在 `.env` 里加：

```bash
JEV_BASE_URL=https://openrouter.ai/api
JEV_API_KEY=sk-or-v1-...

PREFILTER_MODEL=jev
SCORE_MODEL=jev
```

`GROUP_MODEL` 和 `GROUP_REVIEW_MODEL` 同理。没填 `JEV_API_KEY` 时，这几步照常走默认模型，其余流程不受影响。

> **区域限制**：Jev 按出口地区放行。出口在受限地区的部署会收到 403，四个判断步骤随之停摆，写作类的步骤不受影响。

部署到服务器、配域名和 HTTPS 看 [docs/deploy.md](docs/deploy.md)。

## 文档

引擎的完整文档在上游仓库。这个仓库只留几个用得到的。

| 文档 | 内容 |
|---|---|
| [docs/cve-pack.md](docs/cve-pack.md) | 这个行业包改了什么、信源清单、验证记录 |
| [docs/deploy.md](docs/deploy.md) | Docker、域名和 HTTPS、更新、备份 |
| [docs/selection.md](docs/selection.md) | 一条资料怎么变成精选，门槛怎么校准 |
| [docs/architecture.md](docs/architecture.md) | 三个进程、目录、模块、数据库迁移 |

## 上游

引擎来自 [AIHOT](https://github.com/KKKKhazix/AIHOT)，作者 [@KKKKhazix](https://github.com/KKKKhazix)。引擎本身的问题请提到上游，这个仓库的行业改造由我负责。

同步上游更新，`upstream` 加一次就够。

```bash
git remote add upstream https://github.com/KKKKhazix/AIHOT.git
git fetch upstream && git merge upstream/main
```

## 许可

代码是 [MIT](LICENSE)，版权归原作者「数字生命卡兹克」。这个仓库在上游基础上做了改动，同样是 MIT。

AIHOT 的名字和 Logo 不在许可范围内，见 [NOTICE](NOTICE)。`assets/og-fonts/` 里的字体有自己的许可，也写在 NOTICE 里。
