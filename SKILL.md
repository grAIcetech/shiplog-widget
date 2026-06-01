---
name: shiplog-widget
description: >
  Renders an inline session deliverables dashboard and maintains a persistent shiplog across all Claude surfaces.
  Triggers on: "show me what we built", "session summary", "what did we ship", "shiplog", "deliverables",
  "status", "what did we do", "end of session", "wrap up", or when the user is wrapping up a productive session.
  Also triggers proactively when Claude detects it has created 3+ deliverables and the conversation appears to
  be winding down. Works in Cowork, Dispatch, Claude Code, and Claude.ai chat. Use this skill whenever the user
  asks about what was accomplished, wants a visual summary, or you notice a session produced multiple outputs
  and the user seems to be finishing up. NOT for simple Q&A conversations with no file creation.
---

# Shiplog Widget

A cross-surface deliverables tracker. It logs what Claude builds during a session and renders a visual dashboard on demand or at session end.

## Source of truth

All deliverable data lives in a single JSON file:

```
~/Documents/Claude/Projects/shiplog.json
```

This file persists across sessions and surfaces. Every Claude session that creates deliverables writes to it, and any session can render the dashboard from it.

## Modes

### Log mode — recording deliverables

As you create files, push repos, build skills, or produce artifacts during a session, append an entry to shiplog.json. Do this quietly — there is no need to announce each append unless the user asks.

Each entry uses this schema:

```json
{
  "id": "entry-NNN",
  "date": "YYYY-MM-DD",
  "session_type": "dispatch|cowork|claude_code|chat",
  "name": "Human-readable name",
  "description": "One-line summary of what this deliverable is",
  "type": "github_repo|file|notion_page|slack_message|skill|database|other",
  "status": "done|waiting|in_progress",
  "location": "URL, file path, or other identifier",
  "project": "Project name or category"
}
```

Rules for logging:

- Generate a sequential ID based on the highest existing ID (entry-001, entry-002, etc.)
- Set the date to today
- Detect session_type from the environment: check for Cowork tools, Dispatch context, Claude Code CLI, or default to "chat"
- Infer type from what was created — a GitHub push is github_repo, a written file is file, a Notion page is notion_page, etc.
- Set status to "done" unless the item requires user action (use "waiting") or is still being worked on (use "in_progress")
- Include the file path, URL, or other location so the user can find the deliverable later
- Group items by project when the user is working within a named project context
- Update last_updated with the current ISO 8601 timestamp after each write

### Render mode — displaying the dashboard

Triggered on demand ("what did we ship?") or at session end.

**Step 1: Read shiplog.json.** Filter to the relevant entries — today's date by default, or whatever date/range the user specifies.

**Step 2: Choose the rendering format.** Follow the rendering decision tree in the "Rendering decision" section below. The format depends on whether the user is on mobile or desktop and which surface they are using.

**Step 3: Highlight items waiting on the user.** Regardless of rendering format, call out "waiting" items separately so the user sees what needs their attention.

## Session lifecycle

### At session start

If shiplog.json exists at ~/Documents/Claude/Projects/shiplog.json, read it silently. This gives you context about recent work across surfaces without interrupting the user.

If the file does not exist, create it:

```json
{
  "entries": [],
  "last_updated": null
}
```

### During the session

Append entries as deliverables are created. Keep the appends silent. If the user asks "what have we done so far?" at any point mid-session, render the dashboard with the current session's entries.

### At session end

When the conversation is winding down (the user says "thanks", "that's it", "we're done", etc.) or when you detect 3+ deliverables have been created and the pace is slowing:

1. Read shiplog.json
2. Filter to today's entries
3. Render the dashboard
4. Mention any items with "waiting" status so the user knows what needs their attention next

## Rendering decision

Before rendering the shiplog, determine the user's environment. This decides which output format to use.

### Step 1 — Detect the environment

If you do not already know the user's device, ask once per session: "Are you on mobile or at your computer?" Remember the answer for the rest of the session — do not ask again.

If the user does not answer directly, read context clues:

- Voice-to-text artifacts (typos, run-on sentences, "um", missing punctuation) suggest mobile
- File path references, terminal screenshots, or code blocks suggest desktop
- Short messages with autocorrect patterns suggest mobile
- When in doubt, default to PNG image attachment — it works everywhere

### Step 2 — Apply the rendering rules

**Mobile Dispatch (Android/iOS):** Inline widgets and SVGs do not render on mobile Dispatch. Generate the shiplog visual as a PNG image using Python (PIL/Pillow). Design the image to match the widget template layout — metric cards at top, GitHub repos, other deliverables, waiting section at bottom. Use a clean white background, the same font sizing hierarchy (24px numbers, 15px names, 12px descriptions), and colored status badges. Save the PNG to the working directory and attach it via SendUserMessage. This is the only format that works reliably on mobile.

**Desktop Dispatch / Cowork:** Use show_widget to render the inline HTML widget. Read `references/widget-template.md` for the full template. Use title "session_shiplog" and loading messages like "Tallying today's cargo" and "Hoisting the shiplog flag". Full interactivity and light/dark mode support are available.

**Claude.ai chat:** Generate a markdown summary table (see format below). If HTML artifacts are available, create an artifact using the widget template HTML instead.

```
## Shiplog — May 30, 2026

**Shipped:** 15 | **GitHub:** 5

### GitHub repos
| Repo | Description | Status |
|------|-------------|--------|
| shiplog-widget | Deliverables dashboard skill | done |

### Other deliverables
| Name | Type | Description | Status |
|------|------|-------------|--------|
| Brand guidelines | file | grAIce voice and tone guide | done |
| Content calendar | notion_page | Q3 content plan | waiting |
```

**Claude Code (terminal):** Print a formatted text table using box-drawing characters or simple aligned columns. Terminal users expect text, not images. Example:

```
┌─────────────────────────────────────┐
│  Shiplog — May 30, 2026            │
│  Shipped: 17  │  GitHub: 4         │
├─────────────────────────────────────┤
│  REPOS                             │
│  ✓ shiplog-widget                  │
│  ✓ graice-workflow-checklist       │
│  ✓ internal-comms                  │
│  ✓ stripe-webhook-handler          │
├─────────────────────────────────────┤
│  FILES & OTHER                     │
│  ✓ grAIce brand voice guidelines   │
│  ✓ Cowork setup guide              │
│  ⧖ Testimonials landing page       │
├─────────────────────────────────────┤
│  WAITING ON YOU                    │
│  ⌛ Content calendar Q3            │
└─────────────────────────────────────┘
```

### Step 3 — Remember the preference

Store the detected environment (mobile or desktop) for the rest of the session. Every subsequent shiplog render in this session uses the same format without re-asking.

## Notion sync

After writing to shiplog.json, check whether the Notion MCP is connected (look for notion-search or notion-create-pages tools).

If the Notion MCP is available:

1. Search for a database named "Shiplog" or "Ship Log"
2. If found, push any new entries as pages to that database — map the shiplog fields to Notion properties
3. If not found, skip silently — do not create the database automatically

Notion sync is optional and should never block the main logging or rendering flow.

## Image registry

Every time Claude generates a visual or image during a session — diagrams, charts, PNG renders of the shiplog, mockups, illustrations — log it to the image registry:

```
~/Documents/Claude/Projects/grAIce-QA/image-registry.json
```

This tracks all generated visuals across sessions so nothing gets lost and published images can be traced back to their source prompt.

### When to log

Append an entry immediately after generating any image file (PNG, SVG saved to disk, PDF with visual content). This includes shiplog PNG renders on mobile, diagrams created during a session, charts, mockups, and any other visual output.

### Entry schema

```json
{
  "id": "img-NNN",
  "project": "Project this image belongs to",
  "filename": "the-filename.png",
  "date_created": "YYYY-MM-DD",
  "prompt_used": "The exact prompt or description used to generate this image",
  "location": "~/Documents/Claude/Projects/path/to/file.png",
  "published": false,
  "published_to": [],
  "description": "One-line summary of what the image shows"
}
```

### Rules

- Generate a sequential ID based on the highest existing ID (img-001, img-002, etc.)
- Capture the exact prompt or task description that led to the image being created — this makes it possible to regenerate or iterate later
- Set published to false initially. Update it to true and add the destination to published_to when the image is used externally (pushed to a GitHub README, posted on LinkedIn, attached to a Notion page, etc.)
- If the registry file does not exist, create it with an empty images array and a null last_updated field
- Update last_updated with the current ISO 8601 timestamp after each write
- The registry file lives in the grAIce-QA directory alongside other quality assurance files

### Relationship to the shiplog

The image registry and the shiplog are separate files with separate purposes. The shiplog tracks deliverables (what was built). The image registry tracks visuals (what was rendered). An image that is also a deliverable gets entries in both files — one in shiplog.json as a file-type entry, one in image-registry.json with the generation metadata.

## Filtering

By default, render today's entries. Also support these filters when the user asks:

- "show me everything" — all entries across all dates
- "this week" or "last 7 days" — filter by date range
- "the grAIce OSS project" or any project name — filter by project field
- A specific date like "May 28" — filter to that date
- "what's waiting" — show only entries with status "waiting"

## Widget design reference

Before generating the inline widget, always read `references/widget-template.md`. It contains the exact HTML structure, CSS variables, icon mappings, and layout rules. The template is calibrated for the visualize system and handles both light and dark mode automatically through CSS variables.

Key design principles:

- Mobile-first: 380px max width, 2-column metric cards maximum
- Transparent outer background — the host provides the background
- All colors via CSS variables (--color-text-primary, --color-background-secondary, etc.)
- Tabler outline icons only: ti-ship, ti-brand-github, ti-file, ti-notebook, ti-database, ti-wand, ti-package, ti-check, ti-clock, ti-user, ti-message
- Status badges: done = success colors, waiting = warning colors, in_progress = info colors
- GitHub repos grouped at the top in their own section
- Items with "waiting" status flagged separately at the bottom
- Sentence case everywhere — no ALL CAPS in content
- Two font weights only: 400 (regular) and 500 (bold)
- No gradients, shadows, or decorative effects
