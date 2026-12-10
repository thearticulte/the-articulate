# The Articulate — website preview

A responsive front-end prototype for the student-led digital magazine **The Articulate**.

## Open the preview

Open `index.html` in a modern browser. An internet connection is used for the Google Fonts import; the site otherwise runs as static files.

## Included in this prototype

- Editorial-brutalist visual direction with responsive layouts.
- Light/dark theme toggle.
- Magazine homepage, sample story cards and Volume 1 archive placeholder.
- The Pulse updates with category filters.
- Event countdown placeholder (no event date has been supplied yet).
- Contributor section.
- Student submission form preview.
- Editorial dashboard preview for adding/deleting updates, changing a couple of appearance tokens, and viewing/deleting local demo submissions.
- Like, save and share interactions.
- Local browser storage for preview data.

## Important: not production-ready yet

This is a **front-end prototype**, not a live publication platform. The admin dashboard has no real authentication. Submissions, likes, saved items and updates are stored only in the current browser's local storage. They are not private, synchronised, backed up, or accessible to other editors. Do not use it for real student submissions or sensitive information.

Before launch, connect a backend such as Supabase and implement:

1. Supabase Auth for students, owner and editors.
2. Server-enforced role permissions and Row Level Security.
3. Private object storage for student files.
4. Submission review and explicit manual publication.
5. Database-backed articles, volumes, contributors and The Pulse updates.
6. Secure owner succession and editor invitations.
7. Backup/export and restore procedures.

## Suggested next steps

1. Review the visual direction and tell us what to change.
2. Add the real Volume 1 content and approved logo assets.
3. Connect the project to a GitHub repository.
4. Add Supabase only after the page structure is approved.
5. Test all access rules before accepting real submissions.

## Files

- `index.html` — page structure and preview forms.
- `styles.css` — design system and responsive styling.
- `app.js` — prototype interactions and local demo data.
