---
<%*
const noteTitle = tp.file.title || "";
const yearMatch = /(\d{4})/.exec(noteTitle);
const seasonMatch = /(\d{4})年(春|夏|秋|冬)/.exec(noteTitle);
const nowDate = new Date();
const year = yearMatch ? +yearMatch[1] : nowDate.getFullYear();
// 季节 → 锚定季度：冬→1（2月）、春→2（5月）、夏→3（8月）、秋→4（11月），和插件季节锚点一致
const seasonQuarter = { "春": 2, "夏": 3, "秋": 4, "冬": 1 };
const quarter = seasonMatch && seasonQuarter[seasonMatch[2]]
	? seasonQuarter[seasonMatch[2]]
	: Math.ceil((nowDate.getMonth() + 1) / 3);
const quarterLabel = year + "年第" + quarter + "季度";
const config = {
  adcode: "",
  weather: "",
  date: year + "-" + String(quarter * 3).padStart(2, "0") + "-01"
};
const meta = await tp.user.getDiaryMeta(tp, config);
const author = (await tp.system.prompt("输入季记作者")) || "简单";
const keyword = (await tp.system.suggester(["深耕", "转型", "蓄力", "爆发", "复盘", "破局"], ["🌊", "🔄", "🔋", "🌟", "🔍", "🔓"], false, "本季度核心关键词")) || "🌱";
const align = (await tp.system.suggester(["超前", "符合预期", "略有滞后", "需重点调整"], ["🟢", "🟡", "🟠", "🔴"], false, "年度目标对齐度")) || "🟡";
%>

tags:
  - 日记/季记
title: "季记 · <% quarterLabel %>"
type:
  - 日记
  - 季记
季度: <% quarterLabel %>
创建时间: <% tp.file.creation_date("YYYY-MM-DD HH:mm:ss") %>
修改时间: <% tp.file.last_modified_date("YYYY-MM-DD HH:mm:ss") %>
作者: <% author %>
本季度核心关键词: <% keyword %>
年度目标对齐度: <% align %>
aliases:
  - 季记-<% quarterLabel %>
  - 季记 · <% quarterLabel %>

---
# 一、本季度概览 🌍
一句话总结本季度状态：__________
年度核心目标进度：__________
本季度重心/主题：__________

# 二、本季度关键数据 📊
| 项目 | 本季度累计/均值 | 对比上季度变化 | 核心归因/备注 |
| --- | --- | --- | --- |
| 计划执行率 | ___ % | ↑/↓ ___ % | |
| 学习/工作总时长 | ___ h | ↑/↓ ___ h | |
| 习惯打卡完成率 | ___ % | ↑/↓ ___ % | |
| 情绪/精力均值 | ___ /10 | ↑/↓ ___ 分 | |
| 核心产出/交付数 | ___ 项 | ↑/↓ ___ 项 | |

# 三、本季度高光与突破 ✨
- 最具代表性的成果：__________
- 持续积累的复利效应：__________
- 认知/思维模式的升级：__________

# 四、本季度卡点与反思 💡
- 贯穿季度的核心瓶颈：__________
- 策略偏差与调整复盘：__________
- 外部环境与应对总结：__________

# 五、下季度规划 🎯
- 核心目标（≤3个，需对齐年度规划）：__________
- 关键里程碑与节奏：__________
- 资源调配与风险预案：__________

# 六、月度轨迹速览 📅
> 💡 *用于快速串联本季度3个月的月记，建议直接 `[[链接到对应月记]]` 或提取关键词*
- 第1个月：__________
- 第2个月：__________
- 第3个月：__________
