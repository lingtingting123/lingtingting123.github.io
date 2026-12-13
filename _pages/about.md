---
permalink: /
layout: home
description: "Shunge Zou, computer science undergraduate at Sichuan University, researching reliable and adaptive foundation models."
redirect_from:
  - /about/
  - /about.html
---

<section class="hero" id="about-me" aria-labelledby="name" tabindex="-1">
  <div class="hero-copy">
    <div class="hero-heading">
      <h1 id="name">
        <span>{{ site.author.name }}</span>
        <span class="hero-name-zh" lang="zh-Hans">邹顺戈</span>
      </h1>
      <p class="hero-role">Computer Science · Sichuan University</p>
    </div>
    <p>
      Hi! I'm Shunge Zou, a B.S. Candidate in Computer Science with Honor at Sichuan University (2023–2027).
      Since 2025, I started my research internship, where I am fortunate to be
      advised by <a href="https://luoxiao12.github.io/" target="_blank" rel="noopener">Prof. Xiao Luo</a> (UW-Madison) and
      <a href="https://qiaoziyue.com/" target="_blank" rel="noopener">Prof. Ziyue Qiao</a> (GBU). I also collaborate closely with
      <a href="https://juweipku.github.io/" target="_blank" rel="noopener">Prof. Wei Ju</a> (SCU).
      My research interests lie in reliable and adaptive foundation models. My previous work has studied adaptive vision-language models and reliable language models, and I am recently exploring agentic reinforcement learning.
    </p>
    {% if site.author.email %}
      <div class="hero-actions">
        <a class="button" href="mailto:{{ site.author.email }}">Email <span aria-hidden="true">↗</span></a>
      </div>
    {% endif %}
  </div>
  <figure class="hero-portrait">
    <img src="{{ site.author.avatar | relative_url }}" alt="Portrait of {{ site.author.name }}" width="1576" height="2302" fetchpriority="high">
  </figure>
</section>

<section class="content-section" id="-publications" aria-labelledby="publications-heading">
  <h2 id="publications-heading"><span class="section-icon icon-publications" aria-hidden="true"></span>Publications</h2>
  <div class="publication-list">
    <article class="publication">
      <div class="publication-copy">
        <p class="venue">ACL 2026 Findings</p>
        <h3><a href="https://aclanthology.org/2026.findings-acl.1860/" target="_blank" rel="noopener">DANCE: Diversity-attended Dynamic Caching with Asymmetric Quantization for Test-time Adaptation of Vision-language Models <span class="paper-arrow" aria-hidden="true">↗</span></a></h3>
        <p class="authors"><strong>Shunge Zou</strong>, Changhu Wang, Wei Ju, Ziyue Qiao, Xiao Luo</p>
      </div>
      <figure class="publication-figure">
        <img src="{{ '/images/dance-framework.png' | relative_url }}" alt="DANCE framework overview" width="1365" height="555" decoding="async">
      </figure>
    </article>
    <article class="publication">
      <div class="publication-copy">
        <p class="venue">KDD 2027</p>
        <h3>AURORA: Asynchronous Dual Distillation with Trajectory Tracking for Test-time Graph Out-of-Distribution Detection</h3>
        <p class="authors">Xuanting Fan, Chenyu Wang, <strong>Shunge Zou</strong>, Qi Zhang, Yifan Wang, Wei Ju, Chong Chen, Xian-Sheng Hua, Xiao Luo</p>
      </div>
      <figure class="publication-figure">
        <img src="{{ '/images/aurora-framework.png' | relative_url }}" alt="AURORA framework overview" width="1503" height="441" loading="lazy" decoding="async">
      </figure>
    </article>
  </div>
</section>

<section class="content-section details-section" id="-internships" aria-labelledby="internships-heading">
  <h2 id="internships-heading"><span class="section-icon icon-internships" aria-hidden="true"></span>Internships</h2>
  <div class="details-card">
    <div class="detail-row">
      <p class="detail-date"><time datetime="2025-05">May 2025</time> – Present</p>
      <div class="school">
        <!-- Official W Crest from the UW–Madison digital logo bundle. -->
        <img class="school-crest" src="{{ '/images/uw-madison-crest.svg' | relative_url }}" alt="" width="48" height="48" loading="lazy" decoding="async">
        <div>
          <h3>Research Internship</h3>
          <p><a href="https://www.wisc.edu/" target="_blank" rel="noopener">University of Wisconsin–Madison</a>, USA</p>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="content-section details-section" id="-education" aria-labelledby="education-heading">
  <h2 id="education-heading"><span class="section-icon icon-education" aria-hidden="true"></span>Education</h2>
  <div class="details-card">
    <div class="detail-row">
      <p class="detail-date"><time datetime="2023-09">Sep 2023</time> – Present</p>
      <div class="school">
        <img src="{{ '/images/scu.png' | relative_url }}" alt="" width="48" height="48" loading="lazy" decoding="async">
        <div>
          <h3>Sichuan University</h3>
          <p>B.S. Candidate in Computer Science with Honor</p>
        </div>
      </div>
    </div>
    <div class="detail-row">
      <p class="detail-date">English proficiency</p>
      <p>TOEFL <strong>5.5/6</strong></p>
    </div>
  </div>
</section>

<section class="content-section details-section" id="-honors-and-awards" aria-labelledby="honors-heading">
  <h2 id="honors-heading"><span class="section-icon icon-honors" aria-hidden="true"></span>Honors and Awards</h2>
  <ul class="details-card awards" role="list">
    <li class="detail-row">
      <p class="detail-date"><time datetime="2025-12">Dec 2025</time></p>
      <div>
        <h3>National Scholarship</h3>
        <p>Ministry of Education, China</p>
      </div>
    </li>
    <li class="detail-row">
      <p class="detail-date"><time datetime="2024-12">Dec 2024</time></p>
      <div>
        <h3>National Scholarship</h3>
        <p>Ministry of Education, China</p>
      </div>
    </li>
    <li class="detail-row">
      <p class="detail-date"><time datetime="2024-10">Oct 2024</time></p>
      <div>
        <h3>First-Class Scholarship</h3>
        <p>Sichuan University (Top 1%)</p>
      </div>
    </li>
  </ul>
</section>
