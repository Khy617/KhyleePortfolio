# Portfolio Template (Blueprint Style)

A single-file HTML portfolio styled like an engineering drawing sheet, with a
"Sheet / Blueprint" toggle that flips the page like a real blueprint negative.
No build tools, no dependencies to install — just one `index.html` file.

## 1. Fill in your info

Open `index.html` in any text editor and replace the placeholder text:

- **Title block** (top): your name, major/minor/certificate, one-sentence bio,
  and contact info.
- **Specification** (skills): swap the three category labels and skill lists.
- **Revision History** (experience): each `<tr>` is one job/role. Add or
  remove rows as needed — keep the Rev letters in order (A, B, C...).
- **Project Sheets**: each `.project` block is one project. Swap the SVG
  line-art (or replace with a real photo — see below), the title, dates, and
  bullets. The `<li class="todo">` lines are reminders to add real
  numbers/outcomes — delete them once filled in, or leave them as a personal
  to-do.
- **Leadership**: each `.chip` is one org/role.
- **Footer**: update the name and contact line.

### Swapping in a real photo instead of the line-art

Replace the `<svg>...</svg>` block inside `.project-art` with:
```html
<img src="images/your-photo.jpg" alt="Description of your project" style="width:100%; height:auto;">
```
Put your image files in an `images/` folder next to `index.html`.

## 2. Put it on GitHub Pages (free hosting)

1. Create a GitHub account if you don't have one: https://github.com/join
2. Create a new repository:
   - Click the **+** in the top right → **New repository**.
   - Name it `your-username.github.io` (replace `your-username` with your
     actual GitHub username, exactly — this exact name is what makes GitHub
     serve it as a website).
   - Set it to **Public**. Leave "Add a README" unchecked.
   - Click **Create repository**.
3. Upload your file:
   - On the new repo page, click **Add file → Upload files**.
   - Drag in your `index.html` (and an `images/` folder if you have one).
   - Scroll down, click **Commit changes**.
4. Turn on Pages:
   - Go to the repo's **Settings** tab → **Pages** (left sidebar).
   - Under "Build and deployment," Source should be **Deploy from a branch**.
   - Branch: `main`, folder: `/ (root)`. Click **Save**.
5. Wait 1–2 minutes, then visit `https://your-username.github.io`. That's
   your live site.

Any time you want to update the site, go back to the repo, click on
`index.html`, click the pencil (edit) icon, make your changes, and commit —
the live site updates automatically within a minute or two.

## 3. For two people sharing this template

Each person should make their **own** repository named `their-username.github.io`
(GitHub Pages requires the repo name to match the account name for a personal
site, so this can't be shared between two accounts). The easiest path:

1. Person A creates their repo and site by following the steps above.
2. Person B downloads the same `index.html` template (starting from this
   original file, not Person A's filled-in version) and repeats the steps in
   their own new repo.

That's it — no shared repo needed, and no risk of overwriting each other's edits.
