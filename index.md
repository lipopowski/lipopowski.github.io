---
layout: default
title: ""
permalink: /
body_class: home
---

<div class="home-grid">
<div class="home-main" markdown="1">
<img class="headshot" src="{{ '/images/headshot2023.jpg' | relative_url }}" alt="Lindsay Popowski">
**Hi, I'm Lindsay!** I am a sixth year PhD candidate in computer science in the [HCI Group](https://hci.stanford.edu/) at Stanford University, advised by [Michael Bernstein](https://hci.stanford.edu/msb/). Previously, I earned a B.S. in Computer Science and Mathematics and concentrated in literature at Harvey Mudd College. I am currently supported by the [Stanford Interdisciplinary Graduate Fellowship](https://vpge.stanford.edu/fellowships-funding/vpge-fellowships/sigf-stanford-interdisciplinary-graduate-fellowship). In the past, I was supported by the [Google PhD Fellowship](https://research.google/programs-and-events/phd-fellowship/recipients/).

My research areas fall broadly within human-computer interaction (HCI) and social computing. I combine empirical work and system design/building to critique and reimagine the social technologies which mediate our interpersonal interactions, information access, and imagination. 

Most recently, I am interested in facilitating end-user control of social media experiences through the creation of custom feeds. I am also broadly interested in how everyday users make sense of complex systems, conceptualize their behavior, and could perhaps reshape system behavior around their needs and purposes of use.

I am a founding member of the [Positech](https://positech.github.io) collective, a cross-institutional group of researchers who together advance a research agenda of social technology for human flourishing.

Before starting my PhD, I worked on projects related to HCI+AI for user interface applications, agent planning and scheduling, and interdisciplinary computer science education. My research focus has since changed, so I am perhaps not the best resource for current-day discussions on those topics.

</div>

<aside class="home-news">
<h2>News</h2>
<ul class="news-list">
{% for item in site.data.news %}
<li><span class="news-date">{{ item.date }}</span>{{ item.text | markdownify }}</li>
{% endfor %}
</ul>
</aside>
</div>