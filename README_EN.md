<p align="center">
  <img src="./toki_finance_daily/assets/logo.png" alt="TokiQuantLab" width="68">
</p>

<h1 align="center">Toki Finance Daily</h1>

<p align="center"><a href="./README.md" lang="zh-CN">简体中文</a> · <strong>English</strong></p>

<p align="center"><strong>Turn financial news, economic events, and market data into a daily brief with source links</strong></p>

<p align="center">
  <a href="#live-edition">Live Edition</a> ·
  <a href="#daily-poster-and-research-site">Sample Output</a> ·
  <a href="#installation-and-quick-start">Quick Start</a> ·
  <a href="#daily-use">Daily Use</a> ·
  <a href="#data-and-settings">Data and Settings</a> ·
  <a href="#contact">Contact</a> ·
  <a href="#follow-tokiquantlab">Follow</a>
</p>

Toki Finance Daily is an open-source **AI market briefing workflow** by TokiQuantLab. Built with Python and Agent Skills, it turns financial news, economic calendars, and market technical data into a **Chinese-language daily infographic** and a **research website with source links**. Read the infographic before a session, then use the website to check the source and context of each event.

The default watchlist covers gold (XAUUSD), WTI crude oil (USOIL), Bitcoin (BTCUSD), and the Nasdaq 100 (NAS100), along with macroeconomic releases and policy developments that can move those markets.

<p align="center">
  <a href="./assets/readme-showcase.svg">
    <picture>
      <source media="(max-width: 600px)" srcset="./assets/readme-showcase-mobile.svg">
      <img src="./assets/readme-showcase.svg" alt="Actual Toki Finance Daily output showing the Chinese-language infographic and research website" width="100%">
    </picture>
  </a>
  <br><sub>Sample output from a published edition. The infographic and research site cover the same brief. Select the image to view it at full size.</sub>
</p>

## Live Edition

Open the live site to view the published brief, economic calendar, and technical data for the four default markets. [Read the live daily](https://daily.tokiquantlab.com)

## Daily Poster and Research Site

- **Daily Infographic** summarizes key news, market analysis, and upcoming events in a format you can scan or share. The workflow outputs a full poster, a mobile version, and a cover image.
- **Research Site** keeps the collected news, calendar entries, technical data, and source links. Filter items or look up a market's multi-timeframe ratings, indicators, moving averages, and pivot levels.

For example, if the infographic mentions a U.S. economic release, open the event on the research site to see its scheduled time and source, then check the technical context for gold and the Nasdaq 100.

## Installation and Quick Start

The project requires **Python 3.10+**. Technical data collection and image rendering use Playwright Chromium. Paste this prompt into Codex to set up the workflow.

```text
Install toki-finance-daily from https://github.com/TokiQuantLab/toki-finance-daily.
Clone the complete repository into the current workspace, or reuse an existing checkout.
Create or reuse the repository's .venv, install the project with the poster extra, and install Playwright Chromium.
Symlink skills/toki-finance-daily to ~/.agents/skills/toki-finance-daily, reusing a valid installation.
Verify the --help entry point of skills/toki-finance-daily/scripts/daily.py and report the repository and Skill locations.
```

## Daily Use

```text
$toki-finance-daily Generate today's financial brief using Beijing time.
```

The Skill collects the source material, uses your current AI session to draft the brief in Chinese, and renders the images and site. This workflow requires no separate model API key.

- **Images** are saved under `artifacts/live/` as `poster.png`, `poster-mobile.png`, and `poster-cover.png`.
- **The site** is saved as `artifacts/site/index.html`. The workflow starts a preview after generating it. [Open the local research site](http://127.0.0.1:8785/)

To start the preview yourself, run this from the repository.

```bash
python3 -m http.server 8785 --bind 127.0.0.1 --directory artifacts/site
```

## Data and Settings

- **Technical Data** is collected through a visible Chromium session and requires a desktop environment. The workflow checks six timeframes for each of the four default markets, covering overall ratings, indicators, moving averages, and pivot levels. If coverage is incomplete, the previous successful output stays in place.
- **Jin10 Data** requires a personal token for news, calendar entries, and quotes. Set it as the `JIN10_MCP_TOKEN` environment variable. [Jin10 setup guide](https://mcp.jin10.com/app/doc.html)
- **Customize the Watchlist** by asking Codex to update the [source configuration](config/sources.json), the [Skill](skills/toki-finance-daily), and the online watchlist settings together.

## Contact

If you’re interested in this project, consider giving it a star. Your support encourages me to keep improving it.

Scan the WeChat QR code below if you’d like to learn more, share feedback, or discuss a collaboration.

**Email** · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)

<p><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/wechat-qr.png" alt="TokiQuantLab WeChat contact QR code, select to view full size" width="220"></a></p>

## Related Projects

- [TokiQuantLab EA](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — An MT5 workspace for charting, batch orders, hedging, and position management, with a demo edition for hedging-mode demo accounts.
- [Toki Digital Human Studio](https://github.com/TokiQuantLab/toki-digital-human) — Reuse your voice and footage to turn a market briefing script into WAV narration or a talking-head video on your own workstation.

## Follow TokiQuantLab

<p align="center">
  <kbd><a href="https://space.bilibili.com/3747569207347394" title="Bilibili · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/bilibili.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Bilibili</a></kbd>&nbsp;
  <kbd><a href="https://www.douyin.com/user/MS4wLjABAAAAow_MNvMKcLRH-HYJAa6gq2dOIw-Liuk1AJFRV6nOzZA" title="Douyin · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/douyin.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Douyin</a></kbd>&nbsp;
  <kbd><a href="https://www.kuaishou.com/profile/3x9zh9ybd2se929" title="Kuaishou · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/kuaishou.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Kuaishou</a></kbd>&nbsp;
  <kbd><a href="https://www.xiaohongshu.com/user/profile/6ac60af20000000013031001" title="Xiaohongshu · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/xiaohongshu.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;RedNote</a></kbd>&nbsp;
  <kbd><a href="https://weibo.com/u/9160987478" title="Weibo · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weibo.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Weibo</a></kbd>&nbsp;
  <kbd><a href="https://www.zhihu.com/people/zhicdn9do2q" title="Zhihu · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/zhihu.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Zhihu</a></kbd>&nbsp;
  <kbd><a href="https://www.toutiao.com/c/user/1958695689532571/" title="Toutiao · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/toutiao.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Toutiao</a></kbd>&nbsp;
  <kbd><a href="https://author.baidu.com/home?app_id=1878384603898302" title="Baijiahao · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/baijiahao.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Baijiahao</a></kbd>&nbsp;
  <kbd><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weixin-video.jpg" title="WeChat Channels · Open QR code to follow on WeChat"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/channels.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;WeChat Channels</a></kbd>&nbsp;
  <kbd><a href="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weixin-official.jpg" title="WeChat Official Account · Open QR code to follow on WeChat"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/weixin.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;WeChat</a></kbd>
</p>

<p align="center">
  <kbd><a href="https://www.youtube.com/channel/UCK9r6sMiiBGEtDs6uxThi6Q/" title="YouTube · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/youtube.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;YouTube</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.tiktok.com/@tokiquantlab" title="TikTok · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/tiktok.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;TikTok</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://x.com/TokiQuantLab" title="X · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/x.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;X</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.instagram.com/tokiquantlab2/" title="Instagram · @tokiquantlab2"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/instagram.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Instagram</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.threads.com/@tokiquantlab2" title="Threads · @tokiquantlab2"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/threads.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Threads</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.facebook.com/tokiquantlab2/" title="Facebook · @tokiquantlab2"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/facebook.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Facebook</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://www.linkedin.com/in/tokiquantlab/" title="LinkedIn · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/linkedin.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;LinkedIn</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://substack.com/@tokiquantlab" title="Substack · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/substack.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;Substack</a></kbd> &nbsp;&nbsp;
  <kbd><a href="https://blog.csdn.net/TokiQuantLab" title="CSDN · TokiQuantLab"><img src="https://raw.githubusercontent.com/TokiQuantLab/TokiQuantLab/main/assets/social/csdn.svg" alt="" width="17" height="17" align="absmiddle">&nbsp;CSDN</a></kbd>
</p>
