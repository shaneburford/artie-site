# hiartie.io

## Design system (standing rule from Shane, 15 Dec 2026)
Every release of this site uses the **Artie design system** artifact
(A68QqW3HgkUvgGMiKGWsKr) and no other design system.
- Before each release, read its latest version, including project/Web.md, and check the site against it.
- Tokens live by hand in style.css and must match the design system's tokens.json. Don't generate tokens.css.
- The focus ring uses the surface's own text colour: ink on page/sand, on-navy on the navy band.
- Change px radii to rem when you next touch them.

## Publishing
- Work on the session branch. Push to main (GitHub Pages) only after Shane says publish, each time.

## Meal Pad roles release (21 Dec 2026, handed over by the Meal Pad PM session)
Live on main since 3f6d215:
- Privacy policy updated (roles, QR joining, 180-day usage records).
- Fill my week copy removed from the page.
- /mealpad/join/ download page added.
- 404.html redirects /mealpad/join/{code} to /mealpad/join/, so the code never stays in the URL or reaches analytics. Keep this.

Parked until the store release:
- Put real App Store / Google Play links on mealpad/join/ (now "coming soon"). At the same time, remove the "Testing Meal Pad? ..." line under the lede (added 6a4b8c6).
- Meal Pad Terms page. It needs a lawyer, so don't draft one as final.
- Re-render the Meal Pad screenshots once the roles/V6 build ships. The daily design check, trig_01DwVBS7vKCertJ3e9ojxgJX, is waiting on this.
