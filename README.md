# NBAA — New Brunswick African Association (rebrand)

Static HTML/CSS site.

To add a blog post: copy `blog-remembrance-day-2026.html` to a new file, change the text and images (put images in `images/blog/`), and add a card for it at the top of `blog.html`. Open `index.html` in a browser; no build step.

## Pages
- `index.html`: Home
- `about.html`: Story, mission, vision, values, milestones, board
- `programs.html`: Programs & services
- `events.html`: Events & community
- `blog.html`: Blog listing (newest post first)
- `blog-remembrance-day-2026.html`: Blog post, Remembrance Day 2026
- `blog-truth-and-reconciliation-2026.html`: Blog post, National Day for Truth and Reconciliation 2026
- `blog-international-youth-day-2026.html`: Blog post, International Youth Day 2026 (with photo gallery)
- `blog-african-cup-of-nations-fredericton-2026.html`: Blog post, 1st African Cup of Nations Fredericton 2026
- `blog-community-bbq-2026.html`: Blog post, Annual Community BBQ & Pre-NB Afro Fest 2026
- `get-involved.html`: Membership, volunteer, donate, partner
- `contact.html`: Contact form, map, FAQ

## Brand
Red `#c8102e` · Black `#111111` · Green `#0b7a3e` · White · Mustard accent `#e1a800`
All colours are CSS variables at the top of `css/styles.css`.

## Before launch
- Check the copy against the live nbaa.ca text. Add board names, event dates, a contact email and social links as they become available (shown as "To be announced" / "TBA" for now).
- Connect the forms to a form service. They show a confirmation message but don't send anything yet (`js/main.js`).
- Add real photography in `images/` where the patterned panels are.
- `images/logo.svg` was traced from a poster. Replace it with the original logo file when available.
