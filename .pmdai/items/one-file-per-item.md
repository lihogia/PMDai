---
title: Item status is inconsistent across projects - one md file per item with an explicit status?
type: backlog
status: backlog
created: 2026-12-23
---

# Item status is inconsistent across projects - one md file per item with an explicit status?

## Problem

In PMDai's own backlog, statuses are reliable: each item is a file in `.pmdai/items/` with `status:` in its
frontmatter, set on purpose. In other projects, statuses don't follow the real state of the work consistently,
because PMDai has to guess them from free-form tracker files:

- the heading a line sits under (Done / To do / Still open...), and a line that isn't moved stays in its old status;
- checkboxes `[ ]` / `[x]`, or numbered parts with a "**Done**" line (only some sections use either);
- table rows, sometimes with a Status column;
- BMad specs and `sprint-status.yaml`, which can disagree (PMDai takes the more advanced one);
- live status from Claude sessions (investigating / implementing), which depends on the item being named.

Each project (and each Claude session) writes these differently, so the same kind of progress shows as Backlog in one
place and In progress or Done in another.

## Idea to evaluate

Make every backlog item and bug a markdown file with an explicit status, like `.pmdai/items/`:

```
---
title: Room page improvements
type: backlog | bug | task
status: backlog | ready | in-progress | review | done
priority: high
created: 2026-11-17
---
```

## Questions to answer

- Where do the files live: `.pmdai/items/` in every project, or a `backlog/` folder the project already knows?
- Migration: convert existing trackers (BACKLOG.md, seo-audit/status.md...) into item files once, keep the tracker as a
  generated summary, or keep both and treat the tracker as read-only history?
- Who updates `status:`: Claude (a rule in each project's CLAUDE.md, the PMDai hook reminding it to update the file
  when work starts / ends), PMDai (Board drag-and-drop writing the file), or both?
- What happens to derived status (parts done, Claude activity): still shown as a hint next to the written status,
  or a prompt to update the file?
- BMad projects: keep specs + `sprint-status.yaml` as the source, or sync them into the same shape?
