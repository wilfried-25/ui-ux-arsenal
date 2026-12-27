# UI Generation Prompts

20 copy-ready prompts for generating production UI with an AI model. Each prompt carries its own design constraints — paste, swap the bracketed parts, ship.

**Shared constraints (already baked into every prompt):** dark-first glass aesthetic, one accent gradient (indigo → violet → cyan), Inter/Sora type, 4px spacing grid, 12–20px radius, subtle borders `rgba(255,255,255,.09)`, motion 160–420ms with emphasized easing, responsive to 360px, no lorem ipsum, no stock-photo URLs (CSS/SVG only), WCAG AA contrast.

---

## Landing pages

### 1. SaaS landing, dark glass
> Build a single-file HTML SaaS landing page for [product: an AI meeting-notes tool]. Dark background #07080d with an aurora gradient glow behind the hero. Sticky glass nav, hero with badge pill, 56px Sora headline with gradient span, subcopy, two CTAs (gradient primary, ghost secondary), logo strip as text wordmarks. Then: 6-feature bento grid, how-it-works in 3 steps, pricing with monthly/yearly toggle, FAQ accordion, final CTA card, footer. Scroll-reveal animations via IntersectionObserver. Vanilla CSS/JS only, responsive to 360px, real copy, no lorem ipsum.

### 2. Waitlist / pre-launch page
> Single-file HTML waitlist page for [product]. Centered layout, animated gradient orb behind a glass card, headline, email capture with inline validation and success state swap, avatar stack made of CSS initials, "2,400+ already in line" counter that counts up. Dark, minimal, one accent. Mobile-first.

### 3. Product launch with countdown
> Dark launch page for [product] with live countdown timer to [date], feature teaser cards that blur-lock until launch, email capture, share buttons. Glassmorphism, gradient countdown digits in JetBrains Mono, subtle grid background pattern via CSS.

### 4. Agency / studio landing
> Bold agency landing page, dark editorial style: oversized display type (72px+), marquee of services, selected-work grid with CSS-gradient covers and hover zoom, process timeline, testimonial cards, big footer CTA. Single HTML file, smooth reveal animations, no external images.

### 5. App download landing
> Landing page for a mobile app [name]: phone mockup built purely in CSS showing the app UI, store buttons, feature list with SVG icons, rating stars, screenshot strip (CSS-drawn screens), FAQ. Dark glass, gradient accents, responsive.

## Dashboards & SaaS UI

### 6. Analytics dashboard
> Single-file admin dashboard, dark theme: left sidebar with icon nav and active states, top bar with search and avatar, 4 stat cards with delta chips, SVG line/area chart with gradient fill and hover dots, bar chart, recent-activity table with status badges, pagination. All data hardcoded as realistic sample data. Collapsible sidebar on mobile.

### 7. Settings page
> SaaS settings page UI: two-column layout, section nav (Profile, Billing, Notifications, Security, API keys), form fields with focus rings, toggle switches, danger zone card, save bar that appears on change. Dark glass, accessible labels, keyboard focus visible.

### 8. Kanban board
> Kanban board UI in one HTML file: 4 columns (Backlog, In progress, Review, Done), draggable cards with vanilla JS drag-and-drop, priority tags, assignee initials, add-card inline form, column counts. Dark theme, smooth drag ghost, drop indicator.

### 9. Chat / inbox interface
> Messaging inbox UI: conversation list with unread badges and search, chat pane with bubbles, typing indicator animation, composer with attachment button, online presence dots. Dark, glass panels, responsive (list collapses to overlay on mobile).

### 10. Data table power UI
> Advanced data table: sortable columns, filter chips, search, row selection with bulk-action bar, status badges, avatar cells, pagination, empty state. Dark theme, sticky header, zebra-free clean rows, hover actions.

## Mobile

### 11. Fintech app screens
> Three mobile app screens side by side in one HTML file (360px frames): home with balance card and quick actions, transactions list grouped by date, send-money flow with amount keypad. Dark fintech aesthetic, gradient card, bottom tab bar, realistic numbers.

### 12. Fitness app
> Mobile fitness app UI: activity rings (SVG), weekly bar chart, workout cards with difficulty tags, streak flame counter, bottom navigation. Dark with energetic lime/cyan accent, big numerals.

### 13. Food delivery app
> Food delivery mobile UI: location header, search, category chips, restaurant cards with CSS-gradient food covers, rating and delivery-time badges, cart bar that slides up. Warm dark theme, appetizing accent.

### 14. Onboarding flow
> 4-step mobile onboarding: progress dots, illustration area in pure CSS/SVG, headline + copy per step, next/skip, final step with permission toggles and CTA. Swipe-style slide transitions, dark glass.

## E-commerce

### 15. Product page
> E-commerce product page, dark premium: gallery with CSS-gradient product visual and thumbnails, color/size selectors with selected states, price with strikethrough, quantity stepper, add-to-cart with toast confirmation, accordion details, related products row. Sticky buy bar on mobile.

### 16. Storefront grid
> Storefront homepage: hero banner, category tiles, filter sidebar (price range, checkboxes), product grid with hover quick-add, sort dropdown, sale badges. Dark theme, clean cards, responsive 4→2→1 columns.

### 17. Checkout flow
> 3-step checkout UI: cart summary, shipping form with validation states, payment form with card preview that updates as you type, order summary sidebar, progress indicator. Dark, trustworthy, error messages inline.

### 18. Pricing page that converts
> Pricing page: monthly/yearly toggle with animated prices, 3 tiers with highlighted middle plan (gradient border, "Most popular" badge), feature comparison table, FAQ, money-back guarantee strip, logos. Dark glass, single file.

## Portfolio & content

### 19. Creator portfolio
> Creator portfolio single file: hero with gradient name, role ticker, stats row, project grid with CSS covers and tag filters that actually filter, about section, services cards, testimonials, contact CTA with copy-email button. Dark, editorial, reveal animations.

### 20. Blog / docs reader
> Documentation reader UI: left nav tree with collapsible sections, content column with styled code blocks and copy buttons, right "on this page" rail with scroll-spy, search input, dark theme, readable 17px body text, prev/next footer cards.

---

### Pro tips

- Ask for **one file, no build step** — you can preview instantly and port later.
- Always demand **real copy**; lorem ipsum hides layout problems.
- Specify **360px** as the smallest width; most AI layouts break at small phones.
- Name your tokens (colors, radius, durations) in the prompt — consistency compounds across screens.
- End with: *"Check contrast, focus states, and empty states before finishing."*
