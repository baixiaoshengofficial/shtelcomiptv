# 公网频道连续播放替换

2026-11-30 替换 32 条线路。主播放列表共 271 条，其中公网 151 条。筛查 201 个候选，对 146 个候选进行了连续取流测试。入选线路均在对应地区出口连续取流超过 1 分钟，完整解码并核对时间戳与缓冲。其中 25 条在家庭设备的默认路径复测通过。

## 台湾主频默认路径

家庭软路由的 Nikki 1.26.2 使用 TCP Redirect，目标端口设置为「常用端口」。台视、中视、华视、民视、公视的现源使用 IPv4 字面地址及 TCP 8112–8116，三立新闻使用 TCP 3022。这些端口不在该预设内，默认路径会在连接进入 Mihomo 前绕过透明代理。
显式 HTTP 代理将同一请求交给 Mihomo，连接记录显示命中台湾组的 IP 规则。台视、民视、公视在该路径均取得过 90 秒连续播放样本。[Nikki 1.26.2 端口定义](https://github.com/nikkinikki-org/OpenWrt-nikki/blob/v1.26.2/luci-app-nikki/htdocs/luci-static/resources/view/nikki/proxy.js)

## 实际出口

本次默认路径捕获到 107 个已登记的入口或媒体主机，均命中预期策略。地区组当前选中的节点另行取样。

| 策略组 | 采样节点 | 采样时的出口归属 |
| --- | --- | --- |
| 香港 | `hk_cn2->bgp` | 香港 |
| 台湾 | `tw_hktencent->twl` | 香港 |
| 日本 | `jp_cn2->jporacle` | 日本 |
| 韩国 | `kr_oracle` | 韩国 |
| 美国 | `us_megabox` | 美国 |

台湾组的规则匹配正常，当前节点的出口地理归属为香港。两个额外 twl 对照得到相同结果。台湾源已按用户指定的台湾分组重新验收。[台湾复测](taiwan-policy-retest.md)新的美国域名经已确认的美国节点 us_lax 测试。家庭默认路径复测通过的美国候选使用软路由当前美国组。

| 频道 | 地区 | 实测节点 | 连续样本 | 分辨率 |
| --- | --- | --- | ---: | --- |
| 港台电视33 | 香港 | `hk_cn2->bgp`（家庭默认） | 65.001 秒 | 1280×720 |
| NHK WORLD-JAPAN | 日本 | `jp_cn2->jporacle`（隔离测试） | 65.160 秒 | 1920×1080 |
| GSTV 日本珠宝 | 日本 | `jp_cn2->jporacle`（家庭默认） | 65.165 秒 | 1280×720 |
| QVC 日本 | 日本 | `jp_cn2->jporacle`（家庭默认） | 65.033 秒 | 1920×1080 |
| 日本时代剧 TV | 日本 | `jp_cn2->jporacle`（家庭默认） | 65.106 秒 | 1280×720 |
| Business Premium 日本 | 日本 | `jp_cn2->jporacle`（家庭默认） | 65.126 秒 | 1280×720 |
| 围棋将棋 Light | 日本 | `jp_cn2->jporacle`（家庭默认） | 65.110 秒 | 1280×720 |
| 观旅日本 | 日本 | `jp_cn2->jporacle`（家庭默认） | 65.133 秒 | 1280×720 |
| NBC News NOW | 美国 | `us_lax`（隔离测试） | 65.100 秒 | 1280×720 |
| PBS KIDS | 美国 | `us_megabox`（家庭默认） | 65.165 秒 | 1280×720 |
| Create TV（MPT） | 美国 | `us_megabox`（家庭默认） | 65.038 秒 | 1280×720 |
| Newsmax2 | 美国 | `us_megabox`（家庭默认） | 65.098 秒 | 1280×720 |
| FOX Weather | 美国 | `us_lax`（隔离测试） | 65.098 秒 | 1280×720 |
| LiveNOW from FOX | 美国 | `us_lax`（隔离测试） | 65.133 秒 | 1280×720 |
| Scripps News | 美国 | `us_lax`（隔离测试） | 65.066 秒 | 1280×720 |
| Documentary+ | 美国 | `us_lax`（隔离测试） | 65.098 秒 | 1920×1080 |
| PBS Nature | 美国 | `us_megabox`（家庭默认） | 65.065 秒 | 1280×720 |
| PBS Travel | 美国 | `us_megabox`（家庭默认） | 65.060 秒 | 1280×720 |
| PBS Antiques Roadshow | 美国 | `us_megabox`（家庭默认） | 65.134 秒 | 1280×720 |
| PBS Retro | 美国 | `us_megabox`（家庭默认） | 65.098 秒 | 1280×720 |
| CBS News 24/7 | 美国 | `us_megabox`（家庭默认） | 65.098 秒 | 1280×720 |
| WeatherNation 美国气象 | 美国 | `us_lax`（隔离测试） | 65.050 秒 | 1280×720 |
| ABC News Live | 美国 | `us_megabox`（家庭默认） | 65.198 秒 | 1280×720 |
| Reuters 60 | 美国 | `us_megabox`（家庭默认） | 65.098 秒 | 1280×720 |
| BBC News 美国版 | 美国 | `us_megabox`（家庭默认） | 65.165 秒 | 1280×720 |
| AccuWeather NOW | 美国 | `us_megabox`（家庭默认） | 65.106 秒 | 1280×720 |
| OAN Plus | 美国 | `us_megabox`（家庭默认） | 65.098 秒 | 1280×720 |
| ABC 20/20 | 美国 | `us_megabox`（家庭默认） | 65.165 秒 | 1280×720 |
| History & Warfare | 美国 | `us_megabox`（家庭默认） | 65.098 秒 | 1280×720 |
| RTHK第三台 | 香港 | `hk_cn2->bgp`（家庭默认） | 65.024 秒 | 音频 |
| RTHK第四台 | 香港 | `hk_cn2->bgp`（家庭默认） | 65.024 秒 | 音频 |
| RTHK普通话台 | 香港 | `hk_cn2->bgp`（家庭默认） | 65.024 秒 | 音频 |

同频道候选在出现卡顿、身份不明或家庭默认路径复测失败时暂未收录。SBS 本台没有通过验收的替代源。播放列表分组与软路由现有分组沿用原样。[候选源目录](https://github.com/iptv-org/iptv/tree/master/streams) · [地区分流验证](https://github.com/baixiaoshengofficial/rules/blob/main/reports/iptv-validation.md)
