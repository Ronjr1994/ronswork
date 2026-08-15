# Launch Checklist — Ron's Work V40

## Before uploading

- Run `python3 scripts/build_css.py`.
- Run `python3 scripts/validate_site.py`.
- Confirm `site-config.js` keeps `intakeEndpoint: ""` unless a secure endpoint has been tested.
- Open `index.html`, `privacy.html`, and `404.html` locally.
- Confirm the resume PDF opens.
- Confirm Digna's and Kyrie's public project links open.
- Confirm email, LinkedIn, and Upwork links are correct.

## Publish to GitHub Pages

1. Extract the ZIP.
2. Upload the contents—not the outer folder—to the root of the `ronswork` repository.
3. Keep `.nojekyll` and `index.html` at the repository root.
4. Commit the changes.
5. In GitHub Pages settings, publish from the repository branch and root folder used by the site.
6. After deployment, hard-refresh the page and test the live URL.

## Hero and project checks

- Confirm the center lightning area is transparent and has no panel border, inner frame, bottom bar, or curtain overlay.
- Confirm the bolt's internal division is transparent with no visible seam stroke.
- Confirm no floating dots or particle nodes appear.
- Confirm the strike effect remains outside the bolt silhouette and fades after impact.
- Confirm the lightning bolt and glow remain fully visible during the complete scroll reveal.
- Confirm RON'S and WORK never enter the protected lightning gutter.
- Confirm the RMC preview and case-study action both open the Canva assessment video.
- Confirm reduced-motion mode shows a stable, complete lightning mark.

## Live-device checks

- 1440 px desktop
- 1280 px laptop
- 1024 px compact laptop
- 768 px tablet
- 430 px large phone
- 390 px iPhone / Android
- 360 px small phone
- Landscape phone

## Conversion checks

- Header Start Project opens the guided brief.
- Contact Let’s Work opens the guided brief.
- Safety warning is visible.
- Safety confirmation is required.
- Copy brief works.
- Compose email opens the visitor's email application.
- Local saving is off by default.
- Restore and clear draft controls work.
- Ask Ron routes visitors into the correct service brief.

## Trust checks

- Public builds are labeled.
- Concept studies are labeled.
- No unsupported performance metrics appear.
- Feedback and source screenshots match supplied materials.


## Mobile layout checks

- Hero words and portrait are centered with no overlap.
- The positioning section shows only “Clear systems.” and “Useful digital work.”
- Hamburger changes into a visible X.
- All six navigation destinations fit on common phone heights.
- The desktop navbar and Ask Ron launcher are hidden while the menu is open.
- Contact contains no Built with attribution or AI/design-tool logos.


## V41 release gate
- [x] Verify Precision Strike at desktop and mobile widths.
- [x] Confirm project brief opens from the new hero CTA.
- [x] Confirm toolkit disclosure works with keyboard and touch.
- [x] Confirm RMC Canva links remain unchanged.
## V42 interaction check

- [ ] Confirm the cat jumps onto the R once after the loader.
- [ ] Confirm the cat walks above the wordmark without covering the letters.
- [ ] Confirm the final curled sleeping pose remains above WORK.
- [ ] Confirm reduced-motion mode shows a static sleeping cat.

