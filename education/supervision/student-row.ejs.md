```{=html}
<%
const students = items.filter(item =>
  item.placeholder !== true &&
  item.placeholder !== "true"
);

const groups = [
  { status: "current", title: "Current students" },
  { status: "former", title: "Former students" }
];

for (const group of groups) {
  const grouped = students.filter(student =>
    (student.status || "current").toLowerCase() === group.status
  );
%>

<section class="<%= group.status === 'current' ? 'site-band' : '' %>">
  <div class="site-section education-student-section">

    <h2 class="site-section-title"><%= group.title %></h2>
    
      <% if (grouped.length) { %>

      <ul class="education-student-list">
        <% for (const student of grouped) {
          const metadata = [
            student.program || student.degree,
            student.period,
            student.role
          ].filter(Boolean).join(" · ");
        %>

        <li class="education-student-entry">

          <h3 class="education-student-name">
            <%= student.title %>
          </h3>

          <% if (metadata) { %>
            <div class="education-student-info">
              <%= metadata %>
            </div>
          <% } %>

          <% if (student.project) { %>
            <div class="education-student-project-title">
              <%= student.project %>
            </div>
          <% } %>

          <% if (student.description) { %>
            <p class="education-student-description">
              <%= student.description %>
            </p>
          <% } %>
          
          <% if (student.tags && student.tags.length) { %>
            <div class="site-tags">
              <% for (const tag of student.tags) { %>
                <span class="site-tag"><%= tag %></span>
              <% } %>
            </div>
          <% } %>

        </li>

        <% } %>
      </ul>

      <% } else { %>
        <p class="education-student-empty">
          Student project profiles will be added here.
        </p>
      <% } %>
      
  </div>
</section>

<% } %>
```
