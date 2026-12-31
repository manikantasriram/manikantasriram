<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/banner-mobile-light-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/banner-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-light-still.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/banner-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Manikanta Sriram. React and TypeScript frontends, Python and FastAPI backends. Open to work, immediate joiner.">
</picture>

I build web apps from the interface down to the database. I spent three years at Cendyn shipping UI for global hotel brands, and I now design and ship my own products end to end.

**Open to Frontend and Full Stack roles** in Hyderabad or remote, and open to relocation.

[Portfolio](https://manikantasriram.vercel.app) · [LinkedIn](https://www.linkedin.com/in/manekanttasriram/) · [Email](mailto:manikantasriram98@gmail.com)

## Selected work

### [Strider](https://github.com/manikantasriram/strider)

A scrolling window manager for Windows 10 and 11. Your windows sit on one continuous strip, and you move between them from the keyboard.

**The hard part:** arranging other people's apps without modifying them. A Rust engine works out geometry and focus separately from the Win32 calls that move windows, so the layout logic can be tested on its own.

`Rust` `Win32` `Tauri` `React` `TypeScript` · [Try the demo](https://striderwm.vercel.app/#demo) · [Engineering notes](https://striderwm.vercel.app/engineering/)

<a href="https://striderwm.vercel.app"><img src="https://raw.githubusercontent.com/manikantasriram/strider/main/site/public/media/home.webp" width="100%" alt="Strider's Home screen, showing Quick Pair and saved window layouts"></a>

### [NexusFlow](https://github.com/manikantasriram/nexusflow)

A project and document workspace for teams, with roles, a Kanban board and uploads that turn into tasks.

**The hard part:** keeping each organization's data private. Every query is scoped to one organization, and tests prove that an outsider gets a 404 on every read and write. 89 automated tests run in CI, with the API suite on real PostgreSQL and Redis.

`React` `TypeScript` `TanStack Query` `FastAPI` `PostgreSQL` `Redis` · [Live demo](https://nexusflow-manikanta.vercel.app)

### [Hotel Rate & Booking Manager](https://github.com/manikantasriram/hotel-booking-manager)

Rooms, rates and bookings for a small hotel group, with admin and staff roles.

**The hard part:** two people booking the last room at the same moment. The API locks the room type's row, so the second request waits, sees the first booking and gets "sold out" instead of a double booking.

`React` `TypeScript` `TanStack Query` `FastAPI` `PostgreSQL` `Docker` · [Live demo](https://hotel-booking-manager.vercel.app)

<sub>Both live demos have one-click demo accounts. Their APIs sleep when idle, so the first sign-in can take up to a minute.</sub>

## Experience

**Cendyn**, hospitality CRM and marketing · Apr 2023 – Jul 2026

- Delivered 20+ UI and email template projects a month, from requirements to release
- Built a reusable library of React, TypeScript, HTML and SASS components that cut new-template time by an estimated 25%
- Connected 300+ CRM rate and room-type codes to dynamic templates with conditional logic and JSON payloads
- Kept layouts consistent across browsers and email clients, including Outlook

## Stack

| Area | Tools |
|---|---|
| **Frontend** | React, TypeScript, JavaScript, TanStack Query, Tailwind CSS, SASS, HTML email |
| **Backend** | Python, FastAPI, PostgreSQL, Redis, SQLAlchemy |
| **Testing** | Vitest, Jest, Testing Library, Pytest |
| **Delivery** | Docker, GitHub Actions, Azure DevOps, Vercel, Render |
| **Design** | Figma, Adobe XD, WCAG accessibility |
