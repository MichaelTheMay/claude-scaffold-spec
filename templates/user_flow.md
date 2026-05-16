# {Project Name} — User Flow

<!--
FORMAT SPEC for scaffold-spec.
Three sections: master flow graph, page hierarchy, per-page descriptions.
Generated BEFORE design_prompts.md so the design prompts can reference pages by name.
Remove all HTML comments before saving.
-->

## Section 1 — Master flow graph

<!--
DECISION RULE (made by the skill BEFORE writing this section):
- If total screen count (including modals) ≤ 30: write ONE master graph.
- If > 30: write a top-level overview graph showing feature areas as boxes,
  then one ## Subgraph: {Area} section per area.

CONVENTIONS:
- Use `graph TD` for top-down (default) or `graph LR` for left-right when wider.
- `([rounded])` for entry points (Start, Sign-in CTA, Deep link, etc.)
- `[rectangle]` for full screens
- `[/parallelogram/]` for modals / overlays
- `{diamond}` for decision/branch nodes
- Solid arrow `-->` = navigation
- Dashed arrow `-.->` = transient (modal open/close, toast)
- Label edges that depend on state: `-->|signed in|`, `-->|first-time user|`
-->

```mermaid
graph TD
  Start([User opens app]) --> AuthCheck{Signed in?}
  AuthCheck -->|No| Landing[Landing]
  AuthCheck -->|Yes| Dashboard[Dashboard]
  ...
```

<!-- If > 30 screens, add subgraph sections like: -->

### Subgraph: Auth

```mermaid
graph TD
  Landing[Landing] --> SignUp[Sign up]
  ...
```

### Subgraph: Core

```mermaid
graph TD
  Dashboard[Dashboard] --> ProjectList[Project list]
  ...
```

## Section 2 — Page hierarchy

<!--
Grouped by feature area, NOT by URL. Each page lists which states from the
fixed vocabulary apply. States in the vocabulary:

  loading / empty / typing / submitting / success / error /
  filtered / disabled / signed-out / signed-in / permission-denied

Only list states that actually apply to that page.

Include modals/overlays as first-class entries (not nested under parent).
Use [Modal] or [Sheet] suffix in the name to mark them.
-->

- **Auth**
  - Landing
    States: signed-out, signed-in (auto-redirect)
  - Sign up
    States: empty, typing, submitting, error, success
  - Sign in
    States: empty, typing, submitting, error
  - Forgot password
    States: empty, submitting, success, error

- **Onboarding**
  - Welcome
  - Profile setup
    States: empty, typing, submitting, success, error

- **Core**
  - Dashboard
    States: loading, empty, populated, error
  - Project list
    States: loading, empty, populated, filtered, error
  - Project detail
    States: loading, populated, error, permission-denied
  - New project [Modal]
    States: empty, typing, submitting, success, error

- **Settings**
  - Account settings
  - Notifications

- **Errors & edge**
  - 404
  - 500
  - Offline
  - Maintenance

## Section 3 — Page descriptions

<!--
One block per page above, in the same order, with the same names.
Every field except "Tone notes" and "Adjacent" is required.
-->

### Landing

**Purpose:** {One sentence — what the user accomplishes here.}

**Entry points:**
- {Where users arrive from. Multiple bullets if needed.}

**Exit points:**
- {Where users can go next. Each bullet names the target page.}

**Content:**
- {Info architecture, NOT visual design. What's on the page.}
- {More bullets.}

**Primary action:** {What the user is most likely doing here.}

**Secondary actions:** {Filter, search, sort, secondary CTAs, etc.}

**States** (only the ones that apply):
- *signed-out:* {what's shown, what changes}
- *signed-in:* {auto-redirect target or different rendering}

**Tone notes:** {Voice/tone considerations specific to this page. Optional.}

**Adjacent pages:** {Cross-references — pages that share components or context.}

---

### Sign up

**Purpose:** ...

**Entry points:**
- ...

**Exit points:**
- ...

**Content:**
- ...

**Primary action:** ...

**Secondary actions:** ...

**States:**
- *empty:* {form, no values}
- *typing:* {validation hints surfacing}
- *submitting:* {disabled form, spinner on CTA}
- *error:* {field-level errors + summary banner}
- *success:* {redirect to onboarding}

**Tone notes:** ...

**Adjacent pages:** Sign in, Forgot password

---

<!-- Continue for every page in Section 2. Same order. Same names. -->
