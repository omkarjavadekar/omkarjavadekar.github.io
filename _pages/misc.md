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

:root {
--global-theme-color: #0f6f63 !important;
--global-hover-color: #0f6f63 !important;
--global-highlight-color: #a84632 !important;
}

html[data-theme="dark"] {
--global-theme-color: #2f9e8f !important;
--global-hover-color: #2f9e8f !important;
--global-bg-color: #1b1815 !important;
--global-card-bg-color: #241f1b !important;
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
</style>

To be updated
