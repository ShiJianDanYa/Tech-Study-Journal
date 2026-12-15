---
<%*
// 目标日期：优先解析文件名（如 2026年12月14日 / 2026-12-14），兼容从日历点其他日期创建
function parseDiaryDate(title) {
    const m = /(\d{4})年(\d{1,2})月(\d{1,2})日/.exec(title || "") || /(\d{4})-(\d{1,2})-(\d{1,2})/.exec(title || "");
    if (m) {
        const y = +m[1], mo = +m[2], d = +m[3];
        const dt = new Date(y, mo - 1, d);
        if (dt.getFullYear() === y && dt.getMonth() === mo - 1 && dt.getDate() === d) {
            const p2 = (v) => String(v).padStart(2, "0");
            return {
                iso: y + "-" + p2(mo) + "-" + p2(d),
                week: ["星期日", "星期一", "星期二", "星期三", "星期四", "星期五", "星期六"][dt.getDay()]
            };
        }
    }
    return { iso: tp.date.now("YYYY-MM-DD"), week: tp.file.creation_date("dddd") };
}
const target = parseDiaryDate(tp.file.title);
const config = {
    adcode: "",  // 若指定adcode，优先根据adcode获取该地理编码对应的天气
    weather: "",
    date: target.iso  // 农历按目标笔记日期取，而不是按今天
};
const meta = await tp.user.getDiaryMeta(tp, config);
// 弹窗取消（Esc/关闭）不中断模板：没选就退回默认值，避免生成未处理的模板源码
const author = (await tp.system.prompt("输入日记作者")) || "简单";
const mood = (await tp.system.suggester(
    ["开心", "愤怒", "悲伤", "忧愁", "平静", "期待"],
    ["😄", "😡", "😢", "😟", "😐", "🤩"],
    false,
    "心情"
)) || "😐";
%>

tags:
  - 日记
title: <% tp.file.title %>
type:
  - 日记
date: <% target.iso %>
创建时间: <% tp.file.creation_date("YYYY-MM-DD HH:mm:ss") %>
修改时间: <% tp.file.last_modified_date("YYYY-MM-DD HH:mm:ss") %>
农历: <% meta.lunarDate %>
星期: <% target.week %>
位置: <% meta.location %>
☁️: <% meta.weather %>
作者: <% author %>
心情: <% mood %>
aliases:
  - Daily Note - <% target.iso %>

---
# Daily Note - <% target.iso %>

## 1— 📅 今日任务与时间规划

> 💡 柳比歇夫法第一步：预估耗时，明确优先级

```diary-tasks
<!-- dtk:plan -->
| 任务内容 | 预估耗时 | 计划时间段 | 优先级 | 状态 |
| --- | --- | --- | --- | --- |
| 早饭 | 1 H | 6:00~7:00 | P 3 | 待办 |
```

## 2— ⏱️今日任务
📝 柳比歇夫法精髓：**诚实记录实际发生的一切**，不美化、不遗漏。每项结束后及时填写。
🏷️ **分类标签建议**：`📚学习` `💼工作` `🏃运动` `🛌休息` `👨‍👩‍👧家庭` `📱娱乐` `🗑️无意义消耗` `🚗通勤` `🍽️用餐` `🧼洗漱` `🧹清洁`

```diary-log
<!-- dtl:log -->
| 起止时间 | 事项内容 | 分类标签 | 实际耗时 | 专注度 | 备注/干扰源 |
| --- | --- | --- | --- | --- | --- |
```

## 3— 📊 统计分析（日终复盘）
> 📈 柳比歇夫法：量化数据，找出规律
- **总可支配时间**：`___` 小时（24 h - 睡眠 - 刚性事务）

```diary-stats
```

- **计划执行率**：实际完成 / 计划任务 = `___` / `___` (`___` %)
- **关键发现**：
  - 今日最大时间漏洞：
  - 个人高效黄金时段：
  - 偏离计划的主因：

## 4— 🎯决策计划
- **📝 今日经验/教训**：

- **🛠️ 改进策略**（针对漏洞/低效时段）：

- 💡 自我对话/感悟**：

## 5— 💭 闪念

```diary-flash
```
