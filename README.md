# Setup guide

Everything runs in the browser from one file (`index.html`). There's no server, so hosting is free and you don't need a domain. Total setup time is about 20 minutes.

## 1. Host it on GitHub Pages (free URL, no domain needed)

1. Create a new GitHub repository, for example `planner`. It can be public, because the file contains no secrets.
2. Upload `index.html` to the repository root.
3. In the repo, go to **Settings → Pages**, set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/planner/`.

Write down the **origin**, which is just `https://YOUR-USERNAME.github.io` with no path. You need it in step 3.

## 2. Create a Google Cloud project and turn on the APIs

1. Go to console.cloud.google.com and create a new project (any name).
2. Open **APIs & Services → Library**, then search for and enable both:
   - **Google Calendar API**
   - **Google Tasks API**
   - **Google Drive API** (used only to sync your notes between devices)

## 3. Set up Google sign-in (OAuth)

1. Open **Google Auth Platform** (older consoles call it **OAuth consent screen**).
2. Fill in an app name and your email. Choose **External** as the audience.
3. Leave the app in **Testing** mode and add your own Google account under **Test users**. Only test users can sign in, which is what you want for a personal app.
4. Go to **Clients** (or **Credentials → Create credentials → OAuth client ID**) and choose **Web application**.
5. Under **Authorized JavaScript origins**, add your origin from step 1, e.g. `https://YOUR-USERNAME.github.io`. To test on your laptop first, also add `http://localhost:8000`. No redirect URIs are needed.
6. Copy the **Client ID** (ends in `.apps.googleusercontent.com`).
7. Open `index.html`, find `CLIENT_ID: ""` near the top of the script, paste the ID between the quotes, and commit. Doing it in the file means every device picks it up automatically. The client ID isn't a secret.

## 4. Get a Gemini API key (free tier)

1. Go to aistudio.google.com and choose **Get API key → Create API key**. Picking the same Cloud project from step 2 keeps things tidy.
2. **Don't put this key in `index.html`.** The repo is public and keys there get scraped. Instead you'll paste it into the app's Settings on each device, where it's stored only in that browser.
3. Recommended: in Cloud Console under **Credentials**, edit the key and restrict it to the **Generative Language API** and to websites matching `https://YOUR-USERNAME.github.io/*`. Then even if it leaked, it would only work from your site.

## 5. Connect on each device

1. Open your GitHub Pages URL.
2. Tap **Settings**, paste the Gemini key, and save.
3. Tap **Connect Google Calendar** and sign in. Google will say the app isn't verified. That's expected for your own app in Testing mode: choose **Continue**.
4. On iPhone or iPad: in Safari, tap **Share → Add to Home Screen**. The icon opens the page in Safari, which keeps Google's sign-in pop-up working.

## How it behaves

- **Auto-update:** while the page is open it re-syncs every 2 minutes, and immediately whenever you switch back to the tab or app.
- **Sign-in lasts about an hour.** That's a limit of browser-only Google sign-in: without a server there's no long-lived refresh token. When it ends you'll see a **Reconnect** button; it's one tap and usually no password. Your last-synced schedule stays visible in the meantime.
- **Task times:** Google's Tasks API only stores a due *date*. Tasks added through this app save their time as a first line in the notes (`Due at 5:00 PM`), and the app reads that back to put them on the timeline. Tasks with times set in Google's own apps show as "Any time".
- **Calendars:** it shows every calendar that's checked in Google Calendar. Each widget can narrow that down in its filters.
- **Privacy:** only what you type in the AI box goes to Gemini, not your calendar. On the free tier, Google may use those prompts to improve its products.

## Customizing the page

Tap **Customize** at the top.

- **Move a widget:** drag its **Move** button. On a phone, drag toward the top or bottom edge of the screen and the page scrolls with you. With a keyboard, focus Move and use the arrow keys.
- **Change height:** drag the short bar at the bottom of a widget. Double-click it to go back to fitting its content. A fixed height scrolls inside.
- **Change width:** drag the bars between columns. Use **−** and **+** to pick 1 to 4 columns. Phones always stack the columns into one.
- **Add or remove:** **Add widget** (or **Add widget here** at the bottom of a column), and **Remove** on any widget. Remove has an Undo.
- **Filters and names:** **Edit** on any widget. You can add the same widget more than once with different filters, like one tasks widget for a class and another for everything else.

Each device saves its own layout, so your phone and laptop can look different. To copy one device's layout to another, use **Settings → Copy layout**, then **Paste layout** on the other device. Theme and spacing are also in Settings.

## Notes

Tap **Notes** in the top bar, or **Open** in the Notes widget, to open the notes page.

- **Daily notes:** every day has its own note, with that day's schedule above it. Use **‹** and **›** to move between days.
- **Other notes:** **New note** makes a note with a title, for anything that isn't tied to a day. **Pin** keeps a note at the top of the list.
- **Checklists:** tap **Checklist** to start one. Pressing Enter continues the list, and pressing Enter on an empty item ends it. Tap a box (☐) to tick it, or use **Check off**. Bullets (•) and numbered lists (1.) continue the same way. On a keyboard, Ctrl or ⌘ + Enter ticks the current line.
- **Writing from the dashboard:** the **Notes** widget has a note box you can type in directly, with Checklist and Check off buttons. By default it's today's note; its **Edit** lets you pick any other note instead. **Open** jumps to the full notes page.
- **Note box size:** note boxes grow and shrink to fit what you write. In the widget you can instead drag the bar under the box to set a fixed height (double-click the bar to go back to fitting), or pick a height in the widget's **Edit**.
- **Syncing:** notes save on the device instantly and sync through a hidden app folder in your Google Drive, so they show up on your phone, iPad, and laptop. Only this app can see that folder, and it doesn't appear in your Drive file list.

If the notes page says to turn on the Google Drive API, enable it in Cloud Console (step 2), then reload the page.

## Syncing settings between devices

In **Settings → Sync and backup**, pick a group for each device. Devices in the same group share their appearance, layout (widgets, sizes, filters), and where new events and tasks go. For example, put your laptop and PC in **Computers** and your iPhone in **Phones**, so the phone keeps its own one-column layout and look. **New group** makes your own, and the checkboxes let a device share only some of those things.

Joining a group switches that device to the group's current settings. To make a device the starting point instead, join the group, save, then open the tab again and tap **Send this device's settings to the group**. After that, changes on any device in the group show up on the others within a couple of minutes, or as soon as you switch back to the tab.

Your Gemini key and client ID never sync; each device keeps its own. Sync uses the same hidden Drive folder as notes, so it needs the Google Drive API turned on.

## Getting around

The bar at the top has the date on the left, the pages in the middle (**Planner**, **Calendar**, **Notes**, **Assistant**), and **Refresh**, **Customize**, and **Settings** on the right. On a phone the page tabs sit on their own row and the right-side buttons become icons. The browser tab and the home-screen icon show a small calendar; the browser tab's version shows today's date in your accent color.

## Editing events and tasks

Tap the name of any event or task, in a widget, the calendar, the day panel, or a daily note's schedule, to open it.

- **Events:** change the title, start and end, all day, location, description, or calendar (moving it to another calendar). Repeating events change only that occurrence. Events on calendars you can only view open read-only, with a link to Google Calendar.
- **Tasks:** change the title, due date and time, importance, list, or notes, mark it complete, or delete it.

If you click outside the editor with unsaved changes, it asks you to Save or Cancel instead of closing.

## Pages

The **☰** button at the top left opens **Pages**. Each page is its own set of widgets with its own layout, so you can keep one for studying, one for the week ahead, and so on. Start from a blank page, a copy of the current one, or a ready-made Study, Focus, or Week planning page. Rename, reorder, or delete pages from the same menu (Delete has an Undo). The page name shows next to the date when you have more than one. Pages sync with your device group like the rest of your layout, but each device remembers which page it has open.

## Assistant

The **Assistant** page is a planning helper that can read your events (the past week and next six weeks), open tasks, and notes. Ask things like "plan my day," "what's due this week," or "find free time to study." It can suggest events and tasks, which you add with one tap after reviewing them (with the same calendar, list, and importance dropdowns as Add with AI), and it can suggest text to drop into a note, like a checklist for today.

The checkboxes on the right control what it can see. Each question sends what's checked to Google's Gemini using your own key; on the free tier, Google may use that to improve its products. Nothing in your planner changes until you tap Add. **Start over** clears the conversation.

## Calendar

Tap **Calendar** in the top bar. **Month** shows chips for each day (dots on a phone); **Week** shows a time grid with a line for the current time. Use **‹ ›** and **Today** to move around, and the chips above the calendar to show or hide individual calendars and tasks.

To add something, use **New** at the top, the **New event** and **New task** buttons in the day panel, double-click a day in Month view, or click an empty spot in Week view to start an event at that time.

Tap any day to see it on the right (or below, on a phone): its events and tasks, that day's note to write in, and a box to add things to that day with the AI. The calendar loads past and future months as you browse, so it isn't limited to the next couple of weeks. **Settings → Planner → Weeks start on** switches between Sunday and Monday.

## Task importance

Put one of these anywhere in a task's notes (the description field in Google Tasks or Google Calendar):

- `!Importance_low` shows green
- `!Importance_medium` shows yellow
- `!Importance_high` shows red

Capitalization doesn't matter, and the tag is hidden from the notes the app displays. Tasks without a tag show in gray. The **Tasks by importance** widget sorts high to low, then by due date and time. Every widget that shows tasks has an **Importance** filter.

When you ask the AI for a task, words like "urgent," "important," or "low priority" set the importance. You can also say which calendar or task list something belongs on ("on my School calendar," "in Classes"). Before you tap Add, each item has dropdowns to change its calendar, list, or importance.

## Widget widths

By default, widths are set by column: drag the bars between columns. To size each widget on its own, switch **Widths** to **Per widget** in the Customize bar (or **Settings → Planner → Widget widths**). Then drag a widget's right edge while customizing; it snaps to halves, thirds, quarters, and so on, and widgets fill in around each other. Phones always stack everything in one column.

## Settings and appearance

**Settings** has four tabs: **Appearance**, **Planner** (where new events and tasks go), **Google and AI** (client ID, Gemini key, model, disconnect), and **Layout and backup** (copy a layout between devices, download your notes). **Customize → Appearance** opens the same Appearance tab.

On the Appearance tab, **Quick themes** sets a whole color look in one tap: Classic, Ocean, Garden, Dusk, Sunset, Bubblegum, Lemonade, Rainbow, or Midnight. You can then fine-tune:

- **Color palette:** ten background tints, including Sky, Mint, Lavender, Peach, Rose, and Lemon
- **Accent color:** twelve choices
- **Background:** plain, dot grid, graph paper, soft glow, or an Aurora, Sunset, Ocean, or Meadow gradient
- **Widget color:** white, tinted with your accent, or Rainbow (each widget a different color)
- **Text contrast:** High makes gray text darker and easier to read
- Font, text size, corners, widget style, spacing, date header, and note paper

Changes preview live. **Save**, or clicking anywhere outside the Settings panel, keeps them; **Cancel** or Escape puts things back. Each widget's **Edit** also has an accent stripe (which also sets that widget's tint) and an option to hide its name.

## Testing on your laptop before publishing

In the folder with `index.html`, run `python3 -m http.server 8000` and open `http://localhost:8000` (that origin must be in your OAuth client from step 3.5).

## Changing things

The `CONFIG` block at the top of the script controls the refresh interval, how many days "Upcoming" covers, and how many rows each panel shows. The Gemini model is set in Settings and defaults to `gemini-flash-latest`, which tracks Google's current Flash model.
