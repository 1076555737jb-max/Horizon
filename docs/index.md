---
layout: default
title: 每日资讯
---

{% assign zh_posts = site.posts | where: "lang", "zh" %}
{% assign latest = zh_posts.first %}

{% if latest %}
## 最新一期 · {{ latest.date | date: "%Y年%m月%d日" }}

[打开独立日报页面]({{ latest.url | relative_url }}) · [订阅 RSS]({{ '/feed-zh.xml' | relative_url }})

{% else %}
## 日报正在准备中

首次采集与发布完成后，这里将自动显示最新一期。
{% endif %}

<details markdown="1">
<summary>新闻栏目与筛选规则</summary>

**主流新闻**：国内时政、国际新闻、财经与商业、社会与民生、科技与科学、教育与文化、体育与文娱。

**特色栏目**：江西与九江、城乡规划与自然资源、就业与职业机会、开源项目与效率工具。

每天按北京时间早间运行。各栏目按重要性进行筛选、去重，全天最多 45 条；没有可靠新增线索的栏目可空缺。AI 摘要供快速阅读参考，重要事实和招聘政策以原始来源为准。

</details>

<details markdown="1">
<summary>历史日报</summary>

{% for post in zh_posts %}
- [{{ post.date | date: "%Y-%m-%d" }}]({{ post.url | relative_url }})
{% else %}
暂无历史日报。
{% endfor %}

</details>

{% if latest %}

---

{{ latest.content | markdownify }}

{% endif %}
