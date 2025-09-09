Team Member Component (Paragraph) and Landing Page Layout
=========================================================

Overview
--------
This repository demonstrates a reusable Team Member component built with Drupal Paragraphs and a Landing Page content type to showcase multiple team members with flexible column layouts.

Key Pieces
----------
- Paragraph type: team_member
  - Fields: image (headshot), name/title (base title), job title, bio/body, link (optional), background color (select list)
- Landing Page content type:
  - field_section: Paragraph reference (multiple team_member items)
  - field_layout: Select list controlling number of columns (col1, col2, col3, col4)
- Theming: Custom sub-theme (Olivero base) providing Twig templates + CSS
- Layout implementation: Flexbox (replaced earlier grid version)

Current Layout Approach (Flexbox)
--------------------------------
- Wrapper class: .tm-list
- Column modifier classes: .tm-list--cols-1 | .tm-list--cols-2 | .tm-list--cols-3 | .tm-list--cols-4
- Each card: .tm plus background variant .tm--default | .tm--light | .tm--dark | .tm--brand
- Responsive: All multi-column layouts collapse to single column below 640px

Twig Templates
--------------
- paragraph--team-member.html.twig
  - Adds semantic wrapper <article class="tm tm--{variant}">
  - Whitelists background color values (security + consistency)
  - Wraps image in .tm__image
  - Suppresses direct rendering of the background color field itself
- node--landing-page.html.twig
  - Applies flex layout container with the appropriate modifier from field_layout
  - Maps field_layout values col1..col4 -> .tm-list--cols-1..4

Field Value Mapping
-------------------
Background (field_background_color): default, light, dark, brand (fallback = default)
Layout (field_layout): col1, col2, col3, col4 (fallback = col3)

Why Keep the Paragraph Template?
--------------------------------
It's still needed for:
- Controlled class naming and value whitelisting
- Consistent image wrapper markup
- Avoiding extra field markup noise
(If you remove it, you'd need equivalent preprocess logic.)

Local Environment (DDEV)
------------------------
This project is intended to be run with DDEV.

Prerequisites: Install DDEV (https://ddev.readthedocs.io/)

Startup:
  ddev start

Database Import (Provided Dump)
------------------------------
A compressed database dump is included at: db/database.sql.gz

Import it with:
  ddev import-db --src=db/database.sql.gz

Then run config import & cache rebuild:
  ddev drush cim -y
  ddev drush cr

Site URL (default DDEV):
  https://team-member-demo.ddev.site

Admin Credentials (Development Only!)
------------------------------------
Username: admin
Password: 54cvVHb27Z
(Do NOT use these credentials in any non-local environment.)

Initial Usage Flow
------------------
1. Start environment + import DB (see commands above)
2. Log in as admin
3. Add a Landing Page node
   - Choose desired Layout (field_layout)
   - Add multiple Team Member paragraphs in Section field
   - For each paragraph set Background Color + fill other fields
4. Save & view the page: cards display in chosen column count

Styling (CSS Ref)
-----------------
File: web/themes/custom/team_member/css/components/team-member.css
Key selectors:
- .tm (card base)
- .tm__image img (circular headshot sizing)
- .tm--{default|light|dark|brand}
- .tm-list + .tm-list--cols-N (flex container + width rules)

Extending
---------
Add a new background option:
1. Add allowed value to field config (storage & field) via UI or config YAML
2. Update whitelist in paragraph--team-member.html.twig
3. Add corresponding .tm--newvariant CSS rule
4. Export config (ddev drush cex -y)

Change responsive breakpoints:
- Adjust @media queries in the CSS (currently stacks below 640px)

Add gap variants:
- Introduce utility classes (e.g., .tm-list--gap-sm) and optional mapping in node template

Configuration Management
------------------------
All config should be exported after changes:
  ddev drush cex -y
Commit the exported YAML under web/sites/default/files/sync/ (default sync directory in this setup).

Troubleshooting
---------------
Issue: Layout not updating
- Action: Clear caches (ddev drush cr) & ensure field_layout value saved
Issue: Styles missing
- Action: Confirm theme is default (Appearance UI) & library loading (view page source)
Issue: Template not applied
- Action: Enable Twig debug (services.yml) and verify suggestion matches file name
Issue: New background not showing style
- Action: Confirm CSS rule added & field value exactly matches whitelist

Drush Quick Commands (Inside DDEV)
----------------------------------
  ddev drush status
  ddev drush cim -y && ddev drush cr
  ddev drush cex -y

Security Note
-------------
Admin credentials included strictly for local demo convenience—rotate/remove before any public exposure.

License / Usage
---------------
Demo code for instructional purposes; adapt freely.

Changelog (Notable)
-------------------
- Replaced earlier CSS Grid implementation with Flexbox (.tm-grid* removed)
- Added DB dump import instructions & DDEV workflow documentation

Next Ideas
----------
- Add automated tests for paragraph rendering
- Provide a View mode for Team Member cards
- Introduce lazy-loading for images (loading="lazy")
