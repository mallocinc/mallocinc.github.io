---
layout: page
title: Friends
permalink: /friends/
---

<div class="friend-grid">
  {% for friend in site.data.friends %}
    <a class="friend-card" href="{{ friend.url }}" target="_blank" rel="noopener noreferrer">
      {% if friend.avatar %}
        <img class="friend-avatar" src="{{ friend.avatar }}" alt="{{ friend.name }}" loading="lazy">
      {% endif %}
      <div class="friend-info">
        <div class="friend-name">{{ friend.name }}</div>
        {% if friend.desc %}
          <div class="friend-desc">{{ friend.desc }}</div>
        {% endif %}
      </div>
    </a>
  {% endfor %}
</div>