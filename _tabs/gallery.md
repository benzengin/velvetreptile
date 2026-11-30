---
layout: page
title: "3D Gallery"
permalink: /gallery/
icon: fas fa-images
order: 5
---


Hier ist eine Auswahl meiner 3D-Designs und Rendering-Experimente.

<div class="image-gallery">
  {% for image in site.static_files %}
    {% if image.path contains 'assets/img/3d' %}
      <div class="gallery-item">
        <img src="{{ image.path | relative_url }}" alt="3D Art" loading="lazy">
      </div>
    {% endif %}
  {% endfor %}
</div>

<style>
.image-gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 15px;
  margin-top: 20px;
}
.gallery-item img {
  width: 100%;
  height: auto;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}
.gallery-item img:hover {
  transform: scale(1.05);
}
</style>

