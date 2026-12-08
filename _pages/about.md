---
permalink: /
title: "Peiyang Ni"
seo_title: "Peiyang Ni"
description: "Peiyang Ni (倪培洋) is a Computer Science master's student at UESTC researching generative modeling for 3D perception, sensor simulation, world modeling, and robotics."
author_profile: false
homepage: true
show_page_title: false
redirect_from: 
  - /about/
  - /about.html
---

{% capture biography %}
<section id="biography" class="home-section home-section--first profile-intro__biography" aria-label="Introduction">
  <p>
    I am a Master's student in Computer Science at the
    <a href="https://en.uestc.edu.cn/" target="_blank" rel="noopener noreferrer">University of Electronic Science and Technology of China (UESTC)</a>,
    advised by Prof. <a href="https://feinanshan.github.io/" target="_blank" rel="noopener noreferrer">Ping Hu</a> and
    Prof. <a href="https://scholar.google.com/citations?user=-bk1CrcAAAAJ" target="_blank" rel="noopener noreferrer">Xiaofeng Zhu</a> (IEEE Fellow).
    Previously, I received my B.Eng. in Computer Science from
    <a href="https://www.guet.edu.cn/" target="_blank" rel="noopener noreferrer">Guilin University of Electronic Technology (GUET)</a>.
  </p>
  <p>
    My research focuses on image generation with diffusion and flow models, and physics-informed generative modeling for high-fidelity 3D perception. I am particularly interested in LiDAR sensing and measurement formation, as well as realistic generation and restoration under adverse weather. Additionally, I am broadly interested in and open to exploring world models and robotics.
  </p>
  <p>
    I am actively applying to PhD programs in Computer Science, Electrical and Computer Engineering, and Data Science for Fall 2027.
    My TOEFL iBT score is 100/120 (5.0/6.0;
    Reading 5.0, Listening 5.0, Speaking 4.5, Writing 5.5; CEFR C1). If you are recruiting PhD students
    and see a potential fit with my research interests, please feel free to
    <a href="mailto:peiyangni@std.uestc.edu.cn">contact me</a>.
  </p>
</section>
{% endcapture %}

<div id="top" class="profile-intro">
  {% include homepage-profile.html biography=biography %}
</div>

<section id="news" class="home-section" aria-labelledby="news-title">
  <h2 id="news-title">News</h2>
  <ul class="news-list" tabindex="0" aria-labelledby="news-title">
    <li><time datetime="2026-12">Dec 2026</time> · Our <a href="#a2cflow">A2CFlow</a> paper was accepted by <strong>IEEE RA-L</strong>. The <a href="https://arxiv.org/abs/2612.10841" target="_blank" rel="noopener noreferrer">arXiv paper</a> and <a href="https://github.com/bonjour-npy/A2CFlow" target="_blank" rel="noopener noreferrer">code</a> are now available.</li>
    <li><time datetime="2026-10">Oct 2026</time> · Received the <strong>National Scholarship for Graduate Students</strong>.</li>
    <li><time datetime="2026-02">Feb 2026</time> · Our <a href="#sid">SiD</a> paper was accepted by <strong>CVPR’26</strong>.</li>
    <li><time datetime="2023-09">Sep 2023</time> · Received the <strong>National Scholarship for Undergraduate Students</strong>.</li>
  </ul>
</section>

<section id="publications" class="home-section" aria-labelledby="publications-title">
  <h2 id="publications-title">Publications</h2>

  <article id="sid" class="publication-card">
    <a class="publication-card__media" href="https://openaccess.thecvf.com/content/CVPR2026/html/Ni_Structure-to-Intensity_Diffusion_for_Adverse-Weather_LiDAR_Generation_CVPR_2026_paper.html" target="_blank" rel="noopener noreferrer" aria-label="Open the SiD paper">
      <img src="{{ site.baseurl }}/images/sid-overview.png" alt="Overview of Structure-to-Intensity Diffusion and Real-Prior Weather Simulation" loading="lazy">
    </a>
    <div class="publication-card__body">
      <h3 class="publication-card__title">
        <a href="https://openaccess.thecvf.com/content/CVPR2026/html/Ni_Structure-to-Intensity_Diffusion_for_Adverse-Weather_LiDAR_Generation_CVPR_2026_paper.html" target="_blank" rel="noopener noreferrer">Structure-to-Intensity Diffusion for Adverse-Weather LiDAR Generation</a>
      </h3>
      <p class="publication-card__authors">
        <strong>Peiyang Ni</strong>, Longyu Yang, Lu Zhang, Kuniaki Saito, Yap-Peng Tan, Fumin Shen,
        Heng Tao Shen, Xiaofeng Zhu, and Ping Hu
      </p>
      <p class="publication-card__venue">
        <span class="publication-card__venue-tag publication-card__venue-tag--accepted">CVPR 2026</span>
      </p>
      <p class="publication-card__summary">
        A physics-grounded diffusion framework that explicitly factorizes LiDAR generation by reconstructing 3D geometric structure first and generating reflectance intensity conditioned on recovered geometry, supported by real-prior adverse-weather simulation.
      </p>
      <div class="publication-links" aria-label="Publication resources">
        <a class="publication-link" href="https://openaccess.thecvf.com/content/CVPR2026/html/Ni_Structure-to-Intensity_Diffusion_for_Adverse-Weather_LiDAR_Generation_CVPR_2026_paper.html" target="_blank" rel="noopener noreferrer">
          <i class="fa-solid fa-file-lines" aria-hidden="true"></i> Paper
        </a>
        <span class="publication-link publication-link--disabled" aria-disabled="true" title="Coming soon">
          <i class="fa-solid fa-globe" aria-hidden="true"></i> Project Page
        </span>
        <span class="publication-link publication-link--disabled" aria-disabled="true" title="Coming soon">
          <i class="fa-brands fa-github" aria-hidden="true"></i> Code
        </span>
      </div>
    </div>
  </article>

  <article id="a2cflow" class="publication-card">
    <a class="publication-card__media" href="https://arxiv.org/pdf/2612.10841" target="_blank" rel="noopener noreferrer" aria-label="Open the A2CFlow arXiv PDF">
      <img src="{{ site.baseurl }}/images/a2cflow-framework.png" alt="Overview of A2CFlow and Range-Aware Flow Scheduling for adverse-weather LiDAR restoration" loading="lazy">
    </a>
    <div class="publication-card__body">
      <h3 class="publication-card__title">
        <a href="https://arxiv.org/abs/2612.10841" target="_blank" rel="noopener noreferrer">A2CFlow: Range-Aware Rectified Flow for Efficient Adverse-Weather LiDAR Restoration</a>
      </h3>
      <p class="publication-card__authors">
        <strong>Peiyang Ni</strong>, Xiaorui Sun, Lu Zhang, Heng Tao Shen, Xiaofeng Zhu, and Ping Hu
      </p>
      <p class="publication-card__venue">
        <span class="publication-card__venue-tag publication-card__venue-tag--accepted">IEEE Robotics and Automation Letters (RA-L)</span>
      </p>
      <p class="publication-card__summary">
        A conditional rectified-flow framework that restores clean LiDAR scans from a single adverse-weather observation, scheduling transport progress by range-dependent sensing reliability to jointly suppress clutter and reconstruct absent geometry.
      </p>
      <div class="publication-links" aria-label="Publication resources">
        <a class="publication-link" href="https://arxiv.org/pdf/2612.10841" target="_blank" rel="noopener noreferrer">
          <i class="fa-solid fa-file-lines" aria-hidden="true"></i> Paper
        </a>
        <span class="publication-link publication-link--disabled" aria-disabled="true" title="Coming soon">
          <i class="fa-solid fa-globe" aria-hidden="true"></i> Project Page
        </span>
        <a class="publication-link" href="https://github.com/bonjour-npy/A2CFlow" target="_blank" rel="noopener noreferrer">
          <i class="fa-brands fa-github" aria-hidden="true"></i> Code
        </a>
      </div>
    </div>
  </article>
</section>

<section id="experience" class="home-section" aria-labelledby="experience-title">
  <h2 id="experience-title">Experience</h2>
  <h3 class="section-kicker">Education</h3>
  <div class="experience-list">
    <article class="experience-item">
      <img class="experience-item__badge" src="{{ site.baseurl }}/images/uestc-badge.png" alt="UESTC Logo" width="80" height="80" loading="lazy">
      <div class="experience-item__content">
        <div class="experience-item__heading">
          <h4>University of Electronic Science and Technology of China</h4>
          <span class="experience-item__date">2024–2027 (expected)</span>
        </div>
        <p class="experience-item__role">M.Eng. in Computer Science · Advisors: Prof. <a href="https://feinanshan.github.io/" target="_blank" rel="noopener noreferrer">Ping Hu</a> and Prof. <a href="https://scholar.google.com/citations?user=-bk1CrcAAAAJ" target="_blank" rel="noopener noreferrer">Xiaofeng Zhu</a> (IEEE Fellow)</p>
        <p>GPA: 3.98 / 4.00 ｜ <strong>National Scholarship</strong> ｜ Outstanding Graduate</p>
      </div>
    </article>

    <article class="experience-item">
      <img class="experience-item__badge" src="{{ site.baseurl }}/images/guet-badge.svg" alt="GUET Logo" width="80" height="80" loading="lazy">
      <div class="experience-item__content">
        <div class="experience-item__heading">
          <h4>Guilin University of Electronic Technology</h4>
          <span class="experience-item__date">2020–2024</span>
        </div>
        <p class="experience-item__role">B.Eng. in Computer Science</p>
        <p>Weighted Average: 89.8 / 100 ｜ <strong>National Scholarship</strong> ｜ Outstanding Graduate (Provincial-level)</p>
      </div>
    </article>
  </div>
</section>

<section id="awards" class="home-section" aria-labelledby="awards-title">
  <h2 id="awards-title">Awards</h2>
  <ul class="award-list">
    <li><span>Outstanding Graduate, <em>University of Electronic Science and Technology of China</em></span><time>2027</time></li>
    <li><span><strong>National Scholarship for Graduate Students</strong>, <em>Ministry of Education of China</em></span><time>2026</time></li>
    <li><span>Outstanding Graduate (Provincial-level), <em>Guangxi Zhuang Autonomous Region</em></span><time>2024</time></li>
    <li><span><strong>National Scholarship for Undergraduate Students</strong>, <em>Ministry of Education of China</em></span><time>2023</time></li>
    <li><span>CASC Scholarship (Third Prize), <em>China Aerospace Science and Technology Corporation</em></span><time>2022</time></li>
    <li><span>Guangxi Zhuang Autonomous Region People's Government Scholarship</span><time>2021</time></li>
  </ul>
</section>

<section id="academic-services" class="home-section" aria-labelledby="academic-services-title">
  <h2 id="academic-services-title">Academic Service</h2>
  <div class="service-grid">
    <article class="service-card">
      <h3><i class="fa-solid fa-users" aria-hidden="true"></i> Conference Reviewing</h3>
      <p class="service-list">CVPR, PRCV, VCIP</p>
    </article>
    <article class="service-card">
      <h3><i class="fa-solid fa-book-open" aria-hidden="true"></i> Journal Reviewing</h3>
      <p class="service-list">IEEE Robotics and Automation Letters (RA-L)</p>
    </article>
  </div>
</section>
