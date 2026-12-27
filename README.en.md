![Seuly](images/seuly.png)

# Seuly

*[Lire en français](README.md)*

Seuly builds, hosts and maintains websites for craftsmen, shops and small practices in France. Each client gets a fast
site with its own look, and a back office that works from a phone: quote requests, appointments, bookings, texts and
photos.

The source code is private. This page presents the product: what it does, how it is built and where it stands.

> The companies, customers and prices in the screenshots are made up. The screens are the real product, in French.

## What it looks like

One tool, sites that do not look alike: a joiner on the left, a single product on the right.

| Atelier Durand, joiner | Nébuleuse, a lamp |
|---|---|
| ![Home page of a joiner](images/site-artisan.webp) | ![Home page of a single product](images/site-produit.webp) |

On a phone, where most requests come from:

| Ask for a quote | Book an appointment | Rent equipment | The owner's space |
|---|---|---|---|
| ![First step of a quote request](images/devis.webp) | ![Choosing a day and a time slot](images/rendez-vous.webp) | ![Booking two canoes for two days](images/reservation.webp) | ![Home of the owner's space](images/espace-gerant.webp) |

## What visitors can do

- **Ask for a quote** in a few steps, with photos and no account.
- **Book an appointment** among the slots that are really free, get a reminder, move or cancel it themselves.
- **Rent or book** equipment or a trip, with the units left day by day, and pay a deposit or the full price on a payment
  provider's own page.
- **Find their bookings** through a link sent by e-mail, without a password.
- **Check their town**, compare before and after, read prices, guarantees and dated reviews.

![Before and after comparison of a building site](images/avant-apres.webp)

## What the owner can do

- **Handle requests**: call, write, take notes, assign to a colleague.
- **Edit the site**: 25 types of sections, a draft, a preview, then publish. Every version is kept and can be restored.
- **Change the look**: colours, fonts and moods, with a warning when a text becomes hard to read.
- **Follow equipment and calendar**: who has what, day by day.
- **See the audience**, without cookies or a banner.
- **Work as a team**, with four roles.

![Week planning of canoes and kayaks](images/planning.webp)

## What the agency runs

One installation runs every site.

- **Three starting models**: building trades, practice or service, single product.
- **Review stage**: the client reads the site at an address Google does not index, and reports a defect from the page.
- **Going live** is refused while a mandatory piece of information is missing, legal notice included.
- **Content collection** through a private link the client fills in at their own pace.
- **Site archives** can be exported and imported, texts and photos included.

## Found by Google, understood by assistants

Every page is written ahead of time as HTML: it shows quickly and reads without JavaScript. The site produces its own
`sitemap.xml`, structured data, an `llms.txt` file and a Markdown version of its pages for assistants such as ChatGPT.
The client chooses what AI crawlers may read. Each service has a page of its own, with the questions customers really
ask.

## How it is built

```mermaid
flowchart LR
    V(["Visitor"]) --> C["Caddy<br/>https and routing"]
    G(["Owner, agency"]) --> C
    C --> S[("HTML pages<br/>one version per publication")]
    C --> A["Admin application"]
    C --> F["Deno functions<br/>requests, appointments, bookings"]
    F --> D[("PostgreSQL<br/>rules and permissions in SQL")]
    F -->|Publish| P["Publisher<br/>React prerendering"]
    D --> P
    P --> S
    F --> M["Mail server"]
    F -.->|payment page| X["Payment provider"]
```

| Part | Choice | Why |
|---|---|---|
| Public sites | React 19, TypeScript, Vite, prerendered HTML | fast on an average phone, readable by search engines |
| Style | Tailwind CSS 4, themes computed in OKLCH | colours of each client's own, with checked contrast |
| Data | PostgreSQL and Supabase, self-hosted | sensitive rules live in the database, not in the browser |
| Server | Deno functions | a single way in to write, every permission checked again in SQL |
| Payment | page hosted by the provider, client's own merchant account | no card goes through Seuly, and the agency holds no money |
| Booking | installable app (PWA), readable offline | on the road, the network is often missing |
| Translation | LibreTranslate, self-hosted | texts are sent to no one |
| Hosting | Docker and Caddy, on a server in France | no third-party service, except payment |

The server is run with a dedicated command line: install, deploy, republish, back up, restore. A deployment that fails
its checks goes back to the previous version by itself.

## Data and security

- **No cookie, no advertising tracker**, no font or script taken from a third party when a page opens.
- **Clients are kept apart**, checked in the database on every call.
- **Two-factor authentication** for the agency, and an audit log.
- **Personal data**: retention periods, export and erasure are part of the tool.
- **Backups** encrypted every night, with a restore test every month.

## Quality

| Check | On 27 December 2026 |
|---|---|
| Mobile speed (Lighthouse) | 99 or 100 on the seven pages measured on the server, on 26 December 2026 |
| Accessibility | automated checks of the pages and the owner's space, keyboard journeys |
| Unit tests | over 4,200 |
| Database checks | over 2,800 |
| Server function tests | over 400 |
| Scenarios in a real browser | over 200 |

Before a delivery, the whole installation is replayed on a copy of the server: deployment, failure, rollback and restore.

## Where it stands

- **Done**: sites, owner's space, quotes, appointments, bookings, hosting. The first sites are under review.
- **In progress**: the installable booking app.
- **Next**: the first public openings, and payment with real money. So far it has only been tried with a simulated
  payment.

## Author

[Enzo Mattio](https://github.com/enzo-mattio), full-stack and DevOps developer. To talk about it or see a demo, my
contact details are on my profile.

© 2026 Enzo Mattio. All rights reserved on the texts, the images and the Seuly brand.
