---
permalink: /
title: "About Me"
seo_title: "Mohammad Wardat - Assistant Professor, Oakland University"
author_profile: true
redirect_from:
  - "/about/"
  - "/about.html"
  - "/cv/"
  - "/resume"
  - "/talks/"
  - "/talks/ARiSE-Talk"
  - "/talks/Data&AI-Talk"
  - "/talks/DeepDiagnosis-Talk"
  - "/talks/DeepLocalize-Talk"
---
{::nomarkdown}
{% include fault-figure.html %}
{:/nomarkdown}

I am an Assistant Professor in the Department of Computer Science and Engineering at Oakland University. My research lies at the intersection of software engineering, artificial intelligence and data science, with a focus on trustworthy deep learning and large language model (LLM) systems. I investigate the characteristics and root causes of bugs in this software, and develop program analysis and machine learning techniques that locate faults and recommend repairs.

<div class="lab-card">
  <h2 class="lab-card__title">Laboratory for Software Innovation</h2>
  <p>I lead this research lab at Oakland University, where faculty and students work together on software engineering, AI, cybersecurity and data science.</p>
  {% include handwriting.html text="I am actively recruiting highly motivated Ph.D. students to join my research lab." %}
  <a class="lab-card__link" href="https://laboratory-software-innovation.github.io/">Visit the lab website</a>
</div>

My work has been published in software engineering venues including ICSE, ISSTA, EASE, ISSRE, ACM TOSEM and EMSE, and has been supported by the National Science Foundation and Oakland University. I am an IEEE Senior Member and an Associate Editor for Cluster Computing.

I received my Ph.D. in Computer Science from Iowa State University in 2023, supervised by Professor Hridesh Rajan, and my M.Sc. and B.Sc. from Jordan University of Science and Technology. I was also an applied scientist intern with the Data & AI research team at Microsoft.

Research Interests
======
* Software engineering and program analysis
* The intersection of software engineering and machine learning
* Data science and machine learning
* Data mining and cloud computing

Recent Publications
======
{% assign recent = site.publications | where_exp: "p", "p.status != 'under-review'" | sort: "date" | reverse %}
{% for p in recent limit:4 %}{% include publication-item.html pub=p %}{% endfor %}

[See all publications](/publications/)

Honors & Awards
======
* May 2025: IEEE Senior Member
* May 2025: Invited Poster Presenter, CCC Computing Futures Symposium, Washington, DC
* Jun. 2023: NSF Travel Grant, U.S. Leadership in Software Engineering & AI Workshop
* Dec. 2022: Iowa State University Research Excellence Award
* Apr. 2022: Iowa State University Publication Award, for publication at ICSE 2022
* Apr. 2021: Iowa State University Publication Award, for publication at ICSE 2021
* Jun. 2019: ACM Travel Grant, IMA Workshop at University of Minnesota
