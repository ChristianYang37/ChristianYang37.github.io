---
permalink: /
title: ""
description: "Chiwun (Christian) Yang is an AI researcher working on efficient, trustworthy, and theoretically grounded machine learning."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class="anchor" id="about-me"></span>

<section class="profile-hero">
  <p class="profile-kicker">AI Researcher · CityUHK MSc AI Student</p>
  <h1>Building AI systems that are capable, efficient, and trustworthy.</h1>
  <p class="profile-lead">Hello, I’m <strong>Chiwun (Christian) Yang</strong> (杨智桓; Yang Chi Wun in Cantonese). I study the mechanisms and theory of modern machine learning, with a focus on large language models, reasoning and agents, efficient training and inference, and trustworthy AI.</p>
  <p>I am an <a href="https://www.cs.cityu.edu.hk/academic-programmes/msc-artificial-intelligence/admissions">MSc student in Artificial Intelligence at City University of Hong Kong</a> and a Research Assistant at the Hong Kong Institute of AI for Science, working with <a href="https://www.ningmiao.space/">Prof. Ning Miao</a> on AI for mathematics, LLM reasoning, and agentic reinforcement learning. I received my BEng in Artificial Intelligence from Sun Yat-sen University in 2025.</p>
  <div class="profile-actions" aria-label="Profile links">
    <a class="profile-button profile-button--primary" href="https://scholar.google.com/citations?user=LaAT8jwAAAAJ&hl=en">Google Scholar</a>
    <a class="profile-button" href="https://github.com/ChristianYang37">GitHub</a>
    <a class="profile-button" href="https://openreview.net/profile?id=~Chiwun_Yang1">OpenReview</a>
    <a class="profile-button" href="/Blogs/">Blog</a>
    <a class="profile-button" href="mailto:christiannyang37@gmail.com">Email</a>
  </div>
</section>

<span class="anchor" id="research"></span>

## Research {#research-overview}

My research combines theory and experiments to understand how modern machine learning systems learn, reason, and use information. I am interested in LLM inference, fine-tuning, reasoning and agents, the science of deep learning, and trustworthy and data-private machine learning. I especially enjoy connecting mathematical structure to measurable model behavior and working implementations, and I am open to new directions such as world models.

<div class="research-grid">
  <article class="research-card">
    <p class="research-card__index">01</p>
    <h3>Efficient LLMs & Agents</h3>
    <p>Sparse attention, KV-cache compression, speculative decoding, parameter-efficient fine-tuning, and systems for reasoning and agents.</p>
  </article>
  <article class="research-card">
    <p class="research-card__index">02</p>
    <h3>Trustworthy & Secure AI</h3>
    <p>Copyright-aware optimization, data privacy and recovery, calibration, and the foundations of safe and reliable model behavior.</p>
  </article>
  <article class="research-card">
    <p class="research-card__index">03</p>
    <h3>Learning Dynamics & Theory</h3>
    <p>Scaling laws, optimization and generalization, representation geometry, and how pretraining and reward learning shape model capabilities.</p>
  </article>
</div>

<span class="anchor" id="publications"></span>

## Publications & Preprints

<p class="section-note">Select a title for the abstract and BibTeX. An asterisk (*) marks equal contribution with authors in alphabetical order. See <a href="{{ site.author.googlescholar | escape }}">Google Scholar</a> for citations.</p>

{% assign papers = site.papers | sort: 'order' %}
<ol class="publication-list">
  {% for paper in papers %}
  <li>
    <span class="publication-venue">{{ paper.venue | escape }}{% if paper.accepted %} · Accepted{% endif %}</span>
    <a class="publication-title" href="{{ paper.url | relative_url }}" target="_self">{{ paper.title | escape }}</a>
    <div class="publication-authors">{% include paper-authors.html paper=paper %}</div>
    {% include paper-links.html paper=paper %}
  </li>
  {% endfor %}
</ol>

<span class="anchor" id="open-source"></span>

## Open Source {#open-source-projects}

<div class="project-grid">
  <article class="project-card">
    <p class="project-card__meta">Desktop AI · Oct 2026 – Present</p>
    <h3><a href="https://github.com/ChristianYang37/LOLPingYourAI">LOLPingYourAI</a></h3>
    <p>A desktop AI teammate that turns a ping into a screenshot, window context, and task intent for Codex, Claude, or DSH. Built with Electron and React, with persistent sessions, interruption controls, follow-ups, and recovery across app restarts.</p>
    <p class="project-links"><a href="https://github.com/ChristianYang37/LOLPingYourAI">Source</a> · <a href="https://github.com/ChristianYang37/LOLPingYourAI/releases/latest">macOS & Windows downloads</a></p>
  </article>
  <article class="project-card">
    <p class="project-card__meta">LLM Inference · Aug 2026 – Present</p>
    <h3><a href="https://github.com/ChristianYang37/LightCone-Spec">LightCone-Spec</a></h3>
    <p>A framework for online drafter adaptation in speculative decoding. Uses target-model feedback to adapt the drafter at request boundaries, with an SGLang-based runtime, exactness checks, telemetry, and resumable experiments.</p>
    <p class="project-links"><a href="https://github.com/ChristianYang37/LightCone-Spec">Source & documentation</a></p>
  </article>
</div>

Other projects include <a href="https://github.com/ChristianYang37/DLT-Proof-Writing-Skill">DLT Proof Writing Skill</a> for structured mathematical drafting and review, and <a href="https://github.com/ChristianYang37/fast_yolov7_pytorch">fast_yolov7_pytorch</a> for pruning and quantization. Research implementations are linked alongside the papers above.

<span class="anchor" id="honors"></span>

## Honors & Awards

<p class="section-note">Selected scholarships, reviewer recognition, and competition awards.</p>

<div class="honors-grid">
  <article class="honor-card">
    <p class="honor-card__meta">Academic Service · 2026</p>
    <h3>ICML 2026 Silver Reviewer</h3>
    <p>Recognition for reviewing contributions to the International Conference on Machine Learning.</p>
  </article>
  <article class="honor-card">
    <p class="honor-card__meta">Scholarship · 2026–2027</p>
    <h3><a href="https://www.ugc.edu.hk/eng/ugc/activity/ftss.html">Hong Kong Future Talents Scholarship Scheme for Advanced Studies (FTSS)</a></h3>
    <p>Merit-based HKSAR Government scholarship for postgraduate study in priority areas.</p>
  </article>
  <article class="honor-card">
    <p class="honor-card__meta">Mathematical Modeling · 2023–2024</p>
    <h3>Guangdong Provincial Third Prize, <a href="https://en.mcm.edu.cn/html_en/section/b77a1402496e05863c96de6120931806.html">CUMCM</a></h3>
    <p>Provincial recognition in the Contemporary Undergraduate Mathematical Contest in Modeling.</p>
  </article>
  <article class="honor-card">
    <p class="honor-card__meta">Innovation & Entrepreneurship</p>
    <h3>Silver Award, <a href="https://www.sysu.edu.cn/news/info/2161/1128851.htm">“Win at SYSU” Innovation and Entrepreneurship Competition</a></h3>
    <p>University-wide competition evaluating technical innovation, social value, and application potential.</p>
  </article>
  <article class="honor-card">
    <p class="honor-card__meta">Programming</p>
    <h3>Second Prize, Alibaba <a href="https://www.lingxigames.com/">Lingxi Games</a> Programming Competition</h3>
    <p>Industry-sponsored recognition for programming and technical problem solving.</p>
  </article>
  <article class="honor-card">
    <p class="honor-card__meta">Artificial Intelligence</p>
    <h3>Second Prize, SYSU AI Challenge</h3>
    <p>Sun Yat-sen University artificial intelligence competition.</p>
  </article>
</div>

<span class="anchor" id="experience"></span>

## Education & Experience

### Education

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-date">Sep 2026 – Present</div>
    <div><strong>MSc in Artificial Intelligence, City University of Hong Kong</strong><br><span class="timeline-meta">Current student · Department of Computer Science · FTSS scholarship recipient<br>Expected graduation: Jun 2027</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Sep 2021 – Jun 2025</div>
    <div><strong>BEng in Artificial Intelligence, Sun Yat-sen University</strong><br><span class="timeline-meta">School of Artificial Intelligence · Thesis: <a href="https://arxiv.org/abs/2512.22088">Unifying Learning Dynamics and Generalization in Transformers Scaling Law</a></span></div>
  </div>
</div>

### Research {#research-experience}

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-date">Oct 2026 – Present</div>
    <div><strong>Research Assistant, Hong Kong Institute of AI for Science, CityUHK</strong><br><span class="timeline-meta">Department of Data Science · Advisor: <a href="https://www.ningmiao.space/">Prof. Ning Miao</a><br>AI for mathematics, LLM reasoning, and agentic RL; studying representation geometry to understand and improve reasoning</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Oct 2024 – Jan 2026</div>
    <div><strong>Research Intern, <a href="https://www.eee.hku.hk/~nwong/">The University of Hong Kong</a></strong><br><span class="timeline-meta">Long-context compression and efficient LLM inference with Ngai Wong’s group</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Oct 2022 – Mar 2025</div>
    <div><strong>Research Intern, Zhao Song Research Group</strong><br><span class="timeline-meta">Copyright-aware optimization, training-data recovery, NTK analyses of prefix learning and 1-bit scaling, and sparse-attention approximation</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Aug 2022 – Feb 2024;<br>Jun – Dec 2025</div>
    <div><strong>Research Assistant, <a href="https://airs.cuhk.edu.cn/en">Shenzhen Institute of Artificial Intelligence and Robotics for Society</a></strong><br><span class="timeline-meta">Advisor: Nan Li · Efficient machine translation, YOLOv7 pruning and quantization, and few-shot industrial defect detection</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Sep 2022 – Dec 2023</div>
    <div><strong>Project Lead, National Undergraduate Innovation Project: AI Legal Assistant</strong><br><span class="timeline-meta">Advisor: Xuehe Wang · Legal-domain datasets, LLM fine-tuning, and a RASA-based question-answering system evaluated in a law-firm setting</span></div>
  </div>
</div>

### Engineering

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-date">Feb – Jul 2026</div>
    <div><strong>Machine Learning Engineer Intern, <a href="https://humanify.io/">Humanify</a></strong><br><span class="timeline-meta">Agentic RL with Slime/veRL, long-horizon rollout sampling, duplex decoding, and environment-aware audio generation for ASR training</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Nov 2025 – Jan 2026</div>
    <div><strong>Pretraining Engineer Intern (Project-Based), Sihe Cloud</strong><br><span class="timeline-meta">Domain-specific Qwen3-VL for video understanding, dataset iteration, and continual pretraining on 64 H100 GPUs</span></div>
  </div>
  <div class="timeline-item">
    <div class="timeline-date">Jun – Oct 2025</div>
    <div><strong>Machine Learning Engineer Intern, Sengine AI</strong><br><span class="timeline-meta">VLM multi-agent systems for 3D interior planning and multimodal retrieval-augmented generation</span></div>
  </div>
</div>

<span class="anchor" id="service"></span>

## Academic Service

Reviewer for NeurIPS 2026 (main conference and workshop), AAAI (2026–2027), ICLR (2025–2026), ICML (2025–2026; <strong>ICML 2026 Silver Reviewer</strong>), COLM (2025–2026), and AISTATS 2026, with additional reviewing service for ICLR 2025 workshops and a CVPR 2026 workshop.

<section class="contact-callout">
  <p class="profile-kicker">Let’s talk</p>
  <h2>Ideas, criticism, and collaborations are welcome.</h2>
  <p>I am always happy to discuss research on efficient and trustworthy AI, especially work that connects theory with systems.</p>
  <a class="profile-button profile-button--primary" href="mailto:christiannyang37@gmail.com">christiannyang37 [at] gmail [dot] com</a>
</section>

<p class="last-updated">Last updated: December 22, 2026.</p>
