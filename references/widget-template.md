# Widget Template Reference

This file contains the exact HTML template and design rules for the shiplog dashboard widget. Read this before generating the widget with show_widget.

## Rendering rules

- The widget renders inline via show_widget / visualize with `title: "session_shiplog"`
- Use loading messages: `["Tallying today's cargo", "Hoisting the shiplog flag"]`
- All HTML goes in the `widget_code` parameter — no DOCTYPE, html, head, or body tags
- Begin with a visually-hidden h2 for screen readers
- No HTML comments anywhere in the output
- No emoji — use Tabler outline icons only
- No gradients, shadows, blur, or decorative effects
- Outer container must have transparent background
- Sentence case everywhere
- Two font weights: 400 (regular) and 500 (bold) — never 600 or 700
- Maximum 2 columns at 380px width
- Round all displayed numbers

## Icon mapping by type

Use Tabler outline icons. Never use -filled variants.

| Deliverable type | Icon class | Size |
|-----------------|------------|------|
| github_repo | ti-brand-github | 16px |
| file | ti-file | 16px |
| notion_page | ti-notebook | 16px |
| slack_message | ti-message | 16px |
| skill | ti-wand | 16px |
| database | ti-database | 16px |
| other | ti-package | 16px |

All icons get `aria-hidden="true"` and `color: var(--color-text-secondary)`.

## Status badge mapping

| Status | Background | Text color |
|--------|-----------|------------|
| done | var(--color-background-success) | var(--color-text-success) |
| waiting | var(--color-background-warning) | var(--color-text-warning) |
| in_progress | var(--color-background-info) | var(--color-text-info) |

Badge styles: `font-size: 11px; padding: 3px 8px; border-radius: var(--border-radius-md); flex-shrink: 0; white-space: nowrap;`

Display "done", "waiting", or "in progress" as the badge label (use a space in "in progress" for readability).

## Complete HTML template

Below is the full widget HTML. Replace the example data with actual entries from shiplog.json. Omit sections that have no entries (if there are no GitHub repos, skip that section entirely; if nothing is waiting, skip the waiting section).

```html
<h2 class="sr-only">Session deliverables dashboard showing items shipped and their status</h2>
<div style="padding: 1rem 0; max-width: 380px;">
  <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 1rem;">
    <div style="display: flex; align-items: center; gap: 8px;">
      <i class="ti ti-ship" style="font-size: 20px; color: var(--color-text-primary);" aria-hidden="true"></i>
      <span style="font-size: 16px; font-weight: 500; color: var(--color-text-primary);">Today's shiplog</span>
    </div>
    <span style="font-size: 12px; color: var(--color-text-tertiary);">May 30, 2026</span>
  </div>

  <div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-bottom: 1.5rem;">
    <div style="background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 1rem;">
      <div style="font-size: 13px; color: var(--color-text-secondary);">Shipped</div>
      <div style="font-size: 24px; font-weight: 500; color: var(--color-text-primary);">15</div>
    </div>
    <div style="background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 1rem;">
      <div style="font-size: 13px; color: var(--color-text-secondary);">GitHub</div>
      <div style="font-size: 24px; font-weight: 500; color: var(--color-text-primary);">5</div>
    </div>
  </div>

  <div style="font-size: 11px; font-weight: 500; color: var(--color-text-tertiary); letter-spacing: 0.05em; margin-bottom: 8px;">GitHub repos</div>

  <div style="display: flex; align-items: center; justify-content: space-between; padding: 8px 0; border-bottom: 0.5px solid var(--color-border-tertiary);">
    <div style="display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1;">
      <i class="ti ti-brand-github" style="font-size: 16px; color: var(--color-text-secondary); flex-shrink: 0;" aria-hidden="true"></i>
      <div style="min-width: 0; flex: 1;">
        <div style="font-size: 15px; font-weight: 500; color: var(--color-text-primary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">repo-name</div>
        <div style="font-size: 12px; color: var(--color-text-secondary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">One-line description of the repo</div>
      </div>
    </div>
    <span style="font-size: 11px; padding: 3px 8px; border-radius: var(--border-radius-md); background: var(--color-background-success); color: var(--color-text-success); flex-shrink: 0; margin-left: 8px;">done</span>
  </div>

  <div style="font-size: 11px; font-weight: 500; color: var(--color-text-tertiary); letter-spacing: 0.05em; margin-bottom: 8px; margin-top: 1.5rem;">Other deliverables</div>

  <div style="display: flex; align-items: center; justify-content: space-between; padding: 8px 0; border-bottom: 0.5px solid var(--color-border-tertiary);">
    <div style="display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1;">
      <i class="ti ti-file" style="font-size: 16px; color: var(--color-text-secondary); flex-shrink: 0;" aria-hidden="true"></i>
      <div style="min-width: 0; flex: 1;">
        <div style="font-size: 15px; font-weight: 500; color: var(--color-text-primary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">Deliverable name</div>
        <div style="font-size: 12px; color: var(--color-text-secondary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">One-line description</div>
      </div>
    </div>
    <span style="font-size: 11px; padding: 3px 8px; border-radius: var(--border-radius-md); background: var(--color-background-success); color: var(--color-text-success); flex-shrink: 0; margin-left: 8px;">done</span>
  </div>

  <div style="display: flex; align-items: center; justify-content: space-between; padding: 8px 0; border-bottom: 0.5px solid var(--color-border-tertiary);">
    <div style="display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1;">
      <i class="ti ti-notebook" style="font-size: 16px; color: var(--color-text-secondary); flex-shrink: 0;" aria-hidden="true"></i>
      <div style="min-width: 0; flex: 1;">
        <div style="font-size: 15px; font-weight: 500; color: var(--color-text-primary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">Notion page name</div>
        <div style="font-size: 12px; color: var(--color-text-secondary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">One-line description</div>
      </div>
    </div>
    <span style="font-size: 11px; padding: 3px 8px; border-radius: var(--border-radius-md); background: var(--color-background-warning); color: var(--color-text-warning); flex-shrink: 0; margin-left: 8px;">waiting</span>
  </div>

  <div style="font-size: 11px; font-weight: 500; color: var(--color-text-tertiary); letter-spacing: 0.05em; margin-bottom: 8px; margin-top: 1.5rem;">
    <i class="ti ti-user" style="font-size: 14px; vertical-align: -2px; margin-right: 4px;" aria-hidden="true"></i>Waiting on you
  </div>

  <div style="display: flex; align-items: center; justify-content: space-between; padding: 8px 0; border-bottom: 0.5px solid var(--color-border-tertiary);">
    <div style="display: flex; align-items: center; gap: 8px; min-width: 0; flex: 1;">
      <i class="ti ti-notebook" style="font-size: 16px; color: var(--color-text-secondary); flex-shrink: 0;" aria-hidden="true"></i>
      <div style="min-width: 0; flex: 1;">
        <div style="font-size: 15px; font-weight: 500; color: var(--color-text-primary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">Item waiting for user action</div>
        <div style="font-size: 12px; color: var(--color-text-secondary); white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">What the user needs to do</div>
      </div>
    </div>
    <span style="font-size: 11px; padding: 3px 8px; border-radius: var(--border-radius-md); background: var(--color-background-warning); color: var(--color-text-warning); flex-shrink: 0; margin-left: 8px;">waiting</span>
  </div>
</div>
```

## Section logic

When generating the widget from shiplog.json data, apply these rules:

**Header:** Always present. Replace the date with the actual date being shown. If filtering to a range, use the range (e.g., "May 26 – 30, 2026"). Change the label from "Today's shiplog" to "This week's shiplog" or "All-time shiplog" as appropriate.

**Metric cards:** Always present. "Shipped" = total count of all filtered entries. "GitHub" = count of entries where type is "github_repo". If there are no GitHub repos, replace the second card with a different useful metric — for example, the count of entries with status "waiting" labeled "Needs you".

**GitHub repos section:** Only include this section if at least one entry has type "github_repo". List each repo as a row using the ti-brand-github icon and its status badge.

**Other deliverables section:** Only include this section if there are entries that are NOT github_repo type AND have status "done" or "in_progress". List each using the appropriate icon for its type.

**Waiting on you section:** Only include this section if at least one entry has status "waiting". Pull all waiting entries into this section regardless of type. Use the ti-user icon in the section header. These items appear at the bottom of the widget so the user sees them as a clear call to action.

## Generating the widget dynamically

When you render the widget, build the HTML string by:

1. Reading all entries from shiplog.json
2. Filtering to the relevant date/range/project
3. Separating entries into groups: github repos, other done/in-progress items, and waiting items
4. Computing the counts for the metric cards
5. Assembling the HTML sections using the template structure above, replacing example data with real entries
6. Passing the assembled HTML to show_widget with title "session_shiplog"

Each list row follows the same structure: flex container with icon + text block on the left, status badge on the right, and a 0.5px bottom border. The only things that change per row are the icon class, name, description, and badge color/label.
