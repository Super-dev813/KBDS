---
title: Featured Projects
process:
    markdown: true
    twig: false
template: modular/imgwall
content:
    items:
        '@page.children': '/projects'
    order:
        by: date
        dir: desc
    limit: 24
    pagination: false
---