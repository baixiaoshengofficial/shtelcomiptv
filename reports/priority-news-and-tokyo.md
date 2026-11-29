# 三立新闻与日本三家地面台实测（2026-11-29）

11 月 28–29 日测试了 92 个不同地址，台湾 69、澳门 16、日本 7。本轮新增 4 路。主列表共 270 条，其中公网 150 条，4K 24 条。

## 通过验证的线路

| 地区 | 频道 | 实测画面 | 连续音视频样本 |
| --- | --- | --- | ---: |
| 台湾 | 三立新闻台 | 1280×720 | 60.00 秒 |
| 日本 | 日本电视台 NTV | 960×540 | 45.07 秒 |
| 日本 | TBS 电视台 | 960×540 | 45.16 秒 |
| 日本 | 东京电视台 | 960×540 | 45.17 秒 |

- **三立新闻台**在 `tw_cn2->twl` 和 `tw_cdt->twl` 上取流。隔离实例和软路由同名节点使用同一台湾出口 IP。11 月 28 日节目画面显示当日投票新闻，次日再次核对节目。11 月 29 日 `tw_cn2->twl` 的一次样本出现过视频 0.467 秒和音频 0.352 秒的时间戳间隔。该线路重试连续解码 60.03 秒无跳段，第三条台湾线路 `tw_sh->ix2>twl` 也通过 60 秒的连续测试。[三立官方直播入口](https://www.setn.com/VLive.aspx)
- **日本三路**在 `jp_iijv6` 和 `jp_cn2->iij` 分别连续解码约 45 秒，入选样本的相邻解码时间戳间隔均在 250 毫秒以内。11 月 29 日样本分别核对了日视《メシドラ》、TBS《週刊さんまとマツコ》和东京电视台《開運！なんでも鑑定団》的当日节目。中转 HLS 要求播放请求携带原网页的 Referer，列表已用 `#EXTVLCOPT:http-referrer` 配置，并经 VLC 3.0.21 实测。播放器需要支持此选项，或在频道的 HTTP 请求设置里填入对应 Referer。[日视节目页](https://www.ntv.co.jp/meshidora/) · [TBS 当日节目](https://www.tbs.co.jp/tv/20261129_C748.html) · [东京电视台节目表](https://www.tv-tokyo.co.jp/timetable/)

## 未收录

- **TVBS 新闻**有一路可解码，但画面是 2025 年的内容。**东森新闻**的固定候选未取到节目。两台有各自的官方网页播放入口。[TVBS 新闻网](https://news.tvbs.com.tw/about-us) · [东森新闻直播页](https://news.ebc.net.tw/video)
- **澳门莲花、澳亚卫视**没有通过固定源验证。现有节点里没有澳门出口，固定候选仅用香港节点初筛。莲花卫视官网使用短期签名的播放器入口。[澳门莲花卫视](https://www.lotustv.mo/) · [澳门有线频道表](https://www.macaucabletv.com/channels)
- **NHK 教育台**的固定候选无法下载媒体。NHK ONE 提供教育台同播。[NHK ONE 服务公告](https://prtimes.jp/main/html/rd/p/000000007.000160617.html)

## Clash

`TwMandatory.list` 新增三立新闻台的单一 IPv4 地址规则，作用范围为该 IP 的所有端口。日本三路的固定入口和分片各在同一主机，三个精确域名已加入 `JpMandatory.list`。软路由更新订阅并重载后应用新增规则。[路由验证](https://github.com/baixiaoshengofficial/rules/blob/main/reports/iptv-validation.md)
