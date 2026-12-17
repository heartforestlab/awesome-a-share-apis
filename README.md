<div align="center">

<h1>🇨🇳 Awesome A-Share APIs</h1>

<p><b>一份持续更新的 A 股（沪深京）公开数据接口清单 —— 实时行情、K线、资金流、涨停池、龙虎榜、财报、板块，按场景分类，免登录、能直接跑、附可复制请求示例。</b></p>

<p>
<a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
<a href="#-api-清单"><img src="https://img.shields.io/badge/APIs-40%2B-green.svg" alt="APIs" /></a>
<a href="#-如何贡献"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
<a href="https://github.com/heartforestlab/awesome-a-share-apis/stargazers"><img src="https://img.shields.io/github/stars/heartforestlab/awesome-a-share-apis?style=social" alt="Stars" /></a>
</p>

<p>⭐ 如果这个仓库帮到了你，点个 <b>Star</b> 就是对我最大的鼓励 —— 让更多人发现它。</p>

</div>

---

## 📑 目录

- [为什么有这个仓库](#-为什么有这个仓库)
- [收录标准](#-收录标准)
- [API 清单](#-api-清单)
  - [📈 实时行情与快照](#-实时行情与快照)
  - [🕯️ K线与分时](#️-k线与分时)
  - [💰 资金流](#-资金流)
  - [🔥 情绪与榜单](#-情绪与榜单)
  - [🏢 财报与基本面](#-财报与基本面)
  - [🧩 板块与概念](#-板块与概念)
  - [📊 聚合数据工具](#-聚合数据工具)
  - [⚖️ 官方与持牌渠道](#️-官方与持牌渠道)
- [⚠️ 使用须知](#️-使用须知)
- [🤝 如何贡献](#-如何贡献)
- [☕ 请我喝咖啡](#-请我喝咖啡)
- [📄 License](#-license)

---

## 🤔 为什么有这个仓库

A 股公开数据的接口资料散落在各处的博客和 GitHub 仓库里，很多已经年久失修：域名换了、参数变了、字段编号对不上了。

这个仓库的目标很简单：**只收录当下真正能用、尽量免登录、有公开访问途径的 A 股接口**，并且：

- ✅ 按数据类型分类，找起来快
- ✅ 标注鉴权方式、编码、限频与数据口径
- ✅ 每个接口配一条可直接复制的请求示例
- ✅ 明确画出「公开接口」与「官方/持牌渠道」的边界，避免踩合规红线

适合用于：个人项目、毕设、量化学习、数据可视化、Hackathon。

> 姊妹仓库：[Awesome Free APIs](https://github.com/heartforestlab/awesome-free-apis) —— 天气、翻译、开发工具等通用免费 API 清单。

---

## ✅ 收录标准

| 标准 | 说明 |
| --- | --- |
| 公开可访问 | 网页 / App 前端使用的公开异步接口，或免费开源库 |
| 门槛低 | 优先收录免登录 / 免 Key 的接口 |
| 附请求示例 | 至少一条可直接复制运行的 `curl` 示例 |
| 标注清楚 | 鉴权、编码、单位、限频、字段口径都写明白 |

> 标注说明：`🟢 免鉴权` = 直接调用即可（可能需要 UA / Referer）；`🟡 需 Cookie/Token` = 需先获取匿名 cookie 或注册 token；`🔵 开源库` = 可 `pip install` 的封装库；`🏛️ 官方/持牌` = 官方渠道或商业授权数据源。

>
> ⚠️ **重要**：除「官方与持牌渠道」一节外，本文收录的均为**平台前端公开接口，非官方开放 API，无 SLA**，可能随时变更、限频或失效。仅供个人学习与技术研究，**不构成投资建议**。

---

## 📦 API 清单

### 📈 实时行情与快照

| 接口 | 说明 | 鉴权 | 编码 / 限频 / 口径 |
| --- | --- | --- | --- |
| [腾讯财经快照](https://gu.qq.com/) | 沪深京个股实时价、五档盘口、市盈率、市值、涨跌停价，支持批量 | 🟢 免鉴权 | **GBK**，`~` 分隔文本，建议间隔 ≥100ms |
| [新浪财经快照](https://finance.sina.com.cn/) | 实时价、五档、成交量额，支持批量 | 🟢 免鉴权 | **GBK**，需 `Referer: https://finance.sina.com.cn`，无 PE/PB |
| [东方财富实时快照](https://quote.eastmoney.com/) | 个股快照（`f43` 现价）或列表（`f2` 现价），字段编号两套不可混用 | 🟢 免鉴权 | UTF-8 JSON，按源 IP 限流，突发会临时封禁 |
| [东方财富批量报价](https://quote.eastmoney.com/) | `ulist.np/get` 按 secids 批量取报价 | 🟢 免鉴权 | 字段体系同 clist |
| [网易财经快照](https://quotes.money.163.com/) | JSONP 五档快照，`percent` 为小数形式 | 🟢 免鉴权 | UTF-8 JSONP，实时接口稳定性一般 |
| [雪球实时行情](https://xueqiu.com/) | 单股 / 批量报价，估值字段丰富 | 🟡 需 Cookie | 需先访问首页取匿名 `xq_a_token`，建议间隔 ≥300ms |

```bash
# 腾讯：贵州茅台快照（GBK 解码后按 ~ 分割，索引 1=名称 3=现价 32=涨跌幅）
curl -s -A "Mozilla/5.0" "https://qt.gtimg.cn/q=sh600519" | iconv -f GBK -t UTF-8

# 新浪：批量快照（必须带 Referer）
curl -s -A "Mozilla/5.0" -H "Referer: https://finance.sina.com.cn" \
  "https://hq.sinajs.cn/list=sh600519,sz000001"

# 东财：个股快照（fltt=2 必传，否则价格放大 100 倍）
curl -s -A "Mozilla/5.0" -H "Referer: https://quote.eastmoney.com/" \
  "https://push2.eastmoney.com/api/qt/stock/get?secid=1.600519&fields=f43,f44,f45,f46,f47,f48,f57,f58,f60,f170&fltt=2&invt=2"
```

> `secid` 规则：`1.` = 沪市/科创/沪指，`0.` = 深市/创业板/深指/北交所，`116.` = 港股，`105.` = 美股。

### 🕯️ K线与分时

| 接口 | 说明 | 鉴权 | 编码 / 限频 / 口径 |
| --- | --- | --- | --- |
| [东方财富 K线](https://quote.eastmoney.com/) | 日/周/月/分钟线，支持不复权/前复权/后复权 | 🟢 免鉴权 | **必传 `ut`**，否则 `rc:102`；量=手，额=元 |
| [腾讯财经 K线](https://gu.qq.com/) | 日/周/月线（复权），字段名是 `qfqday` 不是 `dayqfq` | 🟢 免鉴权 | UTF-8 JSON，量=手 |
| [新浪财经 K线](https://finance.sina.com.cn/) | 历史日线 / 分钟线，`datalen ≤ 1023` | 🟢 免鉴权 | 返回值为**字符串**，量=**股** |
| [网易财经历史 CSV](https://quotes.money.163.com/) | 唯一提供整段历史 CSV 下载，可回溯上市首日 | 🟢 免鉴权 | **GBK CSV**，仅不复权，无分钟级 |
| [同花顺 K线](http://stockpage.10jqka.com.cn/) | 日/周/月/分钟线，窗口固定不可翻页 | 🟢 免鉴权 | 需 `Referer` + Cookie 伪装，**限频极严**（≥1s 间隔） |
| [雪球 K线](https://xueqiu.com/) | day/week/month/1-60m，带 PE/PB/市值指标 | 🟡 需 Cookie | `begin` 为**毫秒**时间戳，`count=-100` 表示向历史取 |

```bash
# 东财：贵州茅台日前复权 K 线（ut 必传，字段顺序 = 日期,开,收,高,低,量(手),额(元),振幅,涨跌幅,涨跌额,换手率）
curl -s -A "Mozilla/5.0" -H "Referer: https://quote.eastmoney.com/" \
  "https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=1.600519&ut=fa5fd1943c7b386f172d6893dbfba10b&klt=101&fqt=1&lmt=5&end=20500101&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61"

# 腾讯：前复权日线（klt 用 day/week/month，末尾 qfq/hfq/空）
curl -s -A "Mozilla/5.0" \
  "https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=sh600519,day,,,5,qfq"

# 新浪：日线（scale=240 日 / 1200 周 / 5/15/30/60 分钟，量为股）
curl -s -A "Mozilla/5.0" -H "Referer: https://finance.sina.com.cn" \
  "https://money.finance.sina.com.cn/quotes_service/api/json_v2.php/CN_MarketData.getKLineData?symbol=sh600519&scale=240&ma=no&datalen=10"
```

### 💰 资金流

| 接口 | 说明 | 鉴权 | 编码 / 限频 / 口径 |
| --- | --- | --- | --- |
| [东方财富资金流（日线）](https://data.eastmoney.com/) | 近 N 日主力/超大/大/中/小单净流入与占比 | 🟢 免鉴权 | 单位元，量级口径与新浪不同不可直接比较 |
| [东方财富资金流（分钟）](https://quote.eastmoney.com/) | 日内每分钟累计净流入 | 🟢 免鉴权 | `klt=1` |
| [腾讯资金流](https://gu.qq.com/) | `ff_` 前缀，文本格式的主力/散户流入流出 | 🟢 免鉴权 | GBK 文本 |
| [新浪资金流](https://vip.stock.finance.sina.com.cn/) | 逐日净流入，口径 = 超大单 + 大单 | 🟢 免鉴权 | 分级阈值与东财不同 |
| [雪球资金流](https://xueqiu.com/) | 当日分钟 / 逐日 / 八档分布 / 大宗 / 两融 | 🟡 需 Cookie | `flow`/`history`/`assort`/`blocktrans`/`margin` |

```bash
# 东财：近 5 日资金流（lmt 条数，klt=101 日线）
curl -s -A "Mozilla/5.0" -H "Referer: https://data.eastmoney.com/" \
  "https://push2his.eastmoney.com/api/qt/stock/fflow/daykline/get?lmt=5&klt=101&secid=1.600519&fields1=f1,f2,f3,f7&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61,f62,f63,f64,f65"

# 腾讯：实时资金流
curl -s -A "Mozilla/5.0" "https://qt.gtimg.cn/q=ff_sh600519" | iconv -f GBK -t UTF-8
```

### 🔥 情绪与榜单

| 接口 | 说明 | 鉴权 | 编码 / 限频 / 口径 |
| --- | --- | --- | --- |
| [东财涨停池](https://quote.eastmoney.com/) | 涨停 / 炸板 / 跌停 / 强势 / 次新 / 昨涨停六类池，含连板数与封单资金 | 🟢 免鉴权 | `date=YYYYMMDD`，`sort` 必传否则 `rc:102`，价格 ×1000 |
| [同花顺人气榜](https://dq.10jqka.com.cn/) | 个股人气排名、标签、人气亮点 | 🟢 免鉴权 | 需 `Referer`，JSONP 需剥壳 |
| [东财人气榜](https://emappdata.eastmoney.com/) | 前 100 名及排名变动 | 🟢 免鉴权 | UTF-8 JSON |
| [东财龙虎榜](https://data.eastmoney.com/) | 龙虎榜明细、买卖席位 | 🟢 免鉴权 | `datacenter-web`，`reportName` 参数 |
| [同花顺涨停原因](https://data.10jqka.com.cn/) | 涨停题材原因、封板时间 | 🟢 免鉴权 | 需 `Referer` + Cookie |

```bash
# 东财：当日涨停池（注意 p 现价需除以 1000；日期用当天）
curl -s -A "Mozilla/5.0" -H "Referer: https://quote.eastmoney.com/" \
  "https://push2ex.eastmoney.com/getTopicZTPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&date=20261217&sort=fbt%3Aasc&Pageindex=0&pagesize=20"

# 东财：龙虎榜明细（reportName 固定，filter 按日期/代码筛选）
curl -s -A "Mozilla/5.0" -H "Referer: https://data.eastmoney.com/" \
  "https://datacenter-web.eastmoney.com/api/data/v1/get?reportName=RPT_DAILYBILLBOARD_DETAILS&columns=ALL&filter=(TRADE_DATE%3D%272026-12-17%27)&pageNumber=1&pageSize=20&source=WEB&client=WEB"
```

### 🏢 财报与基本面

| 接口 | 说明 | 鉴权 | 编码 / 限频 / 口径 |
| --- | --- | --- | --- |
| [东财数据中心](https://data.eastmoney.com/) | 业绩报表、资产负债表、利润表、现金流量表、分红、股东户数 | 🟢 免鉴权 | `reportName` + `filter`，旧报表名已批量失效 |
| [东财 F10](https://emweb.securities.eastmoney.com/) | 公司概况、核心题材、财务报表 | 🟢 免鉴权 | 代码需 `SH600519` 大写前缀，部分强制 gzip |
| [雪球财报](https://xueqiu.com/) | 三大表 + 财务指标 + 主营业务，多期 | 🟡 需 Cookie | `finance/{cn|hk|us}/{income|balance|cash_flow|indicator|business}.json` |
| [同花顺 F10](http://basic.10jqka.com.cn/) | 每股收益、净利润、ROE 等文本摘要 | 🟢 免鉴权 | 文本/HTML 需解析 |
| [腾讯个股摘要](https://gu.qq.com/) | 精简财务与主营构成 | 🟢 免鉴权 | 无历史三张报表 |

```bash
# 东财：业绩报表（columns=ALL 返回全部字段）
curl -s -A "Mozilla/5.0" -H "Referer: https://data.eastmoney.com/" \
  "https://datacenter-web.eastmoney.com/api/data/v1/get?reportName=RPT_LICO_FN_CPD&columns=ALL&filter=(REPORTDATE%3D%272026-09-30%27)&pageNumber=1&pageSize=10&source=WEB&client=WEB"
```

### 🧩 板块与概念

| 接口 | 说明 | 鉴权 | 编码 / 限频 / 口径 |
| --- | --- | --- | --- |
| [东财板块列表](https://quote.eastmoney.com/) | 行业 / 概念 / 地域板块快照与涨跌排名 | 🟢 免鉴权 | `fs=m:90+t:2`（行业）、`t:3`（概念） |
| [东财板块资金流](https://data.eastmoney.com/) | 板块主力净流入排行 | 🟢 免鉴权 | `clist/get` + `fs` 表达式 |
| [腾讯板块排行](https://gu.qq.com/) | 行业 / 概念板块涨跌排行 | 🟢 免鉴权 | `getRank` / `getBoardRankList` |
| [百度股市通板块资金流](https://gushitong.baidu.com/) | 行业 162 + 概念 779 + 地域 31 个板块 | 🟢 免鉴权（**反爬严**） | 需 `Accept`/`Origin`/`Referer`，仅带 UA 常 403 |

```bash
# 东财：行业板块快照（fs 表达式：行业 m:90+t:2，概念 m:90+t:3）
curl -s -A "Mozilla/5.0" -H "Referer: https://quote.eastmoney.com/" \
  "https://push2.eastmoney.com/api/qt/clist/get?pn=1&pz=10&po=1&np=1&fltt=2&invt=2&fid=f3&fs=m:90+t:2&fields=f2,f3,f12,f14,f62,f184"
```

### 📊 聚合数据工具

> 这类是**封装库 / 托管服务**，不是单一平台接口。优点是覆盖广、调用统一，缺点是上游改版会传导、不宜作生产唯一源。

| 工具 | 说明 | 鉴权 | 备注 |
| --- | --- | --- | --- |
| [AkShare](https://akshare.akfamily.xyz/) | 150+ 接口，聚合东财/新浪/同花顺/百度等：`stock_zh_a_spot_em` 快照、`stock_zh_a_hist` 日线、`stock_lhb_detail_em` 龙虎榜 | 🔵 开源库 | `pip install akshare`，免注册免 token；非官方透传，接口可能失效 |
| [Tushare Pro](https://tushare.pro/) | 标准化程度高：`daily`、`adj_factor`、`daily_basic`、三大表、`top_list` 龙虎榜、`stk_mins` 分钟 | 🟡 需注册 | **积分制**：财报/龙虎榜约 2000 积分，分钟/机构明细约 5000 积分，有频率限制 |
| [BaoStock](http://www.baostock.com/) | 免费 A 股历史日线（含换手）、股票列表、季频财务，含退市股 | 🔵 开源库 | `pip install baostock`，`bs.login()`；偏历史，实时性弱 |
| [stock-api-hub](https://github.com/heartforestlab/stock-api-hub) | 本人另一开源项目：统一封装东财/腾讯/新浪/网易/同花顺/雪球，屏蔽字段差异并自动降级 | 🔵 开源库 | 与本文是姊妹项目，想要「一套模型调多家源」可看它 |

### ⚖️ 官方与持牌渠道

> 商用 / 实盘 / 高频请使用以下渠道。本仓库其余接口均非官方开放 API，无授权关系。

| 渠道 | 说明 | 获取方式 |
| --- | --- | --- |
| [巨潮资讯网](http://www.cninfo.com.cn/) | 上市公司**法定披露公告原文**，权威性最高 | 网页检索下载；社区工具可批量归档 PDF |
| [上交所](https://www.sse.com.cn/) / [深交所](https://www.szse.cn/) / [北交所](https://www.bse.cn/) | 交易规则、涨跌幅规则、异动规则依据 | 官网公开文件 |
| [上证所信息网络](https://www.sseinfo.com/) | Level-1/2 历史行情、快照、逐笔、分钟 K 线 | 面向机构，需授权付费 |
| [深交所深圳证券信息](http://www.szsi.cn/) | 历史增强行情（2008 起全市场全品种） | 需授权 |
| [Wind](https://www.wind.com.cn/) / [东财 Choice](https://choice.eastmoney.com/) / [同花顺 iFinD](http://www.10jqka.com.cn/) | 机构级全品类金融数据 | 商业付费终端，iFinD 另有 HTTP API（需 token） |
| [CSMAR 国泰安](https://www.gtarsc.com/) | 学术主流数据库，19 系列 200+ 子库 | 高校/企业订阅为主 |

---

## ⚠️ 使用须知

1. **免费 ≠ 无限制**：几乎所有公开接口都有速率限制。东财按源 IP 限流，突发请求会临时封禁；同花顺连续请求会跳风控页；雪球同标的短时高频会 403。**务必加缓存、随机延时与指数退避**（收到 `429`/`5xx` 按 `Retry-After` 退避）。
2. **编码坑**：腾讯快照、新浪快照、网易 CSV 均为 **GBK**，须显式解码，否则中文乱码。
3. **单位坑**：新浪快照成交量=股（÷100=手）、K 线量=股；东财 K 线量=手；腾讯快照量=手、额=万元。**跨源比对前先统一换算**。
4. **字段坑**：东财 `stock/get`（`f43` 现价）与 `clist/get`（`f2` 现价）字段编号**不能混用**；东财 K 线必传 `ut` 否则 `rc:102`；东财涨停池必传 `sort` 否则 `rc:102`，价格 ×1000；腾讯 K 线字段名为 `qfqday`。
5. **数值缩放**：东财 `fltt=2` 必传，否则价格放大 100 倍；雪球 K 线 `begin` 用**毫秒**时间戳、`count` 为负数表示向历史取。
6. **接口会变化**：本仓库会尽力维护，但仍可能失效。定期清理与更新失效接口。
7. **合规红线**：以上除「官方与持牌渠道」外，均为网页前端公开异步接口，**非官方开放 API，无 SLA**。请遵守目标平台服务条款与 robots 规则，控制频率，勿高频抓取。**仅供个人学习与技术研究，不构成投资建议；商用/实盘请采购持牌商业数据源。**

---

## 🤝 如何贡献

欢迎任何形式的贡献，让这份清单更完整、更准确：

- 🐛 发现失效接口？提个 **Issue** 告诉我们
- ➕ 补充好用的 A 股公开接口？Fork 后提交 **Pull Request**
- 📝 完善描述、示例或修正字段口径？同样欢迎 PR

提交 PR 时请尽量包含：**接口名称 / 文档链接 / 是否需鉴权 / 编码与单位 / 一条可运行的请求示例 / 实测日期**。

贡献者在下方留名（感谢每一位让开源更美好的人 🙏）：

<a href="https://github.com/heartforestlab/awesome-a-share-apis/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=heartforestlab/awesome-a-share-apis" alt="contributors" />
</a>

---

## ☕ 请我喝咖啡

如果这份清单帮你省下了翻文档、调接口的时间，或者让你少熬夜调编码问题，可以请我喝杯咖啡 ☕ —— 你的支持是我持续维护的最大动力！

<table class="donate-table">
  <tr>
    <td><img src="assets/wechat-pay.jpg" alt="微信收款码" width="200" /><br/>微信支付</td>
    <td><img src="assets/alipay.jpg" alt="支付宝收款码" width="200" /><br/>支付宝</td>
  </tr>
</table>

> 💬 打赏后可在此留下你的 ID，我会放到「捐助名单」里致谢（可选）。

---

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，可自由使用、修改与分发。

> ⚠️ 注意：本仓库仅汇总接口信息，**各接口数据的版权与使用权归其各自平台所有**，使用前请遵守对应服务条款。本仓库不构成投资建议，商用请采购持牌数据源。

---

<div align="center">

<p><b>如果觉得有用，别忘了点个 ⭐ Star，让更多人看到！</b></p>

<p>Made with ❤️ by <a href="https://github.com/heartforestlab">heartforestlab</a></p>

</div>
