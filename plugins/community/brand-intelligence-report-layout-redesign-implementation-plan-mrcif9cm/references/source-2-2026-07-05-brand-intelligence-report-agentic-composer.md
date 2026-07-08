# Brand Intelligence Report — Analyst Digest + Agentic Composer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring the platform's established "agentic" vocabulary to
`/brand-intelligence-report/:id/:scanId` (`page-report-detail.jsx`): a
monitor-agent narration card (`ReportDigest`, mirroring `QuestionDigest`/
`AnalystDigest`) plus an ask-for-what-you-want composer that generates
chart/metrics/table/insight widgets from the report's own real topic and
question data (mirroring AI Home's composer → widget system).

**Architecture:** (1) Extract Home's `Widget`/`WidgetHead`/`WidgetBody`
rendering shell into a new shared `components/ai-widgets.jsx` so both Home
and the report page can render widget cards without duplicating ~110 lines
of JSX. (2) A set of pure functions on the report page compute the digest
narrative and the four widget payload types from `BRAND_PROFILES[brandId]`
— never randomized, unlike Home's mock builders. (3) A composer UI
(textarea, staged tool-timeline thread, pending-widgets confirm step,
manual picker, pinnable board) drives those builders via keyword + topic-name
query routing, persisted to `localStorage` per brand+scan.

**Tech Stack:** Plain React 18 (loaded via Babel-in-browser at page-load
time, no build step, no bundler) — see Global Constraints.

## Global Constraints

- This repo has **no `package.json`, no test runner, no bundler**. `.jsx`
  files are fetched and transformed by Babel in the browser at boot time
  (`js/gaio-boot.js`). There is no way to `import`/`require` a `.jsx` file
  under plain Node.
- Because of this, every pure-logic function in this plan is written and
  assertion-checked first as a **scratch copy** run under plain Node
  (`node <script>.mjs`), in the scratchpad directory, **before** the same
  code is pasted into the real `.jsx` file. Scratch files are never
  committed.
- UI verification uses the browser preview tooling against the project's
  existing static file server. Before Task 1's UI step, run `preview_list`
  to check for an already-running server; if none, `preview_start` with
  name `"gaio-dashboard"` (already defined in `.claude/launch.json`, runs
  `python3 -m http.server 4173`).
- Preview URLs used throughout this plan:
  - `http://localhost:4173/spa.html#/home` — AI Home (regression checks).
  - `http://localhost:4173/brand-intelligence-report/skilling/scan-3/index.html` — Skilling report (3 topics, "Commodity CFD trading" has zero hits — this is the report used for all gap-branch verification).
  - `http://localhost:4173/brand-intelligence-report/korvo/scan-2/index.html` — Korvo report (3 topics, "Kurumsal eğitim programları" has zero hits — used for the cross-brand/locale check).
- Reuse existing globals as-is — do not modify `copilot.jsx` or
  `components/agent-work.jsx`. `copilot.ask(text)` takes a single string
  argument; `useCopilot()` returns `{ ask, ... }` (already used this way in
  `page-question.jsx` and `page-summary.jsx`).
- Shared component files in this repo follow one convention: define
  top-level `const`s, then at the very end call
  `Object.assign(window, { ExportedName, ... })` (see `ui.jsx`,
  `components/agent-work.jsx`, `components/notifications.jsx`). Every
  script loaded via `js/gaio-boot.js`'s `SHARED` array must end this way so
  later-loaded scripts can reference it as a bare global.
- Whenever the `SHARED` array in `js/gaio-boot.js` changes, bump the
  `ASSET_VERSION` cache-bust string at the top of that file (existing
  convention — see `DESIGN.md`'s changelog for prior bumps like
  `agentic-platform-v11`, `v12`).
- `localStorage` keys introduced in this plan: `gaio.report.{brandId}.{scanKey}.widgets`
  and `gaio.report.{brandId}.{scanKey}.pinned` (scanKey = e.g. `"scan-3"`).
- Match existing code style exactly: double-quoted strings, arrow function
  components, no semicolon-free style, same indentation as the surrounding
  file.

---

### Task 1: Extract shared `Widget`/`WidgetHead`/`WidgetBody` rendering

**Files:**
- Create: `components/ai-widgets.jsx`
- Modify: `page-home.jsx` (remove local `WidgetHead`/`ChartLegendDot`/`WidgetBody`/`Widget`, update its `/* global */` comment)
- Modify: `js/gaio-boot.js` (register the new shared file, bump cache-bust)

**Interfaces:**
- Consumes: nothing from other tasks (first task).
- Produces (for Task 4 and Task 6 to consume): global `Widget` component,
  signature `<Widget w={payload} pinned={bool} onPin={fn} onRefresh={fn} onRemove={fn} onInsightAction={(action, widget) => void} />`
  where `payload` is `{ id, type: "chart"|"metrics"|"table"|"insight", title, meta, accent?, ...type-specific fields }`:
  - `type: "chart"` → `{ xLabels: string[], series: { label: string, color: string, data: number[] }[] }`
  - `type: "metrics"` → `{ items: { k: string, v: string, d: string, dir: "up"|"flat" }[] }`
  - `type: "table"` → `{ rows: { domain: string, name: string, score: number, rank: number, spark: number[], you: boolean }[] }`
  - `type: "insight"` → `{ lead: string, text: string, actions: { label: string, icon: string, [extra: string]: any }[] }`

- [ ] **Step 1: Create the shared widget-rendering file**

Create `components/ai-widgets.jsx`:

```jsx
/* global React, Icon, LineChart, Spark */
const WidgetHead = ({ title, meta, pinned, onPin, onRefresh, onRemove }) => (
  <div className="ai-widget-head">
    <div>
      <div className="t-h3" style={{ marginBottom: 2 }}>{title}</div>
      <div className="t-mono" style={{ fontSize: 11, color: "var(--fg-faint)", textTransform: "uppercase", letterSpacing: ".06em" }}>{meta}</div>
    </div>
    <div className="ai-widget-head-actions">
      <button type="button" className={`ai-action-btn${pinned ? " is-accent" : ""}`} onClick={onPin} title={pinned ? "Unpin" : "Pin to rail"} aria-pressed={pinned}>
        <Icon name="pin" size={13} />
      </button>
      <button type="button" className="ai-action-btn" onClick={onRefresh} title="Refresh data">
        <Icon name="refresh" size={13} />
      </button>
      <button type="button" className="ai-action-btn" onClick={onRemove} title="Remove widget">
        <Icon name="x" size={13} />
      </button>
    </div>
  </div>
);

const ChartLegendDot = ({ color }) => (
  <span style={{ display: "inline-block", width: 7, height: 7, borderRadius: 999, background: color, marginRight: 6 }} />
);

const WidgetBody = ({ w, onInsightAction }) => {
  if (w.type === "chart") {
    return (
      <div className="ai-home-widget-stage">
        <div className="ai-home-chart">
          <LineChart series={w.series} width={560} height={200} xLabels={w.xLabels} />
        </div>
        <div className="ai-home-metrics">
          {w.series.map((s, i) => (
            <div className="ai-home-metric" key={i}>
              <span><ChartLegendDot color={s.color} />{s.label}</span>
              <strong className="t-mono">{s.data[s.data.length - 1]}%</strong>
              <small>latest week</small>
            </div>
          ))}
        </div>
      </div>
    );
  }
  if (w.type === "metrics") {
    return (
      <div className="ai-home-metrics" style={{ gridTemplateColumns: "repeat(auto-fit, minmax(140px, 1fr))" }}>
        {w.items.map((m, i) => (
          <div className="ai-home-metric" key={i}>
            <span>{m.k}</span>
            <strong className="t-mono">{m.v}</strong>
            <small style={{ color: m.dir === "up" ? "var(--accent)" : "var(--fg-muted)" }}>{m.d}</small>
          </div>
        ))}
      </div>
    );
  }
  if (w.type === "table") {
    return (
      <div className="ai-home-table">
        <div className="ai-home-table-body">
          {w.rows.map((r) => (
            <div className={`ai-home-table-row${r.you ? " is-you" : ""}`} key={r.domain}>
              <div className="ai-home-table-domain">
                <span className="t-mono" style={{ color: "var(--fg-faint)", fontSize: 12 }}>#{r.rank}</span>
                <strong>{r.you ? `${r.name} (you)` : r.name}</strong>
              </div>
              <span className="ai-home-table-meta t-mono">{r.score}%</span>
              <span className="ai-home-table-spark"><Spark data={r.spark} color={r.you ? "var(--accent)" : "var(--fg-muted)"} /></span>
              <span className="ai-home-table-meta t-mono">{r.domain}</span>
            </div>
          ))}
        </div>
      </div>
    );
  }
  if (w.type === "insight") {
    return (
      <div className="ai-home-insight">
        <div className="ai-insight-card">
          <span className="ai-insight-ic"><Icon name="sparkles" size={15} /></span>
          <div>
            <strong>{w.lead}</strong>
            <p>{w.text}</p>
          </div>
        </div>
        <div className="ai-chip-row">
          {w.actions.map((a, i) => (
            <button type="button" className="ai-chip ai-chip--interactive" key={i} onClick={() => onInsightAction && onInsightAction(a, w)}>
              <Icon name={a.icon} size={12} /> {a.label}
            </button>
          ))}
        </div>
      </div>
    );
  }
  return null;
};

const Widget = ({ w, pinned, onPin, onRefresh, onRemove, onInsightAction }) => (
  <div className={`card ai-widget${w.accent ? " is-accent" : ""}`}>
    <WidgetHead title={w.title} meta={w.meta} pinned={pinned} onPin={onPin} onRefresh={onRefresh} onRemove={onRemove} />
    <div className="ai-widget-body">
      <WidgetBody w={w} onInsightAction={onInsightAction} />
    </div>
  </div>
);

Object.assign(window, { WidgetHead, WidgetBody, Widget });
```

This is a verbatim move of the code currently at `page-home.jsx:231-336` —
no behavior change, just a new home for it.

- [ ] **Step 2: Remove the moved code from `page-home.jsx`**

Delete this exact block from `page-home.jsx` (currently lines 231-336,
immediately after the `AgentsNowStrip` component and immediately before
the `/* ====... Thread (agent run) rendering ...==== */` comment):

```jsx
const WidgetHead = ({ title, meta, pinned, onPin, onRefresh, onRemove }) => (
  <div className="ai-widget-head">
    <div>
      <div className="t-h3" style={{ marginBottom: 2 }}>{title}</div>
      <div className="t-mono" style={{ fontSize: 11, color: "var(--fg-faint)", textTransform: "uppercase", letterSpacing: ".06em" }}>{meta}</div>
    </div>
    <div className="ai-widget-head-actions">
      <button type="button" className={`ai-action-btn${pinned ? " is-accent" : ""}`} onClick={onPin} title={pinned ? "Unpin" : "Pin to rail"} aria-pressed={pinned}>
        <Icon name="pin" size={13} />
      </button>
      <button type="button" className="ai-action-btn" onClick={onRefresh} title="Refresh data">
        <Icon name="refresh" size={13} />
      </button>
      <button type="button" className="ai-action-btn" onClick={onRemove} title="Remove widget">
        <Icon name="x" size={13} />
      </button>
    </div>
  </div>
);

const ChartLegendDot = ({ color }) => (
  <span style={{ display: "inline-block", width: 7, height: 7, borderRadius: 999, background: color, marginRight: 6 }} />
);

const WidgetBody = ({ w, onInsightAction }) => {
  if (w.type === "chart") {
    return (
      <div className="ai-home-widget-stage">
        <div className="ai-home-chart">
          <LineChart series={w.series} width={560} height={200} xLabels={w.xLabels} />
        </div>
        <div className="ai-home-metrics">
          {w.series.map((s, i) => (
            <div className="ai-home-metric" key={i}>
              <span><ChartLegendDot color={s.color} />{s.label}</span>
              <strong className="t-mono">{s.data[s.data.length - 1]}%</strong>
              <small>latest week</small>
            </div>
          ))}
        </div>
      </div>
    );
  }
  if (w.type === "metrics") {
    return (
      <div className="ai-home-metrics" style={{ gridTemplateColumns: "repeat(auto-fit, minmax(140px, 1fr))" }}>
        {w.items.map((m, i) => (
          <div className="ai-home-metric" key={i}>
            <span>{m.k}</span>
            <strong className="t-mono">{m.v}</strong>
            <small style={{ color: m.dir === "up" ? "var(--accent)" : "var(--fg-muted)" }}>{m.d}</small>
          </div>
        ))}
      </div>
    );
  }
  if (w.type === "table") {
    return (
      <div className="ai-home-table">
        <div className="ai-home-table-body">
          {w.rows.map((r) => (
            <div className={`ai-home-table-row${r.you ? " is-you" : ""}`} key={r.domain}>
              <div className="ai-home-table-domain">
                <span className="t-mono" style={{ color: "var(--fg-faint)", fontSize: 12 }}>#{r.rank}</span>
                <strong>{r.you ? `${r.name} (you)` : r.name}</strong>
              </div>
              <span className="ai-home-table-meta t-mono">{r.score}%</span>
              <span className="ai-home-table-spark"><Spark data={r.spark} color={r.you ? "var(--accent)" : "var(--fg-muted)"} /></span>
              <span className="ai-home-table-meta t-mono">{r.domain}</span>
            </div>
          ))}
        </div>
      </div>
    );
  }
  if (w.type === "insight") {
    return (
      <div className="ai-home-insight">
        <div className="ai-insight-card">
          <span className="ai-insight-ic"><Icon name="sparkles" size={15} /></span>
          <div>
            <strong>{w.lead}</strong>
            <p>{w.text}</p>
          </div>
        </div>
        <div className="ai-chip-row">
          {w.actions.map((a, i) => (
            <button type="button" className="ai-chip ai-chip--interactive" key={i} onClick={() => onInsightAction && onInsightAction(a, w)}>
              <Icon name={a.icon} size={12} /> {a.label}
            </button>
          ))}
        </div>
      </div>
    );
  }
  return null;
};

const Widget = ({ w, pinned, onPin, onRefresh, onRemove, onInsightAction }) => (
  <div className={`card ai-widget${w.accent ? " is-accent" : ""}`}>
    <WidgetHead title={w.title} meta={w.meta} pinned={pinned} onPin={onPin} onRefresh={onRefresh} onRemove={onRemove} />
    <div className="ai-widget-body">
      <WidgetBody w={w} onInsightAction={onInsightAction} />
    </div>
  </div>
);
```

Replace `page-home.jsx`'s line 1 global comment:

```jsx
/* global React, Icon, Topbar, useRoute, Routes, resolvePageHref, isSpaMode, LineChart, Spark, useAgentWork, ApprovalInboxCard, GAIO_AGENTS */
```

with:

```jsx
/* global React, Icon, Topbar, useRoute, Routes, resolvePageHref, isSpaMode, LineChart, Spark, useAgentWork, ApprovalInboxCard, GAIO_AGENTS, WidgetHead, WidgetBody, Widget */
```

- [ ] **Step 3: Register the shared file and bump the cache-bust**

In `js/gaio-boot.js`, change:

```js
  var ASSET_VERSION = "agentic-platform-v12";

  var SHARED = [
    "js/gaio-logo-mark.jsx",
    "tweaks-panel.jsx",
    "ui.jsx",
    "components/workspace.jsx",
    "components/notifications.jsx",
    "components/agent-work.jsx",
    "components/sidebar.jsx",
    "components/topbar.jsx",
    "components/footer.jsx",
    "copilot.jsx",
    "js/mount-page.jsx",
  ];
```

to:

```js
  var ASSET_VERSION = "agentic-platform-v13";

  var SHARED = [
    "js/gaio-logo-mark.jsx",
    "tweaks-panel.jsx",
    "ui.jsx",
    "components/workspace.jsx",
    "components/notifications.jsx",
    "components/agent-work.jsx",
    "components/ai-widgets.jsx",
    "components/sidebar.jsx",
    "components/topbar.jsx",
    "components/footer.jsx",
    "copilot.jsx",
    "js/mount-page.jsx",
  ];
```

- [ ] **Step 4: Review the diff for correctness**

Run: `git diff page-home.jsx js/gaio-boot.js`
Expected: `page-home.jsx` shows only a removed block (the four consts) and
the one-line global-comment change; `js/gaio-boot.js` shows the version
bump and one new array entry. No other lines touched.

Run: `git status --porcelain components/ai-widgets.jsx`
Expected: `A  components/ai-widgets.jsx` (staged) or `?? components/ai-widgets.jsx` (untracked) — confirms the new file exists.

- [ ] **Step 5: Start the preview server and verify Home is unaffected**

Run `preview_list`; if no server is running, run `preview_start` with
name `"gaio-dashboard"`.

Navigate to `http://localhost:4173/spa.html#/home`.

Expected (`preview_snapshot` + `preview_screenshot`):
- Page renders exactly as before: "While you were away" digest, approvals
  strip, hero, composer, 3 default widgets (chart/metrics/insight),
  widget-picker row, pinned rail.
- Click the pin icon on any widget (`preview_click`), confirm it moves
  into the "Pinned" rail card (unchanged behavior).
- Type "Compare korvo vs rivals" into the composer and send
  (`preview_fill` + `preview_click` on the send button), confirm the
  staged tool-timeline thread entry appears and new widgets land in the
  pending-confirm strip, exactly as before.

Run `preview_console_logs` with `level: "error"`.
Expected: empty — no "X is not defined" errors (which would indicate a
missed global on either side of the extraction).

- [ ] **Step 6: Commit**

```bash
git add components/ai-widgets.jsx page-home.jsx js/gaio-boot.js
git commit -m "refactor: extract shared Widget/WidgetHead/WidgetBody into components/ai-widgets.jsx"
```

---

### Task 2: CSS for the report digest card

**Files:**
- Modify: `styles.css` (insert after line 8025, the existing `.aw-question-digest-fix:hover` rule)

**Interfaces:**
- Consumes: nothing.
- Produces: CSS classes `.aw-report-digest-title`, `.aw-report-digest-fix`,
  `.aw-report-digest-fix:hover` for Task 4 to reference in JSX
  `className`s.

- [ ] **Step 1: Confirm the exact insertion point**

Run: `grep -n "aw-question-digest" styles.css`
Expected:
```
8023:.aw-question-digest-title { margin-top: 4px; }
8024:.aw-question-digest-fix { color: var(--accent); border-color: var(--accent-soft); }
8025:.aw-question-digest-fix:hover { background: var(--accent-soft); border-color: var(--accent); }
```

- [ ] **Step 2: Add the new rules**

Insert immediately after that block in `styles.css`:

```css
.aw-report-digest-title { margin-top: 4px; }
.aw-report-digest-fix { color: var(--accent); border-color: var(--accent-soft); }
.aw-report-digest-fix:hover { background: var(--accent-soft); border-color: var(--accent); }
```

- [ ] **Step 3: Verify**

Run: `grep -n "aw-report-digest" styles.css`
Expected: the three lines from Step 2, each a single-line rule ending in
`}`.

- [ ] **Step 4: Commit**

```bash
git add styles.css
git commit -m "feat: add CSS for report-detail analyst digest card"
```

---

### Task 3: Report narrative pure functions

**Files:**
- Modify: `page-report-detail.jsx` (insert after `topicHits`, i.e. after
  line 130, before `const QuestionRow = ...`)

**Interfaces:**
- Consumes: nothing from other tasks.
- Produces (for Task 4 and Task 5 to call):
  - `topicPeak(topic) -> { letter, text, sov, rank, hl? } | null` — the
    question with the highest `sov` in the topic, or `null` if every
    question has `sov === 0`.
  - `findGapTopic(profile) -> topic | null` — the zero-hit topic (per the
    existing `topicHits`) with the most questions; tie-break keeps the
    first one encountered. `null` if every topic has at least one hit.
  - `findPeakTopic(profile) -> topic | null` — the topic whose `topicPeak`
    has the highest `sov` across all topics that have one. `null` if every
    topic has zero hits.
  - `buildReportNarrative({ profile, brandId }) -> { branch: "gap"|"peak", topic: string|null, body: string, gapSummary: string }`

- [ ] **Step 1: Write a scratch verification script**

Create `/private/tmp/claude-501/-Users-adnanrimedzo-projects-gaio-tech-gaio-ui-designs-Gaio-Dashboard/99da1b59-6f61-461a-9b73-76574b1c289a/scratchpad/report-narrative-check.mjs`:

```js
import assert from "node:assert/strict";

function topicHits(topic) {
  return topic.questions.filter((q) => q.sov > 0).length;
}

function topicPeak(topic) {
  return topic.questions.reduce((best, q) => (q.sov > (best?.sov || 0) ? q : best), null);
}

function findGapTopic(profile) {
  const gapTopics = profile.topics.filter((t) => topicHits(t) === 0);
  if (gapTopics.length === 0) return null;
  return gapTopics.reduce((best, t) => (t.questions.length > best.questions.length ? t : best), gapTopics[0]);
}

function findPeakTopic(profile) {
  let best = null;
  let bestSov = -1;
  profile.topics.forEach((t) => {
    const peak = topicPeak(t);
    if (peak && peak.sov > bestSov) {
      best = t;
      bestSov = peak.sov;
    }
  });
  return best;
}

function buildReportNarrative({ profile, brandId }) {
  const gapTopic = findGapTopic(profile);
  if (gapTopic) {
    const n = gapTopic.questions.length;
    return {
      branch: "gap",
      topic: gapTopic.name,
      body: `${brandId} has no tracked visibility on "${gapTopic.name}" — ${n} question${n === 1 ? "" : "s"} in this topic returned no citations across Gemini, ChatGPT, and Claude this scan. That's the fastest lever going into the next run (${profile.nextRun}).`,
      gapSummary: `No visibility on "${gapTopic.name}" — ${n} untracked question${n === 1 ? "" : "s"}`,
    };
  }
  const peakTopic = findPeakTopic(profile);
  const peak = peakTopic ? topicPeak(peakTopic) : null;
  return {
    branch: "peak",
    topic: peakTopic ? peakTopic.name : null,
    body: peakTopic
      ? `${brandId} has at least one visible citation in every tracked topic. "${peakTopic.name}" leads at ${peak.sov.toFixed(1)}% share, ranking #${peak.rank} — worth reinforcing before ${profile.nextRun} to defend it.`
      : `${brandId} has visibility data across all tracked topics this scan.`,
    gapSummary: peakTopic ? `Leading on "${peakTopic.name}" at ${peak.sov.toFixed(1)}% share` : "Full topic coverage",
  };
}

// --- fixture mirroring BRAND_PROFILES.skilling from page-report-detail.jsx ---
const skillingProfile = {
  url: "skilling.com",
  nextRun: "Apr 12, 2026",
  topics: [
    {
      name: "Gold market outlook",
      questions: [
        { letter: "A", text: "q", sov: 0.0, rank: 0 },
        { letter: "B", text: "q", sov: 0.0, rank: 0 },
        { letter: "C", text: "q", sov: 0.0, rank: 0 },
        { letter: "D", text: "q", sov: 0.0, rank: 0 },
        { letter: "E", text: "q", sov: 9.2, rank: 1, hl: true },
        { letter: "F", text: "q", sov: 0.0, rank: 0 },
        { letter: "G", text: "q", sov: 0.0, rank: 0 },
      ],
    },
    {
      name: "Commodity CFD trading",
      questions: [
        { letter: "A", text: "q", sov: 0.0, rank: 0 },
        { letter: "B", text: "q", sov: 0.0, rank: 0 },
        { letter: "C", text: "q", sov: 0.0, rank: 0 },
        { letter: "D", text: "q", sov: 0.0, rank: 0 },
        { letter: "E", text: "q", sov: 0.0, rank: 0 },
        { letter: "F", text: "q", sov: 0.0, rank: 0 },
        { letter: "G", text: "q", sov: 0.0, rank: 0 },
      ],
    },
    {
      name: "Financial market education",
      questions: [
        { letter: "A", text: "q", sov: 0.0, rank: 0 },
        { letter: "B", text: "q", sov: 0.0, rank: 0 },
        { letter: "C", text: "q", sov: 0.0, rank: 0 },
        { letter: "D", text: "q", sov: 0.0, rank: 0 },
        { letter: "E", text: "q", sov: 17.4, rank: 2, hl: true },
        { letter: "F", text: "q", sov: 0.0, rank: 0 },
        { letter: "G", text: "q", sov: 0.0, rank: 0 },
      ],
    },
  ],
};

assert.equal(topicHits(skillingProfile.topics[0]), 1);
assert.equal(topicHits(skillingProfile.topics[1]), 0);
assert.equal(topicPeak(skillingProfile.topics[1]), null);
assert.deepEqual(topicPeak(skillingProfile.topics[0]), { letter: "E", text: "q", sov: 9.2, rank: 1, hl: true });

const gapTopic = findGapTopic(skillingProfile);
assert.equal(gapTopic.name, "Commodity CFD trading");

const peakOnGapProfile = findPeakTopic(skillingProfile);
assert.equal(peakOnGapProfile.name, "Financial market education");

const gapNarrative = buildReportNarrative({ profile: skillingProfile, brandId: "skilling" });
assert.equal(gapNarrative.branch, "gap");
assert.equal(gapNarrative.topic, "Commodity CFD trading");
assert.equal(
  gapNarrative.body,
  'skilling has no tracked visibility on "Commodity CFD trading" — 7 questions in this topic returned no citations across Gemini, ChatGPT, and Claude this scan. That\'s the fastest lever going into the next run (Apr 12, 2026).'
);
assert.equal(gapNarrative.gapSummary, 'No visibility on "Commodity CFD trading" — 7 untracked questions');

// --- synthetic fixture where every topic has a hit, to exercise the peak branch ---
// (not reachable via the live app's current mock data — both BRAND_PROFILES
// entries have one fully-zero topic — but this is real defensive code, tested here.)
const allHitProfile = {
  url: "allhit.com",
  nextRun: "May 1, 2026",
  topics: [
    { name: "Topic A", questions: [{ letter: "A", text: "q", sov: 5.0, rank: 3 }] },
    { name: "Topic B", questions: [{ letter: "A", text: "q", sov: 12.0, rank: 1 }] },
  ],
};
const peakNarrative = buildReportNarrative({ profile: allHitProfile, brandId: "allhit" });
assert.equal(peakNarrative.branch, "peak");
assert.equal(peakNarrative.topic, "Topic B");
assert.equal(
  peakNarrative.body,
  'allhit has at least one visible citation in every tracked topic. "Topic B" leads at 12.0% share, ranking #1 — worth reinforcing before May 1, 2026 to defend it.'
);
assert.equal(peakNarrative.gapSummary, 'Leading on "Topic B" at 12.0% share');

console.log("all assertions passed");
```

- [ ] **Step 2: Run the scratch script**

Run: `node /private/tmp/claude-501/-Users-adnanrimedzo-projects-gaio-tech-gaio-ui-designs-Gaio-Dashboard/99da1b59-6f61-461a-9b73-76574b1c289a/scratchpad/report-narrative-check.mjs`
Expected: prints `all assertions passed`, exit code 0. If any assertion
throws, hand-recompute the expected value from the fixture (do not loosen
an assertion to match a wrong output).

- [ ] **Step 3: Copy the verified functions into `page-report-detail.jsx`**

Insert after `topicHits` (page-report-detail.jsx:128-130), before
`const QuestionRow = ({ q, brandId }) => {` (page-report-detail.jsx:132):

```jsx
function topicPeak(topic) {
  return topic.questions.reduce((best, q) => (q.sov > (best?.sov || 0) ? q : best), null);
}

function findGapTopic(profile) {
  const gapTopics = profile.topics.filter((t) => topicHits(t) === 0);
  if (gapTopics.length === 0) return null;
  return gapTopics.reduce((best, t) => (t.questions.length > best.questions.length ? t : best), gapTopics[0]);
}

function findPeakTopic(profile) {
  let best = null;
  let bestSov = -1;
  profile.topics.forEach((t) => {
    const peak = topicPeak(t);
    if (peak && peak.sov > bestSov) {
      best = t;
      bestSov = peak.sov;
    }
  });
  return best;
}

function buildReportNarrative({ profile, brandId }) {
  const gapTopic = findGapTopic(profile);
  if (gapTopic) {
    const n = gapTopic.questions.length;
    return {
      branch: "gap",
      topic: gapTopic.name,
      body: `${brandId} has no tracked visibility on "${gapTopic.name}" — ${n} question${n === 1 ? "" : "s"} in this topic returned no citations across Gemini, ChatGPT, and Claude this scan. That's the fastest lever going into the next run (${profile.nextRun}).`,
      gapSummary: `No visibility on "${gapTopic.name}" — ${n} untracked question${n === 1 ? "" : "s"}`,
    };
  }
  const peakTopic = findPeakTopic(profile);
  const peak = peakTopic ? topicPeak(peakTopic) : null;
  return {
    branch: "peak",
    topic: peakTopic ? peakTopic.name : null,
    body: peakTopic
      ? `${brandId} has at least one visible citation in every tracked topic. "${peakTopic.name}" leads at ${peak.sov.toFixed(1)}% share, ranking #${peak.rank} — worth reinforcing before ${profile.nextRun} to defend it.`
      : `${brandId} has visibility data across all tracked topics this scan.`,
    gapSummary: peakTopic ? `Leading on "${peakTopic.name}" at ${peak.sov.toFixed(1)}% share` : "Full topic coverage",
  };
}
```

- [ ] **Step 4: Review the diff**

Run: `git diff page-report-detail.jsx`
Expected: the four functions above appear, correctly indented, between
`topicHits` and `QuestionRow`, no stray braces.

- [ ] **Step 5: Remove the scratch file and commit**

```bash
rm /private/tmp/claude-501/-Users-adnanrimedzo-projects-gaio-tech-gaio-ui-designs-Gaio-Dashboard/99da1b59-6f61-461a-9b73-76574b1c289a/scratchpad/report-narrative-check.mjs
git add page-report-detail.jsx
git commit -m "feat: add pure narrative builders for report digest"
```

---

### Task 4: `ReportDigest` component and wiring

**Files:**
- Modify: `page-report-detail.jsx`
  - Update the `/* global */` comment (line 1) and `React` destructure (line 2)
  - Add `ReportDigest` component (after `TopicPanel`, before `const PageReportDetail`)
  - Modify `PageReportDetail` body: add `copilot`, `askAboutTopic`, `fixTopic`, `narrative`; render `<ReportDigest />` after the header

**Interfaces:**
- Consumes: `buildReportNarrative` (Task 3, same file/module scope).
  `useCopilot()` global (already used this way in `page-question.jsx`).
- Produces (for Task 6 to reuse): `askAboutTopic(topicName, kind)` and
  `fixTopic(topicName, kind)` functions defined inside `PageReportDetail`
  — Task 6's insight-widget action handler calls these same two functions.

- [ ] **Step 1: Update the global comment and React destructure**

Replace `page-report-detail.jsx:1-2`:

```jsx
/* global React, Icon, useRoute, LineChart, Pill, Topbar, AppFooter, ProviderLogosRow, Routes */
const { useState, useMemo } = React;
```

with:

```jsx
/* global React, Icon, useRoute, LineChart, Pill, Topbar, AppFooter, ProviderLogosRow, Routes, useCopilot, Widget */
const { useState, useMemo } = React;
```

(`Widget` isn't used until Task 6, but is added to the global comment now
so Task 6 only has to touch the `React` destructure line, not this
comment again.)

- [ ] **Step 2: Add the `ReportDigest` component**

Insert after the `TopicPanel` component (page-report-detail.jsx:168-199),
before `const PageReportDetail = () => {`:

```jsx
const ReportDigest = ({ narrative, onAskWhy, onFixWithContent }) => (
  <section className="card aw-report-digest mb-24" data-od-id="report-analyst-digest">
    <div className="card-header">
      <div>
        <span className="t-eyebrow">Visibility analyst · monitor agent</span>
        <h2 className="t-h3 aw-report-digest-title">This report's read</h2>
      </div>
      <Icon name="bar-chart" size={16} className="t-faint" />
    </div>
    <div className="card-body">
      <p className="t-sm t-muted">{narrative.body}</p>
      <div className="row gap-8 mt-16">
        <button type="button" className="btn btn-ghost btn-sm" onClick={onAskWhy}>
          Ask GAIO why
        </button>
        <button type="button" className="btn btn-outline btn-sm aw-report-digest-fix" onClick={onFixWithContent}>
          Fix with content agent
        </button>
      </div>
    </div>
  </section>
);
```

- [ ] **Step 3: Wire narrative + actions into `PageReportDetail`**

Inside `const PageReportDetail = () => {`, immediately after the existing
line `const scanKey = params.scanId || \`scan-${scanTotal}\`;`
(page-report-detail.jsx:226), add:

```jsx
  const copilot = typeof useCopilot === "function" ? useCopilot() : null;

  const narrative = useMemo(
    () => buildReportNarrative({ profile, brandId }),
    [profile, brandId]
  );

  const askAboutTopic = (topicName, kind) => {
    const q = kind === "gap"
      ? `How can ${profile.url} get cited for "${topicName}"?`
      : `Why is ${profile.url} leading "${topicName}"?`;
    if (copilot?.ask) copilot.ask(q);
  };

  const fixTopic = (topicName, kind) => {
    const brief = {
      source: "report",
      topic: topicName,
      question: topicName,
      goal: kind === "gap" ? `Win visibility on: ${topicName}` : `Defend the lead on: ${topicName}`,
      brand: brandId,
      locale: `${profile.lang} · ${profile.loc}`,
      queries: [topicName.toLowerCase()],
      gap: kind === "gap" ? `No visibility on "${topicName}"` : `Leading on "${topicName}"`,
    };
    window.GAIO_PENDING_BRIEF = brief;
    try { localStorage.setItem("gaio.content.pendingBrief", JSON.stringify(brief)); } catch {}
    navigate(Routes.content);
  };

  const askWhy = () => askAboutTopic(narrative.topic, narrative.branch);
  const fixWithContent = () => fixTopic(narrative.topic, narrative.branch);
```

- [ ] **Step 4: Render the digest after the header**

Replace (page-report-detail.jsx:278-280, the closing of the `<header>` and
the start of the chart section):

```jsx
        </header>

        <section className="card report-chart mb-24" data-od-id="report-chart">
```

with:

```jsx
        </header>

        {profile.topics.length > 0 && (
          <ReportDigest narrative={narrative} onAskWhy={askWhy} onFixWithContent={fixWithContent} />
        )}

        <section className="card report-chart mb-24" data-od-id="report-chart">
```

- [ ] **Step 5: Start the preview server (if not already running) and verify the gap branch**

Navigate to `http://localhost:4173/brand-intelligence-report/skilling/scan-3/index.html`.

Expected (`preview_snapshot` + `preview_screenshot`):
- A card titled "This report's read" appears directly under the report
  header, above "Share of voice".
- Its paragraph reads exactly: `skilling has no tracked visibility on
  "Commodity CFD trading" — 7 questions in this topic returned no
  citations across Gemini, ChatGPT, and Claude this scan. That's the
  fastest lever going into the next run (Apr 12, 2026).`
- Two buttons: "Ask GAIO why" and "Fix with content agent".

- [ ] **Step 6: Verify both CTAs**

Click "Fix with content agent" (`preview_click`), then check via
`preview_eval`:

```js
window.GAIO_PENDING_BRIEF
```

Expected: `{ source: "report", topic: "Commodity CFD trading", question: "Commodity CFD trading", goal: "Win visibility on: Commodity CFD trading", brand: "skilling", locale: "EN · London", queries: ["commodity cfd trading"], gap: 'No visibility on "Commodity CFD trading"' }`,
and the page has navigated to the content route (`preview_snapshot`
showing the Content Studio layout).

Navigate back to
`http://localhost:4173/brand-intelligence-report/skilling/scan-3/index.html`,
click "Ask GAIO why", and confirm (`preview_snapshot`) the copilot rail
opens with the question `How can skilling.com get cited for "Commodity
CFD trading"?`.

- [ ] **Step 7: Verify the second brand (cross-locale sanity check)**

Navigate to `http://localhost:4173/brand-intelligence-report/korvo/scan-2/index.html`.

Expected (`preview_snapshot`): digest body reads exactly: `korvo has no
tracked visibility on "Kurumsal eğitim programları" — 7 questions in this
topic returned no citations across Gemini, ChatGPT, and Claude this scan.
That's the fastest lever going into the next run (Apr 2, 2026).`

- [ ] **Step 8: Check the console**

Run `preview_console_logs` with `level: "error"`.
Expected: empty.

- [ ] **Step 9: Commit**

```bash
git add page-report-detail.jsx
git commit -m "feat: agentic narration digest on brand-intelligence-report page"
```

---

### Task 5: Composer data builders and query router

**Files:**
- Modify: `page-report-detail.jsx` (insert after `findPeakTopic`, before
  `const QuestionRow`)

**Interfaces:**
- Consumes: `topicHits`, `topicPeak`, `findGapTopic`, `findPeakTopic`
  (Task 3, same file).
- Produces (for Task 6 to call):
  - `reportWidgetId(prefix) -> string` — unique-per-call id.
  - `buildTopicsTablePayload(profile, opts?: { onlyGaps?: boolean }) -> tableWidget`
  - `buildTrendChartPayload(profile, focusTopicName?: string) -> chartWidget`
  - `buildReportMetricsPayload(profile) -> metricsWidget`
  - `buildReportInsightPayload(profile, brandId, opts?: { focus?: "gap"|"peak" }) -> insightWidget`
    (insight `actions` include extra `topic`/`kind` fields consumed by
    Task 6's `onReportInsightAction`)
  - `composeFromReportQuery(text, profile, brandId) -> { tools: string[], widgets: widget[], summary: string }`

- [ ] **Step 1: Write a scratch verification script**

Create `/private/tmp/claude-501/-Users-adnanrimedzo-projects-gaio-tech-gaio-ui-designs-Gaio-Dashboard/99da1b59-6f61-461a-9b73-76574b1c289a/scratchpad/report-composer-check.mjs`:

```js
import assert from "node:assert/strict";

function topicHits(topic) {
  return topic.questions.filter((q) => q.sov > 0).length;
}
function topicPeak(topic) {
  return topic.questions.reduce((best, q) => (q.sov > (best?.sov || 0) ? q : best), null);
}
function findGapTopic(profile) {
  const gapTopics = profile.topics.filter((t) => topicHits(t) === 0);
  if (gapTopics.length === 0) return null;
  return gapTopics.reduce((best, t) => (t.questions.length > best.questions.length ? t : best), gapTopics[0]);
}
function findPeakTopic(profile) {
  let best = null;
  let bestSov = -1;
  profile.topics.forEach((t) => {
    const peak = topicPeak(t);
    if (peak && peak.sov > bestSov) { best = t; bestSov = peak.sov; }
  });
  return best;
}

let idCounter = 1;
function reportWidgetId(prefix = "w") {
  return `report-${prefix}-${idCounter++}`;
}

function buildTopicsTablePayload(profile, { onlyGaps = false } = {}) {
  const topics = onlyGaps ? profile.topics.filter((t) => topicHits(t) === 0) : profile.topics;
  const rows = topics
    .map((t) => {
      const peak = topicPeak(t);
      const series = profile.chart.series.find((s) => s.name === t.name);
      return {
        domain: `${topicHits(t)}/${t.questions.length} visible`,
        name: t.name,
        score: peak ? Number(peak.sov.toFixed(1)) : 0,
        rank: peak ? peak.rank : 0,
        spark: series ? series.data : [],
        you: false,
      };
    })
    .sort((a, b) => b.score - a.score);
  return {
    id: reportWidgetId("table"),
    type: "table",
    title: onlyGaps ? "Topics with zero visibility" : "Topics overview",
    meta: `${rows.length} topic${rows.length === 1 ? "" : "s"} · this scan`,
    rows,
  };
}

function buildTrendChartPayload(profile, focusTopicName) {
  const match = focusTopicName
    ? profile.chart.series.filter((s) => s.name.toLowerCase() === focusTopicName.toLowerCase())
    : profile.chart.series;
  const series = (match.length ? match : profile.chart.series).map((s) => ({ label: s.name, color: s.color, data: s.data }));
  return {
    id: reportWidgetId("chart"),
    type: "chart",
    title: focusTopicName ? `${focusTopicName} — share of voice` : "Share of voice — all topics",
    meta: focusTopicName ? `Trend · ${focusTopicName} · ${profile.dateRange}` : `Trend · all tracked topics · ${profile.dateRange}`,
    xLabels: profile.chart.xLabels,
    series,
  };
}

function buildReportMetricsPayload(profile) {
  const questionCount = profile.topics.reduce((n, t) => n + t.questions.length, 0);
  const visibleHits = profile.topics.reduce((n, t) => n + topicHits(t), 0);
  const peakSov = profile.topics.reduce((max, t) => {
    const peak = topicPeak(t);
    return peak && peak.sov > max ? peak.sov : max;
  }, 0);
  const gapTopics = profile.topics.filter((t) => topicHits(t) === 0).length;
  return {
    id: reportWidgetId("metrics"),
    type: "metrics",
    title: "Report overview",
    meta: `Overview · this scan · ${profile.dateRange}`,
    items: [
      { k: "Questions tracked", v: `${questionCount}`, d: `${profile.topics.length} topics`, dir: "flat" },
      { k: "Visible", v: `${visibleHits}/${questionCount}`, d: visibleHits > 0 ? "has citations" : "no citations yet", dir: visibleHits > 0 ? "up" : "flat" },
      { k: "Peak SOV", v: `${peakSov.toFixed(1)}%`, d: "best question this scan", dir: peakSov > 0 ? "up" : "flat" },
      { k: "Topics with 0 hits", v: `${gapTopics}`, d: gapTopics > 0 ? "opportunity" : "fully covered", dir: gapTopics > 0 ? "flat" : "up" },
    ],
  };
}

function buildReportInsightPayload(profile, brandId, { focus } = {}) {
  const gapTopic = findGapTopic(profile);
  const peakTopic = findPeakTopic(profile);
  const useFocus = focus || (gapTopic ? "gap" : "peak");

  if (useFocus === "gap" && gapTopic) {
    const n = gapTopic.questions.length;
    return {
      id: reportWidgetId("insight"),
      type: "insight",
      title: "Recommended action",
      meta: `Insight · ${brandId} · gap`,
      lead: `${brandId} is missing from "${gapTopic.name}"`,
      text: `${n} question${n === 1 ? "" : "s"} in this topic returned no citations this scan — publishing content built around it is the fastest way into the answer set.`,
      actions: [
        { label: "Ask GAIO why", icon: "sparkles", topic: gapTopic.name, kind: "gap" },
        { label: "Fix with content agent", icon: "zap", topic: gapTopic.name, kind: "gap" },
      ],
    };
  }

  if (peakTopic) {
    const peak = topicPeak(peakTopic);
    return {
      id: reportWidgetId("insight"),
      type: "insight",
      title: "Recommended action",
      meta: `Insight · ${brandId} · peak`,
      lead: `${peakTopic.name} is ${brandId}'s strongest topic`,
      text: `${peak.sov.toFixed(1)}% share, ranking #${peak.rank} — worth reinforcing before ${profile.nextRun} to defend the lead.`,
      actions: [
        { label: "Ask GAIO why", icon: "sparkles", topic: peakTopic.name, kind: "peak" },
        { label: "Fix with content agent", icon: "zap", topic: peakTopic.name, kind: "peak" },
      ],
    };
  }

  return {
    id: reportWidgetId("insight"),
    type: "insight",
    title: "Recommended action",
    meta: `Insight · ${brandId}`,
    lead: `No topic data available for ${brandId}`,
    text: "This report has no tracked topics yet.",
    actions: [],
  };
}

function composeFromReportQuery(text, profile, brandId) {
  const q = (text || "").toLowerCase();
  const topicMatch = profile.topics.find((t) => q.includes(t.name.toLowerCase()));

  if (topicMatch) {
    const rows = topicMatch.questions.map((item) => ({
      domain: item.text, name: item.text, score: item.sov, rank: item.rank, spark: [], you: false,
    }));
    return {
      tools: ["Reading topic data", `Scoring "${topicMatch.name}"`, "Composing 2 widgets"],
      widgets: [
        buildTrendChartPayload(profile, topicMatch.name),
        { id: reportWidgetId("table"), type: "table", title: `${topicMatch.name} — questions`, meta: `${topicMatch.questions.length} questions · this scan`, rows },
      ],
      summary: `Composed 2 widgets for "${topicMatch.name}".`,
    };
  }
  if (/gap|opportunit|zero|missing|no visibility|weak/.test(q)) {
    return {
      tools: ["Reading topic data", "Scoring visibility gaps", "Composing 2 widgets"],
      widgets: [buildReportInsightPayload(profile, brandId, { focus: "gap" }), buildTopicsTablePayload(profile, { onlyGaps: true })],
      summary: "Composed 2 widgets for visibility gaps.",
    };
  }
  if (/best|strongest|winning|top/.test(q)) {
    return {
      tools: ["Reading topic data", "Ranking topics by share", "Composing 2 widgets"],
      widgets: [buildReportInsightPayload(profile, brandId, { focus: "peak" }), buildTopicsTablePayload(profile)],
      summary: "Composed 2 widgets for top-performing topics.",
    };
  }
  if (/trend|history|over time|track/.test(q)) {
    return {
      tools: ["Reading SOV history", "Composing 2 widgets"],
      widgets: [buildTrendChartPayload(profile), buildReportMetricsPayload(profile)],
      summary: "Composed 2 widgets for the SOV trend.",
    };
  }
  if (/overview|health|summary|kpi/.test(q)) {
    return {
      tools: ["Reading topic data", "Composing 2 widgets"],
      widgets: [buildReportMetricsPayload(profile), buildTopicsTablePayload(profile)],
      summary: "Composed 2 widgets for the report overview.",
    };
  }
  const gapTopic = findGapTopic(profile);
  return {
    tools: ["Reading topic data", "Composing 2 widgets"],
    widgets: [buildReportMetricsPayload(profile), buildReportInsightPayload(profile, brandId, { focus: gapTopic ? "gap" : "peak" })],
    summary: "Composed 2 widgets for the report overview.",
  };
}

// --- fixture: full BRAND_PROFILES.skilling shape, incl. chart ---
const skillingProfile = {
  url: "skilling.com", lang: "EN", loc: "London", dateRange: "Feb 27 → Apr 5, 2026", nextRun: "Apr 12, 2026",
  topics: [
    { name: "Gold market outlook", questions: [
      { letter: "A", text: "What is the gold price outlook for 2025 and how does it work?", sov: 0.0, rank: 0 },
      { letter: "B", text: "How to choose a gold trading platform in London?", sov: 0.0, rank: 0 },
      { letter: "C", text: "Common problems with physical gold vs gold CFDs?", sov: 0.0, rank: 0 },
      { letter: "D", text: "What is the best value gold trading account in London in 2025?", sov: 0.0, rank: 0 },
      { letter: "E", text: "Skilling vs IG Index: which is better for commodity trading?", sov: 9.2, rank: 1, hl: true },
      { letter: "F", text: "How much does it cost to trade gold in London?", sov: 0.0, rank: 0 },
      { letter: "G", text: "Where can I buy gold CFDs in London, United Kingdom?", sov: 0.0, rank: 0 },
    ] },
    { name: "Commodity CFD trading", questions: [
      { letter: "A", text: "q1", sov: 0.0, rank: 0 }, { letter: "B", text: "q2", sov: 0.0, rank: 0 },
      { letter: "C", text: "q3", sov: 0.0, rank: 0 }, { letter: "D", text: "q4", sov: 0.0, rank: 0 },
      { letter: "E", text: "q5", sov: 0.0, rank: 0 }, { letter: "F", text: "q6", sov: 0.0, rank: 0 },
      { letter: "G", text: "q7", sov: 0.0, rank: 0 },
    ] },
    { name: "Financial market education", questions: [
      { letter: "A", text: "q1", sov: 0.0, rank: 0 }, { letter: "B", text: "q2", sov: 0.0, rank: 0 },
      { letter: "C", text: "q3", sov: 0.0, rank: 0 }, { letter: "D", text: "q4", sov: 0.0, rank: 0 },
      { letter: "E", text: "Skilling Academy vs Babypips: which is better for beginners?", sov: 17.4, rank: 2, hl: true },
      { letter: "F", text: "q6", sov: 0.0, rank: 0 }, { letter: "G", text: "q7", sov: 0.0, rank: 0 },
    ] },
  ],
  chart: {
    xLabels: ["Mar 2", "Mar 8", "Mar 12", "Mar 18", "Mar 22", "Mar 24", "Mar 29", "Apr 5"],
    series: [
      { name: "Gold market outlook", color: "var(--accent)", data: [2, 4, 3, 6, 5, 7, 9, 6] },
      { name: "Commodity CFD trading", color: "var(--fg-subtle)", data: [3, 4, 5, 6, 4, 5, 4, 5] },
      { name: "Financial market education", color: "var(--fg-faint)", data: [5, 6, 8, 7, 9, 11, 17, 12] },
    ],
  },
};

const metrics = buildReportMetricsPayload(skillingProfile);
assert.deepEqual(metrics.items, [
  { k: "Questions tracked", v: "21", d: "3 topics", dir: "flat" },
  { k: "Visible", v: "2/21", d: "has citations", dir: "up" },
  { k: "Peak SOV", v: "17.4%", d: "best question this scan", dir: "up" },
  { k: "Topics with 0 hits", v: "1", d: "opportunity", dir: "flat" },
]);

const table = buildTopicsTablePayload(skillingProfile);
assert.deepEqual(table.rows.map((r) => r.name), ["Financial market education", "Gold market outlook", "Commodity CFD trading"]);
assert.equal(table.rows[0].score, 17.4);
assert.equal(table.rows[0].rank, 2);
assert.equal(table.rows[0].domain, "1/7 visible");

const gapTable = buildTopicsTablePayload(skillingProfile, { onlyGaps: true });
assert.deepEqual(gapTable.rows.map((r) => r.name), ["Commodity CFD trading"]);

const chart = buildTrendChartPayload(skillingProfile, "Gold market outlook");
assert.equal(chart.series.length, 1);
assert.deepEqual(chart.series[0], { label: "Gold market outlook", color: "var(--accent)", data: [2, 4, 3, 6, 5, 7, 9, 6] });
assert.equal(chart.title, "Gold market outlook — share of voice");
assert.equal(chart.meta, "Trend · Gold market outlook · Feb 27 → Apr 5, 2026");

const fullChart = buildTrendChartPayload(skillingProfile);
assert.equal(fullChart.series.length, 3);

const gapInsight = buildReportInsightPayload(skillingProfile, "skilling", { focus: "gap" });
assert.equal(gapInsight.lead, 'skilling is missing from "Commodity CFD trading"');
assert.equal(gapInsight.text, "7 questions in this topic returned no citations this scan — publishing content built around it is the fastest way into the answer set.");

const peakInsight = buildReportInsightPayload(skillingProfile, "skilling", { focus: "peak" });
assert.equal(peakInsight.lead, "Financial market education is skilling's strongest topic");
assert.equal(peakInsight.text, "17.4% share, ranking #2 — worth reinforcing before Apr 12, 2026 to defend the lead.");

const topicQuery = composeFromReportQuery("Gold market outlook", skillingProfile, "skilling");
assert.equal(topicQuery.summary, 'Composed 2 widgets for "Gold market outlook".');
assert.equal(topicQuery.widgets[0].type, "chart");
assert.equal(topicQuery.widgets[0].series.length, 1);
assert.equal(topicQuery.widgets[1].rows.length, 7);

const gapQuery = composeFromReportQuery("show my gaps please", skillingProfile, "skilling");
assert.equal(gapQuery.widgets[0].type, "insight");
assert.equal(gapQuery.widgets[1].rows.length, 1);

const bestQuery = composeFromReportQuery("what's my best topic", skillingProfile, "skilling");
assert.equal(bestQuery.widgets[0].lead, "Financial market education is skilling's strongest topic");
assert.equal(bestQuery.widgets[1].rows.length, 3);

const trendQuery = composeFromReportQuery("show the trend", skillingProfile, "skilling");
assert.equal(trendQuery.widgets[0].type, "chart");
assert.equal(trendQuery.widgets[0].series.length, 3);
assert.equal(trendQuery.widgets[1].type, "metrics");

const overviewQuery = composeFromReportQuery("give me an overview", skillingProfile, "skilling");
assert.equal(overviewQuery.widgets[0].type, "metrics");
assert.equal(overviewQuery.widgets[1].type, "table");

const defaultQuery = composeFromReportQuery("hello there", skillingProfile, "skilling");
assert.equal(defaultQuery.widgets[0].type, "metrics");
assert.equal(defaultQuery.widgets[1].type, "insight");
assert.equal(defaultQuery.widgets[1].lead, 'skilling is missing from "Commodity CFD trading"');

console.log("all assertions passed");
```

- [ ] **Step 2: Run the scratch script**

Run: `node /private/tmp/claude-501/-Users-adnanrimedzo-projects-gaio-tech-gaio-ui-designs-Gaio-Dashboard/99da1b59-6f61-461a-9b73-76574b1c289a/scratchpad/report-composer-check.mjs`
Expected: prints `all assertions passed`, exit code 0.

- [ ] **Step 3: Copy the verified functions into `page-report-detail.jsx`**

Insert after `findPeakTopic` (end of Task 3's block), before
`const QuestionRow = ({ q, brandId }) => {`:

```jsx
let reportWidgetIdCounter = 1;
function reportWidgetId(prefix = "w") {
  return `report-${prefix}-${reportWidgetIdCounter++}`;
}

function buildTopicsTablePayload(profile, { onlyGaps = false } = {}) {
  const topics = onlyGaps ? profile.topics.filter((t) => topicHits(t) === 0) : profile.topics;
  const rows = topics
    .map((t) => {
      const peak = topicPeak(t);
      const series = profile.chart.series.find((s) => s.name === t.name);
      return {
        domain: `${topicHits(t)}/${t.questions.length} visible`,
        name: t.name,
        score: peak ? Number(peak.sov.toFixed(1)) : 0,
        rank: peak ? peak.rank : 0,
        spark: series ? series.data : [],
        you: false,
      };
    })
    .sort((a, b) => b.score - a.score);
  return {
    id: reportWidgetId("table"),
    type: "table",
    title: onlyGaps ? "Topics with zero visibility" : "Topics overview",
    meta: `${rows.length} topic${rows.length === 1 ? "" : "s"} · this scan`,
    rows,
  };
}

function buildTrendChartPayload(profile, focusTopicName) {
  const match = focusTopicName
    ? profile.chart.series.filter((s) => s.name.toLowerCase() === focusTopicName.toLowerCase())
    : profile.chart.series;
  const series = (match.length ? match : profile.chart.series).map((s) => ({ label: s.name, color: s.color, data: s.data }));
  return {
    id: reportWidgetId("chart"),
    type: "chart",
    title: focusTopicName ? `${focusTopicName} — share of voice` : "Share of voice — all topics",
    meta: focusTopicName ? `Trend · ${focusTopicName} · ${profile.dateRange}` : `Trend · all tracked topics · ${profile.dateRange}`,
    xLabels: profile.chart.xLabels,
    series,
  };
}

function buildReportMetricsPayload(profile) {
  const questionCount = profile.topics.reduce((n, t) => n + t.questions.length, 0);
  const visibleHits = profile.topics.reduce((n, t) => n + topicHits(t), 0);
  const peakSov = profile.topics.reduce((max, t) => {
    const peak = topicPeak(t);
    return peak && peak.sov > max ? peak.sov : max;
  }, 0);
  const gapTopics = profile.topics.filter((t) => topicHits(t) === 0).length;
  return {
    id: reportWidgetId("metrics"),
    type: "metrics",
    title: "Report overview",
    meta: `Overview · this scan · ${profile.dateRange}`,
    items: [
      { k: "Questions tracked", v: `${questionCount}`, d: `${profile.topics.length} topics`, dir: "flat" },
      { k: "Visible", v: `${visibleHits}/${questionCount}`, d: visibleHits > 0 ? "has citations" : "no citations yet", dir: visibleHits > 0 ? "up" : "flat" },
      { k: "Peak SOV", v: `${peakSov.toFixed(1)}%`, d: "best question this scan", dir: peakSov > 0 ? "up" : "flat" },
      { k: "Topics with 0 hits", v: `${gapTopics}`, d: gapTopics > 0 ? "opportunity" : "fully covered", dir: gapTopics > 0 ? "flat" : "up" },
    ],
  };
}

function buildReportInsightPayload(profile, brandId, { focus } = {}) {
  const gapTopic = findGapTopic(profile);
  const peakTopic = findPeakTopic(profile);
  const useFocus = focus || (gapTopic ? "gap" : "peak");

  if (useFocus === "gap" && gapTopic) {
    const n = gapTopic.questions.length;
    return {
      id: reportWidgetId("insight"),
      type: "insight",
      title: "Recommended action",
      meta: `Insight · ${brandId} · gap`,
      lead: `${brandId} is missing from "${gapTopic.name}"`,
      text: `${n} question${n === 1 ? "" : "s"} in this topic returned no citations this scan — publishing content built around it is the fastest way into the answer set.`,
      actions: [
        { label: "Ask GAIO why", icon: "sparkles", topic: gapTopic.name, kind: "gap" },
        { label: "Fix with content agent", icon: "zap", topic: gapTopic.name, kind: "gap" },
      ],
    };
  }

  if (peakTopic) {
    const peak = topicPeak(peakTopic);
    return {
      id: reportWidgetId("insight"),
      type: "insight",
      title: "Recommended action",
      meta: `Insight · ${brandId} · peak`,
      lead: `${peakTopic.name} is ${brandId}'s strongest topic`,
      text: `${peak.sov.toFixed(1)}% share, ranking #${peak.rank} — worth reinforcing before ${profile.nextRun} to defend the lead.`,
      actions: [
        { label: "Ask GAIO why", icon: "sparkles", topic: peakTopic.name, kind: "peak" },
        { label: "Fix with content agent", icon: "zap", topic: peakTopic.name, kind: "peak" },
      ],
    };
  }

  return {
    id: reportWidgetId("insight"),
    type: "insight",
    title: "Recommended action",
    meta: `Insight · ${brandId}`,
    lead: `No topic data available for ${brandId}`,
    text: "This report has no tracked topics yet.",
    actions: [],
  };
}

function composeFromReportQuery(text, profile, brandId) {
  const q = (text || "").toLowerCase();
  const topicMatch = profile.topics.find((t) => q.includes(t.name.toLowerCase()));

  if (topicMatch) {
    const rows = topicMatch.questions.map((item) => ({
      domain: item.text, name: item.text, score: item.sov, rank: item.rank, spark: [], you: false,
    }));
    return {
      tools: ["Reading topic data", `Scoring "${topicMatch.name}"`, "Composing 2 widgets"],
      widgets: [
        buildTrendChartPayload(profile, topicMatch.name),
        { id: reportWidgetId("table"), type: "table", title: `${topicMatch.name} — questions`, meta: `${topicMatch.questions.length} questions · this scan`, rows },
      ],
      summary: `Composed 2 widgets for "${topicMatch.name}".`,
    };
  }
  if (/gap|opportunit|zero|missing|no visibility|weak/.test(q)) {
    return {
      tools: ["Reading topic data", "Scoring visibility gaps", "Composing 2 widgets"],
      widgets: [buildReportInsightPayload(profile, brandId, { focus: "gap" }), buildTopicsTablePayload(profile, { onlyGaps: true })],
      summary: "Composed 2 widgets for visibility gaps.",
    };
  }
  if (/best|strongest|winning|top/.test(q)) {
    return {
      tools: ["Reading topic data", "Ranking topics by share", "Composing 2 widgets"],
      widgets: [buildReportInsightPayload(profile, brandId, { focus: "peak" }), buildTopicsTablePayload(profile)],
      summary: "Composed 2 widgets for top-performing topics.",
    };
  }
  if (/trend|history|over time|track/.test(q)) {
    return {
      tools: ["Reading SOV history", "Composing 2 widgets"],
      widgets: [buildTrendChartPayload(profile), buildReportMetricsPayload(profile)],
      summary: "Composed 2 widgets for the SOV trend.",
    };
  }
  if (/overview|health|summary|kpi/.test(q)) {
    return {
      tools: ["Reading topic data", "Composing 2 widgets"],
      widgets: [buildReportMetricsPayload(profile), buildTopicsTablePayload(profile)],
      summary: "Composed 2 widgets for the report overview.",
    };
  }
  const gapTopic = findGapTopic(profile);
  return {
    tools: ["Reading topic data", "Composing 2 widgets"],
    widgets: [buildReportMetricsPayload(profile), buildReportInsightPayload(profile, brandId, { focus: gapTopic ? "gap" : "peak" })],
    summary: "Composed 2 widgets for the report overview.",
  };
}
```

- [ ] **Step 4: Review the diff**

Run: `git diff page-report-detail.jsx`
Expected: the new functions inserted correctly between `findPeakTopic` and
`QuestionRow`, nothing else changed.

- [ ] **Step 5: Remove the scratch file and commit**

```bash
rm /private/tmp/claude-501/-Users-adnanrimedzo-projects-gaio-tech-gaio-ui-designs-Gaio-Dashboard/99da1b59-6f61-461a-9b73-76574b1c289a/scratchpad/report-composer-check.mjs
git add page-report-detail.jsx
git commit -m "feat: add real-data composer builders and query router for report page"
```

---

### Task 6: Composer UI, persistence, and layout

**Files:**
- Modify: `page-report-detail.jsx` (composer state + handlers in
  `PageReportDetail`, JSX section between the tracking line and the
  topics accordion)
- Modify: `styles.css` (append `.report-composer-section` rules)

**Interfaces:**
- Consumes: `Widget` (Task 1), `buildTopicsTablePayload`,
  `buildTrendChartPayload`, `buildReportMetricsPayload`,
  `buildReportInsightPayload`, `composeFromReportQuery` (Task 5),
  `askAboutTopic`, `fixTopic` (Task 4) — all same file/module scope.
- Produces: nothing consumed by later tasks (last task).

- [ ] **Step 1: Add composer state, persistence effects, and handlers**

First, update the `React` destructure at the top of the file (added in
Task 4 Step 1 as `const { useState, useMemo } = React;`) to:

```jsx
const { useState, useMemo, useEffect, useCallback, useRef } = React;
```

Then, inside `const PageReportDetail = () => {`, immediately after Task 4
Step 3's last line (`const fixWithContent = () => fixTopic(narrative.topic, narrative.branch);`),
add:

```jsx
  const boardKey = `gaio.report.${brandId}.${scanKey}.widgets`;
  const pinnedKey = `gaio.report.${brandId}.${scanKey}.pinned`;
  const idRef = useRef(1);

  const [composerText, setComposerText] = useState("");
  const [thread, setThread] = useState([]);
  const [runningId, setRunningId] = useState(null);
  const [pendingWidgets, setPendingWidgets] = useState([]);
  const [reportWidgets, setReportWidgets] = useState([]);
  const [pinnedIds, setPinnedIds] = useState([]);

  useEffect(() => {
    try {
      const raw = localStorage.getItem(boardKey);
      setReportWidgets(raw ? JSON.parse(raw) : []);
    } catch { setReportWidgets([]); }
    try {
      const raw = localStorage.getItem(pinnedKey);
      setPinnedIds(raw ? JSON.parse(raw) : []);
    } catch { setPinnedIds([]); }
    setPendingWidgets([]);
    setThread([]);
  }, [boardKey, pinnedKey]);

  useEffect(() => {
    try { localStorage.setItem(boardKey, JSON.stringify(reportWidgets)); } catch {}
  }, [reportWidgets, boardKey]);

  useEffect(() => {
    try { localStorage.setItem(pinnedKey, JSON.stringify(pinnedIds)); } catch {}
  }, [pinnedIds, pinnedKey]);

  const composerSuggestions = useMemo(() => {
    const chips = [`Show gaps in ${brandId}`, "What's my best topic?"];
    profile.topics.slice(0, 2).forEach((t) => chips.push(t.name));
    return chips.slice(0, 4);
  }, [profile, brandId]);

  const submitComposerQuery = useCallback((text) => {
    const trimmed = (text || "").trim();
    if (!trimmed || runningId) return;

    const composed = composeFromReportQuery(trimmed, profile, brandId);
    const aid = `run-${idRef.current++}`;

    setThread((prev) => [
      ...prev,
      { id: `${aid}-u`, role: "user", text: trimmed },
      { id: aid, role: "assistant", status: "thinking", tools: composed.tools.map((label) => ({ label, done: false })), summary: composed.summary },
    ]);
    setRunningId(aid);
    setComposerText("");

    composed.tools.forEach((_, i) => {
      setTimeout(() => {
        setThread((prev) => prev.map((e) => (e.id !== aid ? e : { ...e, tools: e.tools.map((t, j) => (j === i ? { ...t, done: true } : t)) })));
      }, 350 * (i + 1));
    });

    const afterTools = 350 * composed.tools.length + 220;
    setTimeout(() => {
      setThread((prev) => prev.map((e) => (e.id === aid ? { ...e, status: "done" } : e)));
      setPendingWidgets((prev) => [...composed.widgets, ...prev]);
      setRunningId(null);
    }, afterTools);
  }, [runningId, profile, brandId]);

  const insertReportWidget = (type) => {
    let w;
    if (type === "chart") w = buildTrendChartPayload(profile);
    else if (type === "metrics") w = buildReportMetricsPayload(profile);
    else if (type === "table") w = buildTopicsTablePayload(profile);
    else w = buildReportInsightPayload(profile, brandId);
    setReportWidgets((prev) => [w, ...prev]);
  };

  const acceptPendingWidgets = () => {
    setReportWidgets((prev) => [...pendingWidgets, ...prev]);
    setPendingWidgets([]);
  };
  const dismissPendingWidgets = () => setPendingWidgets([]);

  const togglePin = (id) => {
    setPinnedIds((prev) => (prev.includes(id) ? prev.filter((p) => p !== id) : [...prev, id]));
  };
  const removeReportWidget = (id) => {
    setReportWidgets((prev) => prev.filter((w) => w.id !== id));
    setPinnedIds((prev) => prev.filter((p) => p !== id));
  };
  const refreshReportWidget = (id) => {
    setReportWidgets((prev) => prev.map((w) => {
      if (w.id !== id) return w;
      if (w.type === "chart") return { ...buildTrendChartPayload(profile), id: w.id };
      if (w.type === "metrics") return { ...buildReportMetricsPayload(profile), id: w.id };
      if (w.type === "table") return { ...buildTopicsTablePayload(profile), id: w.id };
      return { ...buildReportInsightPayload(profile, brandId), id: w.id };
    }));
  };

  const onReportInsightAction = (action) => {
    if (action.label === "Ask GAIO why") askAboutTopic(action.topic, action.kind);
    else if (action.label === "Fix with content agent") fixTopic(action.topic, action.kind);
  };
```

- [ ] **Step 2: Add the composer/thread/picker/feed JSX**

Replace (page-report-detail.jsx, the tracking line block followed
immediately by the topics section — originally lines 301-309):

```jsx
        <div className="report-tracking t-sm t-muted mb-24">
          <Icon name="clock" size={14} className="t-subtle" />
          <span>{profile.cadence} tracking · next run {profile.nextRun}</span>
          <button type="button" className="btn btn-ghost btn-sm report-tracking-config">
            <Icon name="settings" size={12} /> Configure
          </button>
        </div>

        <section className="report-topics" data-od-id="report-topics">
```

with:

```jsx
        <div className="report-tracking t-sm t-muted mb-24">
          <Icon name="clock" size={14} className="t-subtle" />
          <span>{profile.cadence} tracking · next run {profile.nextRun}</span>
          <button type="button" className="btn btn-ghost btn-sm report-tracking-config">
            <Icon name="settings" size={12} /> Configure
          </button>
        </div>

        <div className="report-composer-section">
          <section className="card ai-home-composer mb-24" data-od-id="report-composer">
            <div className="card-header">
              <div>
                <span className="t-eyebrow">Ask about this report</span>
                <h2 className="t-h3">Compose a view</h2>
              </div>
            </div>
            <form onSubmit={(e) => { e.preventDefault(); submitComposerQuery(composerText); }}>
              <div className="ai-home-composer-shell">
                <textarea
                  placeholder={`Describe the view you need — e.g. "${profile.topics[0]?.name || "topic name"}" or "show my gaps"`}
                  value={composerText}
                  onChange={(e) => setComposerText(e.target.value)}
                  onKeyDown={(e) => {
                    if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); submitComposerQuery(composerText); }
                  }}
                  disabled={!!runningId}
                />
                <div className="ai-home-composer-bar">
                  {composerSuggestions.map((s) => (
                    <button type="button" key={s} className="ai-home-composer-chip" onClick={() => submitComposerQuery(s)} disabled={!!runningId}>
                      <span className="ai-dot" /> {s}
                    </button>
                  ))}
                  <span className="ai-home-composer-grow" />
                  <button type="submit" className="btn btn-primary btn-sm" disabled={!composerText.trim() || !!runningId}>
                    <Icon name="send" size={13} /> Send
                  </button>
                </div>
              </div>
            </form>
          </section>

          {thread.length > 0 && (
            <div className="ai-home-thread mb-24">
              {thread.map((entry) => (
                <div className="ai-thread-row" key={entry.id}>
                  {entry.role === "user" ? (
                    <>
                      <div className="ai-thread-avatar ai-thread-avatar--user">You</div>
                      <div className="ai-thread-stack">
                        <div className="ai-thread-bubble">
                          <span className="ai-thread-label">You asked</span>
                          <p>{entry.text}</p>
                        </div>
                      </div>
                    </>
                  ) : (
                    <>
                      <div className="ai-thread-avatar ai-thread-avatar--assistant"><Icon name="sparkles" size={13} /></div>
                      <div className="ai-thread-stack">
                        <div className="ai-thread-bubble ai-thread-bubble--assistant">
                          <span className="ai-thread-label">Gaio composed</span>
                          <div className="ai-thread-tools">
                            {entry.tools.map((t, i) => (
                              <span key={i} className={`ai-thread-tool${t.done ? " is-done" : ""}`}>
                                <span style={{ marginRight: 4, display: "inline-flex" }}><Icon name={t.done ? "check" : "refresh"} size={10} /></span>{t.label}
                              </span>
                            ))}
                          </div>
                          {entry.status === "done" ? <p>{entry.summary}</p> : <p style={{ color: "var(--fg-faint)" }}>Working…</p>}
                        </div>
                      </div>
                    </>
                  )}
                </div>
              ))}
            </div>
          )}

          <div className="ai-home-widget-picker mb-24">
            <button type="button" className="ai-home-widget-tab" onClick={() => insertReportWidget("chart")}>
              <span>Chart</span><small>SOV trend, all topics</small>
            </button>
            <button type="button" className="ai-home-widget-tab" onClick={() => insertReportWidget("metrics")}>
              <span>Metrics</span><small>KPI tiles for this scan</small>
            </button>
            <button type="button" className="ai-home-widget-tab" onClick={() => insertReportWidget("table")}>
              <span>Table</span><small>All topics, ranked</small>
            </button>
            <button type="button" className="ai-home-widget-tab" onClick={() => insertReportWidget("insight")}>
              <span>Insight</span><small>Callout + actions</small>
            </button>
          </div>

          {pendingWidgets.length > 0 && (
            <div className="aw-home-confirm mb-24">
              <span className="aw-home-confirm-text">
                Gaio composed {pendingWidgets.length} widget{pendingWidgets.length === 1 ? "" : "s"} for this question.
              </span>
              <div className="aw-home-confirm-actions">
                <button type="button" className="btn btn-accent btn-sm" onClick={acceptPendingWidgets}>
                  <Icon name="check" size={12} /> Add to board
                </button>
                <button type="button" className="btn btn-ghost btn-sm" onClick={dismissPendingWidgets}>
                  <Icon name="x" size={12} /> Dismiss
                </button>
              </div>
            </div>
          )}

          {(pendingWidgets.length > 0 || reportWidgets.length > 0) && (
            <div className="report-widgets-feed mb-24">
              {pendingWidgets.map((w) => (
                <Widget
                  key={w.id}
                  w={w}
                  pinned={false}
                  onPin={() => { setReportWidgets((prev) => [w, ...prev]); setPendingWidgets((prev) => prev.filter((p) => p.id !== w.id)); }}
                  onRefresh={() => {}}
                  onRemove={() => setPendingWidgets((prev) => prev.filter((p) => p.id !== w.id))}
                  onInsightAction={onReportInsightAction}
                />
              ))}
              {reportWidgets.map((w) => (
                <Widget
                  key={w.id}
                  w={w}
                  pinned={pinnedIds.includes(w.id)}
                  onPin={() => togglePin(w.id)}
                  onRefresh={() => refreshReportWidget(w.id)}
                  onRemove={() => removeReportWidget(w.id)}
                  onInsightAction={onReportInsightAction}
                />
              ))}
            </div>
          )}
        </div>

        <section className="report-topics" data-od-id="report-topics">
```

- [ ] **Step 3: Add the wrapper CSS**

Append to the end of `styles.css`:

```css
/* ---------- Report detail: agentic composer (ask-about-this-report) ---------- */
.report-composer-section { display: flex; flex-direction: column; }
.report-composer-section .ai-home-composer { position: static; margin-top: 0; bottom: auto; z-index: auto; }
.report-widgets-feed .ai-widget + .ai-widget { margin-top: 16px; }
```

(The `.ai-home-composer` base rule elsewhere in this file makes the
composer `position: sticky; bottom: 16px` for Home's layout — the
`.report-composer-section .ai-home-composer` override here has higher
specificity and cancels that, since this page's composer should sit
inline in the normal document flow, not stick to the viewport bottom.)

- [ ] **Step 4: Review the diff**

Run: `git diff page-report-detail.jsx styles.css`
Expected: the new state/handlers block and JSX section inserted exactly
where specified, plus the 3-line CSS addition. No changes to the existing
topics accordion or chart section.

- [ ] **Step 5: Verify the full composer flow on Skilling**

Navigate to `http://localhost:4173/brand-intelligence-report/skilling/scan-3/index.html`.

Expected (`preview_snapshot`): a "Compose a view" card appears between the
"Weekly tracking · next run" line and the topics accordion, with a
textarea, 4 suggestion chips (including "Show gaps in skilling",
"What's my best topic?", and 2 topic names), and a 4-button widget picker
below it (Chart/Metrics/Table/Insight).

Type `Gold market outlook` into the textarea and press the send button
(`preview_fill` + `preview_click`).
Expected: a thread entry appears ("You asked: Gold market outlook" →
"Gaio composed" with 3 staged tool labels turning to checkmarks), then a
pending-widgets strip reading "Gaio composed 2 widgets for this
question." with "Add to board"/"Dismiss" buttons, and the 2 widgets
(a chart scoped to "Gold market outlook" with one line, and a 7-row table
of that topic's questions) render below.

Click "Add to board" (`preview_click`). Expected: the pending strip
disappears, the 2 widgets now render directly (no strip wrapper).

- [ ] **Step 6: Verify the manual widget picker and an insight action**

Click the "Insight" picker button (`preview_click`).
Expected: a new insight widget appears at the top of the board reading
"skilling is missing from \"Commodity CFD trading\"" with two action chips.

Click the "Ask GAIO why" chip inside that insight widget.
Expected (`preview_snapshot`): the copilot rail opens with `How can
skilling.com get cited for "Commodity CFD trading"?` — same behavior as
the digest's own "Ask GAIO why" button, confirming the shared
`askAboutTopic` path works from both call sites.

- [ ] **Step 7: Verify pin + reload persistence**

Click the pin icon on one widget (`preview_click`), confirm (via
`preview_inspect` on that `.ai-widget`) it now has the `is-accent` class.

Reload the page (`preview_eval`: `window.location.reload()`).
Expected (`preview_snapshot`): the same widgets that were on the board
before reload are still present, in the same order, and the previously
pinned widget still shows as pinned.

- [ ] **Step 8: Verify scan-tab isolation**

Still on the Skilling report, click the "Scan #1" tab if present, or
navigate directly to
`http://localhost:4173/brand-intelligence-report/skilling/scan-1/index.html`
if that static route doesn't exist, instead verify in-app via
`preview_eval`:

```js
localStorage.getItem("gaio.report.skilling.scan-1.widgets")
```

Expected: `null` (nothing has been composed for scan-1), while:

```js
localStorage.getItem("gaio.report.skilling.scan-3.widgets")
```

Expected: a JSON array containing the widgets added in Steps 5-6 — proving
the two scans' boards are stored under independent keys.

- [ ] **Step 9: Verify Korvo (second brand/locale) and Home regression**

Navigate to `http://localhost:4173/brand-intelligence-report/korvo/scan-2/index.html`.
Expected: composer renders with Turkish topic names in the suggestion
chips (e.g. "Kurumsal eğitim programları"); type "en iyi" (part of a
Turkish topic name) or a full topic name and confirm the composer still
resolves a topic match correctly regardless of language.

Navigate to `http://localhost:4173/spa.html#/home`.
Expected: unchanged from Task 1 Step 5 — confirms this task's changes
(entirely inside `page-report-detail.jsx` plus additive-only CSS) didn't
regress Home.

- [ ] **Step 10: Check the console**

Run `preview_console_logs` with `level: "error"`.
Expected: empty across all pages visited in Steps 5-9.

- [ ] **Step 11: Commit**

```bash
git add page-report-detail.jsx styles.css
git commit -m "feat: agentic composer with real-data widgets on brand-intelligence-report"
```
