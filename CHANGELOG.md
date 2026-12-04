# CHANGELOG

## 2026-12-04
- chore: bump version to 0.5.0
- feat(desktop): 下线梭子蟹（suoxie.codes）相关功能——移除每日签到/抽奖福利、梭子蟹余额展示及其令牌抓取/续期、对应通知阈值；旧配置中的 suoxie provider 与气泡项自动归一到 DeepSeek
- 初始化 CHANGELOG（agent，从 git log 生成）

## 2026-11-17

- chore: bump version to 0.4.3 (f622f87)
- feat(desktop): 支持隐藏鲸鱼小窗到托盘 (c8b7d02)

## 2026-11-12

- chore: bump version to 0.4.2-c (1e9bc00)
- fix(pricing): 今日已用改用平台 cost 接口，并更新 DeepSeek 价目 (c8171c4)

## 2026-11-11

- fix(build): MSI 不支持非数字预发布号，改为只产出 NSIS 包 (16ec8a4)
- chore: bump version to 0.4.2-b (67c86bc)
- fix: 凭据有效性改为真实接口自检，避免误判与误开登录窗 (f955272)

## 2026-11-04

- chore: bump version to 0.4.1 (76cd3f2)
- chore: 右键菜单项文案改为「设置」 (0310432)
- feat: 设置页可勾选点击轮换的供应商 (0effe0f)
- chore: bump version to 0.4.0 (f43abbf)

## 2026-10-30

- fix: 报错动画不再被点击回应顶掉 (88a3db9)
- fix: 擦掉左上角那半段豆包水印（水印会换角），素材全量重做 (be8ae60)

## 2026-10-29

- feat: 素材升到 960x540（完整上游管线重做）+ 点击回应播完整段 (cb9aff5)
- feat: 气泡让位角色、余额档位口径、睡姿定格第 155 帧 (e0af364)
- feat: 视频外观放大角色、单击回应、余额档位动画，并修换片段闪烁 (a2731dd)
- feat: 新增 dsh-pet 视频外观并设为默认 (c008be1)

## 2026-10-28

- fix: 梭子蟹请求超时放宽到 30s，连接阶段上限也提到 30s (e8913d2)
- feat: 接口调用日志（profile/api.log，上限 10MB） (700ef75)
- feat: 单击改成原始挤压弹动，不再播 joy 精灵 (b471893)
- fix: 拖拽加死区，单击不再先闪一下 drag 姿势 (b0c2e0c)
- feat: 单击播放 joy 反应；error 动画只播一轮后回 idle (741739a)
- fix: manifest 未就绪时不要强制入睡，避免开机后一直 sleep (3110384)
- feat: 随机作息（每小时 5 次）+ 点击唤醒 + 勿扰模式 (8cc21c1)
- fix: 补 drag 兜底帧数据，切换外观时不要移动撑大的菜单窗 (13191c2)
- feat: 15 个精灵全部启用，按作息表自动轮转并支持走路移窗 (c2cb54c)
- fix: 修正精灵图帧位移的百分比算错导致整帧跑出画面 (3d80474)
- fix: 按 manifest playback 语义播放精灵图，修掉常态闪烁 (85a5ba4)
- feat: 新增 dsh 大肥鱼外观并作为默认，保留原素材与音效 (32a6701)

## 2026-10-27

- fix(updater): pass download events through channel (ca8e94e)
- Merge shared browser credential refresh (009b5e8)
- fix(desktop): refresh shared browser credentials (0e7d7e0)

## 2026-09-04

- chore: bump version to 0.3.0 (#11) (0deffd0)
- feat(desktop): 梭子蟹每日福利自动化（凑调用+签到+抽奖+补签） (#10) (0f778e7)
- fix: 自动更新传 onEvent 回调 id 而非函数（0.1.3/0.2.0 更新器失效） (f8f74c5)

## 2026-09-03

- chore: bump version to 0.2.0 (7b86d90)
- feat(desktop): 右键原生菜单 + 梭子蟹中转站支持 + 调试浏览器附加抓取 (#9) (f437ada)
- feat(desktop): 在线更新（updater 插件 + GitHub Releases 签名源） (#8) (01a94e9)

## 2026-09-02

- fix(bundle): NSIS 语言用官方名 SimpChinese，CI 的 NSIS 3.11 无 ChineseSimplified.nlf (fadc105)
- chore: bump version to 0.1.2 (05ab3f0)
- feat(widget): 透明空白区点击穿透 (#7) (0cb3e4a)

## 2026-08-23

- chore: bump version to 0.1.1 (7f837ec)
- fix(widget): 百炼气泡点击排除额度段，保留高峰/空闲碎碎念；鲸语模式只播按下声 (c065a68)
- chore: 忽略 .codegraph 索引，清理 voice_backup 临时备份 (0a056ea)
- feat(voice): 全部朗读音改用百炼 VC 复刻音色 + 逐条语调定制 (c81e920)
- test(pricing): 修正周末低谷价测试（review 反馈） (55bbee4)
- feat(pricing): 周末全天低谷价（2026-08-23 起新的峰谷政策） (e770f76)
- feat(desktop): 百炼 TTS 语音配音与鲸语音效 (9a19406)
- chore: 全面去 DSH 化，命名统一为 DeepWhaleDesktop (5f19791)
- feat(desktop): 余额/花费通知（DeepSeek 金额 + 百炼百分比阈值） (#6) (e8fe2b1)
- chore: 移除已废弃的 DSH 浏览器插件与 npm 发布流程 (#5) (943c248)

## 2026-08-22

- docs: 更新桌面版 README（多供应商/百炼 TokenPlan/本地记账） (#4) (6a0cd87)
- feat(desktop): 多供应商余额展示（DeepSeek + 百炼 TokenPlan）+ 本地记账升级 (#3) (540b1c3)
- chore(ci): 新增 tag 触发的桌面版打包发布 workflow (#2) (8de1b0f)
- feat(desktop): Tauri v2 桌面版余额鲸鱼 (#1) (5a33eba)

## 2026-08-21

- Merge pull request #7 from under-the-ocean/fix/npm-oidc-upgrade (e18577d)
- fix: 升级 npm 以支持 Trusted Publishing (OIDC) (1a91990)
- Merge pull request #6 from under-the-ocean/feat/npm-publish-on-push (7b07cae)
- feat: push 触发自动发布 npm（替代外部轮询） (1559272)

## 2026-08-20

- fix: 补回顶层常量/函数（soundSetFromUrl、BALANCE_URL、PRICING、isPeakTime、JSON_HEADERS 等） (ef9fdd3)
- v0.2.0: 今日已用双模式、峰谷定价、随机台词、音效与菜单 (306e660)

