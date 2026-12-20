---
layout: base
permalink: /
---
{% assign p = site.data.portfolio %}

{::nomarkdown}

{% assign m = p.meta %}
<section class="hero" aria-label="Introduction">
<div class="hero-top">
{% if m.eyebrow %}<span class="hero-eyebrow">{{ m.eyebrow | escape }}</span>{% endif %}
{% if m.status %}<span class="hero-status"><span class="hero-status-dot" aria-hidden="true"></span>{{ m.status | escape }}</span>{% endif %}
</div>
<div class="hero-layout">
<div class="hero-main">
<h1 class="hero-name">{{ m.name | escape }}</h1>
<p class="hero-tagline">{{ m.tagline | escape }}</p>
<p class="hero-bio">{{ m.bio | escape }}</p>
</div>
<div class="hero-avatar-wrap">
<img class="hero-avatar" src="{{ '/assets/images/profile.jpg' | relative_url }}" alt="{{ m.name | escape }}">
</div>
</div>
<div class="hero-actions">
{% for link in m.links %}
<a class="hero-btn{% if forloop.first %} hero-btn--primary{% endif %}" href="{{ link.url }}"{% if link.external %} target="_blank" rel="noopener noreferrer"{% endif %}>
{% case link.icon %}
{% when "github" %}<svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 .5a12 12 0 0 0-3.79 23.39c.6.11.82-.26.82-.58v-2.03c-3.34.73-4.04-1.61-4.04-1.61-.55-1.39-1.34-1.76-1.34-1.76-1.09-.75.08-.73.08-.73 1.2.08 1.84 1.24 1.84 1.24 1.07 1.83 2.81 1.3 3.5.99.11-.78.42-1.3.76-1.6-2.67-.3-5.47-1.34-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.13-.3-.54-1.52.12-3.17 0 0 1.01-.32 3.3 1.23a11.5 11.5 0 0 1 6.01 0c2.29-1.55 3.3-1.23 3.3-1.23.66 1.65.25 2.87.12 3.17.77.84 1.24 1.91 1.24 3.22 0 4.6-2.81 5.62-5.49 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.22.7.83.58A12 12 0 0 0 12 .5Z"/></svg>
{% when "linkedin" %}<svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.45 20.45h-3.55v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05a3.74 3.74 0 0 1 3.37-1.85c3.6 0 4.27 2.37 4.27 5.45v6.29ZM5.34 7.43a2.06 2.06 0 1 1 0-4.12 2.06 2.06 0 0 1 0 4.12ZM7.12 20.45H3.56V9h3.56v11.45ZM22.22 0H1.77C.79 0 0 .77 0 1.72v20.56C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.72V1.72C24 .77 23.2 0 22.22 0Z"/></svg>
{% when "mail" %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"/><polyline points="22,6 12,13 2,6"/></svg>
{% when "file" %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
{% endcase %}
<span>{{ link.label | escape }}</span>
</a>
{% endfor %}
{% if m.jsonEndpoint %}
<a class="hero-json-pill" href="{{ m.jsonEndpoint | relative_url }}">
<span class="http-method">View Engineering Notes</span><span>{{ m.jsonEndpoint | escape }}</span>
</a>
{% endif %}
</div>
{% if p.metrics.size > 0 %}
<div class="kpi-strip">
{% for metric in p.metrics %}
<div class="kpi-tile">
<div class="kpi-value">{{ metric.value | escape }}</div>
<div class="kpi-label">{{ metric.label | escape }}</div>
</div>
{% endfor %}
</div>
{% endif %}
</section>

<hr>

<h2>🖥️ Professional Experience</h2>
<div class="timeline">
{% for job in p.experience %}
<div class="timeline-item{% if job.current %} is-current{% endif %}">
<div class="timeline-card">
<div class="timeline-header">
<div>
<h3 class="timeline-role">{{ job.role }}</h3>
<p class="timeline-org">{{ job.company }}</p>
</div>
<span class="timeline-date">{{ job.period }}</span>
</div>
{% if job.summary and job.summary != "" %}
<p class="timeline-summary">{{ job.summary }}</p>
{% endif %}
{% if job.highlights.size > 0 %}
<ul class="timeline-list">
{% for item in job.highlights %}
<li>{{ item }}</li>
{% endfor %}
</ul>
{% endif %}
{% if job.tags.size > 0 %}
<div class="timeline-tags">
{% for tag in job.tags %}
<span class="timeline-tag">{{ tag | escape }}</span>
{% endfor %}
</div>
{% endif %}
</div>
</div>
{% endfor %}
</div>

<hr>

<h2>⚡ Skills</h2>
<div class="skills-grid">
{% for group in p.skills %}
{% for skill in group[1] %}
<span class="skill-box">{{ skill | escape }}</span>
{% endfor %}
{% endfor %}
</div>

<hr>

<h2>🌟 Open Source</h2>
{% for repo in p.openSource %}
<h3><a href="{{ repo.url }}">{{ repo.name }}</a></h3>
<table>
<thead>
<tr>
<th>Major Contributions</th>
<th>PR</th>
</tr>
</thead>
<tbody>
{% for c in repo.contributions %}
<tr>
<td>{{ c.summary }}</td>
<td><a href="{{ c.url }}">{{ c.pr }}</a></td>
</tr>
{% endfor %}
</tbody>
</table>
{% endfor %}

<hr>

<div style="text-align: center;">
<h3>{{ p.stats.heading }}</h3>
<img src="{{ p.stats.imageUrl }}" width="{{ p.stats.width }}" height="{{ p.stats.height }}" alt="{{ p.stats.alt }}">
</div>

<hr>

<h2>🎓 Educational Background</h2>
<div class="timeline">
{% for edu in p.education %}
<div class="timeline-item">
<div class="timeline-card">
<div class="timeline-header">
<div>
<h3 class="timeline-role">{{ edu.degree }}</h3>
<p class="timeline-org">{{ edu.institution }}</p>
</div>
<span class="timeline-date">{{ edu.period }}</span>
</div>
<p class="timeline-summary">{{ edu.summary }}</p>
<div class="timeline-tags">
{% if edu.badge %}<span class="timeline-tag highlight">{{ edu.badge | escape }}</span>{% endif %}
{% for course in edu.coursework %}
<span class="timeline-tag">{{ course | escape }}</span>
{% endfor %}
</div>
</div>
</div>
{% endfor %}
</div>

<hr>

<h3>🏅 Certifications</h3>
<div class="certs-list">
{% for cert in p.certifications %}
<div class="cert-card">
<div class="cert-badge" aria-hidden="true">{{ cert.badge | default: "CERT" | escape }}</div>
<div class="cert-body">
<div class="cert-title">{{ cert.title | escape }}</div>
<div class="cert-meta">
<span class="cert-issuer">{{ cert.issuer | escape }}</span>
{% if cert.category %}<span class="cert-sep">&middot;</span><span>{{ cert.category | escape }}</span>{% endif %}
{% if cert.issued %}<span class="cert-sep">&middot;</span><span>Issued {{ cert.issued | escape }}</span>{% endif %}
{% if cert.expires %}<span class="cert-sep">&middot;</span><span>Expires {{ cert.expires | escape }}</span>{% endif %}
{% if cert.credentialId %}<span class="cert-sep">&middot;</span><span>ID {{ cert.credentialId | escape }}</span>{% endif %}
</div>
{% if cert.summary %}<p class="cert-summary">{{ cert.summary | escape }}</p>{% endif %}
{% if cert.tags.size > 0 %}
<div class="cert-tags">
{% for tag in cert.tags %}
<span class="cert-tag">{{ tag | escape }}</span>
{% endfor %}
</div>
{% endif %}
</div>
<a class="cert-action" href="{{ cert.url }}" target="_blank" rel="noopener noreferrer">
<span>{% if cert.verifiedBy %}Verify on {{ cert.verifiedBy | escape }}{% else %}Verify{% endif %}</span>
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="7" y1="17" x2="17" y2="7"/><polyline points="7 7 17 7 17 17"/></svg>
</a>
</div>
{% endfor %}
</div>

{:/nomarkdown}