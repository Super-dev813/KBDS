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
            - _clients
            - _featured
            - _team
offcanvas:
    items: 
        '@page.children': '/offcanvas'
---

