---
layout: page
permalink: /code/
title: Code
nav: true
nav_order: 4
---

This is something that I have been working on recently:

<div class="projects" style="margin: 2.5rem 0 5rem">
  <a href="https://alvarogohe.github.io/periodic-trajectories/">
    <div class="card hoverable">
      <div class="row" style="margin: 0; align-items: center">
        <div class="col-md-6" style="padding: 0">
          <img src="{{ '/assets/img/code/ellipsoid.jpg' | relative_url }}" style="width: 100%; display: block" alt="A laser beam reflecting inside an ellipsoid made of mirrors">
        </div>
        <div class="col-md-6" style="padding: 0">
          <div class="card-body">
            <h2 class="card-title">Periodic trajectories in ellipses and ellipsoids</h2>
            <p class="card-text">An interactive website about billiards on an elliptical table and lasers inside an ellipsoid made of mirrors, and what they have to do with torsion points of Jacobians of curves.</p>
          </div>
        </div>
      </div>
    </div>
  </a>
</div>

{: .mt-5}

## Repositories

I try to keep updated all the coding that I do in my GitHub.

{% if site.data.repositories.github_users %}

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>
{% endif %}

<p style="margin-top: 1rem">These are some of my repositories:</p>

{% if site.data.repositories.github_repos %}

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}

<div style="padding-bottom: 100px; padding-top: 100px;">
<div class="row">
    <div class="col-sm mt-3 mt-md-0 text-center">
        {% include figure.liquid loading="eager" path="assets/img/Website_developer.jpg" title="Me developing a website" class="img-fluid rounded z-depth-1" width="80%" %}
    </div>
</div>
<div class="caption">
    I also made this website (with <a href="https://github.com/alshedivat/al-folio/tree/main">some help</a>)!
</div>
</div>
