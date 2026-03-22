Welcome to the job-hunt-daily wiki!

# Nice-to-Have Ideas

A consolidated list of future enhancement ideas collected from issue Nice-to-Have sections. These are out of scope for their parent issues but worth revisiting as the app matures.

---

## ATS Intelligence

> From [[#1 — Add ATS detection and visual indicators](https://github.com/BobbyDarts/job-hunt-daily/issues/1)](https://github.com/BobbyDarts/job-hunt-daily/issues/1)

- ATS-specific tooltips with tips (e.g. "Workday prefers keyword-rich resumes")
- "Open all Workday sites" batch action
- ATS logos instead of text badges

---

## Application Tracking

> From [[#3 — Add manual application logging](https://github.com/BobbyDarts/job-hunt-daily/issues/3)](https://github.com/BobbyDarts/job-hunt-daily/issues/3)

- Export applications to CSV
- Application statistics and analytics dashboard
- Email reminders for follow-up dates
- Calendar integration for scheduled interviews
- Bulk status updates across multiple applications

---

## Performance Monitoring

> From [[#4 — Optimize ATS detection performance](https://github.com/BobbyDarts/job-hunt-daily/issues/4)](https://github.com/BobbyDarts/job-hunt-daily/issues/4)

- Performance monitoring to track render times
- Developer mode to log computation efficiency
- Document the computed-map optimization pattern in CONTRIBUTING.md for reuse

---

## Pre-commit Hooks

> From [[#8 — Add pre-commit hooks with Husky and lint-staged](https://github.com/BobbyDarts/job-hunt-daily/issues/8)](https://github.com/BobbyDarts/job-hunt-daily/issues/8)

- `commitlint` for conventional commit message validation
- Pre-push hook to run tests before pushing
- Branch name validation
- Document bypass instructions (`git commit --no-verify`) for emergencies

---

## Batch Actions

> From [[#9 — Add batch 'Open All' actions by ATS type](https://github.com/BobbyDarts/job-hunt-daily/issues/9)](https://github.com/BobbyDarts/job-hunt-daily/issues/9)

- Keyboard shortcuts: `Shift+W` for Workday, `Shift+G` for Greenhouse, etc.
- "Open unvisited only" option per ATS type
- User preference for max tabs per batch (default: 10)
- Analytics to track most-used ATS types
- Confirmation dialog for large batches ("Open 15 Workday sites?")
- Animation/transition feedback when batch opening

---

## Link Management

> From [[#10 — Add link management with full CRUD operations](https://github.com/BobbyDarts/job-hunt-daily/issues/10)](https://github.com/BobbyDarts/job-hunt-daily/issues/10)

- Drag-and-drop reordering of sites and categories
- Bulk operations (delete multiple, move multiple)
- URL accessibility checker to detect broken links
- Link template packs ("Tech Startup Pack", "Remote-Friendly Pack", etc.)
- Browser extension to add the current page directly
- Category icons and colors

---

## VueUse Integration

> From [[#11 — Migrate to VueUse composables](https://github.com/BobbyDarts/job-hunt-daily/issues/11)](https://github.com/BobbyDarts/job-hunt-daily/issues/11)

- `useClipboard` — "Copy all URLs" feature for bulk opening
- `useShare` — native share API for sharing progress

---

## Command Palette & Keyboard Shortcuts

> From [[#15 — Add command palette and keyboard shortcuts](https://github.com/BobbyDarts/job-hunt-daily/issues/15)](https://github.com/BobbyDarts/job-hunt-daily/issues/15)

- Recently used commands surfaced at the top of the palette
- User-configurable keyboard shortcut bindings

---

## Cloud Sync

> From [[#24 — Add Supabase backend as alternative data layer via repository pattern](https://github.com/BobbyDarts/job-hunt-daily/issues/24)](https://github.com/BobbyDarts/job-hunt-daily/issues/24)

- Multi-device sync via Supabase backend (env-variable driven, no component changes required)
- Authentication (email/password or magic link) when Supabase mode is active
- Migration utility to export localStorage data into Supabase on first login
- Multi-user / shared link lists