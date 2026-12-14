# App 去广告模块镜像

来源为各原作者仓库，保留署名；每 15 天比对上游 hash，有变化才更新。
合集 `all-in-one.sgmodule` 只含每 App 首选模块；备选/通用模块单独装，勿与合集叠加同 App。
装脚本类模块需开启 MITM、信任证书，装后清缓存或重装 App。

| App | 文件 | 类型 | 合集 | 来源 |
|---|---|---|---|---|
| 哔哩哔哩 | bilibili.sgmodule | MITM+脚本(BoxJS) | 是 | https://github.com/BiliUniverse/ADBlock/releases/latest/download/BiliBili.ADBlock.sgmodule |
| 哔哩哔哩备选 | bilibili-app2smile.sgmodule | MITM+脚本 | 否 | https://raw.githubusercontent.com/app2smile/rules/master/module/bilibili.sgmodule |
| 哔哩哔哩增强备选 | bilibili-helper.sgmodule | MITM+脚本+规则 | 否 | https://raw.githubusercontent.com/Maasea/sgmodule/master/Bilibili.Helper.sgmodule |
| YouTube | youtube-enhance.sgmodule | MITM+脚本 | 是 | https://raw.githubusercontent.com/Maasea/sgmodule/master/YouTube.Enhance.sgmodule |
| YouTube备选 | youtube-app2smile.sgmodule | MITM+脚本 | 否 | https://raw.githubusercontent.com/app2smile/rules/master/module/youtube.sgmodule |
| Spotify | spotify.sgmodule | MITM+脚本 | 是 | https://raw.githubusercontent.com/app2smile/rules/master/module/spotify.module |
| 网易云音乐 | netease-music.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partW/NetEaseCloudMusic.sgmodule |
| QQ音乐 | qqmusic.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partQ/QQMusic.sgmodule |
| 酷狗概念版 | kugou.sgmodule | 纯规则 | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partK/KuGouMusic.sgmodule |
| 淘宝 | taobao.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/ForestofTime/Surge/main/Module/TaobaoAds.sgmodule |
| 京东 | jd.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/Hey-sayiwanna/Surge-Modules/main/JDPure.sgmodule |
| 拼多多 | pdd.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/Hey-sayiwanna/Surge-Modules/main/PDDPure.sgmodule |
| 美团 | meituan.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/ForestofTime/Surge/main/Module/MeituanAds.sgmodule |
| 美团外卖 | meituan-waimai.sgmodule | MITM+Rewrite | 否 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partM/Meituan-MeituanWaimai.sgmodule |
| 闲鱼 | goofish.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/ForestofTime/Surge/main/Module/GoofishAds.sgmodule |
| 1688 | alibaba1688.sgmodule | MITM+脚本 | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partA/Alibaba.sgmodule |
| 微信小程序 | wechat-miniprograms.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/Repcz/Tool/X/Surge/Module/Kelee/WexinMiniPrograms_Remove_ads.sgmodule |
| 微信公众号 | wechat-official.sgmodule | MITM+Rewrite+规则 | 是 | https://raw.githubusercontent.com/Repcz/Tool/X/Surge/Module/Kelee/Weixin_Official_Accounts_remove_ads.sgmodule |
| 小红书 | xiaohongshu.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/ForestofTime/Surge/main/Module/XHS.sgmodule |
| 微博 | weibo.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/Hey-sayiwanna/Surge-Modules/main/WeiboPure.sgmodule |
| 百度贴吧 | tieba.sgmodule | MITM+脚本+规则 | 是 | https://raw.githubusercontent.com/app2smile/rules/master/module/tieba.sgmodule |
| 酷安 | coolapk.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/Repcz/Tool/X/Surge/Module/Kelee/CoolApk_remove_ads.sgmodule |
| X | twitter.sgmodule | 纯规则 | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partT/Twitter.sgmodule |
| Reddit | reddit.sgmodule | MITM+JQ无脚本 | 是 | https://raw.githubusercontent.com/QingRex/LoonKissSurge/refs/heads/main/Surge/Official/Reddit%20%E5%8E%BB%E5%B9%BF%E5%91%8A.sgmodule |
| Reddit备选 | reddit-fmz200.sgmodule | MITM+脚本 | 否 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partR/Reddit.sgmodule |
| 知乎 | zhihu.sgmodule | MITM+脚本 | 是 | https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/script/zheye/zheye.sgmodule |
| 爱阅记 | aiyue.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partA/AiYueShuXiang.sgmodule |
| 起点读书 | qidian.sgmodule | MITM+脚本 | 是 | https://raw.githubusercontent.com/ForestofTime/Surge/main/Module/Qidian_Ad2.sgmodule |
| 番茄小说 | fanqie.sgmodule | MITM+Rewrite+规则 | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partF/FanQieNovel.sgmodule |
| 菠萝包轻小说 | boluobao.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partB/BoLuoBaoLightNovel.sgmodule |
| 彩云天气Pro | caiyun.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partC/CaiYunWeather.sgmodule |
| 高德地图 | amap.sgmodule | MITM+脚本(Beta) | 是 | https://raw.githubusercontent.com/QingRex/LoonKissSurge/refs/heads/main/Surge/Beta/%E9%AB%98%E5%BE%B7%E5%9C%B0%E5%9B%BE%E5%8E%BB%E5%B9%BF%E5%91%8A.beta.sgmodule |
| 饿了么/淘宝闪购 | eleme.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partE/Eleme.sgmodule |
| 网易大神 | netease-dashen.sgmodule | MITM+Rewrite | 是 | https://raw.githubusercontent.com/fmz200/wool_scripts/main/Surge/module/split/partW/NetEaseDashen.sgmodule |
| 通用广告Rewrite | advertising-general.sgmodule | MITM+Rewrite | 否 | https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rewrite/Surge/Advertising/Advertising.sgmodule |
