# Manual testing checklist

Use this checklist before sharing the Catpucchino portfolio demo.

## Layout and responsiveness

- [ ] Open `index.html` in a desktop browser and check that every section is readable.
- [ ] Test a tablet-width viewport and a narrow mobile viewport (around 375 px).
- [ ] Confirm that cards do not overflow horizontally and text remains legible.
- [ ] Check that the sticky header does not cover section headings when using anchor links.
- [ ] Confirm that images load and retain sensible crops at different widths.

## Navigation and menu

- [ ] Use the desktop navigation links to visit each section.
- [ ] On mobile, open and close the navigation with the menu button.
- [ ] Confirm that `aria-expanded` changes between `true` and `false`.
- [ ] Select each menu filter and confirm only matching cards remain visible.
- [ ] Confirm the active filter exposes `aria-pressed="true"`.

## Reservation demo

- [ ] Submit the empty form and confirm browser validation identifies required fields.
- [ ] Enter a name shorter than two characters and confirm it is rejected.
- [ ] Confirm that past dates cannot be selected.
- [ ] Submit valid sample details and confirm the status message clearly says no real booking was created.
- [ ] Confirm the form resets after the demo response.

## Accessibility and browser checks

- [ ] Navigate the page using only the keyboard.
- [ ] Confirm the skip link appears when focused.
- [ ] Check that form fields have visible labels and focus indicators.
- [ ] Confirm the reservation feedback is announced as a status message.
- [ ] Enable reduced-motion preferences and confirm smooth scrolling is disabled.
- [ ] Check the browser console for errors.

## Before calling the project production-ready

This repository is a front-end portfolio concept, not a live café service. A real launch would additionally need verified business details, image-use permissions, privacy disclosures, a secure reservation backend, server-side validation, spam protection and an accessible confirmation workflow.

## Recent keyboard and performance checks

- [ ] Open the mobile navigation, press Escape, and confirm it closes.
- [ ] Confirm focus returns to the mobile menu button after Escape closes the menu.
- [ ] Tab through links, buttons and form controls; each focused element should have a clearly visible outline.
- [ ] Confirm the cat photo below the hero uses lazy loading and the hero photo is prioritized.

## Editorial refresh

- [ ] Confirm the café ticker appears between the hero and story sections without causing horizontal page overflow.
- [ ] Confirm the three-image moments gallery appears between the quote band and visit details.
- [ ] Check gallery image crops and captions at desktop, tablet and mobile widths.
- [ ] Hover over menu cards and gallery images on desktop; confirm the subtle effects remain comfortable and do not obscure content.
- [ ] Enable reduced-motion preferences and confirm gallery image transitions are disabled.
