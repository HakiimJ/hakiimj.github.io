---
layout: archive
title: "Hakiim Lab"
permalink: /lab/
author_profile: false
classes: wide
excerpt: "Hakiim Lab conducts research in statistical methodology, symbolic data analysis and statistical machine learning at Universiti Putra Malaysia."
redirect_from:
  - /group/
---

{% include base_path %}

<style>
/* Page-local styles: the rest of the AcademicPages theme is unchanged. */
#main > .archive:has(> .hl-page){float:none;width:100%;max-width:1080px;margin-inline:auto;clear:both;min-width:0;}
.archive:has(> .hl-page) > .page__title{font-size:1rem;font-weight:600;color:#536271;margin-bottom:18px;}
.hl-page{--navy:#10243c;--blue:#245786;--ink:#263340;--muted:#536271;--line:#dce2e8;--pale:#f4f6f8;--accent:#8b243d;max-width:1080px;margin:0 auto 3rem;min-width:0;container-type:inline-size;font:16px/1.65 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;color:var(--ink);overflow-wrap:break-word;}
.hl-page *, .hl-page *::before,.hl-page *::after{box-sizing:border-box;}
.hl-page :is(h2,h3,h4,p,ul,ol,figure){margin:0;padding:0;border:0;color:inherit;}
.hl-page :is(h2,h3,h4){color:var(--navy);line-height:1.28;font-family:inherit;letter-spacing:normal;}
.hl-page h2{font:400 clamp(1.65rem,3vw,2.25rem)/1.22 Georgia,"Times New Roman",serif;letter-spacing:-.025em;}
.hl-page h3{font-size:1.1rem;font-weight:650;margin-bottom:7px;}
.hl-page h4{font-size:1rem;font-weight:650;margin-bottom:4px;}
.hl-page p+p{margin-top:.65em;}
.hl-page :is(ul,ol){padding-left:1.25em;}
.hl-page li{margin:.38em 0;}
.hl-page a{color:var(--blue);text-decoration:underline;text-underline-offset:3px;overflow-wrap:anywhere;}
.hl-page a:hover{color:var(--accent);}
.hl-page :is(a,summary):focus-visible{outline:3px solid #b58532;outline-offset:4px;}
.hl-page .hl-brand{display:flex;justify-content:space-between;align-items:center;gap:24px;padding:0 0 22px;}
.hl-page .hl-wordmark{font:400 clamp(2.3rem,5vw,3.8rem)/1 Georgia,"Times New Roman",serif;letter-spacing:-.055em;color:var(--navy);}
.hl-page .hl-wordmark small{display:block;font:600 .72rem/1.5 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;letter-spacing:.055em;text-transform:uppercase;color:var(--muted);margin-top:10px;}
.hl-page .hl-brand img{display:block;width:175px;max-width:32%;height:auto;object-fit:contain;border:0;border-radius:0;box-shadow:none;margin:0;}
.hl-page .hl-hero{border-top:3px solid var(--navy);border-bottom:1px solid var(--line);padding:29px 0 27px;display:grid;grid-template-columns:minmax(0,1.55fr) minmax(0,1fr);gap:30px;align-items:center;}
.hl-page .hl-kicker{font-size:.72rem;letter-spacing:.085em;text-transform:uppercase;color:var(--blue);font-weight:700;line-height:1.5;margin-bottom:8px;}
.hl-page .hl-hero h2{font-size:clamp(2rem,4vw,3.05rem);max-width:24ch;margin-bottom:16px;}
.hl-page .hl-lead{font-size:1.13rem;color:var(--navy);line-height:1.55;margin-bottom:11px;}
.hl-page .hl-hero-copy>p:not(.hl-kicker):not(.hl-lead){color:var(--muted);font-size:.95rem;}
.hl-page .hl-figure{background:var(--pale);padding:15px;border:1px solid var(--line);}
.hl-page .hl-figure svg{display:block;width:100%;height:auto;}
.hl-page .hl-figure figcaption{font-size:.74rem;color:var(--muted);line-height:1.45;border-top:1px solid var(--line);padding-top:8px;}
.hl-page .hl-actions{display:flex;flex-wrap:wrap;gap:10px 14px;margin-top:18px;}
.hl-page .hl-btn{display:inline-flex;align-items:center;justify-content:center;min-height:44px;padding:9px 15px;border:1px solid var(--navy);border-radius:2px;color:var(--navy);font-size:.85rem;font-weight:600;line-height:1.4;text-decoration:none;}
.hl-page .hl-primary{background:var(--navy);color:#fff;}
.hl-page .hl-primary:hover{background:var(--blue);color:#fff;}
.hl-page .hl-btn:not(.hl-primary):hover{background:var(--pale);}
.hl-page .hl-affiliation{display:grid;grid-template-columns:minmax(0,1fr) auto;align-items:center;gap:12px 22px;background:var(--pale);border-left:3px solid var(--blue);padding:16px 19px;margin-top:20px;}
.hl-page .hl-affiliation p{font-size:.9rem;}
.hl-page .hl-affiliation strong{color:var(--navy);}
.hl-page .hl-nav{display:flex;flex-wrap:wrap;gap:8px 18px;padding:16px 0;border-bottom:1px solid var(--line);}
.hl-page .hl-nav a{font-size:.84rem;font-weight:600;text-decoration:none;}
.hl-page .hl-section{margin-top:39px;scroll-margin-top:90px;min-width:0;}
.hl-page .hl-section>h2{border-bottom:1px solid var(--line);padding-bottom:10px;margin-bottom:15px;}
.hl-page .hl-intro{color:var(--muted);margin-bottom:18px!important;max-width:82ch;}
.hl-page .hl-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px 24px;}
.hl-page .hl-three{grid-template-columns:repeat(3,minmax(0,1fr));}
.hl-page .hl-card{border-top:1px solid var(--line);padding:15px 0 5px;min-width:0;}
.hl-page .hl-card p,.hl-page .hl-card li{font-size:.93rem;}
.hl-page .hl-meta{font-size:.8rem!important;color:var(--muted)!important;line-height:1.5;margin-bottom:6px!important;}
.hl-page .hl-subhead{margin:24px 0 11px;}
.hl-page .hl-profile{display:grid;grid-template-columns:112px minmax(0,1fr);gap:20px;align-items:start;background:var(--pale);border-left:3px solid var(--blue);padding:19px;margin-bottom:20px;}
.hl-page .hl-profile img{display:block;width:108px;height:108px;object-fit:cover;object-position:center top;border-radius:50%;border:3px solid white;box-shadow:0 0 0 1px var(--line);margin:0;}
.hl-page .hl-profile p{font-size:.92rem;}
.hl-page .hl-profile .hl-kicker{font-size:.72rem;}
.hl-page .hl-person{border-bottom:1px solid var(--line);padding:10px 0 13px;min-width:0;}
.hl-page .hl-person p{font-size:.88rem;}
.hl-page .hl-person .hl-meta{margin-top:5px;}
.hl-page .hl-publication{display:grid;grid-template-columns:55px minmax(0,1fr);gap:14px;border-top:1px solid var(--line);padding:14px 0;}
.hl-page .hl-year{font-weight:650;color:var(--blue);font-size:.86rem;}
.hl-page .hl-publication h3{font-size:.99rem;line-height:1.45;margin-bottom:5px;}
.hl-page .hl-publication h3 a{color:var(--navy);text-decoration:none;}
.hl-page .hl-publication h3 a:hover{text-decoration:underline;color:var(--blue);}
.hl-page .hl-publication p{font-size:.84rem;color:var(--muted);}
.hl-page .hl-event{border-top:1px solid var(--line);display:grid;grid-template-columns:120px minmax(0,1fr);gap:17px;padding:14px 0;}
.hl-page .hl-event p{font-size:.92rem;}
.hl-page .hl-join{background:var(--pale);border-top:3px solid var(--navy);padding:23px;}
.hl-page .hl-footer{display:flex;flex-wrap:wrap;justify-content:space-between;gap:8px 20px;border-top:1px solid var(--line);padding-top:16px;margin-top:33px;color:var(--muted);font-size:.82rem;}
@container (max-width:740px){.hl-page .hl-hero,.hl-page .hl-three{grid-template-columns:1fr;}.hl-page .hl-figure{max-width:380px;}.hl-page .hl-affiliation{grid-template-columns:1fr;}.hl-page .hl-affiliation .hl-btn{justify-self:start;}}
@container (max-width:490px){.hl-page .hl-grid{grid-template-columns:1fr;gap:10px;}.hl-page .hl-brand{gap:14px;}.hl-page .hl-section{margin-top:29px;}.hl-page .hl-profile{grid-template-columns:1fr;gap:12px;}.hl-page .hl-event{grid-template-columns:1fr;gap:4px;}.hl-page .hl-publication{grid-template-columns:42px minmax(0,1fr);gap:9px;}.hl-page .hl-join{padding:17px;}}
@media(max-width:650px){#main > .archive:has(> .hl-page){padding-inline:0;}.hl-page .hl-hero,.hl-page .hl-three{grid-template-columns:1fr;}}
@media print{.hl-page .hl-nav,.hl-page .hl-actions,.hl-page .hl-figure{display:none;}.hl-page .hl-card,.hl-page .hl-person,.hl-page .hl-publication{break-inside:avoid;}}
</style>

<div class="hl-page" markdown="0">
<header class="hl-brand" aria-label="Laboratory identity">
  <div class="hl-wordmark">Hakiim Lab<small>Statistical Methodology &amp; Data Science</small></div>
  <img src="{{ '/images/sdsg/upm-logo.webp' | relative_url }}" alt="Universiti Putra Malaysia logo">
</header>

<section class="hl-hero" aria-labelledby="lab-heading">
  <div class="hl-hero-copy">
    <p class="hl-kicker">Department of Mathematics and Statistics · Faculty of Science</p>
    <h2 id="lab-heading">Statistical inference for complex data</h2>
    <p class="hl-lead">We develop statistical and computational methods for large, complex and aggregated data.</p>
    <p>Our research connects statistical inference, symbolic representations and machine learning with scientific problems in healthcare, climatology and astronomy. We investigate how data can be represented and modelled efficiently while preserving the information needed for reliable inference.</p>
    <div class="hl-actions"><a class="hl-btn hl-primary" href="#lab-people">Meet the lab</a><a class="hl-btn" href="#lab-join">Research opportunities</a></div>
  </div>
  <figure class="hl-figure">
    <svg viewBox="0 0 320 220" role="img" aria-labelledby="hl-figure-title"><title id="hl-figure-title">Raw observations represented by a histogram and fitted density</title><g stroke="#dce2e8" stroke-width="1"><path d="M24 36H296M24 76H296M24 116H296M24 156H296M24 196H296"/></g><g fill="#b8c9da" stroke="#fff"><rect x="32" y="178" width="32" height="18"/><rect x="64" y="155" width="32" height="41"/><rect x="96" y="111" width="32" height="85"/><rect x="128" y="61" width="32" height="135"/><rect x="160" y="77" width="32" height="119"/><rect x="192" y="122" width="32" height="74"/><rect x="224" y="161" width="32" height="35"/><rect x="256" y="182" width="32" height="14"/></g><path d="M24 194C65 190 89 145 114 98S159 35 180 76S238 188 296 194" stroke="#245786" stroke-width="2.7" fill="none"/><path d="M24 26V196H296" stroke="#536271" stroke-width="1.2" fill="none"/><g fill="#8b243d"><circle cx="41" cy="201" r="2"/><circle cx="75" cy="201" r="2"/><circle cx="101" cy="201" r="2"/><circle cx="110" cy="201" r="2"/><circle cx="125" cy="201" r="2"/><circle cx="136" cy="201" r="2"/><circle cx="140" cy="201" r="2"/><circle cx="147" cy="201" r="2"/><circle cx="151" cy="201" r="2"/><circle cx="160" cy="201" r="2"/><circle cx="166" cy="201" r="2"/><circle cx="177" cy="201" r="2"/><circle cx="184" cy="201" r="2"/><circle cx="194" cy="201" r="2"/><circle cx="210" cy="201" r="2"/><circle cx="238" cy="201" r="2"/><circle cx="274" cy="201" r="2"/></g></svg>
    <figcaption>Symbolic representation and likelihood-based modelling. Schematic illustration.</figcaption>
  </figure>
</section>

<aside class="hl-affiliation" aria-label="Research affiliation">
  <div><p class="hl-kicker">Research affiliation</p><p><strong>Statistical Data Science Group (SDSG)</strong></p><p>Hakiim Lab is affiliated with SDSG, a collaborative research group in the Department of Mathematics and Statistics, Universiti Putra Malaysia.</p></div>
  <a class="hl-btn" href="https://sdsg-upm.github.io/">Visit SDSG ↗</a>
</aside>

<nav class="hl-nav" aria-label="Lab page navigation">
  <a href="#lab-about">About</a><a href="#lab-research">Research</a><a href="#lab-applications">Applications</a><a href="#lab-projects">Projects</a><a href="#lab-publications">Publications</a><a href="#lab-people">People</a><a href="#lab-activities">Activities</a><a href="#lab-funded-opportunities">Funded opportunities</a><a href="#lab-join">Join us</a>
</nav>

<section class="hl-section" id="lab-about">
  <h2>About the lab</h2>
  <p>Hakiim Lab is led by Dr. Ahmad Hakiim Jamaluddin, Senior Lecturer in Statistics and Data Science at Universiti Putra Malaysia. Our work centres on statistical methodology, with particular emphasis on symbolic data analysis, computational statistics, statistical machine learning and uncertainty quantification.</p>
  <p>We study the trade-offs between information retention, estimation accuracy and computational cost. Our approach combines mathematical derivation, simulation studies, reproducible computation and evaluation using scientific datasets. We welcome research across statistics, mathematics and computing, including collaborations with domain specialists.</p>
</section>

<section class="hl-section" id="lab-research">
  <h2>Research themes</h2>
  <p class="hl-intro">Our research focuses on the statistical principles underlying scalable inference and reliable learning from complex data.</p>
  <div class="hl-grid">
    <article class="hl-card"><p class="hl-kicker">01</p><h3>Symbolic data analysis</h3><p>Likelihood-based inference for histogram-valued, interval-valued and distribution-valued data, optimal symbolic designs and statistical properties of estimators derived from aggregated observations.</p></article>
    <article class="hl-card"><p class="hl-kicker">02</p><h3>Statistical methodology and computation</h3><p>Likelihood and composite-likelihood methods, Bayesian inference, MCMC, numerical optimisation and efficient computational strategies for large and high-dimensional datasets.</p></article>
    <article class="hl-card"><p class="hl-kicker">03</p><h3>Statistical machine learning</h3><p>Imbalanced classification, adaptive resampling, rare-event learning, predictive modelling and evaluation of model generalisation under complex data structures.</p></article>
    <article class="hl-card"><p class="hl-kicker">04</p><h3>Symbolic deep learning</h3><p>Learning from aggregated and distribution-valued inputs, with an emphasis on information-preserving representations and statistically principled neural network architectures.</p></article>
    <article class="hl-card"><p class="hl-kicker">05</p><h3>Uncertainty quantification</h3><p>Assessment of predictive uncertainty, reliability, calibration and interpretability in statistical and machine learning models, particularly for high-stakes scientific applications.</p></article>
    <article class="hl-card"><p class="hl-kicker">06</p><h3>Privacy-preserving statistical learning</h3><p>Federated modelling and symbolic inference for distributed data, with applications in electronic health records and patient monitoring.</p></article>
  </div>
  <h3 class="hl-subhead">Methodological directions</h3>
  <div class="hl-grid">
    <article class="hl-card"><h4>Symbolic likelihoods for complex models</h4><p>Extending symbolic inference to mixture models, time series, volatility models and extreme value distributions. We study the conditions under which aggregation preserves the information required for estimation.</p></article>
    <article class="hl-card"><h4>Optimal representations and benchmarking</h4><p>Investigating how the resolution and structure of symbolic summaries affect inference, prediction and computational cost, using classical methods as benchmarks.</p></article>
  </div>
</section>

<section class="hl-section" id="lab-applications">
  <h2>Scientific applications and collaboration</h2>
  <div class="hl-grid hl-three">
    <article class="hl-card"><h3>Healthcare</h3><p>Clinical analytics, medical imaging, patient monitoring, electronic health records and responsible medical AI.</p><p class="hl-meta">Research collaborations</p><p>Hospital Tengku Permaisuri Norashikin, Hospital Dalat and Sengkang General Hospital, Singapore.</p></article>
    <article class="hl-card"><h3>Climatology</h3><p>Statistical modelling and machine learning for weather, climate variability, environmental risk and large-scale observations.</p><p class="hl-meta">Research collaboration</p><p><a href="https://www.met.gov.my/en/">Malaysian Meteorological Department (MET Malaysia)</a>.</p></article>
    <article class="hl-card"><h3>Astronomy</h3><p>Exploratory work on scalable inference and machine learning for astronomical observations, source classification and time-dependent data.</p><p class="hl-meta">Research collaboration</p><p><a href="https://www.unisza.edu.my/faculties/east-coast-environmental-research-intitute-eseri/">East Coast Environmental Research Institute (ESERI), UniSZA</a>.</p></article>
  </div>
  <p style="margin-top:14px;">Our interdisciplinary interests also extend to socioeconomic, environmental and industrial modelling.</p>
</section>

<section class="hl-section" id="lab-projects">
  <h2>Funded research projects</h2>
  <p class="hl-intro">Principal-investigator projects in symbolic statistical learning and inference.</p>
  <div class="hl-grid">
    <article class="hl-card"><p class="hl-meta">Geran Putra Khas · 2026–2028</p><h3>Federated Symbolic Statistical Learning for Privacy-preserving Electronic Health Records and Patient Monitoring</h3><p><strong>RM101,028</strong> · Principal investigator</p><p>Collaborators: UiTM, Hospital Dalat and Hospital Tengku Permaisuri Norashikin.</p></article>
    <article class="hl-card"><p class="hl-meta">Geran Putra Inisiatif Putra Muda · 2026–2028</p><h3>Adaptive Composite-Likelihood Symbolic Inference and Optimal Histogram Design for High-Dimensional Data</h3><p><strong>RM20,000</strong> · Principal investigator</p><p>Collaborator: Malaysian Meteorological Department.</p></article>
  </div>
  <p style="margin-top:14px;"><a href="{{ '/' | relative_url }}#funding">Additional research and consultancy projects</a></p>
</section>

<section class="hl-section" id="lab-publications">
  <h2>Selected publications</h2>
  <p class="hl-intro">Selected research by the lab lead and collaborators in symbolic inference, classification and applied statistical modelling.</p>
  <article class="hl-publication"><div class="hl-year">2026</div><div><h3><a href="https://doi.org/10.19139/soic-2310-5070-4242">Accelerating Parametric Inference in Healthcare Data Streams Using Symbolic Histogram Likelihoods</a></h3><p>Jamaluddin, A. H., Anam, S., Mohd Nasir, M. J., Tri Rian Dani, A., &amp; Chamidah, N.</p><p><em>Statistics, Optimization &amp; Information Computing</em>, 17(1), 700–719 (2027 issue; published online 2026).</p></div></article>
  <article class="hl-publication"><div class="hl-year">2026</div><div><h3><a href="https://doi.org/10.19139/soic-2310-5070-3951">A New Nonparametric Regression Approach Using a Three-Mixed Estimator (T-MENR) with Application in Public Health Data: A Case Study of Prevalence of Hypertension</a></h3><p>Dani, A. T. R., et al.</p><p><em>Statistics, Optimization &amp; Information Computing</em>, 16(4), 3030–3049.</p></div></article>
  <article class="hl-publication"><div class="hl-year">2026</div><div><h3><a href="https://doi.org/10.28991/ESJ-2026-010-06-016">Semiparametric Truncated Spline Binary Probit (STSBP) Model for Regional Poverty Analysis</a></h3><p>Ratnasari, V., et al.</p><p><em>Emerging Science Journal</em>, 10(6).</p></div></article>
  <article class="hl-publication"><div class="hl-year">2021</div><div><h3><a href="https://doi.org/10.32890/jict.20.1.2021.6358">Validation Assessments on Resampling Method in Imbalanced Binary Classification for Linear Discriminant Analysis</a></h3><p>Jamaluddin, A. H., &amp; Mahat, N. I.</p><p><em>Journal of Information and Communication Technology</em>, 20(1), 83–102.</p></div></article>
  <article class="hl-publication"><div class="hl-year">2019</div><div><h3>The Effects of Resampling Methods on Linear Discriminant Analysis for Data Set with Two Imbalanced Groups: An Empirical Evidence</h3><p>Jamaluddin, A. H., &amp; Mahat, N. I.</p><p><em>Advances and Applications in Statistics</em>, 59(1), 17–42.</p></div></article>
  <p style="margin-top:12px;"><a href="https://scholar.google.com/citations?user=F8M1UL8AAAAJ">Full publication record on Google Scholar ↗</a></p>
</section>

<section class="hl-section" id="lab-people">
  <h2>People</h2>
  <div class="hl-profile">
    <img src="{{ '/images/photo1.jpg' | relative_url }}" alt="Dr. Ahmad Hakiim Jamaluddin" loading="lazy">
    <div><p class="hl-kicker">Lab lead</p><h3>Dr. Ahmad Hakiim Jamaluddin</h3><p>Senior Lecturer in Statistics and Data Science<br>PhD, Mathematics and Statistics, UNSW Sydney, Australia</p><p>Department of Mathematics and Statistics, Faculty of Science, Universiti Putra Malaysia.</p><p><a href="{{ '/' | relative_url }}">Academic profile</a> · <a href="https://scholar.google.com/citations?user=F8M1UL8AAAAJ">Google Scholar</a> · <a href="mailto:ahmadhakiim@upm.edu.my">Email</a></p></div>
  </div>
  <h3 class="hl-subhead">Doctoral research</h3>
<div class="hl-grid">
  <article class="hl-person">
    <h4>Dr. Ferwahn Fairis Ab Karim</h4>
    <p>Medicine and Health Sciences, UPM</p>
    <p class="hl-meta">Co-supervision with Assoc. Prof. Dr. Mohd Rafee Baharudin</p>
  </article>
  <article class="hl-person">
    <h4>Maitha Allawati</h4>
    <p>Incoming PhD Statistics student, UPM</p>
    <p class="hl-meta">Commencing 2027</p><p class="hl-meta">MSc Applied Statistics, UPM</p>
    <p>Research focus: Deep learning.</p>
  </article>
</div>
  <h3 class="hl-subhead">Master’s by research</h3>
  <div class="hl-grid">
    <article class="hl-person"><h4>Muhammad Abbas</h4><p>Statistics, UPM</p><p class="hl-meta">Co-supervision with Dr. Mohd Shafie Mustafa and Dr. Farid Zamani Che Rose</p></article>
    <article class="hl-person"><h4>Md Shakib</h4><p>Statistics, UPM</p><p class="hl-meta">Co-supervision with Dr. Farid Zamani Che Rose</p></article>
    <article class="hl-person"><h4>Imaduddin Mohd Salleh</h4><p>Incoming MSc Statistics candidate, UPM</p><p class="hl-meta">Commencing 2027</p><p class="hl-meta">BSc (Hons) Physics, University of Edinburgh, UK</p><p>Research focus: Developing symbolic deep learning for histogram-valued data.</p></article>
  </div>
  <h3 class="hl-subhead">International research attachments</h3>
  <div class="hl-grid">
    <article class="hl-person"><h4>Sheriff A. Bah</h4><p>MSc Mathematics (Intelligent Computing and Data Science), Universitas Brawijaya, Indonesia</p><p class="hl-meta">Research attachment · Co-supervision with Assoc. Prof. Dr. Syaiful Anam</p><p>Research focus: Margin behaviour and generalisation of support vector machines in high-dimensional settings.</p></article>
    <article class="hl-person"><h4>Desy Lusiyanti</h4><p>PhD Mathematics (Intelligent Computing and Data Science), Universitas Brawijaya, Indonesia</p><p class="hl-meta">Research attachment · Co-supervision with Assoc. Prof. Dr. Syaiful Anam</p><p>Research focus: Imbalanced classification and deep learning.</p></article>
  </div>
  <h3 class="hl-subhead">Undergraduate honours research</h3>
  <div class="hl-grid">
    <article class="hl-person"><h4>Giridarkhanna A/L Vijay Khanna</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p><p class="hl-meta">Started 2026</p></article>
    <article class="hl-person"><h4>Kevin Clement</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p><p class="hl-meta">Started 2026</p></article>
    <article class="hl-person"><h4>Lochanna Sengottaiyan</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p><p class="hl-meta">Started 2026</p></article>
    <article class="hl-person"><h4>Sametha Sivalingam</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p><p class="hl-meta">Started 2026</p></article>
    <article class="hl-person"><h4>Arman Azad Shahrezad</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p><p class="hl-meta">Started 2026</p></article>
    <article class="hl-person"><h4>Bashiri Surya</h4><p>BSc (Hons) Statistics, Universitas Airlangga, Indonesia</p><p class="hl-meta">Started 2026</p></article>
  </div>
  <h3 class="hl-subhead">Research interns</h3>
  <div class="hl-grid">
    <article class="hl-person"><h4>Afdam Daniel Halid</h4><p>BSc (Hons) Mathematics, Universiti Teknologi Malaysia (UTM)</p><p class="hl-meta">Incoming research intern · 2027</p></article>
  </div>
  <h3 class="hl-subhead">Alumni and completed research internships</h3>
  <div class="hl-grid">
    <article class="hl-person"><h4>Nur Zafnazuhani Jailani</h4><p>BSc (Hons) Statistics, UPM, Malaysia</p><p class="hl-meta">Honours research · Completed 2026</p></article>
    <article class="hl-person"><h4>Nur Hanisah Wazir</h4><p>BSc Data Science, University of Sheffield, UK</p><p class="hl-meta">Research internship · Completed 2026</p></article>
  </div>
</section>

<section class="hl-section" id="lab-activities">
  <h2>Activities and academic engagement</h2>
  <h3 class="hl-subhead">Seminars and research exchange</h3>
  <article class="hl-event"><div class="hl-year"><time datetime="2026-12-15T15:00:00+08:00">15 Dec 2026</time></div><div><h3>SDSG Monthly Seminar Series 1</h3><p>3:00 pm · Department of Mathematics and Statistics, Universiti Putra Malaysia.</p><p>Organised by SDSG. Further details will be announced on the <a href="https://sdsg-upm.github.io/">SDSG website</a>.</p></div></article>
  <h3 class="hl-subhead">Research news</h3>
  <article class="hl-event"><div class="hl-year">2026</div><div><h3>Research funding in symbolic inference</h3><p>Two UPM research grants support federated symbolic statistical learning and adaptive composite-likelihood inference.</p></div></article>
  <article class="hl-event"><div class="hl-year">Feb–Apr 2026</div><div><h3>International Data Science Challenge</h3><p>An international student competition organised in collaboration with UPM and Indonesian universities. <a href="https://idsc2026.github.io/">Event website</a>.</p></div></article>
  <article class="hl-event"><div class="hl-year">2025</div><div><h3>X-CIPTA Silver Medal</h3><p>Collaborative healthcare innovation involving UNSW Sydney, Hospital Dalat and Universiti Putra Malaysia.</p></div></article>
  <p style="margin-top:10px;"><a href="{{ '/' | relative_url }}#updates">More academic news</a></p>
  <h3 class="hl-subhead">Knowledge exchange and professional engagement</h3>
  <div class="hl-grid">
    <article class="hl-card"><h4>National AI policy and strategy</h4><p>Education Sector Lead, AI Talent Working Group, National Artificial Intelligence Office, Ministry of Digital Malaysia (2025), contributing to AI talent development and AI literacy.</p></article>
    <article class="hl-card"><h4>Clinical analytics and AI translation</h4><p>AI research engagements at Sengkang General Hospital, Hospital Kajang and Hospital Dalat, and AI MedTech training with SalamPro (2025).</p></article>
    <article class="hl-card"><h4>Collaborative healthcare innovation</h4><p>Statistical and computational research in collaboration with healthcare professionals and technical teams.</p></article>
    <article class="hl-card"><h4>Corporate analytics and mentorship</h4><p>Work Integrated Learning project advising at UNSW Sydney in collaboration with SAS Institute Australia (2024), complemented by prior banking analytics experience.</p></article>
  </div>
</section>

<section class="hl-section" id="lab-funded-opportunities" aria-labelledby="lab-funded-opportunities-title">
  <h2 id="lab-funded-opportunities-title">Funded research opportunities</h2>
  <p class="hl-intro">Calls for funded postgraduate research and research internships at Hakiim Lab, including application periods and selection updates.</p>
  <h3 class="hl-subhead">Previous calls</h3>
  <div class="hl-grid">
    <article class="hl-card">
      <p class="hl-kicker">Postgraduate research · 2026</p>
      <h3>Call for a funded MSc (Statistics)</h3>
      <p class="hl-meta">Applications closed</p>
      <p><strong>Research area:</strong> Symbolic data analysis and deep learning</p>
      <p><strong>Application period:</strong><br><time datetime="2026-10-01">1 October 2026</time> – <time datetime="2026-11-30">30 November 2026</time></p>
      <p><strong>Results announced:</strong> <time datetime="2026-12-01">1 December 2026</time></p>
    </article>
    <article class="hl-card">
      <p class="hl-kicker">Research internship · 2026</p>
      <h3>Call for a funded research internship</h3>
      <p class="hl-meta">Applications closed</p>
      <p><strong>Research area:</strong> Deep learning and healthcare analytics</p>
      <p><strong>Application period:</strong><br><time datetime="2026-10-01">1 October 2026</time> – <time datetime="2026-11-30">30 November 2026</time></p>
      <p><strong>Results announced:</strong> <time datetime="2026-12-01">1 December 2026</time></p>
    </article>
  </div>
</section>

<section class="hl-section hl-join" id="lab-join">
  <h2>Join Hakiim Lab</h2>
  <p>We welcome enquiries from students and researchers interested in developing statistical methodology, working with scientific data and contributing to interdisciplinary research.</p>
  <div class="hl-grid" style="margin-top:15px;">
    <article class="hl-card"><h3>Postgraduate research</h3><p>Enquire about MSc Statistics by Research and PhD supervision. Applicants with training in statistics, mathematics, data science, actuarial science or related quantitative disciplines are encouraged to apply.</p></article>
    <article class="hl-card"><h3>Research internships and attachments</h3><p>Opportunities to gain experience in statistical modelling, R or Python, simulation studies, applied machine learning and research communication.</p></article>
    <article class="hl-card"><h3>Research training</h3><p>Research projects may involve mathematical derivations, reproducible computational experiments, scientific writing and collaboration with domain specialists. We encourage proficiency in R and/or Python.</p></article>
    <article class="hl-card"><h3>Academic and industry collaboration</h3><p>We welcome collaboration with statisticians, healthcare professionals, software engineers, climate scientists, government agencies and industry partners.</p></article>
  </div>
  <p style="margin-top:14px;font-size:.91rem;">Prospective students should send a brief introduction, academic CV, research interests and proposed start date. Admission, supervision and financial support are subject to the relevant university requirements, supervision capacity and funding availability.</p>
  <div class="hl-actions"><a class="hl-btn hl-primary" href="mailto:ahmadhakiim@upm.edu.my?subject=Hakiim%20Lab%20Research%20Enquiry">Contact the lab</a><a class="hl-btn" href="{{ '/cv/' | relative_url }}">Lab lead's academic CV</a></div>
</section>

<footer class="hl-footer"><span>Hakiim Lab · Universiti Putra Malaysia<br><a href="mailto:ahmadhakiim@upm.edu.my">ahmadhakiim@upm.edu.my</a></span><span><a href="https://sdsg-upm.github.io/">Statistical Data Science Group ↗</a> · <a href="#lab-heading">Back to top ↑</a></span></footer>
</div>
