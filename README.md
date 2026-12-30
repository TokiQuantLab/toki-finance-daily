<p align="center">
  <img src="./toki_finance_daily/assets/logo.png" alt="TokiQuantLab" width="68">
</p>

<h1 align="center">Toki Finance Daily · 财经日报</h1>

<p align="center"><strong>简体中文</strong> · <a href="./README_EN.md" lang="en">English</a></p>

<p align="center"><strong>把当天的财经新闻、经济日历和市场数据整理成一份可追溯的日报</strong></p>

<p align="center">
  <a href="#在线体验">在线体验</a> ·
  <a href="#日报与研究网页">成果展示</a> ·
  <a href="#安装与快速上手">安装与快速上手</a> ·
  <a href="#每日使用">每日使用</a> ·
  <a href="#数据与配置">数据与配置</a> ·
  <a href="#联系作者">联系作者</a> ·
  <a href="#关注-tokiquantlab">关注我</a>
</p>

Toki Finance Daily 是 TokiQuantLab 的开源 **AI 财经日报工作流**，使用 Python 与 Agent Skills，把财经新闻、经济日历和市场技术数据整理成**中文日报长图**与**附来源链接的研究网页**。盘前可以先看长图，再到网页核对事件和出处。

默认观察黄金（XAUUSD）、WTI 原油（USOIL）、比特币（BTCUSD）和纳指 100（NAS100），同时关注会影响市场定价的宏观、政策和经济数据。

<p align="center">
  <a href="./assets/readme-showcase.svg">
    <picture>
      <source media="(max-width: 600px)" srcset="./assets/readme-showcase-mobile.svg">
      <img src="./assets/readme-showcase.svg" alt="财经日报的真实输出示例，包含中文日报长图和研究网页" width="100%">
    </picture>
  </a>
  <br><sub>实际输出示例。同一份日报同时提供长图和研究网页，点击图片可以放大。</sub>
</p>

## 在线体验

直接打开网页版查看已发布的日报、财经日历和四品种技术观察。 [查看在线日报](https://daily.tokiquantlab.com)

## 日报与研究网页

- **日报长图**整理重要新闻、市场解读和近期事件，便于快速阅读或分享。项目生成完整版长图、手机版和封面。
- **研究网页**保留当期采集的新闻、财经日历、技术指标和来源链接。可以筛选条目，按品种查看多周期评级、指标、均线和枢轴点。

例如，长图提到一项美国经济数据时，可以在研究网页打开相应的日历条目，查看公布时间和来源，再对照黄金与纳指 100 的技术数据。

## 安装与快速上手

项目需要 **Python 3.10+**。技术数据采集与图片渲染使用 Playwright Chromium。首次安装可以把下面这段话发给 Codex。

```text
请从 https://github.com/TokiQuantLab/toki-finance-daily 安装 toki-finance-daily。
克隆完整仓库到当前工作目录，已有同一仓库则复用。
创建或复用仓库里的 .venv，安装项目及 poster 可选依赖，并安装 Playwright Chromium。
为 skills/toki-finance-daily 创建符号链接 ~/.agents/skills/toki-finance-daily，已有有效安装则复用。
验证 skills/toki-finance-daily/scripts/daily.py 的 --help 入口，并告诉我仓库与 Skill 的位置。
```

## 每日使用

```text
$toki-finance-daily 请按北京时间生成今天的财经日报
```

Skill 采集资料，由当前 AI 会话整理中文成稿，再按项目版式生成图片和网页。这一流程无需单独配置模型 API 密钥。

- **图片**保存在 `artifacts/live/`，包括 `poster.png`、`poster-mobile.png` 和 `poster-cover.png`。
- **网页**保存在 `artifacts/site/index.html`。生成后项目会启动预览，可以[打开本地研究网页](http://127.0.0.1:8785/)。

也可以在项目目录手动启动预览。

```bash
python3 -m http.server 8785 --bind 127.0.0.1 --directory artifacts/site
```

## 数据与配置

- **技术数据**由普通可见 Chromium 读取，需要可用的桌面会话。四个默认品种分别核对六个周期的综合评级、指标、均线和枢轴点。覆盖不足时保留上一份成功生成的输出。
- **金十数据**的新闻、财经日历与报价需要个人 Token，可通过环境变量 `JIN10_MCP_TOKEN` 配置。 [金十官方接入说明](https://mcp.jin10.com/app/doc.html)
- **调整关注品种**时，让 Codex 同步更新[数据源配置](config/sources.json)、[Skill](skills/toki-finance-daily)和在线观察台的品种设置。

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎扫描下方二维码联系我。

**邮箱** · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab 作者微信二维码，点击查看原图" width="220"></a></p>

## 其他项目

- [TokiQuantLab EA · MT5 交易助手](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — 在 MT5 图表上绘图、分批挂单、锁仓和管理仓位，提供对冲模式模拟账户体验版。
- [Toki Digital Human Studio · 数字人工作室](https://github.com/TokiQuantLab/toki-digital-human) — 把日报解读写成口播稿，复用自己的声音和出镜视频，在本地生成 WAV 配音或 MP4 视频。

## 关注 TokiQuantLab

<p align="center">
  <kbd><a href="https://space.bilibili.com/3747569207347394" title="哔哩哔哩 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/bilibili.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;哔哩哔哩</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.douyin.com/user/MS4wLjABAAAAow_MNvMKcLRH-HYJAa6gq2dOIw-Liuk1AJFRV6nOzZA" title="抖音 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/douyin.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;抖音</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.kuaishou.com/profile/3x9zh9ybd2se929" title="快手 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/kuaishou.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;快手</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.xiaohongshu.com/user/profile/6ac60af20000000013031001" title="小红书 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/xiaohongshu.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;小红书</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://weibo.com/u/9160987478" title="微博 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weibo.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;微博</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.zhihu.com/people/zhicdn9do2q" title="知乎 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/zhihu.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;知乎</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.toutiao.com/c/user/1958695689532571/" title="今日头条 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/toutiao.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;今日头条</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://author.baidu.com/home?app_id=1878384603898302" title="百家号 · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/baijiahao.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;百家号</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weixin-video.jpg" title="视频号 · 打开微信关注码"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/channels.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;视频号</a></kbd>&#8288;&nbsp;&nbsp;&nbsp;&nbsp;&#8288;<kbd><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weixin-official.jpg" title="微信公众号 · 打开微信关注码"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weixin.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;公众号</a></kbd>
</p>

<p align="center">
  <kbd><a href="https://www.youtube.com/channel/UCK9r6sMiiBGEtDs6uxThi6Q/" title="YouTube · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/youtube.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;YouTube</a></kbd> &nbsp;
  <kbd><a href="https://www.tiktok.com/@tokiquantlab" title="TikTok · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/tiktok.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;TikTok</a></kbd> &nbsp;
  <kbd><a href="https://x.com/TokiQuantLab" title="X · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/x.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;X</a></kbd> &nbsp;
  <kbd><a href="https://www.instagram.com/tokiquantlab2/" title="Instagram · @tokiquantlab2"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/instagram.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;Instagram</a></kbd> &nbsp;
  <kbd><a href="https://www.threads.com/@tokiquantlab2" title="Threads · @tokiquantlab2"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/threads.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;Threads</a></kbd> &nbsp;
  <kbd><a href="https://www.facebook.com/tokiquantlab2/" title="Facebook · @tokiquantlab2"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/facebook.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;Facebook</a></kbd> &nbsp;
  <kbd><a href="https://www.linkedin.com/in/tokiquantlab/" title="LinkedIn · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/linkedin.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;LinkedIn</a></kbd> &nbsp;
  <kbd><a href="https://substack.com/@tokiquantlab" title="Substack · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/substack.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;Substack</a></kbd> &nbsp;
  <kbd><a href="https://blog.csdn.net/TokiQuantLab" title="CSDN · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/csdn.svg" alt="" width="18" height="18" align="absmiddle">&nbsp;CSDN</a></kbd>
</p>
