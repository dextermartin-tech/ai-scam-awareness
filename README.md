# FraudWise Canada

**AI fraud awareness and cybersecurity training for Canadian small businesses**

> **Status:** Early-stage educational prototype. **FraudWise Canada is a working name**, not a finalized brand. Full courses and paid services are not yet available.

## Project at a glance

- **Live prototype:** https://ai-scam-awareness.pages.dev
- **GitHub account:** `dextermartin-tech`
- **Repository:** `ai-scam-awareness`
- **Production branch:** `main`
- **Hosting:** Cloudflare Pages, connected to the GitHub repository
- **Current technology:** Static HTML, CSS and JavaScript. No database or backend required.
- **Contact email (temporary):** dextermartin.bookkeeping@gmail.com

## Purpose and audience

FraudWise Canada aims to help employees of Canadian small businesses recognize and respond to AI-enabled scams and related fraud risks. Training should emphasize practical verification procedures, such as independently calling a trusted number and following payment approval controls, rather than relying on the ability to spot a fake voice.

## Current website files

| File | Purpose |
| --- | --- |
| `index.html` | Homepage, training overview and interactive fraud scenario |
| `contact.html` | Contact page with a `mailto:` link to the temporary email address |
| `README.md` | Project context, setup and development notes for future work |

**Important:** Add a visible link to `contact.html` in the homepage navigation so visitors can reach the contact page. The contact page itself includes a link back to `index.html`.

## Features currently implemented

- Responsive homepage designed for desktop and mobile
- Explanation of AI fraud risks and practical verification controls
- One interactive multiple-choice scenario about an urgent transfer request, with feedback and reset
- Overview of proposed training features
- Links to the Canadian Centre for Cyber Security and Canadian Anti-Fraud Centre
- Separate contact page with an email link (no web form or data collection)

The contact page opens the visitor's email application; it does not send or store messages on the website.

## Planned development (not yet available)

1. Finalize the business name and visual identity.
2. Improve navigation, layout, copy and accessibility.
3. Add realistic scenarios involving cloned voices, phishing, business email compromise, fake invoices and banking changes.
4. Develop structured training modules, quizzes, checklists and downloadable resources.
5. Explore employee progress tracking, accounts and completion certificates if needed.
6. Validate customer demand, competitive positioning and pricing before adding payments.

Avoid advertising planned features as though they are already available. Avoid guarantees that training prevents all fraud.

## How to update the live website

1. Download the **latest** repository from GitHub: open `dextermartin-tech/ai-scam-awareness`, choose **Code → Download ZIP**, then extract it.
2. Upload the current files to Microsoft Copilot and describe the requested changes. Ask for complete replacement files while preserving existing working functionality.
3. Review and download the updated files. Keep their filenames and locations consistent.
4. In GitHub, upload or edit the changed files in the **root** of the `ai-scam-awareness` repository. Commit changes to `main`.
5. Cloudflare Pages automatically builds/deploys the new commit if the GitHub integration remains connected and the deployment succeeds.
6. Check the deployment status in Cloudflare Pages and test https://ai-scam-awareness.pages.dev on desktop and phone. Refresh if an older version is cached.

**You normally do not need to manually upload files to Cloudflare.** A failed deployment will not publish the intended changes; inspect the deployment log if needed.

## Guidelines for future Copilot conversations

- Read this README and the latest website files before editing.
- Keep the design professional, clear, mobile-friendly and suitable for Canadian small businesses.
- Preserve the interactive quiz and other working features unless explicitly asked to change them.
- Prefer simple static files and free-tier services while prototyping.
- Clearly distinguish proposed courses from actual products.
- Do not add account systems, databases, analytics or third-party forms without discussing privacy and operational implications.
- Keep contact information accurate and replace the temporary email if a dedicated business address is created.
- Return complete downloadable files, explain what changed, and identify which files to upload to GitHub.

## Starter prompt for a new Copilot conversation

> I'm continuing development of FraudWise Canada, an early-stage Canadian AI fraud awareness training website. The site is deployed on Cloudflare Pages from the `main` branch of GitHub repository `dextermartin-tech/ai-scam-awareness`. I've uploaded the latest `README.md` and website files. Please read them first, preserve existing working features, make the changes I request, and return complete replacement files ready to commit to GitHub.

## Notes

- The repository name and existing `.pages.dev` address can remain `ai-scam-awareness` even while the displayed business name changes.
- The temporary contact email is public on the website, so it may receive spam.
- GitHub commit history can help restore a previous working version if an edit breaks the site.
