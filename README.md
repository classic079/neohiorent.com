# NEO Rental Agent

Marketing site for [NEO Rental Agent](https://neohiorent.com), a property management firm and real estate brokerage in Northeast Ohio. The pages are written for landlords who want one local team to buy, manage, and sell rental property, and for tenants looking for listings, applications, rent payment, and maintenance.

**Live site:** [https://neohiorent.com](https://neohiorent.com)

The production URL is the one hardcoded in the HTML. On 6 Dec 2026 that host responded and identified itself as NEO Rental Agent. Its homepage title (`Homes for Rent & Property Management in Northeast Ohio`) does not match `index.html` in this repository, so treat this tree as the source snapshot, not a byte-for-byte copy of what is deployed.

## Screenshots

Rendered locally from this repository.

![Homepage](docs/homepage.png)

![Landlord services](docs/landlords.png)

![Homepage on a phone-width viewport](docs/homepage-mobile.png)

## What the site includes

- **Home** (`index.html`) introduces the buy / manage / sell pitch, six services (acquisition, tenant screening, rent collection, maintenance, financial reporting, and sales), and a Lorain County map embed.
- **For landlords** (`landlords.html`) describes the management offer and posts a consultation form to `send-email.php`.
- **Available rentals** (`available-rentals.html`) sends prospects to the firm's ManageBuilding portal for listings and applications.
- **Tenants** (`tenants.html`) links out to pay rent and request maintenance on that same portal.
- **About** (`about.html`) tells the company story. The page says the firm was founded in 1998. The people named there are Kim Strader and Mike Allen.
- **Contact** (`contact.html`) shows the published office at 1927 Cooper Foster Park Rd, Amherst, OH 44001, the office phone, and a general contact form.
- **FAQ** (`faq.html`) covers services, screening, buying and selling, and maintenance. Questions open and close in the browser.
- **City pages** for Lorain, Cleveland, Akron, Elyria, Medina, and Sandusky.
- **Discovery files:** `robots.txt`, `sitemap.xml`, and `llms.txt` (a short brief for AI crawlers). JSON-LD on the pages marks the business up as a real estate agent.

The office phone, street address, and staff emails on those pages are the firm's published contact details.

## Tech stack

- Hand-written HTML
- One stylesheet, `css/styles.css` (no CSS framework)
- Vanilla JavaScript in `js/main.js` for the mobile nav, header scroll state, FAQ accordion, form checks, and a small scroll animation
- Google Fonts: DM Serif Display and DM Sans
- PHP only for the two forms (`send-email.php` uses `mail()`)
- No package manager, bundler, or build step

## Run it locally

The pages are static. From this directory:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

To exercise the form handlers, use PHP's built-in server instead:

```bash
php -S localhost:8080
```

`contact.html` and `landlords.html` POST to `send-email.php`. The script validates the fields and, on success, returns JSON. Actual delivery depends on the machine's mail setup. The PHP built-in server usually has no mail transport, so a local submit can validate and still fail at `mail()`.

The contact form requires name, email, phone, a "I am a..." type, and a message. The landlord form requires name, email, phone, and interest, and also accepts property count, area, and a message. Both forms are addressed to `Kstrader@neorentalagent.com` inside `send-email.php`.

## Layout

```
index.html
landlords.html
available-rentals.html
tenants.html
about.html
contact.html
faq.html
property-management-*-ohio.html
send-email.php
css/styles.css
js/main.js
images/mike-allen.jpg
robots.txt
sitemap.xml
llms.txt
```

## Notes

`neo-rental-agent-logo.png` in the repository root is a saved HTML error page, not a PNG. No page links to that filename. The JSON-LD image URL points at `images/neo-rental-agent-logo.png`, and that file is not in this tree. The only photo checked in is `images/mike-allen.jpg`.

`index.html.bak` is an earlier copy of the homepage. Nothing in the navigation links to it.

## Built by

[John Horn](https://github.com/classic079) built this website for NEO Rental Agent. Kim Strader and Mike Allen are the people named on the About page.
