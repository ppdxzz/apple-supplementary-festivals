# 苹果补充节日

一份用于补充 Apple 系统自带「中国大陆节假日」的中文订阅日历。在 Mac 或 iPhone 上订阅到 iCloud 后，两台设备均可自动同步查看，并可在日历列表中独立勾选「苹果补充节日」和「中国大陆节假日」。

## 正式订阅地址

```text
https://ppdxzz.github.io/apple-supplementary-festivals/festivals.ics
```

## 收录节日清单

首版自 2026 年起生效，全部为全天事件，按年自动重复，无截止年份，默认显示为「空闲」且不含提醒。

| 节日名称 | 日期规则 | 首次日期 |
| --- | --- | --- |
| 情人节 | 每年 2 月 14 日 | 2026-02-14 |
| 母亲节 | 每年 5 月第二个星期日 | 2026-05-10 |
| 父亲节 | 每年 6 月第三个星期日 | 2026-06-21 |
| 教师节 | 每年 9 月 10 日 | 2026-09-10 |
| 平安夜 | 每年 12 月 24 日 | 2026-12-24 |
| 圣诞节 | 每年 12 月 25 日 | 2026-12-25 |

> 同一天可以同时显示来自「苹果补充节日」与系统「中国大陆节假日」的不同事件（例如 2026 年 2 月 14 日同时显示「情人节」和「春节（班）」），两者相互独立。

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

## 添加或修改节日

本项目直接维护静态 iCalendar 文件 `festivals.ics`，由日历客户端根据重复规则自动计算每年日期，无需服务端程序。

### 添加新节日

1. 编辑仓库根目录下的 `festivals.ics`（保持 **UTF-8 编码** 和 **CRLF (`\r\n`) 换行**）。
2. 在 `END:VCALENDAR` 之前新增一个 `VEVENT` 块，参考如下模板：

```ics
BEGIN:VEVENT
UID:new-festival@apple-supplementary-festivals.ppdxzz.github.io
DTSTAMP:20261210T024800Z
DTSTART;VALUE=DATE:20261031
DTEND;VALUE=DATE:20261101
RRULE:FREQ=YEARLY
SUMMARY:万圣夜
TRANSP:TRANSPARENT
END:VEVENT
```

3. 字段规范说明：
   - `UID`：全局唯一且长期固定，修改既有节日内容时请**保留原 UID**，不要更改，以免订阅端产生重复事件。
   - `DTSTAMP`：UTC 格式时间戳（`YYYYMMDDTHHMMSSZ`）。
   - `DTSTART;VALUE=DATE` / `DTEND;VALUE=DATE`：全天事件，`DTEND` 取 `DTSTART` 的次日日期。
   - `RRULE`：固定公历日期用 `FREQ=YEARLY`；按“某月第 N 个星期几”计算的节日可结合 `BYMONTH` 和 `BYDAY`（例如 5 月第二个周日为 `FREQ=YEARLY;BYMONTH=5;BYDAY=2SU`）。
   - `TRANSP:TRANSPARENT`：标记为“空闲”，省略 `VALARM` 提醒组件。
4. 提交修改并推送到 `main` 分支，等待 GitHub Pages 自动重新部署。保持订阅路径 `festivals.ics` 不变，已订阅设备将在下一次刷新时自动同步变更。
