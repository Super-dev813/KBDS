---
title: Home
body_classes: "modular homepage"
content:
    items: '@self.modular'
    order:
        by: custom
        dir: asc
        custom:
            - _title
            - _services
            - _about
            - _clients
            - _featured
            - _testimonials
            - _team
offcanvas:
    items: 
        '@page.children': '/offcanvas'
---

