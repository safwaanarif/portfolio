# Portfolio Build A/B Record

- **Build Date:** December 3, 2026
- **Live Portfolio (Approach A & Approach B Switcher):** https://safwaanarif.github.io/portfolio/
- **Portfolio Repository:** https://github.com/safwaanarif/portfolio
- **All Three Separate Linked Repositories:**
  1. **T-shirt Storefront (*NULLSET*):** https://github.com/safwaanarif/is117-brand-studio
  2. **Shared Group Business (*Exit Fresh* — with `@KonradSikorski5`):** https://github.com/KonradSikorski5/is117-group-business
  3. **Portfolio Site:** https://github.com/safwaanarif/portfolio
- **Chosen Layout:** **Approach A (Project-First Grid)** — displays all three repositories, finished vs. planned status badges, and my specific *Exit Fresh* group contribution side-by-side above the fold so a technical reviewer can verify code within seconds, while Approach B stacks the case studies vertically for linear reading.
- **What I Built & Scope Boundaries:**
  - Built a responsive, accessible HTML/CSS/JS portfolio (`index.html`) featuring a live `aria-pressed` layout switcher between Approach A (3-column grid) and Approach B (stacked flow), direct GitHub profile link (`@safwaanarif`), Career Research link, and an on-page **Technical Baseline & Résumé Snapshot**.
  - Explicitly labeled finished/active work (NULLSET storefront, career research, portfolio build) separately from planned milestones (standalone LinkedIn URL, downloadable PDF résumé, and remaining *Exit Fresh* group features).
  - Kept private career reflection notes strictly out of the public repository and inside Canvas.
- **Check Results (Verified in Both Layouts):**
  1. **Findability Check:** Confirmed both project case studies (*NULLSET* and *Exit Fresh*), my specific group contribution (Version B, scent/refill picker, checkout/order history), my résumé snapshot, and all three repository URLs are visible and clickable in both Approach A and Approach B.
  2. **Link & Media Verification:** Tested every external GitHub/documentation link and internal anchor (`#resume-section`) to confirm zero 404 errors.
  3. **Accessibility & Mobile Check:** Verified `:focus-visible` outlines on header links and layout switcher buttons, and confirmed zero horizontal scrolling at `375px` mobile viewport width.
- **Classmate Peer Review:** Tracked in GitHub Issue #1 (`https://github.com/safwaanarif/portfolio/issues/1`) — requested an uncoached walkthrough to locate both projects, my group contribution, and my résumé across both layouts.
- **AI Help Disclosure:** Gemini assisted with semantic HTML structure, responsive CSS Grid styling, `aria-pressed` toggle JavaScript, and this build record; all content, scope labels, and links were reviewed and verified manually on GitHub Pages.

## Improve

- **Review Date:** December 6, 2026
- **Peer Feedback Issue:** https://github.com/safwaanarif/portfolio/issues/1
- **What Was Found:** Peer reviewer (`@KonradSikorski5`) completed an uncoached walkthrough across Approach A and Approach B:
  - **Passed:** Found both case studies (*NULLSET* and *Exit Fresh*), my specific group build contribution (Version B, scent/refill picker, checkout), the web résumé section, and all three separate repository links with zero broken links or horizontal overflow on mobile.
  - **Friction Points Flagged:** (1) Top hero title said *Linux Systems Administration & Web Infrastructure* instead of stating the exact target job title (*Entry-Level Linux System Administrator*); (2) the *Exit Fresh* card still read as in-progress without the merged Version B live link and inaccurately mentioned SQLite instead of browser `localStorage`; (3) LinkedIn profile link is not yet created and the résumé is a web summary section.
- **Improvements Made & Commit:**
  1. Updated the hero `<h1>` and intro in `index.html` to state **Entry-Level Linux System Administrator** clearly up front.
  2. Updated the *Exit Fresh* case-study card to reflect merged/live status, added the live Version B link (`https://konradsikorski5.github.io/is117-group-business/store/b.html`), and corrected the storage description from SQLite to browser `localStorage` (`Fixes #1`).
  3. Kept the LinkedIn status transparent (no fabricated profile link) while keeping the web résumé summary and all three repository links prominent.
- **Retest Verification:** Reloaded `https://safwaanarif.github.io/portfolio/` on desktop and mobile (`375px`) viewports; confirmed the exact job title appears immediately at the top, the live Exit Fresh Version B link opens cleanly, and all repository links work.
- **AI Help Disclosure:** Gemini assisted with copy edits and documenting this section; all HTML updates and live GitHub Pages checks were verified manually.
