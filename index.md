---
---
<div class="intro">
<img class="portrait" src="/assets/img/profile.webp" alt="Portrait of Tony Le" width="180" height="180">
<div markdown="1">

I am a biomechanical engineer focused on advancing research and innovation in surgical navigation and medical robotics to elevate the standard of care and improve patient outcomes.

{% for item in site.social %}[{{ item.label }}]({{ item.url }}){% endfor %}[CV (PDF)]({{ site.cv }})
{: .links}

</div>
</div>

I earned my PhD in Biomedical Engineering at the [University of Utah](https://www.bme.utah.edu/) in 2025, where I conducted research in the [FAMM Laboratory](https://lenzfammlab.mech.utah.edu/) and [Orthopaedic Research Laboratory](https://medicine.utah.edu/orthopaedics/research/labs/harold-dunn). My work focused on foot and ankle orthopaedic biomechanics, developing a robotic cadaveric simulator with an integrated tendon force actuator system to study the kinematic mechanisms of the talocrural, subtalar, and midtarsal joints. This research combines biomechanics, robotics, and machine learning to provide a unique interdisciplinary approach to understanding foot and ankle function.

I also completed a [Graduate Certificate in Deep Learning in AI & Robotics](https://www.cs.utah.edu/graduate/academic-programs/certificate-programs/graduate-certificate-in-deep-learning/) from the [Kahlert School of Computing](https://www.cs.utah.edu/) at the University of Utah, where I strengthened my expertise in robotics, computer vision, and machine learning through advanced coursework in machine learning, deep learning, data visualization, and medical robotics.

My career goal is to leverage systems engineering to address real-world clinical problems, develop human-centered tools, and improve access to healthcare and technology, particularly for disadvantaged and underrepresented communities.

## Selected publications

<ul class="entries">
{% assign selected = site.data.publications | where: "selected", true %}
{% for pub in selected %}{% include publication.html pub=pub %}{% endfor %}
</ul>

[All publications](/publications.html)

## Background

I grew up in Spartanburg, SC and earned my BS in Chemistry with a minor in Applied Mathematics from [Wofford College](https://www.wofford.edu/) in 2015. After graduation, I interned as a research chemist at the [Gallo Winery Research Laboratory](https://www.gallo.com/) in Modesto, CA. My growing interests in medicine and engineering led me to Corvallis, OR, where I completed my MS in [Bioengineering](https://engineering.oregonstate.edu/CBEE) with a minor in [Robotics](https://engineering.oregonstate.edu/CoRIS) at Oregon State University. Under the guidance of [Ravi Balasubramanian](https://engineering.oregonstate.edu/people/ravi-balasubramanian) and Jim Sweeney, I developed data-driven biomechanical models for simulating the kinematics and dynamics of novel implantable passive mechanisms for upper extremity tendon transfer surgery.

After completing my MS, I received an [Oak Ridge Institute for Science and Education](https://orise.orau.gov/index.html) (ORISE) Research Fellowship to conduct research in the Orthopaedic Biomechanics Laboratory at the [Walter Reed National Military Medical Center](https://walterreed.tricare.mil/) in Bethesda, MD. As a research fellow, I collaborated with surgeons to design biomechanical cadaveric studies across multiple orthopaedic specialties, including sports medicine, spine, and trauma.

When I am not designing hardware or troubleshooting code, I am out mountain biking, rock climbing, skiing, or hiking with my dog and friends.
