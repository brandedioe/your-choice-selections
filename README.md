# Your Choice Selection — Home Care & Supported Living Website

A WordPress website for a home-care and supported-living business: seven
service pages, appointment forms on every service, and a full content
revamp that turned an unfinished theme demo into a finished site.

**Status:** demo site built for a client in 2026. The client did not launch
it, so there is no live site. The screenshots below are from the finished
demo build, captured 2 December 2026.

![Homepage](screenshots/homepage.png)

## Walkthrough (64 seconds)

A narrated slideshow tour of the finished demo — the homepage, a service
page, the contact page and the blog:
[your-choice-walkthrough.mp4](walkthrough/your-choice-walkthrough.mp4)

## Why it exists

A home-care business needed a website that explained its services and let
families request care. The first build got as far as a working WordPress
site on a premium theme — then the client went quiet, leaving a theme
demo: Latin filler under every service, fake testimonials, template blog
posts, three different phone numbers, and a "trusted by 50,000+ clients"
claim nobody had earned. The service pages were borrowed from other
organisations — one named Johns Hopkins Medicine and printed their phone
number.

I finished the site as a portfolio piece by fixing what was wrong with it,
not hiding it. Full case study:
https://israelsegun.name.ng/work/your-choice-selections/

## What was done

- All seven service pages rewritten from scratch, in plain English
- Fake testimonials removed entirely — no invented quotes anywhere
- Invented numbers removed (no "285 happy residents", no "50,000+ clients")
- Demo shop, donation forms and 20 sample products removed — a care
  business has no shop and takes no donations
- One consistent phone number and email on every page and form
- Blog replaced: 7 template posts → 3 care guides written for the demo

Before and after, counted in the site database before the revamp and
checked live on every page after it: Latin filler "consetetur" 1,082
mentions → none on any live page; fake testimonial name "Michel Smith"
463 mentions → none; "50k+ clients" 119 mentions → gone.

## Stack and decisions

- WordPress + Elementor Pro
- Charifund theme (premium, customised — **not included in this repo**)
- Contact Form 7 (appointment and contact forms)

**Decisions and tradeoffs:**

- **Customise the theme instead of rebuilding from scratch.** The theme
  was fine; the content was the problem. Faster, and the client needed a
  finished site, not a framework. Tradeoff: the theme's own widgets set
  some limits — two small layout quirks survive (see Limitations).
- **Remove the shop and donation forms instead of keeping them.** They
  were theme leftovers, not part of the brief for a care business.
- **Drop the testimonials instead of replacing them with sample quotes.**
  A visitor cannot tell a sample quote from a real one, so there are no
  quotes at all — only a plain statement of what families can expect.

## How to run it

This repo holds the case study, the revamp copy and the screenshots — not
a runnable WordPress install. To run a site like this:

1. Install WordPress, Elementor + Elementor Pro, and Contact Form 7.
2. Install your own licensed copy of the Charifund theme (or any theme
   you prefer) — the theme files are not in this repo.
3. Recreate the pages from `revamp-copy.md` and the screenshots in
   `screenshots/`.

## Screenshots

| Page | File |
|---|---|
| Homepage | `screenshots/homepage.png` |
| Medication Management (service page) | `screenshots/medication-management.png` |
| Room and Board (service page) | `screenshots/room-and-board.png` |
| About | `screenshots/about.png` |
| Contact | `screenshots/contact.png` |
| FAQ | `screenshots/faq.png` |
| Blog | `screenshots/blog.png` |

All screenshots captured 2 December 2026 from the finished demo build.

## Limitations

- The site never had real visitors, so there are no traffic or
  conversion numbers — the evidence is the before-and-after state above
  and the screenshots.
- Two layout quirks survive: on the homepage the four promise cards sit
  above their heading instead of below it, and the hero keeps an empty
  space where the old counter was deleted. Elementor would not let me
  reorder those widgets; a rebuild would lay the sections out fresh.

## What is in this repo

- `README.md` — this file
- `revamp-copy.md` — the replacement copy written for the revamp
- `screenshots/` — full-page screenshots of the finished site
- `walkthrough/your-choice-walkthrough.mp4` — a 64-second narrated
  slideshow tour of the finished demo

## What is NOT in this repo

- The Charifund theme files (a paid ThemeForest theme — its licence does
  not allow redistribution)
- The database dump, uploads folder, or `wp-config.php` (they contain
  credentials and private data)

## Contact

Built by Oluwasegun Israel Emmanuel — [israelsegun.name.ng](https://israelsegun.name.ng) ·
[GitHub](https://github.com/brandedioe) ·
[LinkedIn](https://www.linkedin.com/in/oluwasegun-israel-emmanuel-62b5672a4/)

Want a website like this for your business? Get in touch and I will quote
you before any work starts — every job is quoted per scope.
