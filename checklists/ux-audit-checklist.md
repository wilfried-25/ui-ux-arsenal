# UX Audit Checklist

The practical pass we run before any interface ships. Work top to bottom; fix blockers (⛔) before polish. Score each section: pass / fix / blocker.

## 1. First impression (5 seconds)
- [ ] A stranger can say what this product does after 5 seconds
- [ ] One primary action is visually obvious; everything else is quieter
- [ ] Headline is a benefit, not a feature list or a slogan with no meaning
- [ ] No competing popups, banners, or cookie walls above the fold

## 2. Visual hierarchy & layout
- [ ] Type scale is consistent (≤ 6 sizes on the page), weights do the talking
- [ ] Spacing follows one grid (4px or 8px); nothing is "eyeballed"
- [ ] Alignment is ruthless: edges line up across sections
- [ ] Whitespace separates groups; borders are the last resort, not the first
- [ ] Color means something: accent = action, red = danger, green = success

## 3. Typography
- [ ] Body text ≥ 16px on mobile, line-height 1.5–1.7
- [ ] Line length 45–75 characters for reading columns
- [ ] Contrast ≥ 4.5:1 body, ≥ 3:1 large text (WCAG AA) ⛔
- [ ] No justified text, no all-caps paragraphs, no italic body copy

## 4. Navigation & wayfinding
- [ ] Current location is always visible (active nav state, breadcrumbs)
- [ ] Logo goes home; back button behaves; deep links work
- [ ] Mobile nav is reachable with one thumb, targets ≥ 44×44px ⛔
- [ ] Search exists if content > ~30 items, and empty results help, not dead-end

## 5. Forms
- [ ] Every field has a visible label (placeholder is not a label) ⛔
- [ ] Right keyboard on mobile (`type=email`, `inputmode=numeric`, etc.)
- [ ] Errors are inline, specific, and say how to fix ("Use at least 8 characters")
- [ ] Validation on blur/submit, not while typing the first character
- [ ] Password fields have show/hide; paste is never blocked ⛔
- [ ] Submit shows progress and can't be double-submitted

## 6. Feedback & states
- [ ] Every action answers: loading → success or error, within 100ms perceived
- [ ] Empty states explain what goes here and offer the first action
- [ ] Skeleton or spinner for anything over ~400ms; never a frozen screen
- [ ] Destructive actions confirm, or better: offer undo
- [ ] Toasts don't cover the thing the user just tapped

## 7. Motion
- [ ] Animations 160–420ms, easing feels physical, nothing bounces without reason
- [ ] Motion explains change (where did this panel come from?) — not decoration
- [ ] `prefers-reduced-motion` is respected ⛔
- [ ] No layout shift from late-loading fonts, images, or injected banners (CLS)

## 8. Mobile & responsive
- [ ] Tested at 360px wide — no horizontal scroll, no clipped text ⛔
- [ ] Tap targets ≥ 44px with ≥ 8px between them
- [ ] Tables scroll or transform; they never squeeze into unreadability
- [ ] Sticky bars don't cover content or the keyboard

## 9. Accessibility
- [ ] Full keyboard path: tab order logical, focus ring visible ⛔
- [ ] Images have alt text; decorative ones are hidden from AT
- [ ] Color is never the only signal (add icon/text to status)
- [ ] Headings are a real outline (one h1, no skipped levels)
- [ ] Modals trap focus and close on Esc; returning focus to the trigger

## 10. Performance feel
- [ ] First paint under ~2s on mid-range Android / 4G
- [ ] Images sized to their slot, modern formats, lazy below the fold
- [ ] No webfont blocking text (swap + fallback metrics)
- [ ] Interactions respond in < 100ms even if the network is slow (optimistic UI)

## 11. Trust & conversion
- [ ] Pricing is findable in one click and states what's included
- [ ] Social proof is specific (names, numbers, logos) — not "loved by thousands"
- [ ] Cancellation/refund terms are as easy to find as the buy button
- [ ] No dark patterns: no confirm-shaming, no pre-ticked boxes, no fake countdowns ⛔

## 12. Content
- [ ] Copy is scannable: short paragraphs, descriptive links ("See pricing", not "click here")
- [ ] Numbers are real and current; no placeholder stats shipped
- [ ] Error/404 pages keep the nav and offer a way forward
- [ ] Dates, currencies, and units match the audience's locale

---

**Scoring:** count blockers first — zero blockers is the ship gate. Then fix the section with the most "fix" marks; it's usually forms or mobile. Re-audit after changes, on a real phone, with one thumb, in bright light.
