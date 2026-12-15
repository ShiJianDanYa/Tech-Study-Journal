---
<%*
// 目标周：优先从文件名（如 2026年第51周）解析 ISO 周，算出该周周一到周日
function isoWeekDays(title) {
    const m = /(\d{4})年第(\d{1,2})周/.exec(title || "");
    let monday;
    if (m) {
        const jan4 = new Date(Date.UTC(+m[1], 0, 4));
        const offset = (jan4.getUTCDay() + 6) % 7;
        monday = new Date(jan4.getTime() - offset * 86400000 + (+m[2] - 1) * 7 * 86400000);
    } else {
        const now = new Date();
        const today = new Date(Date.UTC(now.getFullYear(), now.getMonth(), now.getDate()));
        const offset = (today.getUTCDay() + 6) % 7;
        monday = new Date(today.getTime() - offset * 86400000);
    }
    const days = [];
    for (let i = 0; i < 7; i++) days.push(new Date(monday.getTime() + i * 86400000));
    return days;
}
const p2 = (v) => String(v).padStart(2, "0");
const weekDays = isoWeekDays(tp.file.title);
const fmtISO = (d) => d.getUTCFullYear() + "-" + p2(d.getUTCMonth() + 1) + "-" + p2(d.getUTCDate());
const fmtCN = (d) => d.getUTCFullYear() + "年" + (d.getUTCMonth() + 1) + "月" + d.getUTCDate() + "日";
const weekStart = fmtISO(weekDays[0]);
const weekEnd = fmtISO(weekDays[6]);
const dayCN = weekDays.map(fmtCN);
const config = {
  location: "山东省肥城市安驾庄镇",
  adcode: "",
  weather: ""
};
const meta = await tp.user.getDiaryMeta(tp, config);
const weatherFeature = (await tp.system.suggester(["晴朗干燥", "阴雨连绵", "气温骤降", "舒适宜人", "多风多变", "闷热潮湿"], ["☀️", "🌧️", "🌬️", "🌤️", "🌪️", "💧"], false, "本周天气特征")) || "🌤️";
const author = (await tp.system.prompt("输入周记作者")) || "简单";
const mood = (await tp.system.suggester(["充实", "焦虑", "平淡", "成就感", "疲惫", "期待"], ["😀", "😰", "😐", "🥳", "😫", "🤩"], false, "本周核心心情")) || "😐";
const align = (await tp.system.suggester(["超前", "符合预期", "略有滞后", "需调整"], ["🟢", "🟡", "🟠", "🔴"], false, "周目标对齐度")) || "🟡";
%>

tags:
  - 日记/周记
cssclass: weekly-note
title: "周记 · <% weekStart %> ~ <% weekEnd %>"
type:
  - 日记
  - 周记
日期范围: <% weekStart %> ~ <% weekEnd %>
创建时间: <% tp.file.creation_date("YYYY-MM-DD HH:mm:ss") %>
修改时间: <% tp.file.last_modified_date("YYYY-MM-DD HH:mm:ss") %>
📍 本周主要位置: <% meta.location %>
🌤️ 本周天气特征: <% weatherFeature %>
作者: <% author %>
本周核心心情: <% mood %>
周目标对齐度: <% align %>
aliases:
  - 周记-<% weekStart %>~<% weekEnd %>
  - 周记 · <% weekStart %> ~ <% weekEnd %>
---
# 一、本周概览 🌍
一句话总结本周状态：__________
本周重心/主题：__________

# 二、本周关键数据 📊
> 下表与三张图由插件自动读取本周 7 天日记生成，无需手填；「核心归因/备注」为空时留白即可。

```weekly-data
```

每日任务完成（管=计划任务，水=实际完成）：

```weekly-chart
```

时间分类占比（按日记「分类标签」汇总）：

```weekly-pie
```

本周时间安排（可直接对照日记区间）：

```weekly-timeline
```

# 三、日度轨迹串联 📅
> 💡 *快速定位每日记录，提取趋势关键词*

- 周一：__________ [[<% dayCN[0] %>]]
- 周二：__________ [[<% dayCN[1] %>]]
- 周三：__________ [[<% dayCN[2] %>]]
- 周四：__________ [[<% dayCN[3] %>]]
- 周五：__________ [[<% dayCN[4] %>]]
- 周六：__________ [[<% dayCN[5] %>]]
- 周日：__________ [[<% dayCN[6] %>]]

# 四、高光时刻与复利 ✨
- 最具成就感的成果：__________
- 微小习惯的累积效应：__________
- 认知/技能突破：__________

# 五、卡点洞察与反思 💡
- 本周最大时间/精力漏洞：__________
- 计划偏离的根本原因：__________
- 应对策略调整：__________
- Start / Stop / Continue 微调：
  - 🔛 下周开始：__________
  - 🛑 下周停止：__________
  - 🔄 下周继续：__________

# 六、下周规划 🎯
- 核心目标（≤3个，对齐月/季规划）：
  1. __________
  2. __________
  3. __________
- 关键行动与时间分配：__________
- 环境设计/风险预案：__________

# 七、能量补给与感恩 🕊️
- 本周最滋养的瞬间：__________
- 想感谢的人/事：__________
- 写给下周自己的话：__________
