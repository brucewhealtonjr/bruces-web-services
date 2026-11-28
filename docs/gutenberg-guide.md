# Quick-Start Guide: Using Gutenberg on Bruce's Web Services

Gutenberg is enabled for **Articles** and **Basic Pages** so you can build visual, easy-to-read layouts without writing HTML. **Services** and **Portfolio Projects** continue to use structured fields (starting price, related items, display order) so listings and cards stay consistent automatically.

---

## 1. Creating a New Article or Page with Gutenberg
1. Log in to Drupal admin (`/user/login` or `drush uli`).
2. Go to **Content → Add content → Article** (or **Basic page**).
3. Enter your **Title** at the top.
4. Click the **`+` (Add block)** button (or type `/` on a new line) to insert blocks:
   - **Heading** (`H2` / `H3`) — Keep headings in order for accessibility and SEO.
   - **Paragraph** — Standard body text.
   - **Columns** — Place text beside an image or a **9:16 vertical video**.
   - **Media & Text** — Clean two-column layout with media on one side and text on the other.
   - **YouTube / Embed** — Paste a YouTube URL to embed a 16:9 or 9:16 video cleanly.
   - **Accordion / Details** — Great for FAQs or expandable technical explanations.
   - **Buttons** — Add a call-to-action button linking to `/contact` or a specific `/services/...` page.
5. Open **List View** (top-left three-lines icon, or press `Shift + Alt + O`) to see the outline of every block on the page and drag blocks up or down cleanly.

---

## 2. Adding a Vertical (9:16) Video Beside Explanatory Text
To place a vertical HeyGen or YouTube Short beside explanatory copy on desktop (and stack automatically on phones):
1. Insert a **Columns** block (choose **33 / 66** or **40 / 60**).
2. In the **left column**, add a **YouTube** or **Drupal Media** block with your vertical video.
3. In the **right column**, add your **Heading**, **Paragraphs**, and a **Button** linking to `/contact`.
4. Optional: in the right sidebar under **Advanced → Additional CSS class(es)**, add `video-text-split` to apply our theme's ocean-blue card framing and responsive stacking.

---

## 3. SEO & URL Tips (Built-In!)
- **Automatic Clean URLs (Pathauto):** New articles automatically get `/articles/your-title`, services get `/services/your-title`, and projects get `/projects/your-title`.
- **Meta Tags & Social Previews (Metatag):** In the right sidebar under **Meta tags**, you can customize the SEO description or social sharing preview for any page (or leave defaults, which automatically pull your summary and title).
- **XML Sitemap (Simple Sitemap):** Automatically updates `/sitemap.xml` whenever you publish new pages, services, projects, or articles.

---

## 4. Helpful Keyboard Shortcuts in Gutenberg
- `/` on a blank line — Quick-insert any block (e.g., `/heading`, `/columns`, `/youtube`).
- `Ctrl + K` (Windows) — Command Palette to jump to actions fast.
- `Ctrl + Z` — Undo any block change.
- **Preview** button (top right) — Check desktop and mobile views before clicking **Save**.
