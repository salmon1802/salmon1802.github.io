---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am currently a third-year Ph.D. student in the School of Computer Science and Technology at Anhui University, under the supervision of Professor Yiwen Zhang. My research interests primarily focus on click-through prediction, multimodal data mining, and generative recommender systems:

1. **Click-through Prediction**: Click-through rate prediction is an important task for online advertising and recommendation, which aims to estimate the probability that a user will click on a certain item. Likewise, CTR prediction models have been widely applied to predicting users’ like, favorite, purchase, or download actions. These tasks are usually formulated as a binary classification problem, which incorporates rich but heterogeneous (e.g., numerical, categorical, sequential) features extracted from user profiles, item attributes, and session contexts.
2. **Multimodal Recommender Systems**: Multimodal recommender systems are capable of utilizing multiple types of data (such as text, images, audio, and video) for recommendation. Unlike traditional methods that rely solely on single-modal information, such as user ID, item ID, multimodal recommendation integrates product descriptions, user reviews, images, audio, and other content from different modalities to enhance both the accuracy and diversity of recommendations.
3. **Generative Recommender Systems**: Generative recommender systems leverage auto-encoding models, auto-regressive models, and large language models to generate personalized recommendations. In contrast to traditional recommendation methods that primarily depend on user-item interaction data, generative models introduce novel paradigms for conceptualizing and delivering recommendations, enabling more flexible and creative recommendation strategies.

# 🔥 News
- *2026.12*: &nbsp;🎉🎉 [TQD: Tokenized Quadratic Decoder for Recommender Systems](https://openreview.net/forum?id=BL8430YnJl) has been accepted at AAAI’27.
- *2026.11*: &nbsp;🎉🎉 [From Collapse to Stability: A Knowledge-Driven Ensemble Framework for Scaling Up Click-Through Rate Prediction Models](https://arxiv.org/abs/2411.16122) has been accepted by ACM Transactions on Information Systems (TOIS’27).
- *2026.11*: &nbsp;🎉🎉 [UniRank: Benchmarking Ranking Models for Unified Sequential Modeling and Feature Interaction](https://arxiv.org/pdf/2607.19987) is accepted by the SIGKDD Conference on Knowledge Discovery and Data Mining (KDD'27).
- *2026.08*: &nbsp;🎉🎉 One paper on a unified Mixture-of-Experts and Transformer architecture for multi-domain recommendation is accepted by the ACM International Conference on Information and Knowledge Management (CIKM'26).
- *2026.06*: &nbsp;🎉🎉 Winning Top 1% (4th) place in the preliminary round of the Tencent Advertising Algorithm Competition 2026.
- *2026.05*: &nbsp;🎉🎉 I have been selected for the 2026 Tencent RhinoBird Elite Talent Program, with my research topic being generative recommender systems.
- *2025.12*: &nbsp;🎉🎉 I am selected for the 2025 China Association for Science and Technology Young Scientist Sponsorship Program (Doctoral Student Special Project).
- *2025.11*: &nbsp;🎉🎉 One paper focusing on a simple yet effective cross network for CTR prediction is accepted by the SIGKDD Conference on Knowledge Discovery and Data Mining (KDD'26). 
- *2025.09*: &nbsp;🎉🎉 Winning China National Scholarship (Ranked 1st in the School of Computer Science and Technology, Anhui University, 2025).
- *2025.09*: &nbsp;🎉🎉 Winning Top 1% (14th) place in the preliminary round of the Tencent Advertising Algorithm Competition 2025.
- *2025.05*: &nbsp;🎉🎉 One paper focusing on quadratic neural networks for CTR prediction is accepted by the SIGKDD Conference on Knowledge Discovery and Data Mining (KDD'25). 
- *2025.04*: &nbsp;🎉🎉 Winning 2nd Place in the Web Conference 2025 Multimodal CTR Prediction Challenge Track.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><a href="{{ '/images/TQD.png' | relative_url }}"><img src="{{ '/images/TQD.png' | relative_url }}" alt="TQD architecture diagram comparing single-token and multi-token modeling" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[TQD: Tokenized Quadratic Decoder for Recommender Systems](https://openreview.net/forum?id=BL8430YnJl) (**AAAI’27, CCF A**) [[Code](https://github.com/salmon1802/TQD)]

**Honghao Li**, Yiwen Zhang, Yi Zhang, Lei Sang, Jieming Zhu, Rui Zhong.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2027</div><img src='https://raw.githubusercontent.com/salmon1802/UniRank/main/assets/figures/unirank_logo.png' alt="UniRank logo" width="100%" style="object-fit: contain; background: #fff; padding: 8px;"></div></div>
<div class='paper-box-text' markdown="1">

{% assign unirank_stats = site.data.github_stars.repositories['salmon1802/UniRank'] %}
[UniRank: Benchmarking Ranking Models for Unified Sequential Modeling and Feature Interaction](https://arxiv.org/pdf/2607.19987) (**KDD'27, CCF A**) [[Code](https://github.com/salmon1802/UniRank)] <a class="github-stars" href="https://github.com/salmon1802/UniRank/stargazers" data-github-stars="salmon1802/UniRank" target="_blank" rel="external nofollow noopener" aria-label="UniRank has {{ unirank_stats.stars }} GitHub stars" title="Star count updated {{ site.data.github_stars.updated_at }} (UTC); refreshed hourly"><span class="github-stars__label">★ Star</span><span class="github-stars__count">{{ unirank_stats.stars }}</span></a>

**Honghao Li**, Xianquan Wang, Zibin Zhang, Yi Zhang, Kangyi Lin, Yiwen Zhang.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TOIS 2027</div><a href="{{ '/images/KDEF.png' | relative_url }}"><img src="{{ '/images/KDEF.png' | relative_url }}" alt="KDEF architecture diagram" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[From Collapse to Stability: A Knowledge-Driven Ensemble Framework for Scaling Up Click-Through Rate Prediction Models](https://arxiv.org/abs/2411.16122) (**TOIS’27, CCF A**) [[Code](https://github.com/salmon1802/KDEF)]

**Honghao Li**, Lei Sang, Yi Zhang, Guangming Cui, Yiwen Zhang.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CIKM 2026</div><img src='https://github.com/user-attachments/assets/264cf227-bc9a-41b1-b916-e544403d8af2' alt="MoEFormer architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MoEFormer: A Unified Mixture-of-Experts and Transformer Architecture for Multi-Domain Recommendation](https://github.com/salmon1802/MoEFormer) (**CIKM'26, CCF B**) [[Code](https://github.com/salmon1802/MoEFormer)]

**Honghao Li**, Zihan Lin, Jiapeng Xu, Yiwen Zhang, Rui Zhong, et al.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2026</div><img src='images/FCN.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[FCN: Fusing Exponential and Linear Cross Network for Click-Through Rate Prediction](https://arxiv.org/abs/2407.13349) (**KDD'26, CCF A**) [[Code](https://github.com/salmon1802/FCN)]

**Honghao Li**, Yiwen Zhang, Yi Zhang, Hanwei Li, Lei Sang, Jieming Zhu. 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD 2025</div><img src='images/QNN.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Revisiting Feature Interactions from the Perspective of Quadratic Neural Networks for Click-through Rate Prediction](https://arxiv.org/pdf/2505.17999) (**KDD'25, CCF A**) [[Code](https://github.com/salmon1802/QNN)]

**Honghao Li**, Yiwen Zhang, Yi Zhang, Lei Sang, Jieming Zhu. 

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MM 2024</div><img src='images/SimCEN.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SimCEN: Simple Contrast-enhanced Network for CTR Prediction](https://dl.acm.org/doi/abs/10.1145/3664647.3681203) (**MM'24, CCF A**) [[Code](https://github.com/salmon1802/SimCEN)]

**Honghao Li**, Lei Sang, Yi Zhang, Yiwen Zhang. 

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TOIS 2024</div><img src='images/CETN.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CETN: Contrast-enhanced Through Network for Click-Through Rate Prediction](https://dl.acm.org/doi/pdf/10.1145/3688571) (**TOIS'24, CCF A**) [[Code](https://github.com/salmon1802/CETN)]

**Honghao Li**, Lei Sang, Yi Zhang, Xuyun Zhang, Yiwen Zhang

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCSS 2026</div><img src='images/TF4CTR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TF4CTR: Twin Focus Framework for CTR Prediction via Adaptive Sample Differentiation](https://arxiv.org/pdf/2405.03167) (**TCSS'26, CCF C, JCR Q1**) [[Code](https://github.com/salmon1802/TF4CTR)]

**Honghao Li**, Qiuze Ru, Yiwen Zhang, Yi Zhang, Lei Sang, Yun Yang

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TOIS 2024</div><img src='images/AdaGIN.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[AdaGIN: Adaptive Graph Interaction Network for Click-Through Rate Prediction](https://dl.acm.org/doi/full/10.1145/3681785) (**TOIS'24, CCF A**) [[Code](https://github.com/salmon1802/AdaGIN)]

Lei Sang, **Honghao Li**, Yiwen Zhang, Yi Zhang, Yun Yang (Supervisor as First Author)

</div>
</div>


# 📝 Other Publications 
1. [**TriSAGE: A Tri-subspace Semantic Admission Framework for Multimodal CTR Prediction**](https://dl.acm.org/doi/10.1145/3767308.3835908).
Ziyun Chen, Yuhan Wang, Qing Xie, Mengzi Tang, Huping Yu, **Honghao Li**, Bolong Zheng. (ACM MM'26, CCF A)

1. [**Do We Really Need LLMs to Augment All? A Selective Augmentation Framework with Lightweight Language Models for Multimodal CTR Prediction**](https://dl.acm.org/doi/10.1145/3773078.3831810).
Ziyun	Chen, Yuhan	Wang, **Honghao Li**, Mengzi Tang, Qing	Xie, Yongjian	Liu. (RecSys'26, CCF B)

1. [**Towards Similar Alignment and Unique Uniformity in Collaborative Filtering**](https://www.sciencedirect.com/science/article/pii/S0957417424022139).
Lei Sang, Yu Zhang, Yi Zhang, **Honghao Li**, Yiwen Zhang. Expert Systems with Applications (ESWA'24, CCF C, JCR Q1)

1. [**Dual-domain Collaborative Denoising for Social Recommendation**](https://arxiv.org/pdf/2405.04942).
Wenjie Chen, Yi Zhang, **Honghao Li**, Lei Sang, Yiwen Zhang (TCSS'24, CCF C, JCR Q1)

1. [**Large Language Model Aided QoS Prediction for Service Recommendation**](https://arxiv.org/pdf/2408.02223?).
Huiying Liu, Zekun Zhang, **Honghao Li**, Qilin Wu, and Yiwen Zhang (ICWS'25, CCF B)

1. [**Quadratic Interest Network for Multimodal Click-Through Rate Prediction**](https://arxiv.org/pdf/2504.17699).
**Honghao Li**, Hanwei Li, Jing Zhang, Yi Zhang, Ziniu Yu, Lei Sang, Yiwen Zhang

# 🤝 Academic Service {#academic-service}

## Conference Reviewer

- The Web Conference (WWW)
- ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD)
- AAAI Conference on Artificial Intelligence (AAAI)
- ACM International Conference on Multimedia (ACM MM)
- International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR)

## Journal Reviewer

- IEEE Transactions on Knowledge and Data Engineering (TKDE)
- IEEE Transactions on Computational Social Systems (TCSS)

# 🎖 Honors and Awards
🏆2025 China Association for Science and Technology Young Scientist Sponsorship Program (Doctoral Student Special Project)

🏆China National Scholarship (Ranked 1st in the School of Computer Science and Technology, Anhui University, 2025)

🏆Second Place Globally in the MMCTR Challenge at The Web Conference 2025 ([Multimodal CTR Prediction Challenge Track](https://erel-mir.github.io/challenge/results/), [Technical Report](https://arxiv.org/pdf/2504.17699))

🏆Winning Top 1% (14th) place in the preliminary round of the [Tencent Advertising Algorithm Competition 2025](https://algo.qq.com/).

🏆Winning Top 1% (4th) place in the preliminary round of the [Tencent Advertising Algorithm Competition 2026](https://algo.qq.com/).


# 📖 Educations
- *2018.09 - 2022.06*, Undergraduate student at Bengbu University. 
- *2022.09 - 2027.06*, Ph.D. student in the combined master's and doctoral program in the School of Computer Science and Technology at Anhui University. 

# 💻 Internships
- *2025.11 - 2026.02*, Research intern at Xiaohongshu.
- *2026.07 - now*, Research intern at Tencent WXG.

<div class="site-stats" aria-label="Website visitor statistics">
  <span id="busuanzi_container_site_uv" style="display: none;">Visitors (UV): <span id="busuanzi_value_site_uv"></span></span>
  <span id="busuanzi_container_site_pv" style="display: none;">Page views (PV): <span id="busuanzi_value_site_pv"></span></span>
  <span id="visitor-stats-status" role="status">Loading visitor statistics…</span>
  <small>Statistics by <a href="https://busuanzi.ibruce.info/" rel="external noopener">Busuanzi</a> · Enabled November 12, 2026. Historical traffic before integration is not included.</small>
</div>

<script defer src="{{ '/assets/js/github-stars.js' | relative_url }}"></script>
<script defer src="{{ '/assets/js/visitor-stats.js' | relative_url }}"></script>
