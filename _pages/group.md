---
layout: archive
title: "Hakiim Lab"
permalink: /lab/
author_profile: false
classes: wide
excerpt: "Hakiim Lab conducts research in symbolic data analysis, statistical machine learning and deep learning at Universiti Putra Malaysia."
redirect_from:
  - /group/
---

{% include base_path %}


<style>
/* Local to /lab/. Existing theme, logo files and navigation remain intact. */
#main > .archive:has(> .hl-page){float:none;width:100%;max-width:1000px;margin-inline:auto;clear:both;min-width:0;}
.archive:has(> .hl-page) > .page__title{display:none;}
.hl-page{
 --navy:#10243c;--ink:#263340;--blue:#245786;--muted:#536271;--rule:#dce2e8;
 --pale:#f4f6f8;--accent:#8b243d;
 max-width:1000px;margin:0 auto 2.5rem;min-width:0;
 font:16px/1.55 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
 color:var(--ink);overflow-wrap:break-word;container-type:inline-size;
}
.hl-page *, .hl-page *::before,.hl-page *::after{box-sizing:border-box;}
.hl-page :is(h1,h2,h3,h4,p,ul,figure){margin:0;padding:0;color:inherit;border:0;}
.hl-page :is(h1,h2,h3,h4){color:var(--navy);line-height:1.3;font-family:inherit;}
.hl-page h1{font:400 clamp(2.4rem,5vw,3.4rem)/1.1 Georgia,"Times New Roman",serif;letter-spacing:-.04em;}
.hl-page h2{font:400 1.85rem/1.25 Georgia,"Times New Roman",serif;letter-spacing:-.025em;}
.hl-page h3{font-size:1.02rem;font-weight:650;}
.hl-page h4{font-size:.96rem;font-weight:650;}
.hl-page p+p{margin-top:.35em;}
.hl-page a{color:var(--blue);text-decoration:underline;text-underline-offset:3px;overflow-wrap:anywhere;}
.hl-page a:hover{color:var(--accent);}
.hl-page :is(a,summary):focus-visible{outline:2px solid var(--blue);outline-offset:4px;}
.hl-page .hl-brand{display:flex;align-items:center;justify-content:space-between;gap:1.4rem;padding:4px 0 18px;border-bottom:2px solid var(--navy);}
.hl-page .hl-brand img{display:block;width:160px;max-width:33%;height:auto;object-fit:contain;border:0;box-shadow:none;border-radius:0;margin:0;}
.hl-page .hl-affiliation{font-size:.84rem;color:var(--muted);margin-top:6px;}
.hl-page .hl-intro{padding:20px 0 17px;font-size:1.06rem;max-width:80ch;}
.hl-page .hl-intro p+p{font-size:.89rem;color:var(--muted);}
.hl-page .hl-nav{display:flex;align-items:center;gap:8px 24px;flex-wrap:wrap;padding:10px 0 12px;border-block:1px solid var(--rule);}
.hl-page .hl-nav a{font-weight:600;font-size:.86rem;text-decoration:none;line-height:1.6;}
.hl-page .hl-section{margin-top:32px;scroll-margin-top:90px;}
.hl-page .hl-section>h2{margin:0 0 12px;}
.hl-page [id]{scroll-margin-top:90px;}
.hl-page .hl-note,.hl-page .hl-meta{font-size:.8rem;color:var(--muted);line-height:1.5;}
.hl-page .hl-meta{margin-top:4px;}
.hl-page .hl-themes{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;padding:12px 0 18px;border-top:1px solid var(--rule);}
.hl-page .hl-themes h3,.hl-page .hl-card h3{margin-bottom:5px;}
.hl-page .hl-themes p,.hl-page .hl-card p{font-size:.88rem;}
.hl-page .hl-subtitle{margin:20px 0 4px;}
.hl-page .hl-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 24px;}
.hl-page .hl-card{padding:11px 0;border-top:1px solid var(--rule);min-width:0;}
.hl-page .hl-card .hl-meta{margin-bottom:4px;}
.hl-page .hl-card .hl-kicker{font-size:.8rem;color:var(--muted);}
.hl-page .hl-disclosure{border-top:1px solid var(--rule);padding:0;margin:4px 0;}
.hl-page .hl-disclosure:last-child{border-bottom:1px solid var(--rule);}
.hl-page .hl-disclosure summary{cursor:pointer;min-height:44px;padding:11px 0;font-weight:600;color:var(--navy);font-size:.96rem;}
.hl-page .hl-disclosure summary::marker{color:var(--muted);}
.hl-page .hl-count{font-size:.81rem;color:var(--muted);font-weight:400;margin-left:.4em;}
.hl-page .hl-disclosure>div,.hl-page .hl-disclosure>.hl-note{margin:0 0 10px;}
.hl-page .hl-profile{display:grid;grid-template-columns:76px minmax(0,1fr);gap:16px;align-items:center;margin:4px 0 18px;padding:12px 0;}
.hl-page .hl-profile img{display:block;width:72px;height:72px;object-fit:cover;object-position:center top;border-radius:50%;margin:0;border:0;box-shadow:none;}
.hl-page .hl-profile p,.hl-page .hl-person p{font-size:.84rem;}
.hl-page .hl-profile h3{margin:3px 0;}
.hl-page .hl-roster{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 24px;}
.hl-page .hl-person{padding:8px 0 12px;border-top:1px solid var(--rule);min-width:0;}
.hl-page .hl-person h4{margin-bottom:3px;}
.hl-page .hl-publication,.hl-page .hl-event{display:grid;grid-template-columns:48px minmax(0,1fr);gap:14px;align-items:start;padding:11px 0;border-top:1px solid var(--rule);}
.hl-page .hl-event{grid-template-columns:100px minmax(0,1fr);}
.hl-page .hl-publication h3,.hl-page .hl-event h3{font-size:.95rem;line-height:1.4;margin-bottom:4px;}
.hl-page .hl-publication p,.hl-page .hl-event p{font-size:.84rem;color:var(--muted);}
.hl-page .hl-year{color:var(--muted);font-size:.83rem;font-weight:600;padding-top:1px;}
.hl-page .hl-link{font-size:.86rem;margin-top:10px;}
.hl-page .hl-contact{margin-top:14px;padding:14px 0 0;border-top:1px solid var(--rule);}
.hl-page .hl-contact p{font-size:.88rem;}
.hl-page footer{margin-top:25px;border-top:1px solid var(--rule);padding-top:12px;color:var(--muted);font-size:.82rem;display:flex;flex-wrap:wrap;justify-content:space-between;gap:10px;}
@container (max-width:680px){.hl-page .hl-themes{grid-template-columns:1fr;gap:12px;}}
@container (max-width:480px){.hl-page .hl-grid,.hl-page .hl-roster{grid-template-columns:1fr;}.hl-page .hl-section{margin-top:26px;}.hl-page .hl-nav{gap:8px 15px;}.hl-page .hl-event{grid-template-columns:76px minmax(0,1fr);gap:8px;}}
@media(max-width:600px){.hl-page{font-size:15px;}.hl-page .hl-themes{grid-template-columns:1fr;}.hl-page .hl-grid,.hl-page .hl-roster{grid-template-columns:1fr;}.hl-page .hl-brand{gap:12px;}.hl-page h2{font-size:1.6rem;}}
@media print{.hl-page .hl-nav{display:none;}.hl-page :is(.hl-card,.hl-person,.hl-publication){break-inside:avoid;}}

.hl-page .hl-cohort{display:grid;grid-template-columns:112px minmax(0,1fr);gap:16px;padding:10px 0;border-top:1px solid var(--rule);}
.hl-page .hl-cohort>.hl-year{padding-top:8px;}
.hl-page .hl-cohort-members .hl-person{border-top:0;padding:6px 0 10px;}
.hl-page .hl-cohort-members .hl-person+.hl-person{border-top:1px solid var(--rule);padding-top:10px;}
@media(max-width:480px){.hl-page .hl-cohort{grid-template-columns:1fr;gap:2px;}}
</style>

<div class="hl-page" markdown="0">
<header class="hl-brand" id="lab-heading">
  <div>
    <h1>Hakiim Lab</h1>
    <p class="hl-affiliation">Statistical Methodology &amp; Data Science<br>Department of Mathematics and Statistics, Faculty of Science, Universiti Putra Malaysia</p>
  </div>
  <img src="{{ '/images/sdsg/upm-logo.webp' | relative_url }}" alt="Universiti Putra Malaysia logo">
</header>
<div class="hl-intro" id="lab-about">
  <p>We develop statistical and computational methods for large, complex and aggregated data, with an emphasis on information retention, estimation accuracy and computational efficiency.</p>
  <p>Affiliated with the <a href="https://sdsg-upm.github.io/">Statistical Data Science Group (SDSG)</a>.</p>
</div>
<nav class="hl-nav" aria-label="Lab page navigation">
  <a href="#lab-research">Research</a>
  <a href="#lab-people">People</a>
  <a href="#lab-publications">Publications</a>
  <a href="#lab-activities">Activities</a>
  <a href="#lab-join">Join us</a>
</nav>

<section class="hl-section" id="lab-research">
  <h2>Research</h2>
  <div class="hl-themes">
    <article><h3>Symbolic data analysis</h3><p>Symbolic likelihoods, histogram- and interval-valued data, distribution-valued models and optimal data representations.</p></article>
    <article><h3>Statistical machine learning</h3><p>Imbalanced classification, adaptive resampling, high-dimensional prediction and uncertainty quantification.</p></article>
    <article><h3>Statistical deep learning</h3><p>Symbolic and federated learning, reliable neural networks and inference from complex or aggregated data.</p></article>
  </div>
  <h3 class="hl-subtitle" id="lab-projects">Funded projects</h3>
  <div class="hl-grid">
<article class="hl-card"><p class="hl-meta">Geran Putra Khas · 2026–2028</p><h3>Federated Symbolic Statistical Learning for Privacy-preserving Electronic Health Records and Patient Monitoring</h3><p><strong>RM101,028</strong> · Principal investigator</p><p>Collaborators: UiTM, Hospital Dalat and Hospital Tengku Permaisuri Norashikin.</p></article><article class="hl-card"><p class="hl-meta">Geran Putra Inisiatif Putra Muda · 2026–2028</p><h3>Adaptive Composite-Likelihood Symbolic Inference and Optimal Histogram Design for High-Dimensional Data</h3><p><strong>RM20,000</strong> · Principal investigator</p><p>Collaborator: Malaysian Meteorological Department.</p></article>
  </div>
  <p class="hl-link"><a href="{{ '/academic-record/' | relative_url }}#funding">Additional projects and consultancy</a></p>
  <details class="hl-disclosure" id="lab-applications">
    <summary>Scientific applications and collaborations</summary>
    <div class="hl-grid"><article class="hl-card"><h3>Healthcare</h3><p>Clinical analytics, medical imaging, patient monitoring, electronic health records and responsible medical AI.</p><p class="hl-meta">Research collaborations</p><p>Hospital Tengku Permaisuri Norashikin, Hospital Dalat and Sengkang General Hospital, Singapore.</p></article><article class="hl-card"><h3>Climatology</h3><p>Statistical modelling and machine learning for weather, climate variability, environmental risk and large-scale observations.</p><p class="hl-meta">Research collaboration</p><p><a href="https://www.met.gov.my/en/">Malaysian Meteorological Department (MET Malaysia)</a>.</p></article><article class="hl-card"><h3>Astronomy</h3><p>Exploratory work on scalable inference and machine learning for astronomical observations, source classification and time-dependent data.</p><p class="hl-meta">Research collaboration</p><p><a href="https://www.unisza.edu.my/faculties/east-coast-environmental-research-intitute-eseri/">East Coast Environmental Research Institute (ESERI), UniSZA</a>.</p></article></div>
    <p class="hl-note">Other interests include socioeconomic, environmental and industrial modelling.</p>
  </details>
</section>

<section class="hl-section" id="lab-people">
  <h2>People</h2>
<div class="hl-profile">
    <img src="{{ '/images/photo1.jpg' | relative_url }}" alt="Dr. Ahmad Hakiim Jamaluddin" loading="lazy">
    <div><p class="hl-note">Lab lead</p><h3>Dr. Ahmad Hakiim Jamaluddin</h3><p>Senior Lecturer in Statistics and Data Science<br>PhD in Mathematics and Statistics, UNSW Sydney</p><p><a href="{{ '/' | relative_url }}">Academic profile</a> · <a href="https://scholar.google.com/citations?user=F8M1UL8AAAAJ">Google Scholar</a> · <a href="mailto:ahmadhakiim@upm.edu.my">Email</a></p></div>
  </div>
<details class="hl-disclosure" open><summary>Doctoral research <span class="hl-count">2</span></summary><div class="hl-timeline">
<div class="hl-cohort"><div class="hl-year">2026–202X</div><div class="hl-cohort-members"><article class="hl-person">
    <h4>Dr. Ferwahn Fairis Ab Karim</h4>
    <p>Master in Community Health Science (Occupational Health), Universiti Kebangsaan Malaysia</p>
    <p>Research focus: Occupational health and machine learning.</p>
    <p class="hl-meta">Co-supervision with Assoc. Prof. Dr. Mohd Rafee Baharudin</p>
  </article></div></div>
<div class="hl-cohort"><div class="hl-year">2027–202X</div><div class="hl-cohort-members"><article class="hl-person">
    <h4>Maitha Allawati</h4>
    <p>MSc Applied Statistics, Universiti Putra Malaysia</p>
    <p>Research focus: Statistical deep learning.</p>
    <p class="hl-meta">Main supervisor</p>
  </article></div></div>
</div></details>
<details class="hl-disclosure" open><summary>Master’s by research <span class="hl-count">5</span></summary><div class="hl-timeline">
<div class="hl-cohort"><div class="hl-year">2024–2026</div><div class="hl-cohort-members"><article class="hl-person"><h4>Muhammad Abbas</h4><p>Research focus: Response surface methodology and data science.</p><p class="hl-meta">Completed · Co-supervision with Dr. Mohd Shafie Mustafa and Dr. Farid Zamani Che Rose</p></article></div></div>
<div class="hl-cohort"><div class="hl-year">2026–202X</div><div class="hl-cohort-members"><article class="hl-person"><h4>Md Shakib</h4><p>Research focus: Symbolic Data Analysis and Time Series Modelling.</p><p class="hl-meta">Co-supervision with Dr. Farid Zamani Che Rose</p></article></div></div>
<div class="hl-cohort"><div class="hl-year">2027–202X</div><div class="hl-cohort-members"><article class="hl-person"><h4>Imaduddin Mohd Salleh</h4><p>BSc (Hons) Physics, University of Edinburgh, UK</p><p>Research focus: Symbolic Data Analysis and Data Science.</p><p class="hl-meta">Main supervisor</p></article><article class="hl-person"><h4>Irfan Azhan Mohd Azidan</h4><p>BA Computer Science, Cornell University, USA</p><p>Research focus: Symbolic convolutional neural networks.</p><p class="hl-meta">Main supervisor</p></article><article class="hl-person"><h4>Adham Arif</h4><p>BSc Data Science, Artificial Intelligence and Intelligent Systems, University of Applied Sciences Düsseldorf, Germany</p><p>Research focus: Symbolic multivariate likelihood.</p><p class="hl-meta">Main supervisor</p></article></div></div>
</div></details>
<details class="hl-disclosure"><summary>International research attachments <span class="hl-count">2</span></summary><div class="hl-timeline">
<div class="hl-cohort"><div class="hl-year">2026</div><div class="hl-cohort-members"><article class="hl-person"><h4>Sheriff A. Bah</h4><p>MSc Mathematics (Intelligent Computing and Data Science), Universitas Brawijaya, Indonesia</p><p class="hl-meta">Research attachment · Co-supervision with Assoc. Prof. Dr. Syaiful Anam</p><p>Research focus: Margin behaviour and generalisation of support vector machines in high-dimensional settings.</p></article><article class="hl-person"><h4>Desy Lusiyanti</h4><p>PhD Mathematics (Intelligent Computing and Data Science), Universitas Brawijaya, Indonesia</p><p class="hl-meta">Research attachment · Co-supervision with Assoc. Prof. Dr. Syaiful Anam</p><p>Research focus: Imbalanced classification and deep learning.</p></article></div></div>
</div></details>
<details class="hl-disclosure" open><summary>Undergraduate honours research <span class="hl-count">7</span></summary><div class="hl-timeline">
<div class="hl-cohort"><div class="hl-year">2025</div><div class="hl-cohort-members"><article class="hl-person">
      <h4>Nur Zafnazuhani Jailani</h4>
      <p>Honours research, BSc (Hons) Statistics, UPM</p>
      <p class="hl-meta">Completed 2026</p>
    </article></div></div>
<div class="hl-cohort"><div class="hl-year">2026</div><div class="hl-cohort-members"><article class="hl-person"><h4>Giridarkhanna A/L Vijay Khanna</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p></article><article class="hl-person"><h4>Kevin Clement</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p></article><article class="hl-person"><h4>Lochanna Sengottaiyan</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p></article><article class="hl-person"><h4>Sametha Sivalingam</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p></article><article class="hl-person"><h4>Arman Azad Shahrezad</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p></article><article class="hl-person"><h4>Bashiri Surya</h4><p>BSc (Hons) Statistics · Universitas Airlangga, Indonesia</p></article></div></div>
</div></details>
<details class="hl-disclosure" open><summary>Research interns <span class="hl-count">4</span></summary><div class="hl-timeline">
<div class="hl-cohort"><div class="hl-year">2026</div><div class="hl-cohort-members"><article class="hl-person">
      <h4>Nur Hanisah Wazir</h4>
      <p>BSc Data Science, University of Sheffield, UK</p>
      <p class="hl-meta">Research internship · Completed 2026</p>
      <p>Developed system: <a href="https://glaucoma-dashboard.streamlit.app/">Glaucoma Analytics Dashboard</a>.</p>
      <p><a href="https://www.linkedin.com/in/hanisahwazir/">LinkedIn</a></p>
    </article></div></div>
<div class="hl-cohort"><div class="hl-year">2027</div><div class="hl-cohort-members"><article class="hl-person">
    <h4>Afdam Daniel Halid</h4>
    <p>BSc (Hons) Mathematics, Universiti Teknologi Malaysia (UTM)</p>
    <p class="hl-meta">Incoming research intern · 2027</p>
  </article><article class="hl-person">
    <h4>Oluwafemi Ayoola</h4>
    <p>BSc Statistics, Federal University of Agriculture, Nigeria</p>
    <p class="hl-meta">Research intern</p>
  </article><article class="hl-person">
    <h4>Maryam Mohamed</h4>
    <p>Master of Artificial Intelligence, Monash University Malaysia</p>
    <p class="hl-meta">Research intern</p>
  </article></div></div>
</div></details>
</section>

<section class="hl-section" id="lab-publications">
  <h2>Selected publications</h2>
  <p class="hl-note">Research by the lab lead and collaborators.</p>
<article class="hl-publication"><div class="hl-year">2026</div><div><h3><a href="https://doi.org/10.19139/soic-2310-5070-4242">Accelerating Parametric Inference in Healthcare Data Streams Using Symbolic Histogram Likelihoods</a></h3><p>Jamaluddin, A. H., Anam, S., Mohd Nasir, M. J., Tri Rian Dani, A., &amp; Chamidah, N.</p><p><em>Statistics, Optimization &amp; Information Computing</em>, 17(1), 700–719 (2027 issue; published online 2026).</p></div></article><article class="hl-publication"><div class="hl-year">2026</div><div><h3><a href="https://doi.org/10.19139/soic-2310-5070-3951">A New Nonparametric Regression Approach Using a Three-Mixed Estimator (T-MENR) with Application in Public Health Data: A Case Study of Prevalence of Hypertension</a></h3><p>Dani, A. T. R., et al.</p><p><em>Statistics, Optimization &amp; Information Computing</em>, 16(4), 3030–3049.</p></div></article><article class="hl-publication"><div class="hl-year">2026</div><div><h3><a href="https://doi.org/10.28991/ESJ-2026-010-06-016">Semiparametric Truncated Spline Binary Probit (STSBP) Model for Regional Poverty Analysis</a></h3><p>Ratnasari, V., et al.</p><p><em>Emerging Science Journal</em>, 10(6).</p></div></article>
  <details class="hl-disclosure">
    <summary>Earlier publications <span class="hl-count">2</span></summary>
    <div><article class="hl-publication"><div class="hl-year">2021</div><div><h3><a href="https://doi.org/10.32890/jict.20.1.2021.6358">Validation Assessments on Resampling Method in Imbalanced Binary Classification for Linear Discriminant Analysis</a></h3><p>Jamaluddin, A. H., &amp; Mahat, N. I.</p><p><em>Journal of Information and Communication Technology</em>, 20(1), 83–102.</p></div></article><article class="hl-publication"><div class="hl-year">2019</div><div><h3>The Effects of Resampling Methods on Linear Discriminant Analysis for Data Set with Two Imbalanced Groups: An Empirical Evidence</h3><p>Jamaluddin, A. H., &amp; Mahat, N. I.</p><p><em>Advances and Applications in Statistics</em>, 59(1), 17–42.</p></div></article></div>
  </details>
  <p class="hl-link"><a href="https://scholar.google.com/citations?user=F8M1UL8AAAAJ">Full publication record on Google Scholar</a></p>
</section>

<section class="hl-section" id="lab-activities">
  <h2>Activities and engagement</h2>
<article class="hl-event"><div class="hl-year">2026</div><div><h3>Research funding in symbolic inference</h3><p>Two UPM research grants support federated symbolic statistical learning and adaptive composite-likelihood inference.</p></div></article><article class="hl-event"><div class="hl-year">Feb–Apr 2026</div><div><h3>International Data Science Challenge</h3><p>An international student competition organised in collaboration with UPM and Indonesian universities. <a href="https://idsc2026.github.io/">Event website</a>.</p></div></article><article class="hl-event"><div class="hl-year">2025</div><div><h3>X-CIPTA Silver Medal</h3><p>Collaborative healthcare innovation involving UNSW Sydney, Hospital Dalat and Universiti Putra Malaysia.</p></div></article>
  <details class="hl-disclosure">
    <summary>Professional engagement</summary>
    <div class="hl-grid"><article class="hl-card"><h4>National AI policy and strategy</h4><p>Education Sector Lead, AI Talent Working Group, National Artificial Intelligence Office, Ministry of Digital Malaysia (2025), contributing to AI talent development and AI literacy.</p></article><article class="hl-card"><h4>Clinical analytics and AI translation</h4><p>AI research engagements at Sengkang General Hospital, Hospital Kajang and Hospital Dalat, and AI MedTech training with SalamPro (2025).</p></article><article class="hl-card"><h4>Collaborative healthcare innovation</h4><p>Statistical and computational research in collaboration with healthcare professionals and technical teams.</p></article><article class="hl-card"><h4>Corporate analytics and mentorship</h4><p>Work Integrated Learning project advising at UNSW Sydney in collaboration with SAS Institute Australia (2024), complemented by prior banking analytics experience.</p></article></div>
  </details>
  <p class="hl-link"><a href="{{ '/academic-record/' | relative_url }}#updates">More academic news</a></p>
</section>

<section class="hl-section" id="lab-join">
  <h2>Join the lab</h2>
  <div class="hl-grid">
    <article class="hl-card"><h3>Postgraduate research</h3><p>MSc Statistics by Research and PhD supervision. We welcome applicants from statistics, mathematics, data science, actuarial science and related disciplines.</p></article>
    <article class="hl-card"><h3>Research internships and attachments</h3><p>Statistical modelling, R or Python, simulation, machine learning and scientific writing. Academic and industry collaborations are also welcome.</p></article>
  </div>
  <details class="hl-disclosure" id="lab-funded-opportunities">
    <summary>Previous funded opportunities</summary>
    <div class="hl-grid"><article class="hl-card">
      <p class="hl-kicker">Postgraduate research · 2026</p>
      <h3>Call for a funded MSc (Statistics)</h3>
      <p class="hl-meta">Applications closed</p>
      <p><strong>Research area:</strong> Symbolic data analysis and deep learning</p>
      <p><strong>Application period:</strong><br><time datetime="2026-10-01">1 October 2026</time> – <time datetime="2026-11-30">30 November 2026</time></p>
      <p><strong>Results announced:</strong> <time datetime="2026-12-01">1 December 2026</time></p>
    </article><article class="hl-card">
      <p class="hl-kicker">Research internship · 2026</p>
      <h3>Call for a funded research internship</h3>
      <p class="hl-meta">Applications closed</p>
      <p><strong>Research area:</strong> Deep learning and healthcare analytics</p>
      <p><strong>Application period:</strong><br><time datetime="2026-10-01">1 October 2026</time> – <time datetime="2026-11-30">30 November 2026</time></p>
      <p><strong>Results announced:</strong> <time datetime="2026-12-01">1 December 2026</time></p>
    </article></div>
  </details>
  <div class="hl-contact">
    <p>Prospective students should send a brief introduction, academic CV, research interests and proposed start date. Admission, supervision and funding remain subject to university requirements, capacity and availability.</p>
    <p><a href="mailto:ahmadhakiim@upm.edu.my?subject=Hakiim%20Lab%20Research%20Enquiry">Contact Hakiim Lab</a> · <a href="{{ '/cv/' | relative_url }}">Academic CV</a></p>
  </div>
</section>

<footer><span>Hakiim Lab · Universiti Putra Malaysia<br><a href="mailto:ahmadhakiim@upm.edu.my">ahmadhakiim@upm.edu.my</a></span><a href="#lab-heading">Back to top ↑</a></footer>
</div>
