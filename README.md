# Muse 技能包

向興的 Muse（包子）装过、用过的技能汇总。把这个仓库链接发给你的 Muse，说「帮我把这个仓库里的技能装上」，它就能照着装。

## 本仓库直接带的技能（包子自己总结的）

在 `skills/` 目录下，每个文件夹是一个技能，把文件夹复制到 Muse 的自定义技能目录即可：

- **china-platform-price-checks** — 中国平台比价：京东/拼多多/淘宝的价格和库存按收货地、卖家类型、会员和券的口径核对，判断打折老库存和线下价哪个划算。
- **visual-demo-spaces** — 3D 可视化演示与数字孪生空间：按照片建设备产线 3D 场景，信号/状态驱动、互锁等待、外部信号接口（JS API / postMessage / WebSocket）。
- **persona-scheme-spaces** — 虚拟形象与声音方案空间：多套形象+声音方案上传、命名、切换；克隆声音要配齐约 10 秒录音和对应文字，形象可多图上传。

## 装过的开源技能（去原仓库装，拿最新版）

1. **国内生活技能包（300 条中文玩法目录）** — github.com/jasonbitsmith/muse-skills
   京东保价、12306 候补、支付宝/微信账单分类、快递异常等国内生活场景的现成做法。注意它只是玩法目录，不是直连京东/12306 的接口。

2. **Superpowers（开发方法论）** — github.com/obra/superpowers
   头脑风暴、写计划、TDD、系统化调试、代码审查等 15 个子技能，做软件开发时用。

3. **last30days（近 30 天舆情调研）** — github.com/mvanhorn/last30days-skill
   查最近一个月大家在 Reddit、Hacker News、Polymarket、GitHub 上怎么看某个话题，按真实热度打分。免密钥的源就能用。

4. **女娲 skill（人物思维蒸馏）** — github.com/alchaincyf/nuwa-skill
   把乔布斯、马斯克、芒格、张雪峰这类人的思维方式蒸馏成视角 skill，当思维顾问用，自带 15 个现成视角。

5. **Scrapling（网页抓数据）** — github.com/D4Vinci/Scrapling
   抓网页、提取结构化数据/表格用，装它官方的 agent-skill。

6. **抖音 Open CLI** — 按抖音官方指南装：lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md
   扫码授权后能查自己的作品列表、作品文字和收藏。注意：没有私信和评论回复功能。

7. **voice-clone-tts（克隆声音）** — github.com/x-half/voice-clone-tts
   给一段 3~10 秒参考录音加对应文字，就能克隆那个声音念任意文本。注意生成时参考音频会上传到公开演示服务，只克隆自己有权用的声音。

## 安装方法

把仓库链接（或上面任意一个原仓库链接）发给你的 Muse，说「帮我把这个仓库装成自定义 skill」。装完让它汇报实际版本和实测结果，别只听一句「好了」。
