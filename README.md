# zcx2077

[简体中文](#中文) · [English](#english)

---

## 中文

> Web 风控 / 验证码协议研究，喜欢把“必须跑浏览器”的流程压成纯 Python。

- 关注方向：Imperva reese84、Akamai Bot Manager、GeeTest（v3 / v4）、抖音七神、抖音滑块（App / Web）、TikTok 滑块（App / Web）、航空航司爬虫 / 航班数据采集
- 技术偏好：能纯协议就不上浏览器；重协议还原、指纹一致性、稳定性与延迟
- 技术交流：QQ `262076739`（备注 GitHub 即可）· Telegram [bibilabu4399](https://t.me/bibilabu4399)

### 专题仓库

内容按方向拆成 7 个独立仓库，方便按关键词检索；本页作为统一入口。

| 方向 | 仓库 | 你会看到 |
|---|---|---|
| Imperva reese84 | [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python) | 字节码 VM、`p/st/sr/cr/og` 纯 Python 生成、环境指纹对齐、业务 oracle、~2.4s |
| Akamai Bot Manager | [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python) | `sensor_data` / `_abck` / `dvc` 纯算、build 轮换、IP 信任度、纯算 ~7ms |
| GeeTest 极验 | [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol) | v4 图标点选 90%、v3 文字点选 13/13、OpenCV 各向异性匹配、click_w |
| 抖音七神 | [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python) | `x-gorgon` 8404、`x-helios`、`x-medusa` 端到端纯算，真机逐字节对齐 |
| 抖音滑块 | [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web) | App / Web 双端纯算 + 补环境：BdTuring / rmc-captcha 协议、环境字段对齐、`captchaBody` |
| TikTok 滑块 | [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web) | App OEC / H5 1128 / Web Shop 三路纯算 + 补环境、`captchaBody`、缺口识别、单发 ~1.5–2.2s |
| 航空航司爬虫 | [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler) | 航班时刻 / 动态 / 运价 / 舱位 / 退改签规则；静态页、动态页、公开 API、文件同步；清洗成 Excel / CSV / API / 看板 |

### 常见问题入口

- **reese84**：提交 solution 返回 200 但业务接口 403；缓存解能过、新鲜 `p` 不过；`p` 长度异常 → [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python)
- **Akamai**：`_abck` 一直是 `-1`；`sensor_data` 解码失败；564 / 576 / 588 / 616；build 轮换 → [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- **GeeTest**：v4 图标点选 NCC 低分 / 拉伸 / `forbidden`；v3 文字点选 `click_w` / 提示字数 2–4 → [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- **抖音七神**：`x-gorgon` 8404 对不上；`q + cp` 签名；40.8 → 41.6 升级差异；`x-medusa` 对齐 → [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python)
- **抖音滑块**：App / Web 双端均为纯算 + 补环境；`5014` / `VerifyErr` / 环境字段不一致 / 版本差异 → [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web)
- **TikTok 滑块**：App 1233 / H5 1128 / Web Shop；`500 VerifyErr` / `captchaBody` / 缺口偏几像素 / Web `X-Bogus` / 环境字段不一致 → [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web)
- **航空航司爬虫**：航班时刻 / 动态 / 运价 / 舱位 / 退改签规则；静态页 / 动态渲染页 / 公开 API / 文件同步；航司国际站 reese84 / Akamai / Cloudflare → [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler)

### 关键词

`reese84` · `Imperva Incapsula` · `Akamai Bot Manager` · `_abck` · `sensor_data` · `dvc` · `GeeTest` · `极验` · `图标点选` · `文字点选` · `click_w` · `抖音七神` · `x-gorgon` · `x-argus` · `x-helios` · `x-medusa` · `抖音滑块` · `BdTuring` · `rmc-captcha` · `TikTok 滑块` · `OEC captcha` · `captchaBody` · `H5 1128` · `X-Bogus` · `航空航司爬虫` · `航司爬虫` · `航班数据` · `航班动态` · `运价` · `舱位` · `补环境` · `pure Python` · `reverse engineering` · `环境指纹`

### 更多项目

- [TikTok App Signature Suite（纯 Python）](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python)
- [抖音 Web 算法 / 滑块 / 点选相关](https://github.com/zcx2077/-DouyinSpider-DouyinAutomation-DouyinVideoBot-DouyinInteractionTool-DouyinLiveDanmuCollector-Do)
- [抖音 3.5.77 滑块逆向](https://github.com/zcx2077/-3.5.77-)
- [抖音协议合集（登录 / 评论 / 弹幕 / 发布等）](https://github.com/zcx2077/-)

### 技术交流

如果你也在做类似方向，欢迎交流思路和踩坑：

- QQ：**262076739**（备注 GitHub 即可）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：协议还原思路、指纹对照方法、识别算法、稳定性 / 并发经验
- 不公开：核心实现代码、密钥、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Web risk-control / CAPTCHA protocol research. I like turning workflows that "require a browser" into pure Python.

- Focus: Imperva reese84, Akamai Bot Manager, GeeTest (v3 / v4), Douyin "Qishen" signing, Douyin slider (App / Web), TikTok slider (App / Web), airline flight data crawler
- Preferences: pure protocol over browser; care about protocol fidelity, fingerprint consistency, stability, and latency
- Technical exchange: QQ `262076739` (just mention GitHub) · Telegram [bibilabu4399](https://t.me/bibilabu4399)

### Topic repositories

Each area lives in its own repository for keyword discoverability; this page is the hub.

| Topic | Repository | What you will find |
|---|---|---|
| Imperva reese84 | [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python) | Bytecode VM, pure-Python `p/st/sr/cr/og`, fingerprint alignment, business oracle, ~2.4s |
| Akamai Bot Manager | [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python) | Pure-Python `sensor_data` / `_abck` / `dvc`, build rotation, IP trust, ~7ms calculation |
| GeeTest | [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol) | v4 icon click 90%, v3 word click 13/13, OpenCV anisotropic matching, click_w |
| Douyin Qishen | [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python) | `x-gorgon` 8404, `x-helios`, `x-medusa` end-to-end pure Python, byte-for-byte device alignment |
| Douyin slider | [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web) | App / Web: pure protocol + environment patching; BdTuring / rmc-captcha, environment fields, captchaBody |
| TikTok slider | [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web) | App OEC / H5 1128 / Web Shop pure protocol + environment patching, captchaBody, gap detection, ~1.5–2.2s single shot |
| Airline crawler | [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler) | Flight schedules / status / fares / cabins / refund rules; static pages, dynamic pages, public APIs, file sync; cleaned to Excel / CSV / API / dashboard |

### Quick problem index

- **reese84**: solution POST returns 200 but business API returns 403; cached solution passes, fresh `p` fails; abnormal `p` length → [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python)
- **Akamai**: `_abck` stays `-1`; `sensor_data` decode fails; 564 / 576 / 588 / 616; build rotation → [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- **GeeTest**: v4 icon click low NCC / stretch / `forbidden`; v3 word click `click_w` / 2–4 prompt chars → [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- **Douyin Qishen**: `x-gorgon` 8404 mismatch; `q + cp` signing; 40.8 → 41.6 changes; `x-medusa` alignment → [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python)
- **Douyin slider**: App / Web pure protocol + environment patching; `5014` / VerifyErr / environment field mismatch / version differences → [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web)
- **TikTok slider**: App 1233 / H5 1128 / Web Shop; `500 VerifyErr` / `captchaBody` / gap off by a few pixels / Web `X-Bogus` / environment mismatch → [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web)
- **Airline crawler**: flight schedules / status / fares / cabins / refund rules; static pages / dynamic rendered pages / public APIs / file sync; airline international sites with reese84 / Akamai / Cloudflare → [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler)

### Keywords

`reese84` · `Imperva Incapsula` · `Akamai Bot Manager` · `_abck` · `sensor_data` · `dvc` · `GeeTest` · `icon click` · `word click` · `click_w` · `Douyin Qishen` · `x-gorgon` · `x-argus` · `x-helios` · `x-medusa` · `Douyin slider` · `BdTuring` · `rmc-captcha` · `TikTok slider` · `OEC captcha` · `captchaBody` · `H5 1128` · `X-Bogus` · `airline crawler` · `flight crawler` · `flight data` · `flight status` · `airfare` · `cabin` · `environment patching` · `pure Python` · `reverse engineering` · `fingerprint`

### More repositories

- [TikTok App Signature Suite (pure Python)](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python)
- [Douyin Web algorithms / slider / click captcha](https://github.com/zcx2077/-DouyinSpider-DouyinAutomation-DouyinVideoBot-DouyinInteractionTool-DouyinLiveDanmuCollector-Do)
- [Douyin 3.5.77 slider reverse engineering](https://github.com/zcx2077/-3.5.77-)
- [Douyin protocol collection (login / comments / danmaku / publish, etc.)](https://github.com/zcx2077/-)

### Technical exchange

If you're working on similar problems, feel free to exchange ideas and pitfalls:

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: protocol restoration approaches, fingerprint comparison methods, recognition algorithms, stability / concurrency experience
- Not shared: core implementation code, keys, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.