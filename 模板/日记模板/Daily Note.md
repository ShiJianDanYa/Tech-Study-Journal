---
<%*
const config = {
    adcode: "",  // 若指定adcode，优先根据adcode获取该地理编码对应的天气
    weather: ""
};
const meta = await tp.user.getDiaryMeta(tp, config);
%>

tags:
  - 日记
title: <% tp.file.title %>
type:
  - 日记
date: <% tp.date.now("YYYY-MM-DD") %>
创建时间: <% tp.file.creation_date("YYYY-MM-DD HH:mm:ss") %>
修改时间: <% tp.file.last_modified_date("YYYY-MM-DD HH:mm:ss") %>
农历: <% meta.lunarDate %>
星期: <% tp.file.creation_date("dddd") %>
位置: <% meta.location %>
☁️: <% meta.weather %>
作者: <% tp.system.prompt("输入日记作者")%>
心情: <% tp.system.suggester(["开心","愤怒","悲伤","忧愁","平静","期待"],["😄","😡","😢","😟","😐","🤩"],true,'心情')%>
aliases:
  - Daily Note - <% tp.date.now("YYYY-MM-DD") %>

---
# Daily Note - <% tp.date.now("YYYY-MM-DD") %>

## 1— 📅 今日任务与时间规划

> 💡 柳比歇夫法第一步：预估耗时，明确优先级

```diary-tasks
<!-- dtk:plan -->
| 任务内容 | 预估耗时 | 计划时间段 | 优先级 | 状态 |
| --- | --- | --- | --- | --- |
| 早饭 | 1 H | 6:00~7:00 | P 3 | 待办 |
| 虎码练习 | 1 H | 7:00~8:00 | P 2 | 待办 |
| 行楷练习 | 1 H | 8:00~9:00 | P 2 | 待办 |
```

> 🌱 习惯天天点一下，断了就断在今天，别断明天。

```diary-habits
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
