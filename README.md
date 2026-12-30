# Stash 覆写合集

chi1123x 自用的 Stash 覆写，由馒头（Muse）维护：上游模块转换版 + 自制分流修正，同步上游更新。

## 覆写列表

| 文件 | 说明 | 上游 |
|---|---|---|
| bilibiliEx.stoverride | 哔哩哔哩增强/去广告（19 个开关参数） | nekosayax/bilibiliEx（Egern 版转换，脚本走上游 Surge 版每日更新） |
| 拼多多打卡.stoverride | 百亿补贴每日打卡+消费券点亮（8:00 打卡，6 小时保活） | IBL3ND/module PDD_CheckIn（Egern 版转换，脚本运行时拉取上游） |
| 馒头修正合集.stoverride | 分流误伤修正合集（抖音直连、linux.do 美国、Cloudflare 验证直连、苹果 DNS、广电开屏） | 自制 |
| 分流补齐-各走各的.stoverride | 19 个服务专属策略组 | Ordiluna 规则集（mingforge/ios-rules） |
| Google专属组.stoverride | Google 专属组（守卫油管/Gemini/FCM） | Ordiluna 规则集 |
| 秋风广告规则.stoverride | 秋风广告规则接入（放行微信图片域名） | TG-Twilight/AWAvenue-Ads-Rule |

## 安装

Stash → 覆写 → ＋ → 从 URL 安装，填对应文件的 raw 链接：
`https://raw.githubusercontent.com/chi1123x/stash-overrides/main/<文件名>`

注意覆写顺序：修正合集排在分流补齐与 Google 专属组之前。
