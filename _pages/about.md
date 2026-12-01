---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
/* 强制图片和文字在同一行，并控制间距 */
.paper-box {
    display: flex !important;
    flex-direction: row !important; /* 强制水平排列 */
    flex-wrap: nowrap !important;   /* 禁止换行 */
    align-items: flex-start !important; 
    gap: 5px !important;           /* 【核心】修改这个值来控制间距，越小越近 */
    margin-bottom: 1.5rem;
}

</style>


{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


## 你好! / Hello! / 안녕하세요! / こんにちは! / Здравствуй! / Bonjour! / Guten Tag! / Hola! / Ciao! / السلام عليكم!

Hi there 👋👋 !

My name is Ivan Zhou(周奕帆), a graduate student at [Shanghai Jiao Tong University(SJTU)](https://en.sjtu.edu.cn/), superviesd by [Prof. Xue Yang](https://yangxue0827.github.io/) and [Prof. Junchi Yan](https://thinklab.sjtu.edu.cn/).

My research interests lie in VLM, Agents and AI Scientists, now I'm trying my best to explore. Wish me good luck!

🌟 I’m open to any possible discussions or collaboration opportunities. If you’re interested in working with me, don’t hesitate to drop me an email!

🌟 I'm also actively seeking a PhD position starting in fall 2027. If you’re interested in my research, please feel free to contact!


# 🔥 News
- *2026.12* 🎉🎉 [ResearchClawBench](https://internscience.github.io/ResearchClawBench-Home/) is accepted by ICML 2026. See you in Montréal🇨🇦!
- *2026.09* 🎉🎉 [BEAKER](https://arxiv.org/abs/2611.06911) (Spotlight) and [Frontier-Eng](https://lab.einsia.ai/frontier-eng/) is accepted by NIPS E&D 2026. See you in Sydney🇦🇺!
- *2026.05* 🎉🎉 [VBVR](https://video-reason.com/) is accepted by ICML 2026. See you in Seoul🇰🇷!
- *2026.03* 🎉🎉 [ConstancyBench](https://arxiv.org/abs/2502.10273) is accepted by ES-Reasoning @ ICLR 2026. See you in Brazil🇧🇷!
- *2026.01* 🎉🎉 [MM-HELIX](https://mm-helix.github.io/) is accepted by ICLR 2026. See you in Brazil🇧🇷!
- *2025.05* 🎉🎉 [CharToM-QA](https://arxiv.org/abs/2501.01705) is accepted by ACL 2025. See you in Vienna🇦🇹!
- *2024.01* 🎉🎉 [AuG-KD](https://openreview.net/forum?id=fcqWJ8JgMR) is accepted by ICLR 2024. See you in Vienna🇦🇹!
- *2023.08* 🎉🎉 [SFRLD](https://link.springer.com/chapter/10.1007/978-981-99-8558-6_34) is accepted by PRCV 2023. See you in Xiamen🇨🇳!

# 📝 Publications 
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/longemo.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【LongEmo】 Towards Emotion Understanding And Reasoning In Long Videos [[paper](https://arxiv.org/abs/2609.40079)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/pawbench.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【PAWBench】 PAWBench: How Far Are We from Probabilistically Aligned World Modeling? [[paper](https://arxiv.org/abs/2608.27345)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/SemaPLC.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【SemaPLC】 SemaPLC: A Project-Grounded, Verification-Gated Agent Harness for PLC Code Generation [[paper](https://arxiv.org/abs/2608.18565)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/ideashavegenomes.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【Ideas Have Genomes】 Ideas Have Genomes: Benchmarking Scientific Lineage Reasoning and Lineage-Grounded Idea Generation [[paper](https://arxiv.org/abs/2607.08758)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/researchclawbench.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【ResearchClawBench】 ResearchClawBench: A Benchmark for End-to-End Autonomous Scientific Research [[paper](https://arxiv.org/abs/2606.07591)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/mlevolve.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【MLEvolve】 MLEvolve: A Self-Evolving Framework for Automated Machine Learning Algorithm Discovery [[paper](https://arxiv.org/abs/2606.06473)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/skillgenbench.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【SkillGenBench】 SkillGenBench: Benchmarking Skill Generation Pipelines for LLM Agents [[paper](https://arxiv.org/abs/2605.18693)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/frontier.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【Frontier-Eng】 Frontier-Eng: Benchmarking Self-Evolving Agents on Real-World Engineering Tasks with Generative Optimization [[paper](https://arxiv.org/abs/2604.12290)], preprint
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ES-Reasoning @ ICLR 2026</div><img src='images/workshop_constancy.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【ConstancyBench】 Probing Perceptual Constancy in Large Vision-Language Models [[paper](https://arxiv.org/abs/2502.10273)], ES-Reasoning @ ICLR 2026
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML-2026</div><img src='images/verybig.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【VBVR】 A Very Big Video Reasoning Suite [[homepage](https://video-reason.com/)] [[paper](https://arxiv.org/abs/2602.20159)] [[data](https://huggingface.co/datasets/Video-Reason/VBVR-Dataset)] [[model](https://huggingface.co/Video-Reason/VBVR-Wan2.2)] [[leaderboard](https://huggingface.co/spaces/Video-Reason/VBVR-Bench-Leaderboard)], **ICML 2026**
</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/SGI.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【SGI】 Probing Scientific General Intelligence of LLMs with Scientist-Aligned Workflows [[homepage](https://internscience.github.io/SGI-Page/)] [[paper](https://arxiv.org/abs/2512.16969)] [[code](https://github.com/InternScience/SGI-Bench)] [[data](https://huggingface.co/collections/InternScience/sgi-bench)], preprint
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Technical Report</div><img src='images/SciEvalKit.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【SciEvalKit】 SciEvalKit: An Open-source Evaluation Toolkit for Scientific General Intelligence [[homepage](https://opencompass.org.cn/Intern-Discovery-Eval)] [[paper](https://arxiv.org/abs/2512.22334)] [[code](https://github.com/InternScience/SciEvalKit)] [[leaderboard](https://huggingface.co/spaces/InternScience/SciEval-Leaderboard)], Technical Report
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR-2026</div><img src='images/mm-helix.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【MM-HELIX】 MM-HELIX: Boosting Multimodal Long-Chain Reflective Reasoning with Holistic Platform and Adaptive Hybrid Policy Optimization [[homepage](https://mm-helix.github.io/)] [[paper](https://arxiv.org/abs/2510.08540)] 
 [[code](https://github.com/PhoenixZ810/MM-HELIX)] [[data](https://huggingface.co/datasets/mjuicem/MM-HELIX-100K)] [[model](https://huggingface.co/PhoenixZ/MM-HELIX-7B-Thinking)], **ICLR 2026**
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL-2025</div><img src='images/chart-tom.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
【CharToM】 The Essence of Contextual Understanding in Theory of Mind: A Study on Question Answering with Story Characters [[paper](https://arxiv.org/abs/2501.01705)] [[data](https://huggingface.co/datasets/ZeroXeno/CharToM-QA)], **ACL 2025**
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR-2024</div><img src='images/aug-kd.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

【AuG-KD】 AuG-KD: Anchor-Based Mixup Generation for Out-of-Domain Knowledge Distillation [[paper](https://openreview.net/forum?id=fcqWJ8JgMR)] 
 [[code](https://github.com/IshiKura-a/AuG-KD)], **ICLR 2024**

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">PRCV-2023</div><img src='images/prcv.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

【SFPLR】 Spatial Feature Regularization and Label Decoupling Based Cross-Subject Motor Imagery EEG Decoding [[paper](https://link.springer.com/chapter/10.1007/978-981-99-8558-6_34)] [[code](https://github.com/Geniusyingmanji/SFRLD)], **PRCV 2023**

</div>
</div>
  


#  🏆 Competition Awards
- *2026.07* National Thrid Prize. MinerU Data Intelligence and Cutting-Edge Corpus Challenge. 
- *2023.12* Silver Medal in the 48th **ACM-ICPC** International Collegiate Programming Competition Regional Competition (Jinan).
- *2023.05* Honorable Mention. Mathematical Contest in Modeling.
- *2023.04* National Second Prize Nomination. Undergraduate Mathematical Modeling Competition.
- *2023.03* National Second Prize. Group Programming Ladder Tournament.
- *2022.08* National Thrid Prize. The Lanqiao Cup Competition National Finals.

# 🎖 Scholarships and Honors
- *2024.12* Wanshan Lake Scholarship, SJTU
- *2024.09* First-class scholarship, SJTU
- *2023.10* National Scholarship (Award Rate: 0.2% national-wide) Ministry of Education, China
- *2023.10* Top 10 Student Figures of the Year (**Top 10** students in the school each year, Award Rate: 0.03%)
- *2022.10* National Scholarship (Award Rate: 0.2% national-wide) Ministry of Education, China

# 📖 Educations
- *2024.09 - now*, Shanghai Jiao Tong University. 

# ⚙️ Projects
[CitationClaw](https://github.com/VisionXLab/CitationClaw)(core contributor): A Lightweight Engine for Discovering Scientific Impact through Citations. Turning Every Citation into Explainable Impact. It has already collected *300* more stars on GitHub.

[SciEvalKit](https://github.com/InternScience/SciEvalKit)(core contributor): SciEval is an open-source evaluation framework and leaderboard for measuring the scientific intelligence of large language and vision–language models. It has already collected *80* more stars on GitHub.

[CSBasicKnowledge](https://github.com/CS-BAOYAN/CSBasicKnowledge)(core contributor): This repo will record some knowledge about computer science, artificial intelligence and EE. It has already collected *700* more stars on GitHub.

# 💬 Invited Talks
- Sharing experience in recommended postgraduate students for exemption, Spring 2024.

# 👨‍🏫 Teaching Experiences
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TA-algorithm</div><img src='images/algorithm.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

- Teaching Assistant, Design and Analysis of Algorithms, Undergrads, CCCS, Spring 2023.
- Teaching Assistant, Digital Image Processing, Undergrads, CCCS, Spring 2023.

</div>
</div>

# 📚 Academic Activities
- Conference on Empirical Methods in Natural Language Processing (EMNLP). Reviewer: 2024, 2025, 2026.
- Conference on Neural Information Processing Systems (NeurIPS). Reviewer: 2025.

# 💻 Internships
- *2025.04 - 2026.02*, Shanghai AI Laboratory
- *2024.06 - 2025.03*, Tencent
- *2023.11 - 2024.03*, ByteDance
- *2023.06 - 2023.11*, THU AIR

