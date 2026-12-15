---
<%*
const monthMatch = /(\d{4})年(\d{1,2})月/.exec(tp.file.title || "");
const nowDate = new Date();
const year = monthMatch ? +monthMatch[1] : nowDate.getFullYear();
const month = monthMatch ? +monthMatch[2] : nowDate.getMonth() + 1;
const p2 = (v) => String(v).padStart(2, "0");
const monthLabel = year + "年" + p2(month) + "月";
const config = {
	adcode: "",
	weather: "",
	date: year + "-" + p2(month) + "-01"
};
const meta = await tp.user.getDiaryMeta(tp, config);
const author = (await tp.system.prompt("输入月记作者")) || "简单";
const keyword = (await tp.system.suggester(
	["成长", "调整", "冲刺", "休整", "突破", "迷茫"],
	["🌱", "🔄", "🚀", "🛋️", "💥", "❓"],
	false,
	"本月核心关键词"
)) || "🌱";
%>

tags: 
  - 日记/月记
title: "月记 · <% monthLabel %>"
type: 
  - 日记
  - 月记
月份: <% monthLabel %>
创建时间: <% tp.file.creation_date("YYYY-MM-DD HH:mm:ss") %> 
修改时间: <% tp.file.last_modified_date("YYYY-MM-DD HH:mm:ss") %> 
作者: <% author %> 
本月核心关键词: <% keyword %>
aliases:
  - 月记-<% monthLabel %>
---
# 月记 · <% monthLabel %>
## 一、本月概览
> 一句话总结本月状态：__________

## 二、本月关键数据
| 项目 | 本月情况 | 对比上月变化 | 
|--------------|----------|--------------| 
| 计划执行率 | ___ % | ↑/↓ ___ % | 
| 学习/工作总时长 | ___ h | ↑/↓ ___ h | 
| 习惯打卡完成率 | ___ % | ↑/↓ ___ % | 
| 情绪波动均值 | ___ /10 | ↑/↓ ___ 分 |

## 三、本月高光与突破 ✨
1. 最大的收获：__________ 
2. 最意外的惊喜：__________ 
3. 能力上的提升：__________

## 四、本月卡点与反思 💡 
1. 未解决的问题：__________ 
2. 目标与现实的偏差：__________ 
3. 外部影响与应对：__________

## 五、下月规划 🎯 
1. 核心目标（不超过 3 个）：__________ 
2. 具体行动：__________ 
3. 风险预案：__________

