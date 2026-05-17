# CSV Allocator

A single-page browser tool for filtered allocation. Distribute rows from any CSV across configurable buckets, set per-bucket caps, and relax filters per-bucket when supply runs short.

**No install. No server. No data ever leaves your browser.**

## Why?

Any time you need to distribute items across buckets with a cap per bucket (leads to sales reps, customers to partners, deliveries to drivers, students to sections), you end up writing the same SQL or pandas script. Filter the population, decide how many each bucket gets, deal with the buckets that can't be filled because your filters were too strict.

This tool turns that recurring chore into a three-step UI that runs in a browser tab. It auto-detects which columns are which, lets you filter with multi-selects, exclusion toggles, and numeric ranges, and (the actually clever bit) when a bucket falls short, it tells you exactly which filter values to relax to make up the gap, ranked by marginal customer recovery.

## Use cases

- **Sales ops**: Distribute new leads across reps with a weekly quota
- **Customer success**: Allocate enterprise accounts to CSMs by region and tier
- **Operations**: Assign deliveries to drivers with route and capacity filters
- **Support**: Route tickets to agents matching skills and language
- **Education**: Place students into sections with seat caps
- **Research**: Distribute audit samples or survey respondents to reviewers
- **Marketing**: Split a list of contacts across campaigns or A/B groups

If you have a CSV and a "give me N rows per bucket, but only the ones matching these filters" problem, this tool is for you.

## Features

- **Bring any CSV**: no schema requirements, no required column names
- **Smart defaults**: auto-detects which column is the bucket, which is the item, and which others are useful filters, all from a quick statistical profile of your data
- **Three filter types** per column:
  - **Multi-select** for categorical (e.g. priority bucket, region, segment)
  - **Exclusion toggle** for "skip rows where this column has a value" (e.g. already-processed flag)
  - **Numeric range** with min/max bounds
- **Per-bucket quota** with one-click "apply N to all"
- **Shortfall detection**: banner shows how many buckets can't be filled and by how much
- **Per-bucket filter relaxation**: for any short bucket, see ranked suggestions like _"include Priority P5 to gain 12 more matches"_; tick them per-bucket without affecting others
- **Bucket-list upload**: drop a second CSV to restrict allocation to a specific subset of buckets
- **Multiple exports**: full allocated CSV (preserves all original columns), allocation summary, plain ID list, or clipboard copy
- **Reproducible**: sort by original CSV order, random, or any column you choose
- **Local, private**: everything runs in the browser via PapaParse; nothing is uploaded anywhere

## Quick start

1. **Download** `index.html` (one file, ~110 KB)
2. **Open it** in any modern browser (double-click, or drag into a tab)
3. **Drop your CSV** onto the page
4. **Review the auto-detected configuration**: change the bucket / item / label columns or filter setup if needed
5. **Filter** in step 2
6. **Set the per-bucket quota** in step 3 and export

That's it. There's no installation, no build step, no dependencies to fetch (PapaParse is loaded once from a CDN).

## How it works

### Step 1: Upload & configure

Drop a CSV. The tool parses it locally with PapaParse and analyzes every column:

- Unique value count
- Percentage of blank cells
- Whether all non-blank values are numeric, and if so the min/max range
- A few example values

Based on that profile, it auto-picks:

| Role | How it's chosen |
|------|------------------|
| **What to allocate** (items) | Column whose name ends in `id` or `_id` with high uniqueness; falls back to the most unique column |
| **Allocate to** (buckets) | Column whose name contains `site`, `partner`, `store`, `branch`, `region`, `team`, `rep`, or `agent`; falls back to a medium-cardinality column |
| **Display label** (optional) | Column with `name`, `title`, `label`, or `partner` in the name and matching cardinality to the bucket column |

You see a filter-configuration table with one row per column showing the profile pills and an editable type dropdown. Suggested filters are pre-ticked with sensible types. Override anything; uncheck what you don't need.

### Step 2: Filter

The filter sidebar is generated from your configuration. Multi-select filters have a Select all / Deselect all bulk row at the top. Exclusion filters are an on/off toggle. Range filters take min/max numeric input.

At the top of the sidebar, the **allocate-to filter** is special: in addition to manual selection, you can drop a separate CSV of just the bucket values you want to scope to. Mismatches are reported (so if your CSV has 50 site IDs and only 47 are in the base, you'll know which three aren't).

The live count updates as you filter, plus a sortable table of every bucket showing how many matching items are in scope vs. how many are in the bucket in total.

### Step 3: Allocate & export

Set the per-bucket quota (the **N**). Each bucket gets up to N matching items. Order is your pick: original CSV order, random shuffle, or by any column ascending/descending.

For any bucket that falls short, click **+ Relax** to see ranked filter relaxation suggestions.

Ticking a suggestion relaxes that filter **only for this bucket**, so you can be precise: maybe Site A can include lower-priority leads but Site B can't.

Three one-click bulk actions also handle common cases:

- **Auto-cap to available**: for every short bucket, set N = available (no relaxation)
- **Drop blanket N to fit all**: finds the minimum available across non-empty buckets and sets N globally
- **Reset** per-row: return any manually changed bucket to the blanket N

Then export:

- **Allocated rows (CSV)**: full original columns for every selected row
- **Allocation summary (CSV)**: one row per bucket: requested, allocated, shortfall, relaxations applied
- **Item IDs only (txt)**: just the item-column values, one per line
- **Copy IDs to clipboard**: same, ready to paste

## Filter types

| Type | What it does | When to use |
|------|--------------|-------------|
| **Multi-select** | Row passes if the column's value is in your selected set | Categorical columns like priority, region, segment, status |
| **Exclusion toggle** | When on, rows where this column has any non-empty value are skipped | "Already allocated" flags, "do-not-contact" markers, "archived" timestamps |
| **Numeric range** | Min/max bounds (either can be open). Rows with non-numeric or blank values are excluded when any bound is set | Amounts, scores, counts, dates as YYYYMMDD numbers |

Filter relaxation is supported for multi-select and exclusion. Range filters are not auto-relaxed (too many degrees of freedom; adjust the bounds globally instead).

## Privacy & data handling

- **The CSV never leaves your browser tab.** Parsing happens in-page via PapaParse
- **No analytics, no telemetry, no error reporting.** Open DevTools and watch the Network panel. You'll see exactly one request, for the PapaParse library, which loads once and is cached
- **No localStorage or cookies** are written by the tool
- **The HTML is auditable.** It's one file (~110 KB), and 95% of it is the JavaScript you can read for yourself

## Tech stack

- **One HTML file.** That's it
- [PapaParse](https://www.papaparse.com/) for streaming CSV parsing
- Vanilla JavaScript, no framework, no build step
- Custom CSS (no Tailwind, no Bootstrap). The design uses Fraunces, Public Sans, and JetBrains Mono from Google Fonts

No `node_modules`, no webpack, no transpile. Open the file in a browser and it runs.

## Browser support

Tested on:

- Chrome / Edge 90+
- Firefox 88+
- Safari 14+

Requires ES2020+ features (optional chaining, nullish coalescing). Should work in any browser from 2021 onward. Not designed for IE.

## File size limits

- CSVs up to **~200 MB** parse comfortably in browsers with at least 4 GB of RAM
- Beyond that, browser memory becomes a concern. The tool will warn if parsing fails
- The number of unique bucket values is more constraining than the row count: keep buckets under ~10,000 for snappy UI; allocations themselves handle 100K+ rows fine

## Contributing

PRs and issues welcome. The codebase is intentionally simple:

- HTML, CSS, and JavaScript all in one file
- No build step to wrestle with
- Single source of truth, easy to grep

For bug reports, please include:

- Browser and version
- A snippet of the CSV that triggered the issue (or schema description if it's sensitive)
- What you expected vs. what happened

## Acknowledgments

Built originally for an internal allocation problem at scale, then generalized when it became clear the same shape of problem comes up everywhere. Inspired in spirit by a single-file utility like [csvkit](https://csvkit.readthedocs.io/).
