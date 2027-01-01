# zcx2077

[简体中文](#中文) · [English](#english)

---

## 中文

> Web 风控 / 验证码协议研究，喜欢把“必须跑浏览器”的流程压成纯 Python。

- 关注方向：Imperva reese84（含 Safeway 案例）、Akamai Bot Manager、验证码点选（极验 GeeTest / 网易易盾 / 腾讯验证码：文字点选、图标点选、六宫格）、hCaptcha（Steam 注册 / Steam 申诉 / Stripe）、京东拼图滑块（PC 端 / M 端 m.jd.com）、抖音七神、抖音滑块（App / Web）、TikTok Android 六神（47.7.1）、TikTok 滑块（App / Web）、航空航司爬虫 / 航班数据采集
- 技术偏好：能纯协议就不上浏览器；重协议还原、指纹一致性、稳定性与延迟
- 技术交流：QQ `262076739`（备注 GitHub 即可）· Telegram [bibilabu4399](https://t.me/bibilabu4399)

### 专题仓库

内容按方向拆成 12 个独立仓库，方便按关键词检索；本页作为统一入口。

| 方向 | 仓库 | 你会看到 |
|---|---|---|
| Imperva reese84 | [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python) | 字节码 VM、`p/st/sr/cr/og` 纯 Python 生成、环境指纹对齐、业务 oracle、~2.4s；**Safeway 案例 4/4 单次通过、928KB 真实业务页**、TE token 流 427 vs 427 对拍 |
| Akamai Bot Manager | [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python) | `sensor_data` / `_abck` / `dvc` 纯算、build 轮换、IP 信任度、纯算 ~7ms |
| GeeTest 极验 | [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol) | v4 图标点选 90%、v3 文字点选 13/13、OpenCV 各向异性匹配、`click_w` |
| 网易易盾 | [yidun-captcha-pure-protocol](https://github.com/zcx2077/yidun-captcha-pure-protocol) | 文字点选 type=3、图标点选 type=7（55/56 = 98.2%）、滑块 / 无感、纯 Python 指纹与 validate 封装、三题型自动分流 |
| 腾讯验证码 | [tencent-captcha-pure-protocol](https://github.com/zcx2077/tencent-captcha-pure-protocol) | 图标点选识别 24/24、六宫格语义点选 18/18、文字点选、老版 / 新版滑块纯算、`12` / `51` / `206` 错误码定位 |
| hCaptcha | [hcaptcha-protocol](https://github.com/zcx2077/hcaptcha-protocol) | Steam 注册、Steam 申诉、Stripe 实测可通过；hsw / WASM 补环境、Python 协议层、enterprise 评分与 pass 票据解析 |
| 京东拼图滑块 | [jd-slider-pc-mobile](https://github.com/zcx2077/jd-slider-pc-mobile) | PC 端纯 Python 闭环（首打 25/26 ≈ 96%，单轮 ~1s）、四路掩膜 ZNCC 缺口识别（MAE 0.08px）、拟人轨迹、M 端 m.jd.com 协议与识别、频控与错误码 |
| 抖音七神 | [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python) | `x-gorgon` 8404、`x-helios`、`x-medusa` 端到端纯算，真机逐字节对齐 |
| 抖音滑块 | [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web) | App / Web 双端纯算 + 补环境：BdTuring / rmc-captcha 协议、环境字段对齐、`captchaBody` |
| TikTok 滑块 | [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web) | App OEC / H5 1128 / Web Shop 三路纯算 + 补环境、`captchaBody`、缺口识别、单发 ~1.5–2.2s |
| TikTok 六神（Android App） | [TikTok-App-Signature-Suite-Pure-Python](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python) | Android 47.7.1 / aid=1233、`libmetasec_ov.so` v05.03.04-ov-android、passport 接口六类签名头纯算、pb f7/f8 与 UA 版本锚定、纯 Python 可并发 |
| 航空航司爬虫 | [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler) | 航班时刻 / 动态 / 运价 / 舱位 / 退改签规则；静态页、动态页、公开 API、文件同步；清洗成 Excel / CSV / API / 看板 |

### 常见问题入口

- **reese84**：提交 solution 返回 200 但业务接口 403；缓存解能过、新鲜 `p` 不过；`p` 长度异常；Safeway 的 WebAudio / URL / Permissions / WebAssembly 探针 token 流错位 → [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python)
- **Akamai**：`_abck` 一直是 `-1`；`sensor_data` 解码失败；564 / 576 / 588 / 616；build 轮换 → [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- **GeeTest 极验**：v4 图标点选 NCC 低分 / 拉伸 / `forbidden`；v3 文字点选 `click_w` / 提示字数 2–4 → [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- **网易易盾**：文字点选点位容差 4–8px / 点击顺序 / 轨迹统计；图标点选图例掩膜 / 诱饵 / R² 低；滑块轨迹；无感指纹与 host 不一致；`validate` 业务端不认 → [yidun-captcha-pure-protocol](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- **腾讯验证码**：图标点选网格 / 随机位置 / 淡色图标；文字点选；六宫格语义点选；`errorCode=12` / `51` / `206`；PoW 与 sess 复用 → [tencent-captcha-pure-protocol](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- **hCaptcha**：Steam 注册 / Steam 申诉 / Stripe 过不去；hsw / WASM 补环境；`n` 签名换版本失效；TLS / HTTP2 指纹不一致；enterprise 评分低；拿不到 pass 票据 → [hcaptcha-protocol](https://github.com/zcx2077/hcaptcha-protocol)
- **京东拼图滑块**：PC 端 / M 端 m.jd.com；滑到位仍 `16130` / `16807`；白描边导致缺口偏 8–12px；稀疏轨迹不过；`15103` 频控；PC / M 端信封不通用 → [jd-slider-pc-mobile](https://github.com/zcx2077/jd-slider-pc-mobile)
- **抖音七神**：`x-gorgon` 8404 对不上；`q + cp` 签名；40.8 → 41.6 升级差异；`x-medusa` 对齐 → [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python)
- **抖音滑块**：App / Web 双端均为纯算 + 补环境；`5014` / `VerifyErr` / 环境字段不一致 / 版本差异 → [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web)
- **TikTok 滑块**：App 1233 / H5 1128 / Web Shop；`500 VerifyErr` / `captchaBody` / 缺口偏几像素 / Web `X-Bogus` / 环境字段不一致 → [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web)
- **TikTok Android 六神**：47.7.1 `X-Gorgon` / `X-Argus` 对不上；换版本签名失效；pb f7/f8 与 UA 没同步；`libmetasec_ov.so` v05.03.04；passport 接口签名头取舍 → [TikTok-App-Signature-Suite-Pure-Python](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python)
- **航空航司爬虫**：航班时刻 / 动态 / 运价 / 舱位 / 退改签规则；静态页 / 动态渲染页 / 公开 API / 文件同步；航司国际站 reese84 / Akamai / Cloudflare → [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler)

### 关键词

`reese84` · `Imperva Incapsula` · `Safeway` · `Safeway reese84` · `Akamai Bot Manager` · `_abck` · `sensor_data` · `dvc` · `GeeTest` · `极验` · `图标点选` · `文字点选` · `click_w` · `网易易盾` · `易盾` · `NetEase Yidun` · `Yidun` · `type=3` · `type=7` · `腾讯验证码` · `Tencent Captcha` · `TCaptcha` · `六宫格` · `语义点选` · `点选验证码` · `click captcha` · `hCaptcha` · `hCaptcha Enterprise` · `hsw` · `Steam 注册验证码` · `Steam 申诉` · `Stripe 验证码` · `补环境` · `京东拼图滑块` · `京东滑块` · `JD puzzle slider` · `jcap` · `m.jd.com` · `PC 端` · `M 端` · `缺口识别` · `京东验证码` · `抖音七神` · `x-gorgon` · `x-argus` · `x-helios` · `x-medusa` · `抖音滑块` · `BdTuring` · `rmc-captcha` · `TikTok 滑块` · `OEC captcha` · `captchaBody` · `H5 1128` · `X-Bogus` · `TikTok 六神` · `TikTok 47.7.1` · `TikTok Android 六神` · `X-Gorgon` · `X-Argus` · `X-Ladon` · `libmetasec_ov.so` · `v05.03.04-ov-android` · `passport` · `aid=1233` · `com.zhiliaoapp.musically` · `航空航司爬虫` · `航司爬虫` · `航班数据` · `航班动态` · `运价` · `舱位` · `补环境` · `pure Python` · `reverse engineering` · `环境指纹`

### 更多项目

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

- Focus: Imperva reese84 (including the Safeway case), Akamai Bot Manager, click CAPTCHA (GeeTest / NetEase Yidun / Tencent: word click, icon click, six-grid), hCaptcha (Steam sign-up / Steam appeal / Stripe), JD puzzle slider (PC / M-site m.jd.com), Douyin "Qishen" signing, Douyin slider (App / Web), TikTok Android six-header signing (47.7.1), TikTok slider (App / Web), airline flight data crawler
- Preferences: pure protocol over browser; care about protocol fidelity, fingerprint consistency, stability, and latency
- Technical exchange: QQ `262076739` (just mention GitHub) · Telegram [bibilabu4399](https://t.me/bibilabu4399)

### Topic repositories

Each area lives in its own repository for keyword discoverability; this page is the hub.

| Topic | Repository | What you will find |
|---|---|---|
| Imperva reese84 | [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python) | Bytecode VM, pure-Python `p/st/sr/cr/og`, fingerprint alignment, business oracle, ~2.4s; **Safeway case 4/4 first-attempt pass, 928KB real business page**, TE token stream 427 vs 427 |
| Akamai Bot Manager | [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python) | Pure-Python `sensor_data` / `_abck` / `dvc`, build rotation, IP trust, ~7ms calculation |
| GeeTest | [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol) | v4 icon click 90%, v3 word click 13/13, OpenCV anisotropic matching, click_w |
| NetEase Yidun | [yidun-captcha-pure-protocol](https://github.com/zcx2077/yidun-captcha-pure-protocol) | Word click type=3, icon click type=7 (55/56 = 98.2%), slider / invisible, pure-Python fingerprint and validate wrapping, auto type dispatch |
| Tencent CAPTCHA | [tencent-captcha-pure-protocol](https://github.com/zcx2077/tencent-captcha-pure-protocol) | Icon click recognition 24/24, six-grid semantic click 18/18, word click, legacy / new slider pure calculation, `12` / `51` / `206` diagnosis |
| hCaptcha | [hcaptcha-protocol](https://github.com/zcx2077/hcaptcha-protocol) | Verified on Steam sign-up, Steam appeal, and Stripe; hsw / WASM environment patching, Python protocol layer, enterprise score and pass-ticket parsing |
| JD puzzle slider | [jd-slider-pc-mobile](https://github.com/zcx2077/jd-slider-pc-mobile) | PC pure-Python closed loop (first attempt 25/26 ≈ 96%, ~1s per round), four-route masked ZNCC gap detection (MAE 0.08px), human-like trajectory, M-site m.jd.com protocol & recognition, rate control and error codes |
| Douyin Qishen | [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python) | `x-gorgon` 8404, `x-helios`, `x-medusa` end-to-end pure Python, byte-for-byte device alignment |
| Douyin slider | [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web) | App / Web: pure protocol + environment patching; BdTuring / rmc-captcha, environment fields, captchaBody |
| TikTok slider | [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web) | App OEC / H5 1128 / Web Shop pure protocol + environment patching, captchaBody, gap detection, ~1.5–2.2s single shot |
| TikTok six-header signing (Android App) | [TikTok-App-Signature-Suite-Pure-Python](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python) | Android 47.7.1 / aid=1233, `libmetasec_ov.so` v05.03.04-ov-android, six-header pure-Python signing for `passport` endpoints, pb f7/f8 and UA version anchor, pure Python with concurrency |
| Airline crawler | [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler) | Flight schedules / status / fares / cabins / refund rules; static pages, dynamic pages, public APIs, file sync; cleaned to Excel / CSV / API / dashboard |

### Quick problem index

- **reese84**: solution POST returns 200 but business API returns 403; cached solution passes, fresh `p` fails; abnormal `p` length; Safeway WebAudio / URL / Permissions / WebAssembly probe token-stream misalignment → [reese84-pure-python](https://github.com/zcx2077/reese84-pure-python)
- **Akamai**: `_abck` stays `-1`; `sensor_data` decode fails; 564 / 576 / 588 / 616; build rotation → [akamai-bot-manager-pure-python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- **GeeTest**: v4 icon click low NCC / stretch / `forbidden`; v3 word click `click_w` / 2–4 prompt chars → [geetest-captcha-pure-protocol](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- **NetEase Yidun**: word-click 4–8px tolerance / click order / trajectory stats; icon-click legend mask / decoys / low R²; slider trajectory; invisible fingerprint-host mismatch; `validate` rejected by business endpoint → [yidun-captcha-pure-protocol](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- **Tencent CAPTCHA**: icon-click grid / random positions / pale icons; word click; six-grid semantic click; `errorCode=12` / `51` / `206`; PoW and sess reuse → [tencent-captcha-pure-protocol](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- **hCaptcha**: Steam sign-up / Steam appeal / Stripe failing; hsw / WASM environment patching; `n` signature breaks after version changes; TLS / HTTP2 fingerprint mismatch; low enterprise score; no pass ticket → [hcaptcha-protocol](https://github.com/zcx2077/hcaptcha-protocol)
- **JD puzzle slider**: PC / M-site m.jd.com; right distance but `16130` / `16807`; white outline biases gap by 8–12px; sparse trajectory fails; `15103` rate control; PC / M-site envelopes differ → [jd-slider-pc-mobile](https://github.com/zcx2077/jd-slider-pc-mobile)
- **Douyin Qishen**: `x-gorgon` 8404 mismatch; `q + cp` signing; 40.8 → 41.6 changes; `x-medusa` alignment → [douyin-qishen-pure-python](https://github.com/zcx2077/douyin-qishen-pure-python)
- **Douyin slider**: App / Web pure protocol + environment patching; `5014` / VerifyErr / environment field mismatch / version differences → [douyin-slider-app-web](https://github.com/zcx2077/douyin-slider-app-web)
- **TikTok slider**: App 1233 / H5 1128 / Web Shop; `500 VerifyErr` / `captchaBody` / gap off by a few pixels / Web `X-Bogus` / environment mismatch → [tiktok-slider-app-web](https://github.com/zcx2077/tiktok-slider-app-web)
- **TikTok Android six-header signing**: 47.7.1 `X-Gorgon` / `X-Argus` mismatch; signatures break after switching versions; pb f7/f8 and UA out of sync; `libmetasec_ov.so` v05.03.04; header selection for `passport` endpoints → [TikTok-App-Signature-Suite-Pure-Python](https://github.com/zcx2077/TikTok-App-Signature-Suite-Pure-Python)
- **Airline crawler**: flight schedules / status / fares / cabins / refund rules; static pages / dynamic rendered pages / public APIs / file sync; airline international sites with reese84 / Akamai / Cloudflare → [airline-flight-data-crawler](https://github.com/zcx2077/airline-flight-data-crawler)

### Keywords

`reese84` · `Imperva Incapsula` · `Safeway` · `Safeway reese84` · `Akamai Bot Manager` · `_abck` · `sensor_data` · `dvc` · `GeeTest` · `icon click` · `word click` · `click_w` · `Yidun` · `NetEase Yidun` · `type=3` · `type=7` · `Tencent Captcha` · `TCaptcha` · `six-grid` · `semantic click` · `click captcha` · `hCaptcha` · `hCaptcha Enterprise` · `hsw` · `Steam CAPTCHA` · `Steam appeal` · `Stripe CAPTCHA` · `environment patching` · `JD puzzle slider` · `JD CAPTCHA` · `jcap` · `m.jd.com` · `PC` · `M-site` · `gap detection` · `Douyin Qishen` · `x-gorgon` · `x-argus` · `x-helios` · `x-medusa` · `Douyin slider` · `BdTuring` · `rmc-captcha` · `TikTok slider` · `OEC captcha` · `captchaBody` · `H5 1128` · `X-Bogus` · `TikTok six-header signing` · `TikTok Android` · `TikTok 47.7.1` · `X-Gorgon` · `X-Argus` · `X-Ladon` · `libmetasec_ov.so` · `v05.03.04-ov-android` · `passport` · `aid=1233` · `com.zhiliaoapp.musically` · `airline crawler` · `flight crawler` · `flight data` · `flight status` · `airfare` · `cabin` · `environment patching` · `pure Python` · `reverse engineering` · `fingerprint`

### More repositories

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