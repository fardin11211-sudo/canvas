# Canvas

**Developed by Fardin Hossain.**

A free whiteboard for online classes and meeting notes, made for a **mouse or a graphics tablet**.
Everything is saved on your own computer and it costs nothing to run. Notes never leave your device; only a live class you start sends your board to your students.
Use it in the browser (`npm run dev`), or install it as a real program on Windows, Mac or Linux (section 2).

**What makes it different from the tool it replaces**

- **The eraser never deletes an image.** It only removes ink drawn on top. Images, imported PDF pages and locked items are never erased.
- **Lock / unlock anything** (image, shape, text, even ink) so it can't be moved or erased while you draw over it.
- **PDF export is exactly what you see.** Same colours (a black board stays black), same layout, sharp vector ink, correct Bangla text. Page size is customisable; the default is **16:9** (13.33 × 7.5 in, the PowerPoint widescreen size).

---

## 1. Quick start (run it on your computer)

You need this once: **Node.js** (free). Download the **LTS** version from <https://nodejs.org> and install it with the default options.

Then:

1. Unzip `whiteboard-app-source.zip` somewhere, for example `Documents\whiteboard-app`.
2. Open that folder in File Explorer, click the address bar, type `cmd` and press Enter. A black terminal window opens in that folder.
3. Install the parts it needs (takes 1–2 minutes, only the first time):
   ```
   npm install
   ```
4. Start it:
   ```
   npm run dev
   ```
5. Open **<http://localhost:5173>** in Chrome or Edge. Done.

To stop it, press `Ctrl + C` in the terminal. Next time you only need step 2, 4 and 5.

> **Tip:** Chrome and Edge give the best pen-pressure support on Windows. Firefox works too.

---

## 2. Install Canvas as a program (Windows, Mac, Linux)

Canvas comes with a desktop version (built with Electron). It installs like any other software: a setup file,
a Start-menu and desktop shortcut, its own window, and an entry in *Add or remove programs* to uninstall it.
It works fully offline and keeps notes on that computer.

### Try it right now (Windows, no install)
`Canvas-Portable-1.2.0.exe` is included with this delivery. Double-click it and Canvas opens.
Windows SmartScreen may say *"Windows protected your PC"* because the file isn't code-signed: click
**More info → Run anyway**. Notes made in the portable app stay on that computer.

### Make the Windows installer (`Canvas-Setup-1.2.0.exe`) on your own PC
You need Node.js (section 1) and the source folder.

1. Open a terminal in the source folder (or VS Code's terminal) and run `npm install` (once).
2. Run:
   ```
   npm run dist:win
   ```
3. After a few minutes the installer is in the **`release`** folder: **`Canvas-Setup-1.2.0.exe`**.
4. Give that one file to anyone. They double-click it, choose where to install, click **Install**, and get a
   **Canvas** shortcut on the desktop and in the Start menu. Uninstall from *Settings → Apps*.

Other commands: `npm run dist:win-portable` (single portable .exe), `npm run app` (open the desktop app without installing).

### Mac and Linux
- **Linux:** `npm run dist:linux` makes `release/Canvas-1.2.0-x86_64.AppImage` (make it executable and double-click).
  An AppImage is included with this delivery.
- **Mac:** a Mac installer (`.dmg`) can only be built on a Mac: run `npm run dist:mac` there. Because it isn't signed
  with an Apple developer certificate, the first time you open it **right-click Canvas → Open → Open**.
- **All three at once, without owning each computer:** put the source folder in a GitHub repository, open the
  **Actions** tab, choose **Build installers → Run workflow**. After about 10 minutes, download the Windows `.exe`,
  Mac `.dmg` and Linux `.AppImage` from the run's **Artifacts** (free for personal use).

### Changing the version, name or icon
- Version: `"version"` in `package.json` (the installer file name follows it).
- Icon: replace `build/icon.png` (1024×1024 PNG) and `public/icon.svg` / `public/icon-*.png`.
- App name and developer line: `src/config.ts`.

> **Note:** each copy keeps its own notes (the browser version, the installed app and the portable app don't share
> notes). Use **Home → ☰ → Back up all notes** and **Restore from a backup** to move notes between them.
> A code-signing certificate (paid) would remove the Windows/Mac security warnings; it is optional.

## 3. Put it online for free (use it from any browser, install it like an app)

### Option A: Netlify Drop (easiest, no tools needed)

1. Use the ready-made `whiteboard-app-site.zip` (or build it yourself: `npm run build` creates a `dist` folder).
2. Go to <https://app.netlify.com/drop>.
3. Drag the **zip file** (or the `dist` folder) onto the page.
4. You get a web address ending in `.netlify.app`. Sign up for a free account and **claim** the site so it stays online.
   If your free team is "private by default", only you (logged in) can open it, which is fine for personal use.
   To change that: Project configuration → Visibility.

To update later, drag the new `dist` folder onto your site's **Deploys** page.

### Option B: Cloudflare Pages or Vercel (via GitHub, auto-updates)

1. Put this folder in a GitHub repository.
2. In Cloudflare Pages (<https://pages.cloudflare.com>) or Vercel (<https://vercel.com>), choose **Import from GitHub**.
3. Settings: **Build command** `npm run build`, **Output directory** `dist`. Everything else default.
4. Every time you push a change, the site rebuilds by itself.

### Install as an app

Open your site in Chrome or Edge and click the **Install** icon at the right end of the address bar
(or ⋮ menu → *Cast, save and share* → *Install page as app*). It then opens in its own window,
full screen, and works **offline** after the first visit.

> **Important: notes belong to one web address.** Notes made on `localhost:5173` are not visible on
> `yourname.netlify.app` and the other way round. Use **Home → ☰ → Back up all notes** on one and
> **Restore from a backup** on the other to move them.

---

## 3b. Live class: teach students on your board (free, up to 3 students)

Students open a link, watch your board live, and can chat, raise a hand and send you a photo of their work.
**There is no voice or video** by design: keep using Google Meet or Zoom for that, and use Canvas as the board.

**Teacher:** open a board, then **Extras → Live class → Start class**. Copy the link (or tell the 6-letter code) and send it on Meet/Zoom/WhatsApp.
- Only you draw. Tick **Can draw** next to a student to let them draw on your board, untick to take it back. A student who can draw can also erase your ink (locked items stay protected).
- The badge at the top right shows the code, how many students are in, raised hands ✋, new photos and unread chat.
- **Photos tab:** a student's photo can be put on the board in one click, or saved.
- Pages, images and PDFs, laser pointer, rulers and set squares all show live. Your notes still save only on your computer.
- **End class** closes it for everybody. If you reload the page the class keeps running and you reconnect to it automatically.

**Student:** open the link, type a name, done. Phone, tablet or computer, in any browser, no account. Buttons: ✋ raise hand, chat, camera (opens the phone camera and sends the photo), fit page, leave.

### What it needs: a small class server (free)
Live classes need one tiny program running somewhere both of you can reach (`server/index.mjs`). It keeps nothing on disk and stores nothing after the class.

**A. On your own PC (testing, or students on the same Wi-Fi)**
1. `npm install` then `npm run build` (once), then `npm run server`. It prints `http://localhost:8787`.
2. Open `http://localhost:8787` in the browser: this is Canvas, and live class works with no further setup.
3. For students on the same Wi-Fi, find your PC's address (Windows: `ipconfig` → IPv4, like `192.168.1.20`), open `http://192.168.1.20:8787` yourself and start the class there. The link it shows works for them. (Allow Node.js through the Windows firewall when asked.)
4. Using the desktop app or `npm run dev`? Open **Settings → Live class → Class server address** and type `ws://192.168.1.20:8787`.

**B. Free on the internet (students anywhere): Render**
1. Put this folder on GitHub (a free private repo is fine).
2. On <https://render.com> (free account): **New → Blueprint** (it reads `render.yaml`) or **New → Web Service**, build command `npm install --include=dev && npm run build`, start command `node server/index.mjs`, plan **Free**.
3. Render gives you an address like `https://canvas-class.onrender.com`. **Open that address** in your browser and use Canvas from there; the links you share are then `https://…onrender.com/#/join/CODE`, with HTTPS included.
4. The free plan sleeps after ~15 minutes without visitors and takes about 30–60 seconds to wake. Open your address a minute before class. Any other free Node host works too (Railway, Fly.io, a spare PC).

**Limits:** 3 students per class (change with the `MAX_STUDENTS` variable), rooms live in memory (a server restart ends the class), pictures/PDFs up to about 40 MB per class, a class closes after 30 minutes with nobody in it.

---

## 3c. Extras (toolbar → the grid button)

The toolbar stays clean: everything below is behind one **Extras** button.
- **Magnifier:** a round lens that shows what is under it bigger (×2 to ×6, three sizes, always sharp). *Follow* keeps it under your pen; *Parked* leaves it where you drag it and shows what your pen points at, handy for showing a small detail on screen share.
- **Stopwatch & timer:** big numbers, one click on the time starts/pauses. Timer has +1/+5/+10 minute buttons and beeps at zero. Drag it anywhere, − / + make it smaller or bigger, ✕ hides it (it keeps running).
- **Desmos graphing calculator:** opens the real Desmos (<https://www.desmos.com/calculator>) in a window on the board. Drag it, resize it, ◧ puts it on the right half, ⤢ makes it full screen. It needs internet. If it stays blank, use **Open in browser**.
- **Clock on screen:** the current time at the top. Turn it off in Extras or **Settings → On screen** (also 24-hour and seconds).

---

## 4. Feature guide

### Home screen
- **Blank board** (black) · **White board** · **Open a PDF** (each PDF page becomes a page you can write on) · **New board…** (choose page size, title, a background template **or any colour**, with plain / grid / lined pattern).
- **My notes**: thumbnail, title, page count, last edit. Hover a note to **rename, duplicate, download PDF or move to trash**.
- Search and sort. **Trash** keeps deleted notes for 30 days (☰ menu).
- **☰ → Back up all notes / Restore from a backup.** Do this now and then: your notes live only in this browser.

### Board: bottom-left (note bar)
Home · note title (click to rename) · save status (green = saved, amber = saving, red = problem) · **Export PDF** · Full screen · **⋯ more** (presentation mode, PNG export, all pages, settings, shortcuts).

### Board: bottom-right (page bar)
Previous / next page · page counter · **+ add page** (right after the current page, same background) · **All pages** · zoom − / **Fit** (shows %) / +.

### Board: main toolbar (bottom centre)
The three bars always fit the window. On smaller screens the title shortens and the zoom buttons hide
(use Ctrl + / Ctrl − / Ctrl 0), then the favourite pens hide (keys 1, 2, 3 still work), and on narrow or
portrait windows the toolbar moves to the **left side, vertical**, automatically. Settings → *Toolbar position*
can force bottom or left.
Click a tool to use it; click it **again** to open its options.

| Tool | Options |
|---|---|
| **Select** (V) | Box or **lasso** selection. Drag to move, corner handles to resize, the **round blue knob** above the box to **rotate** (snaps to 0/90/180/270°, hold **Shift** for 15° steps), **Shift**-click to add to the selection. A bar above the selection has **Lock**, duplicate, front/back, **send to background**, **rotate 90°** / reset rotation, **crop** (images), **edit formula** (math), colours, fill, thickness, shape settings, text size/bold/italic/alignment, delete. |
| **Pen** (P) | **Pen, Pencil, Marker, Brush, Dashed** · 15 colours + custom colour + recent colours · the pen switches between white and black automatically when you move between dark and light pages · size slider and quick sizes · **Shape assist**: hold the pen still for half a second at the end of a stroke and it becomes a clean line, circle/ellipse, triangle, rectangle or polygon. |
| **Highlighter** (H) | 7 colours + custom · size · **Snap to text in PDFs** (swipe across a line of PDF text for a neat highlight; a scribble stays freehand). Always drawn under your pen ink. |
| **Laser** (L) | Glowing pointer trail that fades. Colour and fade time. Never saved or exported. |
| **Eraser** (E) | **Partial** (cuts strokes) or **Whole stroke** · size · **Palm eraser** (touch screens) · optional "also erase shapes & text" · **Clear ink on this page** / **Clear everything on this page** (both undoable). **Images, PDF pages and locked items are never erased.** |
| **Shapes** (S) | Search box, recent shapes, fill (none / light / solid). **Lines:** line, dashed, dotted, arrow, both ways. **Shapes:** rectangle, rounded, circle, triangle, right triangle, diamond, parallelogram, trapezium, pentagon, hexagon, star, block arrow, speech bubble. **Math & graphs:** XY axes, 1st quadrant, graph paper, number line, table, cube, cylinder, cone. **Logic gates:** AND, OR, NOT, NAND, NOR, XOR, XNOR, Buffer, truth table. **Circuit:** resistor, cell, battery, capacitor, bulb, switch, ammeter, voltmeter, galvanometer. **Physics:** inclined plane, pulley, convex lens, concave lens, spring. **Biology:** animal cell, plant cell, leaf. **Drag** on the page to draw the chosen shape (a single click never drops a shape). The new shape is selected straight away, and **clicking any shape** while the Shapes tool is on selects it: move, resize, rotate, recolour, change fill/thickness or **lock** it from the bar above it. **Shift** = perfect square/circle (or 15° steps for lines), **Alt** = draw from the centre. Tables, truth tables, axes, graph paper and number lines have settings in the selection bar (rows, inputs, range…). |
| **Text** (T) | Sans, **বাংলা** (Hind Siliguri) and handwriting fonts · size · colour. Click to type; double-click text with Select to edit. |
| **Math ∑** (M) | Click the page, type **LaTeX** (e.g. `\frac{a}{b}`, `\sqrt{x}`, `\int_0^1`), see a live preview, pick colour and size, **Insert**. Quick buttons for fractions, powers, roots, sums, integrals, matrices, Greek letters and chemistry. Double-click a formula (or *Edit ∑*) to change it. Formulas are vector paths, so they stay sharp in the PDF and need no fonts. |
| **Geometry** | **Ruler** (16 cm, mm ticks), **set square 45°** and **30°/60°**, **protractor** (0–180° both ways) and **compass**. Drag an instrument to move it, turn it with its blue knob (shows the angle; Shift = 15°), close it with ×. **Start a pen or highlighter stroke on an edge** and the line follows that edge exactly (straight along the ruler and set square, round along the protractor). Instruments are only on screen: they are never saved or exported. R toggles the ruler. |
| **Compass** (C) | Press at the centre and drag out the radius (shown in cm), then drag around to draw an arc or a full circle in the current pen colour and size. Shift-drag (or press on the centre) to set a new centre, Esc to clear. |
| **Image** (I) | Insert from file. You can also **paste** (Ctrl+V) or **drag and drop** images onto the board. **Crop**: double-click an image (or *Crop* in its bar), drag the corners, drag inside to choose the part to keep, then **Enter** / *Done*. *Reset* brings the whole image back. The PDF shows exactly the cropped part. |
| **Hand** | Pan. Or hold **Space**, or use the middle mouse button, or scroll. |
| Undo · Redo · Delete | Unlimited undo for the session. |
| **★ 1 2 3** | Favourite pens. Click to use; **right-click** to save the current pen there. Keys 1, 2, 3. |

### All pages (G)
Thumbnails, **Go to page #**, add a page with **Black, White, Grid, Lined, Dark grid, Green board** backgrounds
or **Any colour…** (12 presets or any colour from the colour picker, plain / grid / lined; grid lines adapt to light or dark colours).
**New pages are added right after the selected page** (the last ticked page, otherwise the current page, shown as
"Add a page after page N"), and the new page becomes the current one, so several adds stay in order.
Also
per page **move left/right, duplicate, insert blank page, delete**, **drag to reorder**, and tick boxes to
**export or delete selected pages**.

### Locking
- Select → 🔒 in the selection bar, right-click → Lock, or **Ctrl+Shift+L**.
- A locked item can't be selected, moved, resized or erased. You draw straight over it.
- A small 🔒 badge shows on locked items only while the Select tool is active (never in the PDF).
- **Unlock**: double-click or right-click it → *Unlock this item*, or right-click the page → *Unlock all on this page*.
- **Send to background** puts an item under everything and locks it, which is perfect for a diagram you annotate all lesson.
- Settings has *Lock images right after inserting*.

### Right-click menu
Unlock item · lock / rotate / duplicate / order / delete selection · paste · unlock all · add page · change the page background (templates or any colour + pattern).

### Presenting
**⋯ → Presentation mode** (or **Ctrl+Shift+P**): the toolbars fade away and the page grows to fill the screen for a clean screen share. Move the mouse to the toolbar edge (bottom, or left in vertical mode) to bring the tools back while you keep teaching. **Esc** or the faint × at the top right to exit.

### PDF export (Ctrl+E)
- **Page size:** 16:9 (default), 4:3, 16:10, A4 / Letter portrait or landscape, *Same as the board pages*, or **Custom** (mm or inches). Notes opened from a PDF default to the PDF's own size.
- **Pages:** all, current, range (e.g. `1-3, 5`), or the pages ticked in All pages.
- **If the shape differs:** fit (borders in the page's own colour), fill (crop), or stretch.
- **Quality:** best (vector ink, original images) or smaller file (compressed images).
- Optional page numbers, title at top, date at bottom. Live preview.
- What you see is what you get: colours are never changed. Ink, shapes and grids are **vector**, imported PDF pages are embedded as the **original** PDF (text stays selectable), and text is rendered by the browser at ~300 DPI so Bangla joins correctly.

### Graphics tablet
- Pressure from Wacom, Huion, XP-Pen and pen displays via the browser (Chrome/Edge on Windows: keep **Windows Ink** on in the tablet driver).
- **Pen eraser end** erases. The **side button** is configurable (eraser, pan, laser or nothing) in Settings.
- Settings → pressure curve (soft / normal / firm / off) and **Stabiliser** (smooth out shaky lines).
- If a short pause turns into a right-click: Windows Settings → Bluetooth & devices → Pen & Windows Ink → turn off *press and hold* right-click.

### Keyboard shortcuts
Press **?** on the board for the full list. Most used: V select · P pen · H highlighter · L laser · E eraser · S shapes · T text · M math · C compass · R ruler · I image ·
Space pan · 1/2/3 favourites · Ctrl+Z / Ctrl+Y · Ctrl+Shift+L lock · Delete · Ctrl+D duplicate · PgUp/PgDn pages ·
Ctrl+Enter new page · G all pages · Ctrl+0 fit · F full screen · Ctrl+E export.

---

## 5. Where your data lives, and optional cloud sync
- In the browser's own database (IndexedDB) for the site's address. Autosaves about a second after each change.
- Images and PDFs are stored once even if used on many pages.
- The app asks the browser to keep the data even when disk space is low.
- Clearing "site data / cookies" for the site **deletes your notes**. Keep backups (Home → ☰).

### Cloud sync (built in, switched off)
Canvas is set up as **local-only**: there is no cloud sync option in Settings. The sync code is kept for later.
To switch it on, open `src/config.ts`, change `CLOUD_SYNC = false` to `true`, and follow the steps below.

Without this the app works **fully offline** and nothing leaves your computer. Turn it on if you want the same notes on
several computers (or a safe copy online). It uses **your own** free [Supabase](https://supabase.com) project, so your
notes are in your account, not someone else's server. It takes about 5 minutes, once:

1. Go to <https://supabase.com>, **Start your project**, sign up (free plan, no card), and click **New project**.
   Pick any name, set a database password (save it somewhere), choose the region closest to you, **Create**.
2. When it is ready, open **SQL Editor → New query**, paste this, and click **Run**:
   ```sql
   create table public.notes (
     id text primary key,
     user_id uuid not null default auth.uid() references auth.users on delete cascade,
     updated_at bigint not null,
     deleted_at bigint,
     data jsonb not null
   );
   alter table public.notes enable row level security;
   create policy "own notes" on public.notes for all
     using (user_id = auth.uid()) with check (user_id = auth.uid());

   insert into storage.buckets (id, name, public) values ('assets', 'assets', false);
   create policy "own files read" on storage.objects for select
     using (bucket_id = 'assets' and (storage.foldername(name))[1] = auth.uid()::text);
   create policy "own files add" on storage.objects for insert
     with check (bucket_id = 'assets' and (storage.foldername(name))[1] = auth.uid()::text);
   create policy "own files update" on storage.objects for update
     using (bucket_id = 'assets' and (storage.foldername(name))[1] = auth.uid()::text);
   ```
   This makes a private notes table and a private file store; each signed-in person can only ever see their own rows and files.
3. Click **Connect** at the top of the project (or **Project Settings → API Keys**) and copy the **Project URL** and the
   **publishable** key (starts with `sb_publishable_`; older projects call it the *anon / public* key, which works too).
   Never use the *secret* / *service_role* key in the app.
4. In the whiteboard: **⋯ → Settings → Cloud sync**, paste the URL and the publishable key, **Connect**.
5. Type your email and a password and click **Create account**. Supabase sends a confirmation email: click the link,
   come back and **Sign in**. (To skip the email step: Supabase → Authentication → Sign In / Providers → Email → turn off *Confirm email*.)
6. Done. On every other computer or browser, repeat steps 4–5 with **Sign in**.

How it behaves:
- Syncs when the app opens, about 10 seconds after you stop drawing, every 2 minutes, and when the internet comes back.
  Click the cloud icon in the note bar to sync immediately. Blue = syncing, green = up to date, grey = offline, red = problem (details in Settings).
- If the same note was changed on two computers, the most recently edited copy wins for that note.
- Notes moved to the trash, restored or deleted forever are synced too. Images and PDFs are uploaded once.
- Offline works as normal; changes go up the next time you are online.
- The free Supabase plan (500 MB database, 1 GB files) is plenty for teaching notes. A free project **pauses after about
  a week without any use**: open the Supabase dashboard and click *Restore* if sync suddenly fails after a long break.
- The URL and publishable key are safe to keep in the app: the security rules above are what protect your data.

---

## 6. Project structure (for whoever edits the code)

```
src/
  types.ts                 data model (units are PDF points, so board = PDF)
  render/
    ops.ts                 the display list shared by screen and PDF
    displayList.ts         page → display list (backgrounds, ink, shapes, text, images)
    shapes.ts              the whole shape library (add new shapes here)
    canvasRender.ts        draws the display list on screen / thumbnails / PNG
    pdfExport.ts           draws the same display list into a PDF (pdf-lib)
  board/
    controller.ts          pointer input: pen, pressure, eraser rules, select, rotate, crop, lock, laser,
                           compass, geometry instruments, zoom
    Extras.tsx             Extras menu, magnifier bar, clock, stopwatch, Desmos window
    LivePanel.tsx          teacher live-class badge and panel
    Board.tsx, Toolbar.tsx, Bars.tsx, PagesView.tsx, ExportDialog.tsx, MathDialog.tsx
  live/                    student join page + student view, chat box
  home/Home.tsx            home screen, trash, backup/restore
  lib/                     storage (Dexie), assets, ink, shape assist, PDF import (pdf.js),
                           room.ts (live class client), instruments.ts (ruler/set square/protractor), math.ts (MathJax), sync.ts (Supabase)
  state/                   editor state (undo/redo) and saved preferences
```

Other folders: `server/index.mjs` (live-class server, `npm run server`), `render.yaml` (free hosting), `electron/main.cjs` (desktop app window), `build/icon.png` (installer icon),
`.github/workflows/installers.yml` (builds Windows/Mac/Linux installers on GitHub), `src/config.ts` (name, developer, cloud sync switch).

Useful commands: `npm run dev` (develop), `npm run build` (make `dist`), `npm run preview` (test the built site), `npm run typecheck`.

Built with free, open-source libraries: React, Vite, perfect-freehand, pdf-lib, pdf.js, Dexie, Zustand, MathJax, supabase-js and Google's Noto / Hind Siliguri / Kalam fonts.

---

## 7. Not built yet (from the plan)
- Grouping, snap/alignment guides
- "Extend page downward", spotlight/reveal
- Automatic mirroring to a folder
- The biology shapes are a starter set: send a screenshot of your old tool's biology list and they can be matched
