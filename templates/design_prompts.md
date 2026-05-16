# {Project Name} — Design Prompts

<!--
FORMAT SPEC for scaffold-spec.
Output is two copy-paste blocks for Claude Design's "design system creation" form.
Skip GitHub link, .fig file, and logo/fonts upload fields.

When generating: READ ./spec/user_flow.md BACK FROM DISK first. Enumerate every
page in Section 2 there. Field 2 §5 has one block per page, same name, same order.

Per-page intent should be self-contained — restate purpose, layout, hierarchy,
state design. Reader of design_prompts.md should not need to alt-tab to
user_flow.md to design a page.

CRITICAL — VALUES ARE PLACEHOLDERS, NOT DEFAULTS:
The concrete values shown in §1 below (specific hex colors, specific typefaces,
specific durations, specific shadow values) are EXAMPLE OUTPUT FOR SHAPE REFERENCE
ONLY. They are wrapped in <!-- EXAMPLE OUTPUT (for shape only) --> ... <!-- /EXAMPLE -->
markers. Do not copy them. Generate values that match THIS project's voice,
mood, and locked palette/typography choices from the loop.

Remove all HTML comments before saving.
-->

> Paste the contents below into Claude Design's design system creation form.
> Two fields to fill. Skip GitHub link, .fig upload, fonts/logos upload.

---

## Field 1 — "Company name and blurb (or name of design system)"

```
{Project Name}: {one-line product description that names the surfaces (web, mobile, kiosk, etc.)}
```

<!--
Derived from project_overview §1 (One-Liner) + the surfaces dimension.
Example: "Sundial: daily-planning web + mobile app for remote knowledge workers
who batch notifications into focused sync windows."
-->

---

## Field 2 — "Any other notes?"

<!--
Paste this entire block. You can also copy a single subsection (especially
§5 per-page blocks) if you want to refine one page later.
-->

### 1. Design system foundations

<!--
Required structure: each subsection below must appear, with concrete values.
The VALUES are project-specific — generate them from the locked voice/mood
and the palette/typography choices the user picked during the loop.

The block enclosed in <!-- EXAMPLE OUTPUT (shape only — do not copy) --> below
shows ONE possible output for a hypothetical warm-editorial brand. Use it to
understand the level of specificity expected. Do not copy its values.
-->

**Visual mood.** {one line distilled from project_overview §8 — describe the felt experience, name a reference if it sharpens}

**Color palette.** {fill in concrete hex values from the locked palette choice}
- Background: `{hex}` {brief descriptor}
- Surface: `{hex}`
- Surface elevated: `{hex}` {with elevation treatment if different}
- Primary text: `{hex}` {high-contrast}
- Secondary text: `{hex}`
- Border / divider: `{hex}`
- Accent (primary): `{hex}` {descriptor — warm? cool? saturated?}
- Accent (hover): `{hex}` {shifted version of primary accent}
- Success / Warning / Error: `{hex}` / `{hex}` / `{hex}` {tuned to harmonize with palette}

**Typography.** {fill in concrete typefaces from the locked typography choice}
- Display: `{typeface}` — {weight range, where used}
- Body: `{typeface}` — {weight pattern}
- Monospace: `{typeface}` — {where used}
- Scale: {size scale in px, base usually 16 — adjust if mood is editorial / brutalist / etc.}
- Body line-height: {ratio}
- Display line-height: {ratio}

**Spacing & grid.** {tune to mood — generous spacing for editorial, tighter for dense data tools}
- Base unit: {px}
- Spacing scale: {sequence}
- Layout containers: {widths}
- Breakpoints: {mobile / tablet / desktop targets}

**Corner treatment.** {match mood — sharp for brutalist/editorial, rounded for playful/friendly}
- Default radius: {px}
- Cards / panels: {px}
- Pills / chips: {full / px}
- Notes on where sharp vs rounded

**Depth & shadow.** {match mood — flat-modern, soft-warm, dramatic-premium, etc.}
- Philosophy: {one sentence on how depth is used}
- Card lift: `{shadow value}`
- Modal: `{shadow value}`

**Motion principles.** {tune to mood — fast/snappy, slow/deliberate, playful/bouncy}
- Duration scale: {micro / default / modal / large entrance values}
- Easing: {primary curve(s) with cubic-bezier values}
- Always animate: {list}
- Never animate: {list}
- Reduced-motion: {behavior}

**Iconography.** {match mood — geometric outlined, hand-drawn, glyph-style, etc.}
- Style: {outlined / filled / duotone / etc.}
- Stroke weight: {px}
- Sizes: {scale}
- Library or directive: {Lucide / Phosphor / Heroicons / custom set / etc.}

<!-- EXAMPLE OUTPUT (shape only — do not copy values, only structure):

**Visual mood.** Editorial minimalism with a single warm accent. Reads like a well-set magazine, not a SaaS dashboard.

**Color palette.**
- Background: `#FAF7F2` (warm off-white)
- Surface: `#FFFFFF`
- Primary text: `#1A1814`
- Secondary text: `#6B6760`
- Border / divider: `#E8E3DA`
- Accent (primary): `#D4623A` (warm terracotta)
- Accent (hover): `#B85530`
- Success / Warning / Error: `#3B7A57` / `#C99A2E` / `#B23A3A`

**Typography.**
- Display: `Fraunces` — weight 500-600, used for h1/h2 and hero copy
- Body: `Inter` — weight 400 body / 500 emphasis
- Monospace: `JetBrains Mono`
- Scale: 12 / 14 / 16 / 18 / 22 / 28 / 36 / 48 / 64
- Body line-height: 1.55
- Display line-height: 1.15

(A "playful kids-edtech" project might instead pick `Quicksand` + `Nunito`, a saturated multi-color accent set, and chunky 16px radii. A "trading terminal" project might pick `IBM Plex Mono` + `IBM Plex Sans`, neutral cool grays with a single saturated green accent, and 2px radii. Adjust EVERY value to match this project's voice.)
/EXAMPLE -->


### 2. Component conventions

**Buttons.**
- Primary: filled, accent color background, white text, 6px radius, 12×16 padding (small) / 16×24 (default) / 20×32 (large)
- Secondary: outlined, accent color border + text, white background
- Ghost: text + hover background tint, no border
- Destructive: red background variant
- Disabled: 40% opacity, no hover, cursor not-allowed

**Inputs.**
- 1px border, default `border-color`, focus state shows 2px accent ring without shifting layout
- Label always above, 14px, 600 weight
- Helper text below, 13px, secondary color
- Error: red border + red helper, no shake animation

**Cards.**
- Surface color, card radius, soft lift shadow
- Internal padding: 24px
- Hover: lift increases slightly, no scale

**Lists & tables.**
- Tables: 12px row padding, divider between rows, header is 13px uppercase tracking 0.04em
- Lists: optional hover background, no zebra stripes

**Navigation.**
- Top nav: 64px height, single row, brand left + actions right
- Side nav (if used): 240px wide, collapses to icons at 48px on narrow breakpoint
- Mobile: bottom tab bar or hamburger; specify per-project

**Modals.**
- Centered, 480px (small) / 640px (default) / 880px (large)
- Backdrop: `rgba(0, 0, 0, 0.4)`, click to dismiss unless destructive
- Always include explicit close (X) and primary CTA
- Animate in: 240ms, fade + 8px translate-y

**Tooltips.**
- Dark background, white text, 12px font, 8px padding
- Delay: 400ms before show

**Toasts.**
- Bottom-right or top-center (specify per-project)
- 4s default duration, 8s for error
- Stack with 8px gap

**Loading states.**
- Skeletons preferred over spinners for content > 200ms expected delay
- Spinners only for buttons mid-submit and tiny inline operations

**Empty states.**
- Illustration or icon + short headline + single CTA
- Never just "No data" — always a verb in the empty state

**Error states.**
- Inline, contextual, with a recovery action
- Never lose user input on error

### 3. Brand voice (UX copy)

**Voice adjectives:** {3-5 from project_overview §8 — e.g., "warm, specific, plainspoken, quietly confident, never cute"}

**Copy patterns:**
- Error tone: {how errors sound — e.g., "blame the system, offer the action, never the user"}
- Empty-state tone: {e.g., "invite to action, no apologies for emptiness"}
- Success tone: {e.g., "acknowledge briefly, get out of the way"}
- Button labels: {pattern — e.g., "verb-first, no 'Click here', no exclamation points"}

**Never sound like:** {anti-examples — phrases, tone, brands}

**Anchor brands (voice reference):** {2-4 brands whose voice we're aiming for}

### 4. Accessibility floor

- **Contrast:** WCAG AA minimum for body text (4.5:1), AAA for display (7:1)
- **Focus visibility:** Always visible, 2px accent ring with 2px offset from element
- **Reduced motion:** Honor `prefers-reduced-motion`, disable all non-essential transitions
- **Keyboard nav:** Every interactive element reachable via Tab, all modals trap focus, Escape closes
- **Touch targets:** 44×44 minimum on mobile
- **Screen reader:** Every icon-only button has `aria-label`, every form input has a label

### 5. Per-page design directives

<!--
ONE BLOCK PER PAGE in user_flow.md Section 2. Same order. Same names.
Self-contained: restate purpose, layout, hierarchy, state design.
Reader should not need user_flow.md to design this page.
-->

#### Landing

**Purpose recap:** {one line from user_flow.md}

**Layout:** {single-column / split / sidebar / canvas / kiosk / etc.}

**Hierarchy:**
- Primary: {what dominates the eye}
- Secondary: {next visual weight}
- Tertiary: {supporting content}

**Density:** {sparse / balanced / dense — and one phrase of why}

**Distinct components:** {one-offs this page needs that aren't in §2 — e.g., "animated hero scroll-snap section", "live demo embed"}

**State design:**
- *signed-out:* {how this looks visually}
- *signed-in:* {how this looks visually — or "auto-redirects, no render"}

**Tone notes:** {anything specific to this page's copy or feel}

**Inspiration anchor (optional):** {"feels like X's Y page, but with Z" — only if the user provided one during the loop}

---

#### Sign up

**Purpose recap:** ...

**Layout:** Single-column, max-width 480px, vertically centered

**Hierarchy:**
- Primary: Email + password fields and the primary CTA
- Secondary: Social auth options if any
- Tertiary: Footer link to sign in

**Density:** Sparse — this is a focus moment, not a marketing page

**Distinct components:** Password strength indicator

**State design:**
- *empty:* clean form, primary CTA disabled
- *typing:* inline validation hints below each field, primary CTA enables when valid
- *submitting:* form disabled, spinner replaces CTA label, prevent double-submit
- *error:* per-field red borders + summary banner above, focus first error
- *success:* fade out + redirect to onboarding

**Tone notes:** Warm, no friction language. Never "Please enter your email" — just "Email".

**Inspiration anchor:** ...

---

<!--
Continue for EVERY page in user_flow.md Section 2.
Same names, same order. Modals get their own block too.
-->
