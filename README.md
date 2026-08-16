# Ally Said

Emergency medicine resident at Muhimbili National Hospital. Founder & CTO of **LUNO Mwanajando Technologies**, a verified rent-to-own ledger for bodaboda and bajaji fleets in Tanzania.

I own a fleet myself — LUNO was built from lived experience, not a market study.

---

[App Store](https://apps.apple.com/app/luno-mwanajando/id6782275114) · [Google Play](https://play.google.com/store/apps/details?id=com.lunomj.driver) · [Product site](https://lunomj.com)

<!-- Optional: add a GIF or screenshot here -->
<!-- ![demo](./assets/demo.gif) -->

## Table of contents
- [About LUNO](#about-luno)
- [Shipped](#shipped)
- [How it works](#how-it-works)
- [Built with](#built-with)
- [Architecture & infra](#architecture--infra)
- [Writing & background](#writing--background)
- [Books](#books)
- [Get in touch](#get-in-touch)
- [Contributing](#contributing)
- [License](#license)

---

## About LUNO
LUNO Mwanajando is a digital rent‑to‑own ledger used by fleet owners and drivers to track daily payments toward vehicle ownership. It replaces paper notebooks and memory with a shared, date‑stamped ledger so drivers and owners always agree on balances and history.

Currently used across 11 regions in Tanzania.

## Shipped
| Item | Notes |
|---|---|
| **LUNO Mwanajando — iOS** | Fleet-owner app, live on the App Store · [Download](https://apps.apple.com/app/luno-mwanajando/id6782275114) |
| **LUNO Mwanajando — Android** | Driver app, live on Google Play · [Download](https://play.google.com/store/apps/details?id=com.lunomj.driver) |
| **lunomj.com** | Product site, calculator, and documentation · [Visit](https://lunomj.com) |
| **EMD Survival** | Offline-first shift & wellbeing dashboard for the Muhimbili Emergency Medicine Department · [Visit](https://emd-survival.netlify.app) |
| **Resident Life OS** | Wellness & financial tracking for medical residents · [Visit](https://app.resident.health) |

## How it works
- Fleet owner registers vehicles and drivers in the system.
- Drivers make daily payments; each payment is recorded with a date and amount.
- Both parties can view the ledger: remaining balance, payment history, and ownership progress.
- The shared ledger reduces disputes and the need for memory or single-point paper records.

## Built with
- Mobile: Kotlin, Jetpack Compose, Clean Architecture, Hilt, Room  
- Backend & web: Python, Next.js, Supabase, PostgreSQL  
- Infrastructure: Google Cloud, Vertex AI, GitHub Actions

## Architecture & infra (brief)
- Mobile apps communicate with Supabase (Postgres) APIs for auth and ledger operations.
- Background jobs and analytics run on Google Cloud / Vertex AI for reconciliation and insights.
- CI/CD via GitHub Actions; production backups and DB migrations included in infrastructure workflows.

## Writing & background
I write under the pen name **Dr Robert T. Zholanga** and am currently drafting five books about building software from inside a hospital in Dar es Salaam.

## Books
1. From Fire to Finance — Robert T. Zholanga (author of LUNO Mwanajando: The Scientist Without Lab)
2. The Doctor Who Shipped — Robert T. Zholanga (author of LUNO Mwanajando: The Scientist Without Lab)
3. The Democracy of Death — Robert T. Zholanga (author of LUNO Mwanajando: The Scientist Without Lab)
4. A Sad Story of Being a Doctor in Africa — Robert T. Zholanga (author of LUNO Mwanajando: The Scientist Without Lab)
5. LUNO Mwanajando — The Story of a Scientist Without Lab — Robert T. Zholanga

📍 Dar es Salaam, Tanzania

## Get in touch
- Primary email: ally@lunomj.com
- Alternate email: ednbntm60@gmail.com
- X (Twitter): https://twitter.com/SaidAlibn
- LinkedIn: https://www.linkedin.com/in/dr-ally-said-tz
- GitHub: https://github.com/DrAlly05

## Contributing
Thank you for wanting to contribute. To keep collaboration smooth and fast, please follow these guidelines:

1. Issues
   - Before opening a new issue, search existing issues to avoid duplicates.
   - Use clear titles and include steps to reproduce, expected vs actual behavior, and environment (app version, Android/iOS version or web).

2. Branches
   - Create a branch from `main` named with the pattern: `type/short-description`, e.g. `fix/login-crash` or `feat/export-ledger`.

3. Development workflow
   - Fork the repository and work on a topic branch.
   - Run tests locally and include or update tests for any bug fixes or features.
   - Keep changes focused and limited to a single concern per PR.

4. Pull requests
   - Open a PR against `main` with a descriptive title and a summary of changes.
   - Include screenshots or recordings for UI changes and link to any relevant issue.
   - Add the label that best describes your PR: `bug`, `enhancement`, `docs`, etc.

5. Code style & testing
   - Follow existing project linting rules. For Android Kotlin, follow Kotlin coding conventions; for Swift, follow Swift API design guidelines.
   - Include unit/integration tests where applicable and ensure CI (GitHub Actions) passes before merging.

6. Review process
   - Collaborator reviews aim for timely feedback. Maintain a constructive tone and explain trade-offs when suggesting changes.

If you're unsure where to start, look for issues labeled `good first issue` or `documentation`.

## License
This project is licensed under the MIT License — see the included LICENSE file for details.
