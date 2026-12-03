---
layout: page
permalink: /misc/
title: Miscellaneous
description: ""
nav: true
nav_order: 6
---

<!-- Import the modern 'Inter' font from Google -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Source+Serif+4:wght@500;600;700&display=swap" rel="stylesheet">

<style>
/* 1. Apply the clean sans-serif font globally (excluding math and headings) */
body, body *:not(.math):not(.MathJax):not(.katex):not(mjx-container):not(mjx-container *):not(h1):not(h2):not(h3):not(h4):not(h5):not(h6) {
font-family: 'Inter', sans-serif !important;
}

/* 1b. Headings get a distinct serif + a refreshed accent palette */
body h1, body h2, body h3, body h4, body h5, body h6 {
font-family: 'Source Serif 4', Georgia, serif !important;
font-weight: 600 !important;
letter-spacing: -0.01em;
}

html[data-theme="dark"] {
--global-bg-color: #1b1815 !important;
--global-card-bg-color: #241f1b !important;
}

/* 1c. Underline the active nav tab */
.navbar-nav .nav-item.active > .nav-link {
border-bottom: 2px solid var(--global-theme-color);
}

  /* 1d. Give the navbar a blueish backdrop */
  .navbar {
      background-color: #1e3a5f !important;
  }

  .navbar-brand,
  .navbar-nav .nav-link {
      color: #e8f1fb !important;
  }

  .navbar-nav .nav-link:hover {
      color: #ffffff !important;
      background-color: rgba(255, 255, 255, 0.08);
      border-radius: 4px;
  }

  .navbar-toggler-icon {
      filter: invert(1);
  }

/* 2. Set the base size ONLY on the body so headers stay big */
body {
font-size: 16px;
line-height: 1.6;
}

/* 3. Ensure strong/bold tags pop nicely */
b, strong {
font-weight: 600 !important;
}

.post-header .post-title {
display: none;
}

.post-header .post-description {
display: none;
}
/* Keep the site name and all nav tabs on a single line instead of wrapping */ .navbar > .container { flex-wrap: nowrap; } .navbar-brand { flex-shrink: 0; white-space: nowrap; } .navbar-collapse, .navbar-nav { flex-wrap: nowrap !important; overflow-x: auto; -webkit-overflow-scrolling: touch; } .navbar-nav .nav-item { flex-shrink: 0; } .navbar-nav .nav-link { white-space: nowrap; } </style>

To be updated
