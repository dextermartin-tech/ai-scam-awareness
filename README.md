# FraudWise Canada

**AI fraud awareness and cybersecurity training for Canadian small businesses**

> **Status:** Educational prototype. The training services described on this site are planned offerings; paid courses are not currently available.

## Project at a glance

- **Live site:** https://ai-scam-awareness.pages.dev
- **Repository:** `dextermartin-tech/ai-scam-awareness`
- **Production branch:** `main`
- **Hosting:** Cloudflare Pages
- **Technology:** Static HTML, CSS and JavaScript; no build step, backend or database
- **Contact:** dextermartin.bookkeeping@gmail.com

## Purpose

FraudWise Canada aims to help Canadian small businesses prepare employees to recognize and respond to AI-enabled fraud. The educational approach emphasizes practical awareness and independent verification procedures rather than expecting staff to detect every convincing impersonation.

Topics include voice cloning, deepfakes, phishing, business email compromise, fraudulent invoices, payment scams and payroll-change requests. The site encourages safe habits such as calling a trusted number already on file, using approved sign-in routes, and following payment and payroll controls.

## Website files

| File | Purpose |
| --- | --- |
| `index.html` | Responsive homepage, What We Do and planned services sections, and five interactive workplace scenarios |
| `contact.html` | Contact page with a `mailto:` link to the public contact email |
| `README.md` | Project context and development notes |

## Current features

- Responsive, mobile-first presentation with navy, white and teal visual styling
- Homepage navigation to What We Do, Our Services, the interactive scenarios and the contact page
- Plain-language overview of AI-enabled fraud risks and practical verification habits
- Six planned training-service cards, clearly labelled as planned offerings
- Five interactive scenarios: CEO voice clone, changed supplier invoice, phishing email, deepfake video call and payroll-change request
- Multiple-choice responses with immediate explanations and a practical prevention tip for every scenario
- Scenario reset and next-scenario controls; the original urgent CEO transfer scenario is retained as the first scenario
- No accounts, payments, user data collection, database or third-party service dependencies
- External links to the Canadian Centre for Cyber Security and Canadian Anti-Fraud Centre

The contact link opens the visitor's email application. The website does not submit or store contact messages.

## Local preview and checks

Open `index.html` directly in a browser, or serve the project root using any static HTTP server. The site has no package installation or build step. Test the homepage and `contact.html` at desktop and narrow mobile widths, and try each answer, reset and next-scenario control.

## Cloudflare Pages

Cloudflare Pages can serve the static files directly from the repository root; no framework preset, build command or output-directory generation is required. The connected `main` branch is the production branch. Review changes on a separate branch before merging. Do not merge or deploy without an explicit decision to do so.

## Future direction

The service cards describe ideas for future training, not available paid products. Potential future work may include structured modules, facilitator materials, checklists and additional practice scenarios. Do not advertise planned features as available, promise that training will prevent all fraud, or add accounts, databases, analytics, payments or forms without reviewing privacy and operational implications.

## Contact

For questions about the prototype or interest in future training, email [dextermartin.bookkeeping@gmail.com](mailto:dextermartin.bookkeeping@gmail.com).
