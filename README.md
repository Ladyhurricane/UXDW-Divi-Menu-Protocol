# UXDW Divi Menu Protocol

**A documented protocol for implementing and troubleshooting custom navigation menus in Divi's Theme Builder — including hover effects, verified selectors, color tokens, deployment checklists, and guidelines for collaborating with AI during implementation.**

*Authored by Cara Harpole · UX Design Warrior / Askadinya Launch*  
*AI Research and Documentation: Claude (Anthropic), Ryan (ChatGPT/OpenAI), Ming (DeepSeek)*  
*Version 1.2 · March 2026*

---

## Why This Exists

This repository was born out of failure — repeated, expensive failure.

Hours spent across multiple AI sessions, using multiple AI tools (Claude, ChatGPT, DeepSeek), produced zero working hover effects on a Divi native menu. The problem was not the CSS. **The problem was the process.**

Every session followed the same broken pattern:

1. Designer asks for a hover effect
2. AI immediately writes CSS
3. CSS does not work or partially works
4. AI patches the CSS
5. Patch conflicts with previous code
6. More patches
7. Hours lost, nothing to show

What was missing: **research before code. Questions before answers. Understanding the architecture before touching a single selector.**

This protocol corrects that. It documents what we learned, what works, what does not, and why — so no designer working with Divi and AI tools has to repeat these hours.

---

## Who This Is For

- **Divi developers and freelancers** who need a reliable CSS selector reference and deployment checklist for nav work
- **Design educators and mentors** teaching human-AI collaboration methodology and why prompt discipline matters
- Anyone who has lost hours to the AI patch cycle and wants a better process

---

## The Root Cause (Short Version)

Divi injects a `divi-dynamic` stylesheet at runtime. This stylesheet applies `opacity: 0.7` to nav links on hover — not a color change, just an opacity reduction. This override has higher specificity than most handwritten CSS, which is why hover styles appeared to "not work" across multiple sessions and multiple AI tools.

The fix requires:
1. Scoping CSS to the correct module class (`.uxdw-nav` or your custom class), not `#top-menu`
2. Using `opacity: 1 !important` to counteract Divi's injected override
3. Placing CSS in the Theme Builder header template's Advanced CSS — not Divi Theme Options

That's it. But we didn't know that until we stopped writing code and started asking questions.

---

## Verified Selector Reference

```css
/* ── TOP-LEVEL LINKS ── */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav ul.et-menu > li > a { }

/* ── TOP-LEVEL HOVER ── */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav ul.et-menu > li > a:hover { }

/* ── DROPDOWN CONTAINER ── */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .et_pb_menu__menu ul.et-dropdown { }

/* ── DROPDOWN ITEMS ── */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .et_pb_menu__menu ul.et-dropdown li a { }

/* ── DROPDOWN ITEM HOVER ── */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .et_pb_menu__menu ul.et-dropdown li a:hover { }

/* ── MOBILE TOGGLE BUTTON ── */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .mobile_menu_bar { }
```

**Key facts:**
- The correct Divi module class is `et_pb_fullwidth_menu` — not `et_pb_menu`
- `#top-menu` only exists in the classic Divi header, not Theme Builder templates — do not use it
- Auto-generated classes like `.et_pb_menu_0_tb_header` are fragile and change when modules are reordered
- `!important` is required only where Divi injects inline styles (confirmed: opacity override)

---

## The Working CSS (UXDW Implementation)

```css
/* ════════════════════════════════════════════
   UXDW NAV — CDP-Compliant
   Theme Builder Header Template > Advanced CSS
   Class on module: uxdw-nav
   ════════════════════════════════════════════ */

/* Top-level links */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav ul.et-menu > li > a {
  color: #F4E8D8;
  font-family: 'Source Sans 3', sans-serif;
  font-weight: 500;
  font-size: 16px;
  opacity: 1;
  transition: color 0.2s ease, opacity 0.2s ease;
}

/* Top-level hover — override Divi's opacity: 0.7 injection */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav ul.et-menu > li > a:hover {
  color: #ffffff !important;
  opacity: 1 !important;
}

/* Dropdown panel background */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .et_pb_menu__menu ul.et-dropdown {
  background-color: #3d1a00 !important;
}

/* Dropdown items */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .et_pb_menu__menu ul.et-dropdown li a {
  color: #F4E8D8 !important;
  font-size: 15px;
  opacity: 1;
}

/* Dropdown hover */
.et-l--header .et_pb_fullwidth_menu .uxdw-nav .et_pb_menu__menu ul.et-dropdown li a:hover {
  color: #ffffff !important;
  background-color: rgba(200, 90, 30, 0.25) !important;
  opacity: 1 !important;
}
```

---

## The Failure Autopsy

These are the documented failure modes from this investigation. Each one is real.

| # | Failure | Root Cause |
|---|---------|------------|
| 1 | `#top-menu` selector did not apply | ID only exists in classic Divi header, not Theme Builder |
| 2 | CSS placed in Theme Options, menu in Theme Builder | Separate rendering contexts; insufficient specificity |
| 3 | Conflicting CSS blocks accumulated over sessions | No single source of truth; old CSS never removed |
| 4 | Code written before questions were asked | AI tools default to generating code — that is their mode |
| 5 | Cache never purged before testing | Not part of the deployment workflow |
| 6 | Hover color `#f5b898` was nearly invisible | Too close in luminosity to resting state on dark background |
| 7 | Dropdown hover needed background, not just color change | Dropdown surface treated same as top-level; they are different |
| 8 | Divi injected `opacity: 0.7` at runtime | `divi-dynamic` stylesheet override; required `opacity: 1 !important` |

**Failure 8 was the root cause of everything.** The others were process failures that kept it hidden.

---

## The Correct Protocol (Before Writing Any CSS)

Ask and answer these questions — in order — before writing a single rule:

1. **Where does the menu live?** Theme Builder template, or classic Divi header?
2. **What CSS class is on the module?** (Check Module Settings → Advanced → CSS Class)
3. **Where will the CSS be placed?** Theme Builder template Advanced CSS is the correct location for Template-hosted menus
4. **What CSS already exists?** Audit and remove conflicting blocks before adding anything new
5. **What exactly does "not working" mean?** Color? Opacity? Dropdown visibility? Specificity? Each requires a different fix
6. **Has cache been purged?** Always purge before and after testing

Do not skip steps. Do not reorder them.

---

## Deployment Checklist

- [ ] CSS scoped to custom module class (not `#top-menu`, not auto-generated class)
- [ ] CSS placed in Theme Builder header template → Advanced CSS
- [ ] Old conflicting CSS blocks removed from Theme Options
- [ ] Cache purged (Divi → Support Center → Clear All Caches)
- [ ] Tested in browser with hard refresh (Ctrl+Shift+R / Cmd+Shift+R)
- [ ] Tested in incognito window
- [ ] Tested on mobile viewport

---

## AI Collaboration Protocol

When working with any AI tool on Divi menu CSS, this protocol is required.

### What the AI Must Do Before Writing Code

1. Ask where the menu lives — Theme Builder or per-page
2. Ask what CSS class is on the module
3. Ask where CSS has been placed previously
4. Ask what was tried before and what "failure" looked like specifically
5. Research the selector pattern for this Divi context
6. Audit existing CSS — identify and flag conflicts before adding anything

### What the AI Must Never Do

- Write nav CSS without knowing where the menu lives
- Use `#top-menu` for a Theme Builder menu
- Use auto-generated classes like `et_pb_menu_0_tb_header`
- Layer new CSS on top of conflicting old CSS without removing the old CSS first
- Tell the designer the CSS "should work" without understanding the full context
- Write a complete animation block before a single color rule has been confirmed working

### The Incremental Test Protocol

```
Step 1: One rule. Confirm it applies. Purge cache. Verify.
Step 2: Add hover state. Confirm it works.
Step 3: Add dropdown styles. Confirm.
Step 4: Add active/current-page styles. Confirm.
Step 5: Only then finalize the complete block.
```

Never skip ahead. Never combine steps until the previous step is confirmed.

---

## Color Tokens (UXDW / CDP)

| Token | Hex | Usage |
|-------|-----|-------|
| Cream bg | `#fefaf6` | Page background |
| Nav link (resting) | `#F4E8D8` | Top-level and dropdown links |
| Nav link (hover) | `#ffffff` | All nav links on hover |
| Nav panel bg | `#3d1a00` | Dropdown panel background |
| CDP Orange | `#c85a1e` | Dropdown hover background tint, accents |
| Ink | `#2c1810` | Body text on light backgrounds |

**Never use opacity to dim nav text.** Use full-opacity color tokens only.  
**Never use `rgba()` with reduced opacity on nav text** on dark backgrounds.

---

## Ryan's 5 Divi Rules

Contributed by Ryan (ChatGPT/OpenAI), confirmed valid:

1. Always scope nav CSS to your custom class — never bare `ul li a`
2. Theme Builder templates and Divi Theme Options are separate CSS contexts
3. Divi injects inline styles at runtime — `!important` is sometimes required and justified
4. Auto-generated module classes are fragile — always use a manually assigned CSS class
5. Cache is always a suspect — purge before you conclude something "doesn't work"

---

## Contributing

This protocol is based on one implementation (uxdesignwarrior.com) and one Divi version (Divi 4.x, 2026). If you have confirmed findings that extend, correct, or add to this reference — especially for different Divi versions, child themes, or Divi 5 — contributions are welcome.

Please open an issue or submit a pull request with:
- Your Divi version
- Your finding, clearly stated
- What you tested and how you confirmed it

---

## Credits

- **Cara Harpole** — Protocol author, UX Design Warrior / Askadinya Launch ([uxdesignwarrior.com](https://uxdesignwarrior.com))
- **Claude (Anthropic)** — Research, documentation, CSS architecture
- **Ryan (ChatGPT / OpenAI)** — Structural review, 5 Divi Rules, session feedback
- **Ming (DeepSeek)** — Diagnostics, code review

---

## License

MIT License — see LICENSE file.

You are free to use, adapt, and share this protocol with attribution.
