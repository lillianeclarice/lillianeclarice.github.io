# Lilliane Clarice: personal website

This repository holds my website. Every change saved here goes live automatically within a minute or two.

## How to edit the text

1. Open this repository on github.com and click **index.html**.
2. Click the **pencil icon** (Edit this file) at the top right of the file.
3. Press **Ctrl+F** (Cmd+F on a Mac) and search for the words you want to change.
   Each part of the page starts with a marker you can search for, such as `EDIT: ABOUT` or `EDIT: EXPERIENCE`.
4. Change only the words **between** the tags. For example, in
   `<p>I hold a BSc in Computer Science...</p>`
   change the sentence but leave `<p>` and `</p>` alone.
5. Click **Commit changes...**, add a short note (e.g. "Updated experience"), then **Commit changes** again.
6. Wait 1–2 minutes and refresh the website.

### Common edits

| I want to... | Search for | What to do |
|---|---|---|
| Update my LinkedIn link | `linkedin.com/in/` | Replace the address in both places |
| Add a new experience item | `EDIT: EXPERIENCE` | Copy one whole block from `<li>` to `</li>`, paste it below, change the words |
| Change the headline | `class="role"` | Edit the sentence |
| Fill in a placeholder | `[` | Anything in square brackets is waiting for my details |

**Symbols:** write `&amp;` instead of `&` (e.g. `Monitoring &amp; evaluation`). Apostrophes are fine as they are.

## How to change a photo

1. Prepare the new photo as a JPG, ideally under 300 KB (squoosh.app shrinks photos for free).
2. Give it exactly the same name as the one it replaces:
   - `portrait.jpg`: main photo at the top
   - `speaking.jpg`: photo on stage
   - `portrait-seated.jpg`: photo next to the contact details
3. Open the **images** folder in the repository, click **Add file → Upload files**, drop the photo in and commit. It replaces the old one.

## If something breaks

Every saved change is kept. Click **History** (the clock icon) on index.html, open the last version that worked, and copy it back. Or ask Claude to fix the file.
