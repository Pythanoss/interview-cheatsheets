# 🎨 Cheatsheet Build Guide

> The reusable recipe for every cheatsheet in this repo.
> Instead of re-typing a giant prompt, just say:
>
> **"Create a cheatsheet for `<TOPIC>` following CHEATSHEET_GUIDE.md"**

---

## 🎯 Purpose

This repo is a **daily revision folder** for interview prep. Each topic gets one
self-contained HTML page you can open, skim, and be interview-ready in minutes.

The reader is a **visual learner**. Walls of text fail. Diagrams, colors, emojis,
and analogies win.

---

## 📁 File Layout

```
interview/
├── README.md               # index of all topics + status
├── CHEATSHEET_GUIDE.md     # this file
├── docker/docker.html
├── kubernetes/kubernetes.html
├── linux/linux.html
└── <topic>/<topic>.html
```

One folder per topic. One HTML file per topic. No shared assets — each page stands alone.

---

## 📋 Content Rules

### 1. Exhaustive, not selective
Cover **everything** in the topic — basics through internals. If a command,
flag, or concept could show up in an interview, it goes in. Err toward too much.

### 2. Layered difficulty
Every section and every question carries a badge:

| Badge | Level | Who |
|-------|-------|-----|
| 🟢 | Beginner | 0-2 yrs — fundamentals, daily commands |
| 🟡 | Intermediate | 2-5 yrs — patterns, config, debugging |
| 🔴 | Advanced | 5+ yrs — internals, security, architecture |

This lets the reader skip what they know and drill what they don't.

### 3. Every concept gets an analogy
Hard concept → real-world comparison in a colored callout box.
Examples: layers = transparent sheets stacked; namespaces = separate apartments
in one building; volumes = external hard drive.

Analogy emojis: 🏠 house · 📦 shipping · 🍕 restaurant · 🚗 car · 📚 library · 🏭 factory

### 4. Every command gets context
Never a bare command. Always:

```
<command>          ← the actual command
# what it does     ← one-line plain-English explanation
# real example     ← concrete, runnable, with real values (not foo/bar)
# expected output  ← what you'll actually see (when useful)
```

### 5. Commands grouped by task, not alphabetically
People think "how do I clean up disk?", not "what starts with p?".

### 6. Traps and gotchas are first-class
Every topic has a ⚠️ **Gotcha** callout wherever behavior surprises people, plus a
dedicated troubleshooting section formatted as **Symptom → Cause → Fix**.

### 7. Interview Q&A section
- **100+ questions minimum** for a big topic
- Click-to-reveal answers (question visible, answer hidden until clicked)
- Grouped by difficulty 🟢 🟡 🔴
- Tagged by type: `Concept` · `Command` · `Scenario` · `Trap`
- Include scenario/system-design questions, not just definitions
- Include a **rapid-fire** block — 30-second answers

### 8. Printable quick reference
Final section: dense command table, styled with `@media print` to fit on
one or two sheets of paper.

---

## 🎨 Design Rules

### Palette
Dark base, neon accents. Each topic picks its **own brand accent** but keeps the
same structure so all pages feel like one family.

```css
--bg:        #0d1117;   /* page background          */
--bg-soft:   #161b22;   /* card background          */
--bg-card:   #1c2128;   /* raised card              */
--border:    #30363d;   /* borders                  */
--text:      #e6edf3;   /* body text                */
--text-dim:  #8b949e;   /* muted text               */
--accent:    <topic>;   /* Docker #2496ED, K8s #326CE5, Linux #FCC624 ... */
--green:     #3fb950;   /* beginner / success       */
--yellow:    #d29922;   /* intermediate / warning   */
--red:       #f85149;   /* advanced / danger        */
--purple:    #a371f7;   /* interview favourite      */
--cyan:      #39d0d8;   /* tips                     */
```

### Required interactive features
| Feature | Why |
|---------|-----|
| 📋 Copy button on every code block | Daily revision — grab and run |
| 🔍 Live search filter | Pages are long; find things instantly |
| 🌓 Dark/light toggle | Reading comfort |
| 📌 Sticky sidebar nav + scroll-spy | Always know where you are |
| 📊 Reading progress bar | Sense of completion |
| 👆 Click-to-reveal Q&A | Active recall beats passive reading |
| ⬆️ Back-to-top button | Long page ergonomics |

### Required visuals
- **Animated inline SVG diagrams** — hand-written, CSS `@keyframes`, no libraries.
  At least one per major concept area.
- **Emoji section icons** — every heading leads with an emoji.
- **Callout cards**:
  - 💡 **Tip** (cyan) — pro move
  - ⚠️ **Gotcha** (yellow/red) — surprising behavior
  - 🎯 **Interview Favourite** (purple) — asked constantly
  - 🧪 **Try It** (green) — hands-on exercise
  - 🧠 **Analogy** (accent) — real-world comparison
- **Comparison tables** with colored cells for X vs Y sections.
- **Hover animations** on cards, **fade-in on scroll** for sections.

### Hard constraints
- ✅ **Single self-contained HTML file** — all CSS + JS inline
- ✅ **Zero external requests** — no CDNs, no web fonts, no remote images. Works offline.
- ✅ **Responsive** — sidebar collapses on mobile
- ✅ **`prefers-reduced-motion`** honoured — animations disable for those who ask
- ✅ **System font stack** only

---

## 🏗️ Build Process (important)

Big topics get missed content when written in one shot. Always:

1. **Write the section index first** — full list of every section, numbered
2. **Build the HTML skeleton** — CSS vars, nav, search, copy-JS, empty section stubs
3. **Fill sections sequentially**, in small groups (3-6 at a time)
4. **After each group, verify the count** — no section silently dropped
5. **Final audit** — every nav link resolves to a real `id`, print CSS works,
   no external requests

---

## 🧩 Reusable Skeleton

Copy this structure verbatim for a new topic; only content and `--accent` change.

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🐳 <TOPIC> Cheatsheet</title>
  <style>/* CSS variables, layout, components, animations, print */</style>
</head>
<body>
  <div class="progress-bar"></div>
  <aside class="sidebar"><!-- search + nav links --></aside>
  <main>
    <header class="hero"><!-- title, subtitle, stats, legend --></header>
    <section id="s1"><!-- ... --></section>
    <!-- ... -->
  </main>
  <button class="to-top">⬆️</button>
  <script>/* copy, search, scroll-spy, reveal, theme */</script>
</body>
</html>
```

### JS helpers to reuse
```js
// 1. Delegated copy-to-clipboard — one listener, all code blocks
// 2. Live search — hide non-matching sections/rows, highlight matches
// 3. Scroll-spy — IntersectionObserver marks the active nav link
// 4. Click-to-reveal — toggle .open on .qa items
// 5. Theme toggle — flip data-theme, persist in localStorage
// 6. Progress bar — scroll position → width %
```

---

## ✅ Definition of Done

- [ ] Every section in the index exists and is filled
- [ ] Every command has explanation + real example
- [ ] Every hard concept has an analogy
- [ ] 100+ interview questions, difficulty-tagged, click-to-reveal
- [ ] At least 4 animated SVG diagrams
- [ ] Troubleshooting section as Symptom → Cause → Fix
- [ ] Printable quick-reference at the end
- [ ] All nav links resolve
- [ ] Opens offline with zero network requests
- [ ] README.md topic table updated
