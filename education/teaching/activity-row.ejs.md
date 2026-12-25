```{=html}
<div class="teaching-engagements">
<%
const preferredGroups = ["University teaching", "Workshops & learning experiences", "Curriculum development"];
const groups = [...new Set(items.map(item => item.group || "Other teaching engagements"))];
groups.sort((a, b) => {
  const rank = name => preferredGroups.includes(name) ? preferredGroups.indexOf(name) : preferredGroups.length;
  return rank(a) - rank(b);
});
for (const group of groups) {
  const grouped = items
  .filter(item =>
    (item.group || "Other teaching engagements") === group
  )
  .sort((a, b) =>
    (b.start || "").localeCompare(a.start || "")
  );
%>
  <section class="<%= group === 'Workshops & learning experiences' ? 'site-band' : '' %>">
    <div class="site-section">
    
        <h2 class="site-section-title"><%= group %></h2>
        
        <div class="teaching-entry-list">
          <% for (const item of grouped) { %>
          <article class="teaching-entry">
            <div class="teaching-entry-meta">
              <% if (item.period) { %><div class="teaching-entry-period"><%= item.period %></div><% } %>
              <% if (item.status) { %><span class="teaching-entry-status"><%= item.status %></span><% } %>
              <div class="teaching-entry-role"><%= item.role %></div>
              <div class="teaching-entry-institution"><% if (item.institution_url) { %><a href="<%= item.institution_url %>"><%= item.institution %></a><% } else { %><%= item.institution %><% } %></div>
            </div>
            <div class="teaching-entry-body">
              <% if (item.code) { %><div class="teaching-entry-code"><%= item.code %></div><% } %>
              <h4 class="teaching-entry-title">
                <% if (item.url) { %><a href="<%= item.url %>"><%= item.title %><span class="external-arrow" aria-hidden="true">↗</span></a><% } else { %><%= item.title %><% } %>
              </h4>
              <% if (item.context) { %>
              <div class="teaching-entry-context">
                <% if (item.context_url) { %><a href="<%= item.context_url %>"><%= item.context %></a><% } else { %><%= item.context %><% } %>
              </div>
              <% } %>
              <p><%= item.description %></p>
              <% if (Array.isArray(item.tags) && item.tags.length) { %>
              <div class="site-tags teaching-tags">
                <% for (const tag of item.tags) { %><span class="site-tag"><%= tag %></span><% } %>
              </div>
              <% } %>
            </div>
          </article>
          <% } %>
        </div>
        
    </div>
  </section>
<% } %>
</div>
```
