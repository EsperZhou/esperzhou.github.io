---
permalink: /
title: "Zheyu Zhou | Operations Research"
layout: folio-home
redirect_from: 
  - /about/
  - /about.html
---

I am a first-year PhD student in Operations Research in the Department of Mechanical & Industrial Engineering (MIE) at the University of Toronto. I am fortunate to be advised by [Peyman Mohajerin Esfahani](https://mohajerinesfahani.github.io/) (Mechanical & Industrial Engineering, University of Toronto), [Vahid Roshanaei](https://www.rotman.utoronto.ca/the-rotman-experience/our-community/people/roshanaei-vahid/) (Rotman School of Management, University of Toronto), and [Amir Ardestani-Jaafari](https://management.ok.ubc.ca/about/contact/amir-ardestani-jaafari/) (Faculty of Management, University of British Columbia).

Before starting my PhD, I earned a Bachelor of Science in Applied Mathematics and Statistics and a Master of Engineering with an emphasis in Data Analytics & Machine Learning, both at the University of Toronto.

## Research Interests

I have broad interests at the intersection of operations research
theory, theoretical computer science, and economics, including:

- **Online algorithms and fair division**
- **Inverse optimization**
- **Mechanism design**
- **Stochastic programming**

I'm also interested in applying these tools to health care operations.

## News {#selected-research}

{% assign featured = site.publications | where: 'featured', true | sort: 'news_date' | reverse %}
{% for paper in featured %}
  {% include folio-paper.html paper=paper %}
{% endfor %}

[All research]({{ '/publications/' | relative_url }})

## Education
- **PhD in Operations Research**, Department of Mechanical & Industrial Engineering, University of Toronto (2026 – present)
- **Master of Engineering**, emphasis in Data Analytics & Machine Learning, University of Toronto (2025 – 2026)
- **Bachelor of Science in Applied Mathematics and Statistics**, University of Toronto (2021 – 2025)
