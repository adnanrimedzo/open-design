# Brand Intelligence Report — Layout Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restructure `page-report-detail.jsx` from 11 stacked sections into 4 clear zones (Header / Overview / Workspace / Topics) so the share-of-voice story leads, without changing any color, font, or component-style token.

**Architecture:** Pure front-end refactor of one React component file (`page-report-detail.jsx`) plus additive/edited rules in `styles.css`. No new dependencies, no data-layer changes, no build step (plain `<script>`-loaded JSX compiled at runtime by the app's existing toolchain).

**Tech Stack:** Vanilla React (global `React`, no JSX transpile step beyond what the app already does), hand-written CSS custom properties in `styles.css`, static mock data in `page-report-detail.jsx`.

## Global Constraints

- No color, font-family, radius, or spacing **token** changes — only new layout rules (grid/flex wrappers) using existing `var(--...)` tokens. (Design spec, "Problem"/"Non-goals")
- No changes to data builders (`buildTopicsTablePayload`, `buildTrendChartPayload`, `buildReportMetricsPayload`, `buildReportInsightPayload`, `composeFromReportQuery`, `buildReportNarrative`) or to `BRAND_PROFILES`. (Design spec, "Non-goals")
- No changes to `copilot.jsx`, `components/agent-work.jsx`, `components/ai-widgets.jsx`, `Routes`, or the `GAIO_PENDING_BRIEF` handoff. (Design spec, "Non-goals")
- No changes to `localStorage` key names or persistence behavior (`gaio.report.{brandId}.{scanKey}.widgets` / `.pinned`). (Design spec, "Non-goals")
- This repo has no automated test suite (static front-end mockup) — every task's verification is a manual check via the browser preview at `http://localhost:4173/spa.html#/brand-intelligence-report/<brandId>/<scanId>`, started with the `gaio-dashboard` launch config. Use brand `skilling` (3 scans, has a zero-hit topic on `scan-3`) and brand `korvo` (2 scans) to cover both narrative branches.

---

## Task 1: Tighten the header (Zone 1)

**Files:**
- Modify: `page-report-detail.jsx:620-652` (the `<header className="report-header">` block)
- Modify: `styles.css:2928-2960` (`.report-header`, `.report-header-stats`)

**Interfaces:**
- Consumes: existing `profile`, `brandId`, `questionCount`, `visibleHits`, `scanTotal`, `scanNum` locals already in scope in `PageReportDetail` — unchanged.
- Produces: nothing new consumed by later tasks (this task only removes a line and adjusts layout).

- [ ] **Step 1: Remove the header stats line**

In `page-report-detail.jsx`, find this block (around line 620-631):

```jsx
        <header className="report-header">
          <div className="report-header-main">
            <h1 className="report-title">{brandId}</h1>
            <div className="report-header-meta">
              <a href={`https://${profile.url}`} className="report-url" target="_blank" rel="noreferrer">{profile.url}</a>
              <span className="report-meta-sep">·</span>
              <span>{profile.lang} · {profile.loc} · {profile.cadence}</span>
            </div>
            <div className="report-header-stats t-sm t-muted">
              {questionCount} questions · {visibleHits} with visibility · {profile.dateRange}
            </div>
          </div>
```

Replace it with (the `report-header-stats` div is deleted — that information now lives in the Zone 2 stat grid built in Task 2):

```jsx
        <header className="report-header">
          <div className="report-header-main">
            <h1 className="report-title">{brandId}</h1>
            <div className="report-header-meta">
              <a href={`https://${profile.url}`} className="report-url" target="_blank" rel="noreferrer">{profile.url}</a>
              <span className="report-meta-sep">·</span>
              <span>{profile.lang} · {profile.loc} · {profile.cadence}</span>
            </div>
          </div>
```

- [ ] **Step 2: Update `.report-header` for a cleaner left/right split**

In `styles.css`, find `.report-header` (around line 2928):

```css
.report-header {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-bottom: 24px;
}
```

Replace with:

```css
.report-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
  margin-bottom: 24px;
}
```

- [ ] **Step 3: Delete the now-unused `.report-header-stats` rule**

In `styles.css`, find (around line 2959):

```css
.report-header-stats {
  margin-top: 8px;
}
```

Delete this rule entirely (the class is no longer referenced in the JSX after Step 1).

- [ ] **Step 4: Manual verification**

Start the preview server (`gaio-dashboard` launch config, `http://localhost:4173`) and open `spa.html#/brand-intelligence-report/skilling/scan-3`. Confirm:
- The old "21 questions · 8 with visibility · Feb 27 → Apr 5, 2026" line under the title is gone.
- Title, domain link, and `EN · London · Weekly` still render on the left; the `Scan #1/#2/#3` tabs still render on the right, wrapping below the title on a narrow window instead of overlapping it.

- [ ] **Step 5: Commit**

```bash
git add page-report-detail.jsx styles.css
git commit -m "refactor(report): tighten header, drop redundant stats line"
```

---

## Task 2: Build the Overview panel (Zone 2)

**Files:**
- Modify: `page-report-detail.jsx:415-436` (delete `ReportDigest` component, replace with `ReportOverview`)
- Modify: `page-report-detail.jsx:602-677` → new range after Task 1 (render call site: replace `<ReportDigest .../>` + the `report-chart` `<section>` with `<ReportOverview .../>`)
- Modify: `page-report-detail.jsx` inside `PageReportDetail` body (add a `stats` `useMemo` near the existing `questionCount`/`visibleHits` locals, around line 461-463)
- Modify: `styles.css` (add new rules after the `.report-tracking-config` rule, around line 2974)

**Interfaces:**
- Consumes: `topicHits`, `topicPeak` (module-level functions already defined at lines 128-134), `profile`, `narrative` (from `buildReportNarrative`, already computed in `PageReportDetail`), `askWhy`, `fixWithContent` (already-defined handlers), `questionCount`, `visibleHits` (already-defined locals).
- Produces: `ReportOverview` component — props `{ profile, questionCount, stats, narrative, onAskWhy, onFixWithContent }`. `stats` shape: `{ questionCount, topicsCount, visibleHits, peakSov, gapTopics }` — used only by this component, not by any later task.

- [ ] **Step 1: Replace the `ReportDigest` component with `ReportOverview`**

In `page-report-detail.jsx`, find the entire `ReportDigest` component (lines 415-436):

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

Replace it with:

```jsx
const ReportOverview = ({ profile, questionCount, stats, narrative, onAskWhy, onFixWithContent }) => (
  <section className="card report-overview mb-24" data-od-id="report-overview">
    <div className="report-overview-grid">
      <div className="report-overview-chart">
        <div className="report-overview-chart-head">
          <div>
            <h2 className="t-h3">Share of voice</h2>
            <div className="t-sm t-muted">{questionCount} questions · Gemini, ChatGPT, Claude</div>
          </div>
          <ProviderLogosRow size={16} gap={8} />
        </div>
        <div className="chart-wrap">
          <LineChart series={profile.chart.series} xLabels={profile.chart.xLabels} />
        </div>
        <div className="report-chart-legend row gap-16">
          {profile.chart.series.map((s, i) => (
            <div key={i} className="row gap-6 t-xs t-muted">
              <span className="dot" style={{ background: s.color }} />
              {s.name}
            </div>
          ))}
        </div>
      </div>
      {profile.topics.length > 0 && (
        <aside className="report-overview-aside">
          <span className="t-eyebrow">AI read</span>
          <p className="t-sm t-muted report-overview-narrative">{narrative.body}</p>
          <div className="row gap-16 report-overview-links">
            <button type="button" className="link-action" onClick={onAskWhy}>Ask why</button>
            <button type="button" className="link-action" onClick={onFixWithContent}>Fix with content agent</button>
          </div>
          <div className="report-overview-stats">
            <div className="report-overview-stat">
              <span className="t-eyebrow">Questions tracked</span>
              <span className="t-num report-overview-stat-value">{stats.questionCount}</span>
              <span className="t-xs t-faint">{stats.topicsCount} topics</span>
            </div>
            <div className="report-overview-stat">
              <span className="t-eyebrow">Visible</span>
              <span className="t-num report-overview-stat-value">{stats.visibleHits}/{stats.questionCount}</span>
              <span className="t-xs t-faint">{stats.visibleHits > 0 ? "has citations" : "no citations yet"}</span>
            </div>
            <div className="report-overview-stat">
              <span className="t-eyebrow">Peak SOV</span>
              <span className="t-num report-overview-stat-value">{stats.peakSov.toFixed(1)}%</span>
              <span className="t-xs t-faint">best this scan</span>
            </div>
            <div className="report-overview-stat">
              <span className="t-eyebrow">Gaps</span>
              <span className="t-num report-overview-stat-value">{stats.gapTopics}</span>
              <span className="t-xs t-faint">{stats.gapTopics > 0 ? "opportunity" : "fully covered"}</span>
            </div>
          </div>
        </aside>
      )}
    </div>
  </section>
);
```

- [ ] **Step 2: Add the `stats` useMemo**

In `page-report-detail.jsx`, find (around line 461-463):

```jsx
  const questionCount = profile.topics.reduce((n, t) => n + t.questions.length, 0);
  const visibleHits = profile.topics.reduce((n, t) => n + topicHits(t), 0);
  const scanKey = params.scanId || `scan-${scanTotal}`;
```

Replace with (adds a `stats` memo right after the two existing locals, same math `buildReportMetricsPayload` already uses at lines 200-220, computed here as raw values instead of a widget payload):

```jsx
  const questionCount = profile.topics.reduce((n, t) => n + t.questions.length, 0);
  const visibleHits = profile.topics.reduce((n, t) => n + topicHits(t), 0);
  const stats = useMemo(() => {
    const gapTopics = profile.topics.filter((t) => topicHits(t) === 0).length;
    const peakSov = profile.topics.reduce((max, t) => {
      const peak = topicPeak(t);
      return peak && peak.sov > max ? peak.sov : max;
    }, 0);
    return {
      questionCount,
      topicsCount: profile.topics.length,
      visibleHits,
      peakSov,
      gapTopics,
    };
  }, [profile, questionCount, visibleHits]);
  const scanKey = params.scanId || `scan-${scanTotal}`;
```

- [ ] **Step 3: Replace the digest + chart render call site**

In `page-report-detail.jsx`, find (this is the block right after the `</header>` closing tag from Task 1, originally around lines 654-677):

```jsx
        {profile.topics.length > 0 && (
          <ReportDigest narrative={narrative} onAskWhy={askWhy} onFixWithContent={fixWithContent} />
        )}

        <section className="card report-chart mb-24" data-od-id="report-chart">
          <div className="card-header report-chart-head">
            <div>
              <h2 className="t-h3">Share of voice</h2>
              <div className="t-sm t-muted">{questionCount} questions · Gemini, ChatGPT, Claude</div>
            </div>
            <ProviderLogosRow size={16} gap={8} />
          </div>
          <div className="card-body chart-wrap">
            <LineChart series={profile.chart.series} xLabels={profile.chart.xLabels} />
          </div>
          <div className="card-footer report-chart-legend row gap-16">
            {profile.chart.series.map((s, i) => (
              <div key={i} className="row gap-6 t-xs t-muted">
                <span className="dot" style={{ background: s.color }} />
                {s.name}
              </div>
            ))}
          </div>
        </section>
```

Replace with:

```jsx
        <ReportOverview
          profile={profile}
          questionCount={questionCount}
          stats={stats}
          narrative={narrative}
          onAskWhy={askWhy}
          onFixWithContent={fixWithContent}
        />
```

(The `report-tracking` block that follows this in the file is untouched — it already sits directly after the section being replaced, so no reordering is needed.)

- [ ] **Step 4: Add the new CSS**

In `styles.css`, right after the `.report-tracking-config` rule (around line 2974), add:

```css
.report-overview-grid {
  display: grid;
  grid-template-columns: 1.85fr 1fr;
  gap: 24px;
  padding: 20px;
}

.report-overview-chart-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 12px;
}

.report-overview-aside {
  display: flex;
  flex-direction: column;
  gap: 16px;
  border-left: 1px solid var(--border);
  padding-left: 24px;
}

.report-overview-narrative {
  margin: 0;
}

.report-overview-links {
  margin-top: -8px;
}

.link-action {
  background: none;
  border: none;
  padding: 0;
  font-size: 13px;
  color: var(--fg-muted);
  cursor: pointer;
  transition: color 0.12s var(--ease);
}

.link-action:hover {
  color: var(--fg);
  text-decoration: underline;
}

.report-overview-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.report-overview-stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.report-overview-stat-value {
  font-size: 20px;
}

@media (max-width: 900px) {
  .report-overview-grid {
    grid-template-columns: 1fr;
  }
  .report-overview-aside {
    border-left: none;
    border-top: 1px solid var(--border);
    padding-left: 0;
    padding-top: 20px;
  }
}
```

- [ ] **Step 5: Manual verification**

Reload `spa.html#/brand-intelligence-report/skilling/scan-3` in the preview:
- One bordered panel now contains the chart (left) and an "AI read" narrative + 4-stat grid (right), matching the reviewed Stitch mockup.
- The 4 stat values (`Questions tracked`, `Visible`, `Peak SOV`, `Gaps`) show the same numbers the old header stats line and digest used to imply — cross-check `Questions tracked` = 21, `Visible` = the same `visibleHits` value previously shown.
- "Ask why" / "Fix with content agent" render as plain text links (no button border/background) and still work: "Ask why" opens the copilot rail, "Fix with content agent" navigates to `/content` with a brief.
- Resize the window below ~900px — the grid collapses to one column (chart on top, narrative/stats below), and the vertical divider becomes a horizontal one.
- Load a brand+scan where `profile.topics.length === 0` is not reachable in current mock data, so instead confirm the guard is at least syntactically correct by reading the rendered output — the `aside` should simply not appear if `profile.topics` were empty (code-review check, no live data path exists to force this today).

- [ ] **Step 6: Commit**

```bash
git add page-report-detail.jsx styles.css
git commit -m "refactor(report): merge digest + chart + stats into one Overview panel"
```

---

## Task 3: Remove the widget-type picker (Zone 3, part 1)

**Files:**
- Modify: `page-report-detail.jsx:565-572` (delete `insertReportWidget` function)
- Modify: `page-report-detail.jsx:758-771` (delete the `ai-home-widget-picker` JSX block)

**Interfaces:**
- Consumes: nothing new.
- Produces: nothing new (pure deletion). `.ai-home-widget-picker` / `.ai-home-widget-tab` CSS rules in `styles.css` are left untouched (still used by `page-home.jsx`).

- [ ] **Step 1: Delete the `insertReportWidget` function**

In `page-report-detail.jsx`, find (around line 565-572):

```jsx
  const insertReportWidget = (type) => {
    let w;
    if (type === "chart") w = buildTrendChartPayload(profile);
    else if (type === "metrics") w = buildReportMetricsPayload(profile);
    else if (type === "table") w = buildTopicsTablePayload(profile);
    else w = buildReportInsightPayload(profile, brandId);
    setReportWidgets((prev) => [w, ...prev]);
  };
```

Delete this function entirely.

- [ ] **Step 2: Delete the widget-picker JSX block**

In `page-report-detail.jsx`, find (around line 758-771):

```jsx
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

```

Delete this block entirely (including the trailing blank line before the pending-widgets banner).

- [ ] **Step 3: Manual verification**

Reload the preview. Confirm the row of "Chart / Metrics / Table / Insight" buttons under the composer chips is gone, and the pending-widgets confirm banner (when it appears, after Task 4's verification) is now the very next element after the composer card.

- [ ] **Step 4: Commit**

```bash
git add page-report-detail.jsx
git commit -m "refactor(report): remove redundant widget-type picker"
```

---

## Task 4: Remove the chat thread, add a composing state to Send (Zone 3, part 2)

**Files:**
- Modify: `page-report-detail.jsx:500-563` (remove `idRef`/`thread` state, simplify `submitComposerQuery`)
- Modify: `page-report-detail.jsx:509-520` (remove `setThread([])` from the reset effect)
- Modify: `page-report-detail.jsx:713-716` (Send button: add composing state)
- Modify: `page-report-detail.jsx:721-756` (delete the `ai-home-thread` JSX block)
- Modify: `styles.css` (add a small spin keyframe near `.ai-home-composer-bar`, around line 5989)

**Interfaces:**
- Consumes: `composeFromReportQuery` (unchanged, still returns `{ tools, widgets, summary }` — `tools.length` is read for timing only, `summary` is no longer read anywhere).
- Produces: nothing new consumed by later tasks. `runningId` remains a truthy/falsy flag consumed by the existing `disabled={!!runningId}` checks on the textarea and chip buttons — unchanged usage, just no longer a thread-entry id.

- [ ] **Step 1: Remove `idRef` and `thread` state**

In `page-report-detail.jsx`, find (around line 500-507):

```jsx
  const boardKey = `gaio.report.${brandId}.${scanKey}.widgets`;
  const pinnedKey = `gaio.report.${brandId}.${scanKey}.pinned`;
  const idRef = useRef(1);

  const [composerText, setComposerText] = useState("");
  const [thread, setThread] = useState([]);
  const [runningId, setRunningId] = useState(null);
  const [pendingWidgets, setPendingWidgets] = useState([]);
```

Replace with:

```jsx
  const boardKey = `gaio.report.${brandId}.${scanKey}.widgets`;
  const pinnedKey = `gaio.report.${brandId}.${scanKey}.pinned`;

  const [composerText, setComposerText] = useState("");
  const [runningId, setRunningId] = useState(null);
  const [pendingWidgets, setPendingWidgets] = useState([]);
```

- [ ] **Step 2: Remove the thread reset from the boardKey/pinnedKey effect**

In `page-report-detail.jsx`, find (around line 509-520):

```jsx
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
```

Replace with:

```jsx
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
  }, [boardKey, pinnedKey]);
```

- [ ] **Step 3: Simplify `submitComposerQuery`**

In `page-report-detail.jsx`, find (around line 536-563):

```jsx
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
```

Replace with:

```jsx
  const submitComposerQuery = useCallback((text) => {
    const trimmed = (text || "").trim();
    if (!trimmed || runningId) return;

    const composed = composeFromReportQuery(trimmed, profile, brandId);
    setRunningId(true);
    setComposerText("");

    const afterTools = 350 * composed.tools.length + 220;
    setTimeout(() => {
      setPendingWidgets((prev) => [...composed.widgets, ...prev]);
      setRunningId(null);
    }, afterTools);
  }, [runningId, profile, brandId]);
```

- [ ] **Step 4: Add a composing state to the Send button**

In `page-report-detail.jsx`, find (around line 713-716):

```jsx
                  <button type="submit" className="btn btn-primary btn-sm" disabled={!composerText.trim() || !!runningId}>
                    <Icon name="send" size={13} /> Send
                  </button>
```

Replace with:

```jsx
                  <button type="submit" className="btn btn-primary btn-sm" disabled={!composerText.trim() || !!runningId}>
                    {runningId ? (
                      <><Icon name="refresh" size={13} className="ai-composer-spin" /> Composing…</>
                    ) : (
                      <><Icon name="send" size={13} /> Send</>
                    )}
                  </button>
```

- [ ] **Step 5: Delete the thread JSX block**

In `page-report-detail.jsx`, find (around line 721-756):

```jsx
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

```

Delete this block entirely (including the trailing blank line before the widget-picker's former location — Task 3 already removed the picker itself, so this leaves the pending-widgets banner directly after the composer `</section>`).

- [ ] **Step 6: Add the spin keyframe CSS**

In `styles.css`, right after the `.ai-home-composer-bar` rule (around line 5989), add:

```css
.ai-composer-spin {
  animation: ai-composer-spin 0.8s linear infinite;
}

@keyframes ai-composer-spin {
  to { transform: rotate(360deg); }
}
```

- [ ] **Step 7: Manual verification**

Reload the preview at `spa.html#/brand-intelligence-report/skilling/scan-3`:
- Type "show my gaps" into the composer and press Send (or click the "Show gaps in skilling" chip).
- Confirm no chat-bubble thread appears; instead the Send button briefly shows a spinning refresh icon and "Composing…", textarea and chips are disabled during that window.
- After the delay, confirm the pending-widgets confirm banner ("Gaio composed 2 widgets...") appears with working "Add to board" / "Dismiss" buttons, same as before this task.
- Confirm accepted widgets still render in the feed below with working pin/refresh/remove icons, and still persist across a page reload (`localStorage` keys unchanged).

- [ ] **Step 8: Commit**

```bash
git add page-report-detail.jsx styles.css
git commit -m "refactor(report): drop chat-thread UI, show composing state on Send"
```

---

## Task 5: Add a Topics section heading (Zone 4)

**Files:**
- Modify: `page-report-detail.jsx:817-833` (add heading row, remove the old bottom "Add topic" block)
- Modify: `styles.css` (add `.report-topics-head`, near `.report-topics` around line 2976)

**Interfaces:**
- Consumes: nothing new.
- Produces: nothing new consumed by later tasks.

- [ ] **Step 1: Add the heading row and remove the old bottom button**

In `page-report-detail.jsx`, find (around line 817-833):

```jsx
        <section className="report-topics" data-od-id="report-topics">
          {profile.topics.map((topic, ti) => (
            <TopicPanel
              key={ti}
              topic={topic}
              brandId={brandId}
              open={openTopics.has(topic.name)}
              onToggle={() => toggleTopic(topic.name)}
            />
          ))}
        </section>

        <div className="report-add-topic">
          <button type="button" className="btn btn-ghost btn-sm">
            <Icon name="plus" size={13} /> Add topic
          </button>
        </div>
```

Replace with:

```jsx
        <div className="report-topics-head">
          <h2 className="t-h3">Topics</h2>
          <button type="button" className="btn btn-ghost btn-sm">
            <Icon name="plus" size={13} /> Add topic
          </button>
        </div>
        <section className="report-topics" data-od-id="report-topics">
          {profile.topics.map((topic, ti) => (
            <TopicPanel
              key={ti}
              topic={topic}
              brandId={brandId}
              open={openTopics.has(topic.name)}
              onToggle={() => toggleTopic(topic.name)}
            />
          ))}
        </section>
```

- [ ] **Step 2: Add the heading-row CSS**

In `styles.css`, right after the `.report-topics` rule (around line 2981), add:

```css
.report-topics-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}
```

- [ ] **Step 3: Manual verification**

Reload the preview. Confirm a "Topics" heading with an "+ Add topic" ghost button now renders directly above the accordion list (not below it), and that expand/collapse plus question-row navigation are unaffected.

- [ ] **Step 4: Commit**

```bash
git add page-report-detail.jsx styles.css
git commit -m "refactor(report): add Topics section heading, relocate Add topic"
```

---

## Task 6: Full-page verification pass

**Files:** none (verification only)

**Interfaces:** none

- [ ] **Step 1: Start the preview server**

Use the `gaio-dashboard` launch config (`python3 -m http.server 4173`), confirm it's serving at `http://localhost:4173`.

- [ ] **Step 2: Walk both brand profiles**

- `spa.html#/brand-intelligence-report/skilling/scan-1` through `scan-3` — confirm each scan tab shows its own Overview panel numbers and its own composer board (per-scan `localStorage` isolation, unchanged from before this plan).
- `spa.html#/brand-intelligence-report/korvo/scan-1` and `scan-2` — confirm the Turkish-language topic/question text renders correctly in the Overview aside and the Topics accordion.

- [ ] **Step 3: Responsive check**

Resize the browser to ~700px wide on both brands. Confirm: header wraps cleanly, the Overview grid collapses to one column (chart above, AI-read/stats below), the composer and widget feed remain single-column as before, and the Topics accordion is unaffected.

- [ ] **Step 4: Regression check on `/home`**

Load `spa.html#/home`. Confirm it renders identically to before this plan (this plan added new CSS classes but did not edit any shared `.ai-home-*`/`.card`/`.btn-*` rule that `/home` also uses).

- [ ] **Step 5: Screenshot for the record**

Take a screenshot of `spa.html#/brand-intelligence-report/skilling/scan-3` at desktop width and compare it side-by-side against the approved Stitch mockup — confirm the 4-zone order and general proportions match (chart/aside split, composer below, topics last).

## Provenance

Formalized by Open Design from candidate 2086e8b4-0a04-4336-8038-74ce059d3525.
