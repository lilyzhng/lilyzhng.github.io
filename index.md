---
layout: splash
title: "Lily Zhang"
permalink: /
author_profile: true
---

<div class="header-container home-header">
  <div class="name-container">
    <h1 class="author-name">Lily Zhang</h1>
  </div>
  <div class="navigation-container">
    <a href="/" class="nav-link">Home</a>
    <a href="/writing/" class="nav-link">Writing</a>
    <a href="/projects" class="nav-link">Projects</a>
    <a href="/talks" class="nav-link">Talks</a>
  </div>
</div>

<div class="home-frame">
<div class="intro-section">
<!-- ░░░ Bio block with photo and links ░░░ -->
<div class="intro-flex">
  <div class="intro-left">          <!-- NEW wrapper -->
      <img src="/assets/img/prof_pic.jpeg"
           alt="Lily Zhang"
           class="intro-avatar">
  </div>

  <div class="intro-text">
    <p>
      I’m Lily Zhang, a Tech Lead and Research Scientist in the Bay Area, California. I have 10 years of experience building AI products for post-training. This includes generating AI training data, RL environments, designing evaluations, agentic post-training pipelines. Papers at CVPR, ICCV, NeurIPS, RAL
      <a href="https://arxiv.org/abs/2412.15447">[1]</a>
      <a href="https://openaccess.thecvf.com/content/CVPR2022/papers/Zhang_SIMBAR_Single_Image-Based_Scene_Relighting_for_Effective_Data_Augmentation_for_CVPR_2022_paper.pdf">[2]</a>
      <a href="https://openaccess.thecvf.com/content/ICCV2023W/OODCV/papers/Shrivastava_DatasetEquity_Are_All_Samples_Created_Equal_In_The_Quest_For_ICCVW_2023_paper.pdf">[3]</a>
      <a href="https://openaccess.thecvf.com/content/CVPR2022W/VDU/papers/Jaipuria_deepPIC_Deep_Perceptual_Image_Clustering_for_Identifying_Bias_in_Vision_CVPRW_2022_paper.pdf">[4]</a>
      <a href="https://openaccess.thecvf.com/content_CVPRW_2020/papers/w45/Jaipuria_Deflating_Dataset_Bias_Using_Synthetic_Data_Augmentation_CVPRW_2020_paper.pdf">[5]</a>.
      Keynotes at <a href="https://www.linkedin.com/feed/update/urn:li:activity:7043634213106974720/" target="_blank" rel="noopener">NVIDIA GTC</a> and <a href="https://www.linkedin.com/pulse/from-lab-road-turning-self-driving-research-production-zhang/?trackingId=eV%2FKTo9HTx6STl2nFehbLA%3D%3D" target="_blank" rel="noopener">IEEE IROS</a>.
    </p>
    <p>
      I like turning research into products people use, open-sourced: <a href="https://sofagenius.ai/" target="_blank" rel="noopener">SofaGenius</a> (Anthropic hackathon finalist, top 15/13k), <a href="https://github.com/zarazhangrui/frontend-slides" target="_blank" rel="noopener">Frontend Slides</a> (25K+ GitHub stars), and the <a href="https://github.com/dzhng/deep-seek" target="_blank" rel="noopener">Deep-Seek</a> research agent (500+ GitHub stars).
      At <a href="https://lat.ai/" target="_blank" rel="noopener">Latitude AI</a>, I build LLMs, multimodal LLMs, and AI agents for physical AI (<a href="https://x.com/lily_gpupoor/status/2032687023832838450" target="_blank" rel="noopener">Modal GTC</a> panel on agentic post-training).
    </p>
    <p>
      Recent work: <a href="https://openreview.net/pdf?id=hX4sExRWLW" target="_blank" rel="noopener">C-Instrument</a>, automating RL data generation and hillclimbing with a constitution-grid instrument (COLM 2026 ER); <a href="/writing/harbor-rlvr-environment/">AURA</a>, RLVR reward shaping from a hierarchical failure taxonomy; <a href="https://arxiv.org/abs/2605.25297" target="_blank" rel="noopener">Eureka</a>: feature engineering as agentic code generation w Alibaba Cloud, SFT + RL post-trained AI-infra agent deployed in production (<a href="https://neurips.cc/virtual/2025/loc/mexico-city/129981">NeurIPS-W 2025</a>, <a href="https://doi.org/10.1007/978-981-92-0378-9_33" target="_blank" rel="noopener">DASFAA 2026</a>). Publishing as Xianling Zhang.
    </p>
    <p class="social-links"><a href="https://x.com/lily_gpupoor" target="_blank" rel="noopener">X</a> / <a href="/assets/pdf/lily_cv.pdf" class="cv-link" target="_blank" rel="noopener">CV</a> / <a href="https://www.linkedin.com/in/lilyzhng/" target="_blank" rel="noopener">In</a> / <a href="mailto:lilyzhng.ai@gmail.com">Email</a> / <a href="https://scholar.google.com/citations?user=la-Mx-UAAAAJ" target="_blank" rel="noopener">Scholar</a> / <a href="https://github.com/lilyzhng" target="_blank" rel="noopener">GitHub</a></p>
  </div>
</div>
</div><!-- /.intro-section -->

<h2 class="status-quo-heading" id="sota">SOTA TV</h2>
<div class="sota-grid">
{% for episode in site.data.sota %}
  <div class="sota-episode">
    <a class="sota-post" href="https://x.com/lily_gpupoor/status/{{ episode.post }}" target="_blank" rel="noopener">
      <img src="/assets/img/sota/{{ episode.youtube }}.jpg" width="640" height="360" alt="" />
      <span class="sota-guest"><span class="sota-number">0{{ forloop.index }}</span> {{ episode.guest }} <span class="sota-affiliation">·&nbsp;{{ episode.affiliation }}</span></span>
      <span class="sota-views">{{ episode.views }} views on X</span>
    </a>
    <a class="sota-video" href="https://www.youtube.com/watch?v={{ episode.youtube }}" target="_blank" rel="noopener" aria-label="Full episode with {{ episode.guest }} on YouTube">YouTube</a>
  </div>
{% endfor %}
</div>

<h2 class="status-quo-heading" id="ai-research">AI Research</h2>

<div class="news-section research-section">
<p class="research-more">Find all published research <a href="https://scholar.google.com/citations?user=la-Mx-UAAAAJ" target="_blank" rel="noopener">here</a>.</p>

<div class="research-entry">
  <a class="research-title" href="https://neurips2026-speculative-decoding.vercel.app/" target="_blank" rel="noopener">Speculative Decoding: How It Evolved, When It Stays Lossless, and What's Next</a>
  <div class="research-authors"><strong>L Zhang</strong>, M Kanna · Published at NeurIPS 2026 Education Track</div>
  <div class="research-desc">Inference research on how EAGLE-3, DFlash, DeepSeek DSpark, and DFlash 2 evolved to overcome successive bottlenecks, and where are future promising directions.</div>
  <div class="research-links">
    <a href="https://x.com/lily_gpupoor/status/2096663433068556361" target="_blank" rel="noopener">X (136k views, 1.1k+ bookmarks)</a>
    <a href="https://neurips2026-speculative-decoding.vercel.app/" target="_blank" rel="noopener">Interactive Tutorial</a>
    <a href="https://neurips.cc/virtual/2026/loc/sydney/177876" target="_blank" rel="noopener">NeurIPS</a>
    <a href="https://openreview.net/forum?id=WWZJoOl2H1" target="_blank" rel="noopener">OpenReview</a>
    <a href="https://github.com/lilyzhng/2026_NeurIPS_Education" target="_blank" rel="noopener">Code</a>
  </div>
</div>

<div class="research-entry">
  <a class="research-title" href="https://openreview.net/pdf?id=hX4sExRWLW" target="_blank" rel="noopener">C-Instrument: Automating RL Data Generation and Hillclimbing with a Constitution-Grid Instrument</a>
  <div class="research-authors"><strong>X Zhang</strong> · COLM 2026 ER</div>
  <div class="research-desc">Post-trained safety guard model with RL, automatic synthetic data generation for safety alignment</div>
  <div class="research-links"><a href="https://openreview.net/pdf?id=hX4sExRWLW" target="_blank" rel="noopener">Paper</a> <a href="/writing/c-instrument/">Blogpost</a> <a href="https://github.com/lilyzhng/c-instrument" target="_blank" rel="noopener">Code</a> <a href="https://huggingface.co/datasets/lilyzhng/c-guard" target="_blank" rel="noopener">Dataset</a></div>
</div>

<div class="research-entry">
  <a class="research-title" href="https://arxiv.org/abs/2605.25297" target="_blank" rel="noopener">Eureka: Feature Engineering as Agentic Code Generation</a>
  <div class="research-authors">H Li, R Jia, X Wu, Y Qian, Z Zheng, <strong>X Zhang</strong> · NeurIPS-W 2025, Proceedings of the 31st International Conference on Database Systems for Advanced Applications (DASFAA 2026, Oral)</div>
  <div class="research-desc">SFT + RL post-trained AI-infra agent deployed at Alibaba Cloud: +16% demand, 91% adoption.</div>
  <div class="research-links"><a href="https://arxiv.org/abs/2605.25297" target="_blank" rel="noopener">Paper</a> <a href="/assets/pdf/eureka_poster_neurips.pdf" target="_blank" rel="noopener">Poster</a> <a href="http://eureka.swam.top/eureka/home.html" target="_blank" rel="noopener">Project Page</a></div>
</div>

<div class="research-entry">
  <a class="research-title" href="/writing/harbor-rlvr-environment/">AURA: Automatic Reward Shaping from a Hierarchical Failure Taxonomy</a>
  <div class="research-authors"><strong>X Zhang</strong></div>
  <div class="research-desc">Build verifiable failure taxonomy for RL reward shaping in Multi-turns harbor terminal environment.</div>
  <div class="research-links"><a href="/writing/harbor-rlvr-environment/">Blogpost</a> <span class="research-soon">Code (Soon)</span> <span class="research-soon">Data (Soon)</span></div>
</div>

<div class="research-entry">
  <a class="research-title" href="https://supergeneral.vercel.app/" target="_blank" rel="noopener">SuperGeneral: Compositional Tool Environments for Long-Horizon Agents</a>
  <div class="research-authors"><strong>X Zhang</strong></div>
  <div class="research-desc">Learn meta skills. Evaluates four frontier models on tool use, composition, and creation on law, consulting, and investment banking domain datasets.</div>
  <div class="research-links"><a href="https://supergeneral.vercel.app/" target="_blank" rel="noopener">Project Page</a> <a href="https://github.com/lilyzhng/OpenEnv" target="_blank" rel="noopener">Code</a></div>
</div>

<div class="research-entry">
  <a class="research-title" href="https://simbarv1.github.io" target="_blank" rel="noopener">SIMBAR: Single Image-Based Scene Relighting for Effective Data Augmentation for Automated Driving Vision Tasks</a>
  <div class="research-authors"><strong>X Zhang</strong>, N Tseng, A Syed, R Bhasin, N Jaipuria · Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2022</div>
  <div class="research-links"><a href="https://simbarv1.github.io" target="_blank" rel="noopener">Project Page</a> <a href="https://openaccess.thecvf.com/content/CVPR2022/papers/Zhang_SIMBAR_Single_Image-Based_Scene_Relighting_for_Effective_Data_Augmentation_for_CVPR_2022_paper.pdf" target="_blank" rel="noopener">Paper</a></div>
</div>

<div class="research-entry">
  <a class="research-title" href="https://openaccess.thecvf.com/content_CVPRW_2020/papers/w45/Jaipuria_Deflating_Dataset_Bias_Using_Synthetic_Data_Augmentation_CVPRW_2020_paper.pdf" target="_blank" rel="noopener">Deflating Dataset Bias Using Synthetic Data Augmentation</a>
  <div class="research-authors">N Jaipuria, <strong>X Zhang</strong>, R Bhasin, M Arafa, P Chakravarty, S Shrivastava, S Manglani, VN Murali · Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW), 2020</div>
  <div class="research-links"><a href="https://openaccess.thecvf.com/content_CVPRW_2020/papers/w45/Jaipuria_Deflating_Dataset_Bias_Using_Synthetic_Data_Augmentation_CVPRW_2020_paper.pdf" target="_blank" rel="noopener">Paper</a></div>
</div>
</div>

<h2 class="status-quo-heading">Advisory Boards</h2>

<div class="news-section research-section">
<div class="research-entry">
  <a class="research-title" href="https://www.linkedin.com/feed/update/urn:li:activity:7265427014088556546/" target="_blank" rel="noopener">Industry Advisory Board, Texas A&amp;M University</a>
  <div class="research-desc">Robotics / MXET program.</div>
  <div class="research-links"><a href="https://www.linkedin.com/feed/update/urn:li:activity:7265427014088556546/" target="_blank" rel="noopener">Board Meeting</a></div>
</div>

<div class="research-entry">
  <span class="research-title">Industry Advisory Board, University of Delaware</span>
  <div class="research-desc">Supporting young researchers and shaping strategic directions for the CAR Robotics Lab.</div>
</div>

<div class="research-entry">
  <a class="research-title" href="https://dl.acm.org/journal/tiot/calls-for-papers" target="_blank" rel="noopener">Guest Editor, ACM Transactions on Internet of Things</a>
  <div class="research-desc">Autonomous Driving special issue.</div>
  <div class="research-links"><a href="https://dl.acm.org/journal/tiot/calls-for-papers" target="_blank" rel="noopener">Call for Papers</a></div>
</div>
</div>

</div><!-- /.home-frame -->




<!-- put this at the very end of index.md (or whatever page),            -->
<!-- right before the closing markdown '---' or before any footer include -->
{% raw %}
<script>
/* unified handler from previous message */
document.addEventListener("DOMContentLoaded", () => {
  // Hide 'Show more' buttons if there are no hidden items
  document.querySelectorAll(".more-button").forEach(btn => {
    const target = document.querySelector(btn.dataset.target);
    if (target && target.querySelectorAll(".hidden").length === 0) {
      btn.style.display = 'none';
    }
    
    btn.addEventListener("click", () => {
      const target = document.querySelector(btn.dataset.target);
      if (!target) return;

      target.querySelectorAll(".hidden").forEach(fig => {
        fig.classList.remove("hidden");
        const ifr = fig.querySelector("iframe[data-src]");
        if (ifr) ifr.src = ifr.dataset.src;
      });

      btn.remove();
    });
  });
});
</script>
{% endraw %}


<style>
.sota-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 16px; margin: 0 0 1.5rem; }
.sota-episode { --number-width: 1rem; font-size: .73rem; line-height: 1.45; }
.sota-grid a { border: 0; text-decoration: none; }
.sota-post img { display: block; width: 100%; height: auto; border-radius: 5px; margin-bottom: 8px; }
.sota-guest { display: block; position: relative; padding-left: var(--number-width); color: #043976; font-size: .84rem; font-weight: 700; }
.sota-number { position: absolute; left: 0; line-height: 1.218rem; color: #747e8b; font-size: .7rem; font-weight: 500; }
.sota-affiliation { color: #555e6a; font-size: .7rem; font-weight: 400; }
.sota-views { margin-left: var(--number-width); white-space: nowrap; }
.sota-grid .sota-views, .sota-grid .sota-video { color: #043976; text-decoration: underline; }
.sota-grid .sota-video { margin-left: .4em; }
.sota-post:hover .sota-guest { text-decoration: underline; }
@media (max-width: 900px) {
  .sota-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px 12px; }
}
@media (max-width: 500px) {
  .sota-grid .sota-video { display: block; margin-left: var(--number-width); }
}
.status-quo-heading { margin-bottom: 0.6rem; }
.research-section { align-items: stretch; text-align: left; padding-left: calc(220px + 1.5rem); }
@media (max-width: 767px) { .research-section { padding-left: 0; } }
.research-section .research-more,
.research-section .research-entry { width: 100%; }
.research-more { margin: 0 0 1rem; }
.research-more a { color: #2437e7; text-decoration: underline; border-bottom: none; }
.research-entry { margin: 0 0 1rem; }
.research-title { display: block; color: #043976; font-weight: 700; font-size: 0.97rem; line-height: 1.4; text-decoration: none; border-bottom: none; }
a.research-title:visited { color: #043976; }
a.research-title:hover { text-decoration: underline; border-bottom: none; }
.research-authors { font-size: 0.83rem; color: #333; margin-top: 2px; }
.research-desc { font-size: 0.79rem; color: #666; margin-top: 2px; line-height: 1.45; }
.research-links { margin-top: 3px; font-size: 0.83rem; }
.research-links a { color: #1a1a1a; text-decoration: underline; margin-right: 0.6rem; border-bottom: none; }
.research-links a:hover { color: #2437e7; border-bottom: none; }
.research-soon { color: #9aa3ad; }
.section-ruled { display: flex; align-items: center; gap: 14px; }
.section-ruled::after { content: ""; flex: 1; height: 1px; background: linear-gradient(to right, #c9c9c9, transparent); }
</style>

<!-- Visitor Counter -->
{% include visitor_counter_inline.html %}