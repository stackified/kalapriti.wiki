# Pages and Content

Routes are declared in `src/App.jsx`. Menus are driven by `NAV` in `src/data/site.js`; routes marked
`hidden: true` still work by URL but are left out of every menu.

## Routes

| Route | Page | In menus | Content |
|---|---|:---:|---|
| `/` | `Home.jsx` | Yes | Hero (still image, or video when `HERO_VIDEO` is set), studio statement, the two service streams, the six process steps, closing call to action |
| `/services` | `Services.jsx` | Yes | Exterior and Interior streams with their disciplines, then the engagement models (from `services.js`) |
| `/process` | `Process.jsx` | Yes | The six steps with a sticky numeral and a rail that fills as you scroll (from `process.js`) |
| `/about` | `About.jsx` | Yes | Practice introduction, vision, values and team roles (from `site.js`) |
| `/contact` | `Contact.jsx` | Yes | Phone numbers, email and the enquiry form |
| `/projects` | `Projects.jsx` | No | Placeholder projects, labelled as such in the UI |
| `/resources` | `Resources.jsx` | No | Prototype guides, journal and common questions for client review |
| anything else | `NotFound.jsx` | - | 404 page |

## Shared components

- **Layout**: skip link, background, cursor, page transition rule, Nav, `<main>`, Footer and the
  floating actions.
- **Nav**: visible menu items from `VISIBLE_NAV`, with a mobile menu toggle.
- **FloatingActions**: floating Call and WhatsApp buttons. Each opens a small menu listing both
  published numbers; menus close on Escape, an outside click or a choice.
- **Cursor**: a drafting crosshair on desktop fine pointers only, behind `FEATURES.cursor`.
- **Atmosphere**: the fixed drafting grid and grain background, behind `FEATURES.grain`.
- **PageHeader**: the shared masthead on inner pages.
- **Reveal** and **Picture**: see [[Architecture|Architecture]].

## Contact form

The form collects a name, a phone number or email, a project type and a message, and validates them
in the browser. With `MODE = 'whatsapp'` (the current setting in `Contact.jsx`) it opens WhatsApp on
the primary number with the enquiry pre-filled. Setting `MODE` to `'endpoint'` and filling
`ENDPOINT` switches it to a JSON `POST` to a form service; no endpoint is configured yet.

## Common edits

| Change | Where |
|---|---|
| Phone numbers, email, Instagram | `CONTACT` in `src/data/site.js` |
| Brand name or tagline | `BRAND` in `src/data/site.js` |
| Show or hide a page in menus | `hidden` on its `NAV` entry |
| Service copy | `src/data/services.js` |
| Process steps | `src/data/process.js` (step names need client sign-off) |
| Real projects | `src/data/projects.js`, then set `PROJECTS_ARE_PLACEHOLDER` to `false` |
| Hero video | Add the file to `public/assets` and set `HERO_VIDEO` in `site.js` |
| Turn off cursor, smooth scroll or grain | `FEATURES` in `site.js` |
| New page URL for search engines | `public/sitemap.xml` (keep it in step with `NAV`) |

## Known placeholders

- Projects and Resources are held back from menus until real content arrives.
- The Open Graph image reuses the hero image; `index.html` has a TODO for a 1200x630 card.
- The contact form uses WhatsApp until a destination inbox is confirmed.
