# 苹果补充节日

一份用于补充 Apple 系统自带「中国大陆节假日」的中文订阅日历。在 Mac 或 iPhone 上订阅到 iCloud 后，两台设备均可自动同步查看，并可在日历列表中独立勾选「苹果补充节日」和「中国大陆节假日」。

## 正式订阅地址

```text
https://ppdxzz.github.io/apple-supplementary-festivals/festivals.ics
```

## 收录节日清单（共 26 项）

全部事件均为**全天事件**、显示为**空闲**（`TRANSP:TRANSPARENT`）且**不含内置提醒**。同一天可以与系统「中国大陆节假日」共存显示，互不干扰。

### 一、公历固定日与浮动星期节日（16 项，2026 年起无限期按年重复）

| 节日名称 | 日期规则 | 首次日期 | 重复规则 |
| --- | --- | --- | --- |
| 情人节 | 每年 2 月 14 日 | 2026-02-14 | `RRULE:FREQ=YEARLY` |
| 植树节 | 每年 3 月 12 日 | 2026-03-12 | `RRULE:FREQ=YEARLY` |
| 愚人节 | 每年 4 月 1 日 | 2026-04-01 | `RRULE:FREQ=YEARLY` |
| 母亲节 | 每年 5 月第二个星期日 | 2026-05-10 | `RRULE:FREQ=YEARLY;BYMONTH=5;BYDAY=2SU` |
| 父亲节 | 每年 6 月第三个星期日 | 2026-06-21 | `RRULE:FREQ=YEARLY;BYMONTH=6;BYDAY=3SU` |
| 日本宣布无条件投降 | 每年 8 月 15 日 | 2026-08-15 | `RRULE:FREQ=YEARLY` |
| 中国人民抗日战争胜利纪念日 | 每年 9 月 3 日 | 2026-09-03 | `RRULE:FREQ=YEARLY` |
| 教师节 | 每年 9 月 10 日 | 2026-09-10 | `RRULE:FREQ=YEARLY` |
| 九一八事变纪念日 | 每年 9 月 18 日 | 2026-09-18 | `RRULE:FREQ=YEARLY` |
| 烈士纪念日 | 每年 9 月 30 日 | 2026-09-30 | `RRULE:FREQ=YEARLY` |
| 程序员节 | 每年 10 月 24 日（中国互联网习俗） | 2026-10-24 | `RRULE:FREQ=YEARLY` |
| 万圣夜 | 每年 10 月 31 日 | 2026-10-31 | `RRULE:FREQ=YEARLY` |
| 感恩节（美国） | 每年 11 月第四个星期四 | 2026-11-26 | `RRULE:FREQ=YEARLY;BYMONTH=11;BYDAY=4TH` |
| 南京大屠杀死难者国家公祭日 | 每年 12 月 13 日 | 2026-12-13 | `RRULE:FREQ=YEARLY` |
| 平安夜 | 每年 12 月 24 日 | 2026-12-24 | `RRULE:FREQ=YEARLY` |
| 圣诞节 | 每年 12 月 25 日 | 2026-12-25 | `RRULE:FREQ=YEARLY` |

### 二、农历节日与寒食节（10 项，覆盖公历 2026-01-01 至 2050-12-31）

| 节日名称 | 日期规则 | 首次日期 | 末次日期 | 覆盖期内次数 |
| --- | --- | --- | --- | --- |
| 腊八节 | 农历腊月初八 | 2026-01-26 | 2050-01-01 | 25 次（含 2041-01-10 与 2041-12-30） |
| 北方小年 | 农历腊月廿三 | 2026-02-10 | 2050-01-16 | 25 次 |
| 南方小年 | 农历腊月廿四 | 2026-02-11 | 2050-01-17 | 25 次 |
| 破五 | 农历正月初五 | 2026-02-21 | 2050-01-27 | 25 次 |
| 龙抬头 | 农历二月初二 | 2026-03-20 | 2050-02-22 | 25 次 |
| 寒食节 | 当年清明节气（北京时间）前一日 | 2026-04-04 | 2050-04-03 | 25 次 |
| 上巳节 | 农历三月初三 | 2026-04-19 | 2050-03-25 | 25 次 |
| 中元节 | 农历七月十五 | 2026-08-27 | 2050-08-31 | 25 次 |
| 寒衣节 | 农历十月初一 | 2026-11-09 | 2050-11-14 | 25 次 |
| 下元节 | 农历十月十五 | 2026-11-23 | 2050-11-28 | 25 次 |

#### 农历与寒食节数据来源、生成口径与 Apple 日历兼容说明
- **覆盖区间**：公历 `2026-01-01` 至 `2050-12-31`。
- **数据来源**：[香港天文台公历与农历对照表](https://www.hko.gov.hk/sc/gts/time/conversion.htm)（逐年文本对照表 `https://www.hko.gov.hk/tc/gts/time/calendar/text/files/T{YYYY}c.txt`）。
- **取日口径**：
  - 农历节日均取**常规月**，遇同名闰月跳过（例如跳过 2042 闰二月初二、2031/2050 闰三月初三、2044 闰七月十五）；
  - 年初承接上一年末的农历月份，公历同一年内若两次落入目标农历日则完整保留（如 2041 年腊八节为 2041-01-10 与 2041-12-30）；
  - 寒食节按当年对照表中的「清明」节气日期减 1 个自然日确定。
- **事件结构与 Apple 日历兼容性**：
  - 因 Apple 日历（EventKit）对 `RDATE` 系列存在兼容性问题（往往只显示首次日期而忽略后续 `RDATE`），上述 10 项均按每个实际公历日期拆分为**独立全天 `VEVENT`**（共 250 个），每个事件写入当天 `DTSTART;VALUE=DATE` 与次日 `DTEND;VALUE=DATE`，**省略 `RDATE` 和 `RRULE`**。
  - 加上 16 个无限期公历重复事件（`RRULE`），整份 `festivals.ics` 共包含 **26 个节日名称、266 个唯一 `UID`**。
  - UID 规则：10 项农历与寒食节的 2026 年首次事件沿用既有 `<slug>@apple-supplementary-festivals.ppdxzz.github.io`；后续每次事件使用 `<slug>-<YYYYMMDD>@apple-supplementary-festivals`，以完整公历日期确保全局唯一并区分同一公历年的两次节日（如 2041 年两次腊八节）。

## 订阅步骤

只需在 Mac 或 iPhone 任一设备上添加一次订阅，并确保两台设备登录同一 Apple 账户且开启了 **iCloud 日历**，订阅会自动同步到另一台设备。请务必通过“订阅”入口添加，以便后续节日更新自动刷新。

### 从 Mac 添加

1. 打开「日历」App。
2. 在顶部菜单栏依次选择 **文件 → 新建日历订阅**。
3. 粘贴正式订阅地址：`https://ppdxzz.github.io/apple-supplementary-festivals/festivals.ics`，点击 **订阅**。
4. 名称保留或填写 **苹果补充节日**，位置选择 **iCloud**，自动刷新建议选择 **每天**，点击 **好**。
5. 等待同步完成后，在 iPhone 的「日历」列表中勾选 **苹果补充节日** 即可。

### 从 iPhone 添加

1. 打开「日历」App，轻点底部的 **日历**。
2. 轻点左下角 **添加日历 → 添加订阅日历**。
3. 粘贴正式订阅地址：`https://ppdxzz.github.io/apple-supplementary-festivals/festivals.ics`，轻点 **订阅**。
4. 名称保留或填写 **苹果补充节日**，账户选择 **iCloud**，轻点 **添加**。
5. 等待同步完成后，在 Mac 的「日历」侧边栏勾选 **苹果补充节日** 即可。

### 已订阅用户刷新更新

- **Mac**：在「日历」App 按 `Command + R`（或菜单栏 **显示 → 刷新日历**）立即拉取最新订阅。
- **iPhone**：打开「日历」App → 轻点底部 **日历** → 下拉列表刷新，或等待系统按周期自动同步。

## 维护、添加节日与延长覆盖年份

本项目直接维护静态 iCalendar 文件 `festivals.ics`，无需服务端程序。

### 添加新节日

1. 编辑仓库根目录下的 `festivals.ics`（保持 **UTF-8 无 BOM 编码**、**CRLF (`\r\n`) 换行**、单行不超过 75 字节，且顶层不声明 `METHOD:PUBLISH`）。
2. 在 `END:VCALENDAR` 之前新增一个 `VEVENT` 块：
   - **公历固定/浮动节日**（使用 `RRULE`）：
     ```ics
     BEGIN:VEVENT
     UID:new-festival@apple-supplementary-festivals.ppdxzz.github.io
     DTSTAMP:20261210T072800Z
     DTSTART;VALUE=DATE:20260601
     DTEND;VALUE=DATE:20260602
     RRULE:FREQ=YEARLY
     SUMMARY:示例节日
     TRANSP:TRANSPARENT
     END:VEVENT
     ```
   - **农历或节气类节日**（独立全天事件，避免使用 `RDATE`）：按每个实际公历日期单独建一个 `VEVENT`，写入当天 `DTSTART;VALUE=DATE`、次日 `DTEND;VALUE=DATE`，`UID` 使用 `<slug>-<YYYYMMDD>@apple-supplementary-festivals`，省略 `RDATE` 和 `RRULE`。
3. 字段规范说明：
   - `UID`：全局唯一且长期固定，修改既有节日内容时请**保留原 UID** 并更新 `DTSTAMP` / `LAST-MODIFIED` 修改时间戳，避免订阅端出现重复或未刷新。
   - `DTSTAMP` / `LAST-MODIFIED`：UTC 格式时间戳（`YYYYMMDDTHHMMSSZ`）。
   - `TRANSP:TRANSPARENT`：标记为“空闲”，省略 `VALARM` 提醒组件。
4. 提交修改并推送到 `main` 分支，等待 GitHub Pages 自动部署。保持订阅路径 `festivals.ics` 不变，已订阅设备刷新后即可同步。

### 延长农历与寒食节覆盖区间（2050 年以后）

1. 从香港天文台下载延续年份（含衔接前一年，例如 2050 与 2051–2075）的逐年文本对照表 `T{YYYY}c.txt`。
2. 按相同规则（常规月、跳过闰月、年初承接上年农历月份、寒食节取清明前一日）提取新增公历日期。
3. 打开 `festivals.ics`，**保持所有既有事件的 `UID` 与日期不变**，为每个新增日期在 `END:VCALENDAR` 之前追加独立全天 `VEVENT`（`UID` 格式为 `<slug>-<YYYYMMDD>@apple-supplementary-festivals`，省略 `RDATE`/`RRULE`），并同步更新本文档中的覆盖区间和事件数量说明。
4. 提交并推送至 `main` 分支，等待 GitHub Pages 自动部署后执行验收。

### 发布前与线上验收清单

1. **格式与唯一性**：确认 `festivals.ics` 为 UTF-8 无 BOM、严格 CRLF 换行、单行 ≤ 75 字节、无 `METHOD` 与 `RDATE`；所有 `UID` 全局唯一，且无重复的「节日名称 + 日期」组合（当前为 26 个节日名称、266 个唯一 `UID`）。
2. **线上一致性**：匿名请求正式 HTTPS 订阅地址返回 `HTTP 200`，与发布提交的 `festivals.ics` 逐字节一致。
3. **日期与设备核对**：核对 2027-01-15 腊八节、2027-01-30 北方小年、2027-01-31 南方小年、2027-04-04 寒食节（清明前一日），以及 2028-01-04、2041-01-10、2041-12-30 腊八节；在 Mac 和 iPhone 刷新现有订阅确认以上日期均正常出现且既有节日无重复。
