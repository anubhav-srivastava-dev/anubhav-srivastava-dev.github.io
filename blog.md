---
layout: page
title: Engineering Notes
---

<div class="search-wrapper">
  <input
    type="text"
    id="tag-input"
    placeholder="Search by tag..."
    aria-label="Search engineering notes by tag"
  >
</div>

<p id="results-meta" class="results-meta" hidden></p>

<div id="blog-container" class="blog-container">
  {% assign sorted_posts = site.blog | sort: "date" | reverse %}
  {% for post in sorted_posts %}
    <a href="{{ post.url | relative_url }}" class="blog-card" data-tags="{{ post.tags | join: '|' | downcase | strip }}">
      <div class="blog-card-content">
        <div class="blog-date">
          {{ post.date | date: "%d %b %Y" }}
        </div>

        <div class="blog-title">
          {{ post.title | escape }}
        </div>

        {% if post.description %}
          <div class="blog-desc">
            {{ post.description | escape }}
          </div>
        {% endif %}

        {% if post.tags.size > 0 %}
          <div class="blog-tags">
            {% for tag in post.tags %}
              <span class="tag">{{ tag | escape }}</span>
            {% endfor %}
          </div>
        {% endif %}
      </div>
    </a>
  {% endfor %}
</div>

<p id="blog-empty" class="blog-empty" hidden></p>

<nav id="pagination" class="pagination" aria-label="Pagination" hidden></nav>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const POSTS_PER_PAGE = Math.max(
    1,
    parseInt("{{ site.blog_posts_per_page | default: 9 | escape }}", 10) || 6
  );

  const input = document.getElementById("tag-input");
  const container = document.getElementById("blog-container");
  const cards = Array.from(container.querySelectorAll(".blog-card"));
  const pagination = document.getElementById("pagination");
  const emptyState = document.getElementById("blog-empty");
  const resultsMeta = document.getElementById("results-meta");

  const params = new URLSearchParams(window.location.search);
  let currentPage = Math.max(1, parseInt(params.get("page"), 10) || 1);
  if (params.get("tag")) {
    input.value = params.get("tag");
  }

  function getFilteredCards() {
    const query = input.value.toLowerCase().trim();
    if (!query) return cards;

    return cards.filter(card => {
      const tags = (card.getAttribute("data-tags") || "").split("|");
      return tags.some(tag => tag.trim().includes(query));
    });
  }

  function syncUrl(query, page) {
    const url = new URL(window.location.href);
    if (query) {
      url.searchParams.set("tag", query);
    } else {
      url.searchParams.delete("tag");
    }
    if (page > 1) {
      url.searchParams.set("page", String(page));
    } else {
      url.searchParams.delete("page");
    }
    history.replaceState(null, "", url);
  }

  function getPageItems(current, total) {
    if (total <= 7) {
      return Array.from({ length: total }, (_, i) => i + 1);
    }
    const items = [1];
    if (current > 3) items.push("...");
    const start = Math.max(2, current - 1);
    const end = Math.min(total - 1, current + 1);
    for (let i = start; i <= end; i++) items.push(i);
    if (current < total - 2) items.push("...");
    items.push(total);
    return items;
  }

  function createButton(label, page, { disabled = false, active = false, ariaLabel = "" } = {}) {
    const btn = document.createElement("button");
    btn.type = "button";
    btn.className = "page-btn" + (active ? " is-active" : "");
    btn.textContent = label;
    btn.disabled = disabled;
    if (ariaLabel) btn.setAttribute("aria-label", ariaLabel);
    if (active) btn.setAttribute("aria-current", "page");

    if (!disabled && !active) {
      btn.addEventListener("click", () => {
        currentPage = page;
        render({ shouldScroll: true });
      });
    }
    return btn;
  }

  function renderPagination(totalPages) {
    pagination.innerHTML = "";
    if (totalPages <= 1) {
      pagination.hidden = true;
      return;
    }
    pagination.hidden = false;

    pagination.appendChild(
      createButton("← Prev", currentPage - 1, {
        disabled: currentPage === 1,
        ariaLabel: "Previous page"
      })
    );

    getPageItems(currentPage, totalPages).forEach(item => {
      if (item === "...") {
        const span = document.createElement("span");
        span.className = "page-ellipsis";
        span.textContent = "…";
        span.setAttribute("aria-hidden", "true");
        pagination.appendChild(span);
      } else {
        pagination.appendChild(
          createButton(String(item), item, {
            active: item === currentPage,
            ariaLabel: `Page ${item}`
          })
        );
      }
    });

    pagination.appendChild(
      createButton("Next →", currentPage + 1, {
        disabled: currentPage === totalPages,
        ariaLabel: "Next page"
      })
    );
  }

  function render({ shouldScroll = false } = {}) {
    const query = input.value.trim();
    const filtered = getFilteredCards();
    const total = filtered.length;
    const totalPages = Math.max(1, Math.ceil(total / POSTS_PER_PAGE));

    if (currentPage > totalPages) currentPage = totalPages;

    const start = (currentPage - 1) * POSTS_PER_PAGE;
    const end = start + POSTS_PER_PAGE;
    const visibleSet = new Set(filtered.slice(start, end));

    cards.forEach(card => {
      card.hidden = !visibleSet.has(card);
    });

    if (total === 0) {
      emptyState.textContent = query
        ? `No notes found matching "${query}".`
        : "No notes published yet.";
      emptyState.hidden = false;
      resultsMeta.textContent = "";
      resultsMeta.hidden = true;
    } else {
      emptyState.hidden = true;
      resultsMeta.hidden = false;
      const from = start + 1;
      const to = Math.min(end, total);
      resultsMeta.textContent = query
        ? `Showing ${from}–${to} of ${total} matching "${query}"`
        : `Showing ${from}–${to} of ${total} notes`;
    }

    renderPagination(totalPages);
    syncUrl(query, currentPage);

    if (shouldScroll) {
      input.scrollIntoView({ behavior: "smooth", block: "start" });
    }
  }

  input.addEventListener("input", () => {
    currentPage = 1;
    render();
  });

  window.filterByTag = function (tag) {
    input.value = tag;
    currentPage = 1;
    render();
  };

  render();
});
</script>