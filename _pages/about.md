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

Hi! My name is Zhaoshu Yu (余兆舒 in Chinese). I am currently a Ph.D. student at Tongji University's School of Computer Science and Technology under the supervision of Prof. [Jingkuan Song](https://jingkuansong.github.io/index.html).

My research interests focus on Embodied AI and Multimodel Learning.

# 🔥 News
- *2027.01*: &nbsp;🎉🎉 We’re open-sourcing the [ActiveLab dataset](https://yuzhaoshu.github.io/activelab/#dataset) and launching the [ActiveLab Challenge](https://yuzhaoshu.github.io/activelab/challenge.html). Everyone is welcome to compete and test their policies on real robots!
- *2026.12*: &nbsp;🎉🎉 Our paper [WSA<sub>1</sub>: a 3D-Centric World-Spatial-Action Model for Generalizable Robot Control](https://zaleni.github.io/WSA1/) has been accepted at ICLR 2027.
- *2026.09*: &nbsp;🎉🎉 Our paper [A Survey on Efficient Vision-Language-Action Models](https://arxiv.org/abs/2510.24795) has been accepted by IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI).
- *2025.10*: &nbsp;🎉🎉 We release [A Survey on Efficient Vision-Language-Action Models](https://arxiv.org/abs/2510.24795), the first comprehensive survey specifically dedicated to efficient Vision-Language-Action (VLA) models, providing an in-depth coverage of the entire model–training-data pipeline.

# 📝 Publications 

<div class="paper-box" id="activelab">
  <div class="paper-box-image">
    <div>
      <div class="badge">Benchmark</div>
      <img src="https://yuzhaoshu.github.io/activelab/assets/media/benchmark-overview.webp" width="2049" height="1148" loading="lazy" alt="ActiveLab overview showing the laboratory setup, data collection, task hierarchy and evaluation metrics">
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://yuzhaoshu.github.io/activelab/assets/media/ActiveLab_paper.pdf" type="application/pdf">ActiveLab: Benchmarking Precise Manipulation with Active Perception in Real-World Laboratories</a></p>
    <p>Sen Wang<sup>*</sup>, <strong>Zhaoshu Yu</strong><sup>*</sup>, Xuanhan Wang, Xinning Zhang, Yuxuan Wang, Yiming Qin, Haotian Xue, Xiangxu Kong, Haohang Feng, Jiarui Liu, Libin Cao, Ruoyu Li, Zhengtian Li, Duo Peng, Peng-Fei Zhang, Ying Cheng, Lianli Gao, Pengpeng Zeng, Jingkuan Song, and Heng Tao Shen<br>
    <small><sup>*</sup> Equal contribution</small></p>
    <p>
      <a href="https://yuzhaoshu.github.io/activelab/"><strong>Project</strong></a>
      <span role="link" aria-disabled="true" title="Dataset link coming soon"><strong>Dataset</strong></span>
      <a href="https://yuzhaoshu.github.io/activelab/challenge.html"><strong>Challenge</strong></a>
    </p>
  </div>
</div>

<div class="paper-box" id="wsa1">
  <div class="paper-box-image">
    <div>
      <div class="badge">ICLR 2027</div>
      <a class="image-popup" href="images/wsa1-overview.png" aria-label="Enlarge the WSA₁ overview">
        <img src="images/wsa1-overview.png" width="2292" height="1476" loading="lazy" alt="WSA₁ pretraining data, model architecture and robot control results">
      </a>
    </div>
  </div>
  <div class="paper-box-text">
    <p><a href="https://arxiv.org/abs/2607.03941">WSA<sub>1</sub>: a 3D-Centric World-Spatial-Action Model for Generalizable Robot Control</a></p>
    <p>Jiahao Jiang, Jianing Zhang, Xuanhan Wang, Duo Peng, Ruidong Chen, Zhenhan Yin, Sen Wang, <strong>Zhaoshu Yu</strong>, Pengpeng Zeng, Xiaofeng Cao, Jingkuan Song, and Heng Tao Shen</p>
    <p>
      <a href="https://zaleni.github.io/WSA1/"><strong>Project</strong></a>
      <a href="https://github.com/zaleni/WSA"><strong>GitHub</strong></a>
      <a href="https://huggingface.co/collections/zaleni/wsa1"><strong>Models</strong></a>
    </p>
  </div>
</div>

<div class="paper-box" id="efficient-vla-survey">
  <div class="paper-box-image">
    <div>
      <div class="badge">TPAMI 2026</div>
      <a class="image-popup" href="images/evla_survey.png?v=00dde4b3ca" aria-label="Enlarge the Efficient VLA survey table of contents">
        <img src="images/evla_survey.png?v=00dde4b3ca" width="2160" height="1024" loading="lazy" alt="Survey overview of efficient VLA model design, training, data collection and applications">
      </a>
    </div>
  </div>
<div class='paper-box-text' markdown="1">

[A Survey on Efficient Vision-Language-Action Models.](https://ieeexplore.ieee.org/document/11692675/)

**Zhaoshu Yu**, Bo Wang, Pengpeng Zeng, Haonan Zhang, Ji Zhang, Zheng Wang, Lianli Gao, Jingkuan Song, Nicu Sebe, and Heng Tao Shen

[**Project**](https://evla-survey.github.io/) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
[**GitHub**](https://github.com/YuZhaoshu/Efficient-VLAs-Survey) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>

- The list of papers will be updated in real time on the GitHub repository.

</div>
</div>

# 🎖 Honors and Scholarships
- *2023-12* Outstanding Students of Tongji University for the 2022-2023 Academic Year
- *2023-12* National Scholarship for Undergraduates for the 2022–2023 Academic Year
- *2024-01* Bronze Medal in the 2023 International University Physics Competition
- *2024-11* 2024 Ningquan Research Scholarship
- *2024-12* Outstanding Students of Tongji University for the 2023-2024 Academic Year
- *2024-12* National Scholarship for Undergraduates for the 2023–2024 Academic Year
- *2024-12* Tongji University Zhui Yuan Scholarship for the 2023–2024 Academic Year
- *2024-12* Tongji University Undergraduate Social Activities Scholarship for the 2023-2024 Academic Year
- *2025-12* National Scholarship for Undergraduates for the 2024–2025 Academic Year

# 📖 Educations
- *2026.09 - unknown*, Tongji University, Shanghai, China, Ph.D. student of Computer Science and Technology.
- *2022.09 - 2026.06*, Tongji University, Shanghai, China, Bachelor of Applied Physics.

<a href="https://www.easycounter.com/">
<img src="https://www.easycounter.com/counter.php?zhaoshuyu"
border="0" alt="Free Web Counters"></a> visitors since Feb. 2026
