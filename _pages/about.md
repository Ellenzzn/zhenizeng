---
permalink: /
title: "Home"
excerpt: "Zheni Zeng - Academic Homepage"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="language-switch">
  <button class="lang-btn active" onclick="switchLang('en')">English</button>
  <button class="lang-btn" onclick="switchLang('zh')">中文</button>
</div>

<div id="content-en" class="lang-content">

# Zheni Zeng

**Assistant Professor**

School of Intelligent Science and Technology, Nanjing University

My research focuses on AI for Science and Large Language Models, particularly scientific knowledge modeling, structure-aware reasoning, and reliable intelligent systems for scientific discovery.

I received my Ph.D. in Engineering from Tsinghua University in 2025, where I worked with THUNLP.

**Prospective Students.** I welcome inquiries from motivated students interested in AI for Science and large language models. (2028 Fall PhD / 2027 Fall Master's)

## Research Interests

- **AI for Science:** Scientific knowledge modeling, molecular intelligence, and AI-driven scientific discovery.
- **Scientific Reasoning:** Knowledge-guided reasoning, structured constraints, and reliable scientific problem solving.
- **Large Language Models:** Domain adaptation, knowledge-enhanced generation, retrieval-augmented generation, and AI agents.

## Honors & Awards

**2025 — Second Prize, Natural Science**

Ministry of Education Award for Outstanding Scientific Research Achievements. Team ranking: 3/15.

- 2025 · Outstanding Graduate, Department of Computer Science, Tsinghua University
- 2024 · Outstanding Paper Award, Tsinghua Science and Technology
- 2020 · Outstanding Graduate of Beijing
- 2020 · Outstanding Graduate of Tsinghua University
- 2017 · National Scholarship

## Selected Publications

Selected publications are listed below. See [all publications](/publications/).

### 2026

- **Scientific Knowledge-driven Decoding Constraints Improving the Reliability of LLMs.** EMNLP Findings 2026.
- **SciCore-Mol: Augmenting Large Language Models with Pluggable Molecular Cognition Modules.** Preprint.

### 2025

- **KBAlign: Efficient Self Adaptation on Specific Knowledge Bases.** EMNLP Findings 2025.
- **PersLLM: A Personified Training Approach for Large Language Models.** EMNLP Findings 2025.

### 2024

- **Interactive Molecular Discovery with Natural Language.** Bioinformatics 2024.
- **Tool Learning with Foundation Models.** ACM Computing Surveys 2024.

## Teaching

**Instructor**

Fundamentals of C Programming · Nanjing University · 2025–2026

See [Teaching](/teaching/) for more information.

## Contact

[zengzn@nju.edu.cn](mailto:zengzn@nju.edu.cn) · [Google Scholar](https://scholar.google.com/citations?user=CM3VSeQAAAAJ&hl=en) · [GitHub](https://github.com/Ellenzzn)

</div>

<div id="content-zh" class="lang-content" style="display:none;">
# 曾哲妮

**助理教授**

南京大学智能科学与技术学院

我的研究方向为“科学智能”（AI for Science）与大语言模型，重点关注科学知识建模、结构感知推理，以及用于科学发现的可靠智能系统。

我于2025年获得清华大学工学博士学位，在读期间隶属于清华大学自然语言处理实验室（THUNLP）。

**招生信息：** 欢迎对“科学智能”及大语言模型感兴趣、有志向的学生与我联系。（招收2028年秋博 / 2027年秋硕）

## 研究兴趣

- **科学智能 (AI for Science)：** 科学知识建模、分子智能、人工智能驱动的科学发现。
- **科学推理：** 知识引导的推理、结构化约束、可靠的科学问题求解。
- **大语言模型：** 领域适配、知识增强生成、检索增强生成 (RAG)、人工智能体 (AI Agents)。

## 荣誉与奖项

**2025年 — 自然科学奖二等奖**

教育部高等学校科学研究优秀成果奖。团队排名：3/15。

- 2025年 · 清华大学计算机系优秀毕业生
- 2024年 · 《清华大学学报（自然科学版）》优秀论文奖
- 2020年 · 北京市优秀毕业生
- 2020年 · 清华大学优秀毕业生
- 2017年 · 国家奖学金

## 代表性论文

以下列出部分代表性论文。查看[全部论文](/publications/)。

### 2026年

- **基于科学知识驱动的解码约束：提升大语言模型的可靠性 (Scientific Knowledge-driven Decoding Constraints Improving the Reliability of LLMs)**。发表于 EMNLP Findings 2026。
- **SciCore-Mol：通过可插拔分子认知模块增强大语言模型 (SciCore-Mol: Augmenting Large Language Models with Pluggable Molecular Cognition Modules)**。预印本。 ### 2025年

### 2025年

- **KBAlign：针对特定知识库的高效自适应方法。** EMNLP Findings 2025。
- **PersLLM：一种面向大语言模型的人格化训练方法。** EMNLP Findings 2025。

### 2024年

- **基于自然语言的交互式分子发现。** Bioinformatics 2024。
- **基于基础模型的工具学习。** ACM Computing Surveys 2024。

## 教学经历

**授课教师**

C语言程序设计基础 · 南京大学 · 2025–2026年

详情请见[教学](/teaching/)页面。

## 联系方式

[zengzn@nju.edu.cn](mailto:zengzn@nju.edu.cn) · [Google Scholar](https://scholar.google.com/citations?user=CM3VSeQAAAAJ&hl=en) · [GitHub](https://github.com/Ellenzzn)

<script>
function switchLang(lang) {
  document.querySelectorAll('.lang-content').forEach(function(el) {
    el.style.display = 'none';
  });
  document.querySelectorAll('.lang-btn').forEach(function(el) {
    el.classList.remove('active');
  });
  document.getElementById('content-' + lang).style.display = 'block';
  document.querySelectorAll('.lang-btn').forEach(function(el) {
    if (el.textContent.trim() === (lang === 'en' ? 'English' : '中文')) {
      el.classList.add('active');
    }
  });
  try { localStorage.setItem('preferred-language', lang); } catch(e) {}
}
document.addEventListener('DOMContentLoaded', function() {
  try {
    var lang = localStorage.getItem('preferred-language');
    if (lang === 'zh') switchLang('zh');
  } catch(e) {}
});
</script>


