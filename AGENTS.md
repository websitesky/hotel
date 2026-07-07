# Repository Guidelines

## Українська коротка версія

Це прототип сайту для вигаданого люксового готелю в Каннах під назвою `Maison Solara Cannes`. Сайт зроблений просто: `index.html`, `styles.css`, `script.js` і папка `assets/` з картинками. Його можна відкрити напряму в браузері через файл `index.html`.

Мета дизайну: світлий, сонячний, повітряний, елегантний сайт у стилі Лазурного узбережжя. Важливо уникати шаблонного вигляду. Сайт має виглядати як справжній дорогий готель: море, тераси, світлі номери, басейн, ресторан, spa/wellness, бронювання і контакт.

Якщо хтось продовжує роботу, нехай зберігає просту структуру HTML/CSS/JS, не додає складні інструменти без потреби, перевіряє сайт на комп’ютері й телефоні, а також зберігає плавні scroll-анімації без перевантаження.

## Project Structure & Module Organization

This project is a luxury hotel website prototype for a fictional hotel in Cannes. Use the working name `Maison Solara Cannes` unless the user chooses another name. Start with plain HTML, CSS, and JavaScript unless the user explicitly asks to switch to a framework or build tool.

Recommended structure:

- `index.html` for the main page.
- `styles.css` or `css/` for styling.
- `script.js` or `js/` for small interactive behavior.
- `assets/` for hotel photos, icons, fonts, and other media.
- `docs/` for notes, copy drafts, or design references.

Keep the first version simple and easy to open directly in a browser.

## Build, Test, and Development Commands

There is currently no package manager setup. For now, open `index.html` directly in a browser to preview the site.

If tooling is added later, document the exact commands here, for example:

- `npm run dev` to start a local development server.
- `npm test` to run automated tests.
- `npm run build` to create production files.

Do not introduce npm, frameworks, or build steps unless they clearly improve the website or the user requests them.

## Coding Style & Naming Conventions

Use readable, maintainable HTML, CSS, and JavaScript. Prefer 2-space indentation for new files. Use semantic HTML elements such as `header`, `main`, `section`, `nav`, and `footer`.

Use lowercase kebab-case for filenames and CSS classes, for example `room-card`, `booking-form`, and `hero-image`. Keep JavaScript small and focused; avoid complex abstractions while the site is static.

## Site Structure & Content Direction

Model the page structure on high-end Cannes hotel websites: a strong visual home page, rooms and suites, dining, beach or pool, spa or wellness, Cannes experiences, events or weddings, gallery, offers, and contact or booking.

For the first version, prefer a polished single-page website with anchored sections instead of many separate pages. Keep booking and contact actions visible and easy to find.

## Design & Visual Direction

The site should feel like a real hotel website, not a generic template. Make design choices based on the hotel’s location, audience, atmosphere, price level, and visual references supplied by the user.

The desired mood is sunny, luxurious, bright, airy, and optimistic, inspired by Cannes and the Côte d’Azur. Favor spacious layouts, refined typography, warm sunlight, Mediterranean blues, soft whites, pale stone, glass, sea views, terraces, and elegant hospitality details.

Generate custom images or videos when useful. Visual assets should show recognizable hotel experiences: exterior, lobby, suite, pool, private beach, restaurant terrace, spa, and Cannes lifestyle moments. Avoid vague stock-like imagery, dark generic luxury, and filler marketing copy.

Use scroll animations to add motion and depth. Keep them tasteful: fade-ins, gentle parallax, image reveals, sticky moments, and smooth section transitions. Respect usability and avoid motion that hides important content or makes reading difficult.

## Testing Guidelines

No automated test framework is configured yet. Manually verify pages in a browser after changes.

Check at minimum:

- Desktop and mobile layout.
- Navigation links and buttons.
- Contact or booking form behavior, if present.
- Image loading and readable text contrast.

If automated tests are introduced later, place them in `tests/` and document the command here.

## Commit & Pull Request Guidelines

This directory currently has no Git history, so no existing commit convention can be inferred. Use short, imperative commit messages such as `Add hotel homepage` or `Refine room gallery`.

Pull requests should include a concise summary, visual screenshots for UI changes, notes about manual testing, and any open design questions.

## Agent-Specific Instructions

Agents may make creative design decisions because the user does not yet have a complete visual concept. Before large visual changes, infer direction from the latest user preferences and preserve existing work.

Keep the implementation lightweight, static-first, and easy for a beginner to understand. When adding new tools, dependencies, or a framework, explain why and update this guide.
