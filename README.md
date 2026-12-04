# Planner

A personal planner on top of Google Calendar, Google Tasks, and Gemini, built as a website you can use from any device.

**Current version: 26.3** (December 4, 2026). The version number is shown in **Settings** next to the title, and in **Settings → Help**. If it doesn't change after you upload a new `index.html`, your browser is still showing the old copy (add `?v=26.3` to the address to skip the wait).

## Version history

Version numbers follow what's being worked on: the whole number is a feature area, and the decimal counts builds within it. A small fix elsewhere bumps the decimal of the current area.

- **26 Hobbies**
  - **26.3:** Session tags (like Piano, Guitar, and Music production inside Music) on each log, with a picker on every hobby, a By tag breakdown and a per-tag view on the details page. The earlier hobby-level tags are now called Groups.
  - **26.2:** Time before tracking: a rough estimate of past hours that counts toward totals and milestones. *(Was labeled 28.)*
  - **26.1:** Hobby tags, a tag filter with per-tag totals, and a details page for every hobby. *(Was 27.)*
  - **26.0:** The Hobbies tab: quick logging, a synced timer, weekly goals, milestones, ideas, and the weekly summary. *(Was 26.)*
- **23 Kitchen and AI services**
  - **23.2:** − and + buttons for amounts. *(Was 25.)*
  - **23.1:** Several free AI services with automatic switching, focused Assistant requests, Plan my meals for today, and photo review. *(Was 24.)*
  - **23.0:** The Kitchen tab. *(Was 23.)*
- **22 Shortcut links:** simpler `?add=` links for Siri Shortcuts.
- **21 Assistant chats and notifications:** chat tabs, Planning and General help modes, reminders through Google Calendar, simpler note typing on phones, and version numbers in Settings.
- **20 Siri, widgets, and settings:** Siri Shortcut links, the Scriptable widget script, the steadier notes header, and the version label in Help.

## Files

- `index.html`: the whole planner. Replace it when there's a new version.
- `config.js`: your Google client ID. Upload once and leave it alone.
- `README.md`: this guide. GitHub shows it on your repo's front page.
- `planner-widget.js`: optional, for an iPhone Home Screen widget (goes into the Scriptable app, not GitHub).

Everything runs in the browser from one file (`index.html`). There's no server, so hosting is free and you don't need a domain. Total setup time is about 20 minutes.

## 1. Host it on GitHub Pages (free URL, no domain needed)

1. Create a new GitHub repository, for example `planner`. It can be public, because the file contains no secrets.
2. Upload `index.html` and `config.js` to the repository root.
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
7. Open `config.js`, paste the ID between the quotes after `CLIENT_ID:`, and upload `config.js` to your repo next to `index.html`. Every device picks it up automatically, and you never have to touch it again when you update `index.html`. The client ID isn't a secret.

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

## Updating the site

When you get a new version, upload just `index.html` (replacing the old one). Leave `config.js` alone; it keeps your client ID.

## Notes

Tap **Notes** in the top bar, or **Open** in the Notes widget, to open the notes page.

- **Daily notes:** every day has its own note, with that day's schedule above it. Use **‹** and **›** to move between days.
- **Other notes:** **New note** makes a note with a title, for anything that isn't tied to a day. **Pin** keeps a note at the top of the list.
- **Checklists:** tap **Checklist** to start one. Pressing Enter continues the list, and pressing Enter on an empty item ends it. Tap a box (☐) to tick it, or use **Check off**. Bullets (•) and numbered lists (1.) continue the same way. On a keyboard, Ctrl or ⌘ + Enter ticks the current line.
- **Writing from the dashboard:** the **Notes** widget has a note box you can type in directly, with Checklist and Check off buttons. By default it's today's note; its **Edit** lets you pick any other note instead. **Open** jumps to the full notes page.
- **Note box size:** note boxes grow and shrink to fit what you write. In the widget you can instead drag the bar under the box to set a fixed height (double-click the bar to go back to fitting), or pick a height in the widget's **Edit**.
- **Folders:** **New folder** in the notes list groups notes, like one per class, and folders can go inside other folders. Tap a folder's name to open it in the main area, where you'll see everything inside it, plus **New note here**, **New folder inside**, a picker to move it inside another folder, **Rename**, and **Delete folder** (its notes and folders move up a level). The arrow next to a folder expands it in the list. Each note shows its folder path above the title, and its toolbar has a folder picker for moving it. Folders sync with your notes.
- **Full-screen notes:** the note fills the rest of the screen and scrolls inside itself as it gets long, and the notes list on the left fills the full height too. An open folder in the list scrolls within its own area instead of stretching the list.
- **On a phone:** the note grows as you write and the page scrolls with it, so Safari keeps the line you're typing above the keyboard. The Checklist, Check off, and Bullet buttons stay pinned at the top while you scroll, and **Done** closes the keyboard.
- **Picks up where you left off:** the Notes tab reopens the last note you were on.
- **Syncing:** notes save on the device instantly and sync through a hidden app folder in your Google Drive, so they show up on your phone, iPad, and laptop. Only this app can see that folder, and it doesn't appear in your Drive file list.

If the notes page says to turn on the Google Drive API, enable it in Cloud Console (step 2), then reload the page.

## Hobbies

The **Hobbies** tab tracks time on the things you do for yourself.

- **Adding hobbies:** tap a suggestion or use **New hobby**. Each one gets a name, an optional emoji, a color, and an optional weekly goal in hours (a gentle target with a progress bar, not a streak). **Edit** changes any of it.
- **Logging time:** **+15 min**, **+30 min**, and **+1 h** log instantly (with Undo). **Log…** lets you set the exact hours and minutes, the day, and a note like "finished the chorus."
- **Timer:** **Start timer** runs a clock at the top of the page and in the Hobbies widget. It keeps running if you close the page, and syncs, so you can start on your phone and stop on your computer. **Stop and log** saves the time; **Discard** throws it away. Starting a different hobby's timer logs the first one.
- **Progress:** each hobby shows time this week, total hours, when you last did it, days this month, and the next milestone (1, 5, 10, 25, 50, 100 hours, and so on). You get a 🎉 when you pass one.
- **Ideas for next time:** a short list per hobby (a song idea, a photo spot) so starting is easier. Tick ideas off when done. **Plan a session** puts one on your calendar, using your first open idea as the title.
- **This week:** a sentence with your totals, followed by one bar per hobby (longer bar means more time; a dark line marks the weekly goal).
- **Recent sessions:** your last 15 logs; **Edit** changes or deletes one.
- **Time before tracking:** for hobbies you've done for years, enter a rough number of hours (and optionally since when, like "2018") when you create the hobby or in **Edit**. It's added to your total and milestones, and milestones it already passes say "reached before you started tracking." It doesn't count toward any week, day, session average, or streak, since it didn't happen on a specific day. On the details page it has its own tile and a row at the top of **Every session**.
- **Session tags:** kinds of sessions inside a hobby, like Piano, Guitar, and Music production inside a Music hobby. Set them in the hobby's **Edit** (suggested hobbies come with some), then tap them on the card under **Tag next session**. Quick logs (+15 min, +30 min, +1 h) and the timer use whichever tags are selected, and they stay selected until you change them. **Log…** and editing a session let you pick tags or type a new one, which is added to the hobby. Sessions show their tags in Recent sessions and Every session.
- **Groups:** sort whole hobbies, like Creative or Fitness. Set them in **Edit**; tap a group at the top of the Hobbies page to show only those, and **By group** shows each group's time (a hobby in two groups counts toward both).
- **Details page:** tap a hobby's name or **Details**. It shows total time (and since when), this week against your goal, this month, the last 30 days, this year, number of sessions and their average length, days you did it, your longest session, active weeks in a row (and your best run), and when you last did it. Below that:
  - **Last 12 weeks:** a sentence with your recent weekly average, whether it's up or down from the four weeks before, your best week, and how many weeks you met your goal. Under it, one column per week (oldest on the left, this week on the right; taller means more time, with hours on top and your goal as a dark line).
  - **Which days:** a sentence with the day you do it most, then one bar per day of the week showing your total time on that day.
  - **Milestones:** each one you've reached with the date, and how far the next one is, with an estimate of when you'll hit it at your recent pace.
  - **By tag:** a sentence with which session tag gets most of your time, then one bar per tag showing its total and share of your tracked time, with this week, this month, and session counts underneath. Tap a tag, or use **Showing** at the top, to switch every stat and chart on the page to just that kind of session (time from before tracking and milestones are left out there, since they don't have tags).
  - **Ideas for next time** and **Every session**, grouped by month with each month's total (tap a month to open it).

Hobbies sync between devices through the same private Drive folder as notes. Ask the Assistant things like "how much music production did I do this week?" and it can see your hobby time.

## More free AI services

Gemini's free tier is often busy. In **Settings → Google and AI → More free AI services**, you can add free keys from:

- **Groq** (console.groq.com/keys) and **Cerebras** (cloud.cerebras.ai): very fast, generous free tiers. Start with one of these.
- **Mistral** (console.mistral.ai) and **OpenRouter** (openrouter.ai/keys): extra backups. OpenRouter's free models allow about 50 requests a day.

Paste a key and tap **Test**. If it says "Couldn't connect," that service doesn't allow websites to call it directly, so leave it out. With **Use first** on **Automatic**, the planner tries the fastest services first, skips any that were busy in the last couple of minutes, and gives each request up to about 40 seconds before moving on. Photos always go to Gemini, since the others can't read images. Free tiers and model names change often; if a service starts failing with "doesn't have that model," type a current model name from that service's site into its **Model** box.

## Kitchen

The **Kitchen** tab keeps track of the food you have and helps you get the most out of it.

- **Adding food:** type a list ("12 eggs, rice, 2 cans black beans, milk use by Friday") and tap **Add**, or tap **Photo** and snap your groceries, your fridge, or a receipt. Receipts work best, and you'll get a checklist of what it found to fix or uncheck before anything is added. With a Gemini key, the AI sorts it, guesses where it's kept, tags protein and staples, and estimates use-by dates for food that spoils (marked with ~). Without a key, typed lists still work; you can edit any item by tapping its name.
- **Amounts:** tap **−** or **+** next to an item. The number changes and the unit follows it ("2 cans" to "1 can"); at 0 the item goes on your shopping list, and + brings it back. Amounts without a number, like "half a bag," step through the how-much-is-left levels instead.
- **How much is left:** tap the bars next to an item to go from plenty to half to low to out. Low and out items show up on your **Shopping list** automatically; ticking something off the list puts it back in your kitchen.
- **Use soon:** anything with a use-by date in the next three days, most urgent first.
- **Plan my meals for today** (the default in **What can I make?**): breakfast, lunch, dinner, and a snack from what you have, timed around today's schedule. **Save this plan to today's note** adds it as a checklist.
- **What can I make?:** meal ideas from what you have, starting with what needs using up, with short steps. Pick a style (use up what's expiring, filling and cheap, quick, or high protein). **I made this** lowers the ingredients you used, and **Add what I'd need** puts any missing ingredients on your list.
- **Plan a cheap grocery trip:** enter a budget and how long it needs to last, and the AI builds a list around what you already have, with rough prices and the meals it makes.
- **Foods I like:** add favorites, or "no mushrooms" for things you don't eat; meal ideas follow them.
- **Free food and help:** the Pitt Pantry (O'Hara Student Center), how to email them when you can't make the hours, the Greater Pittsburgh Community Food Bank, PA 211, and SNAP. Hours change each term, so check before going. **Plan a visit** puts a pantry trip on your calendar, and you can edit entries or add your own.

Your kitchen syncs between devices through the same private Drive folder as notes. The dashboard has a **Kitchen** widget, and the Assistant can see your kitchen (you can turn that off in Settings → Assistant).

## Notifications

Reminders come through the **Google Calendar** app on your phone (or Apple Calendar, if your Google account is added to it), so they arrive even when the planner is closed. Install the app and allow its notifications. In **Settings → Notifications**, pick the reminder for events you add, events the AI adds, and tasks with a start and Until time; each event's editor also has its own **Reminder** setting. Google doesn't let apps set reminders on tasks themselves, so give a task an Until time if you want a reminder for it.

## Siri and Shortcuts

The planner understands three links that the Shortcuts app can open (and Siri can run):

- `https://YOUR-USERNAME.github.io/planner/?auto=1&add=...` adds events and tasks with the AI. Leave out `auto=1&` to review them before they're added.
- `.../planner/?note=...` adds a line to today's note.
- `.../planner/?ask=...` asks the Assistant.

(The older `#/add?text=...` form still works too.)

To make "Hey Siri, add to planner," build a shortcut with four actions, in this order:

1. **Ask for Input** (Text), with a prompt like "What should I add?"
2. **URL Encode**, using **Provided Input**.
3. **URL**, containing the add link with **URL Encoded Text** inserted at the end, after `add=`.
4. **Open URLs**, using the **URL** from step 3.

Building the address in its own **URL** action matters: typing the link straight into Open URLs can fail with "couldn't convert from Rich Text to URL." Name the shortcut "Add to planner." **Settings → Help → Siri and Shortcuts** shows the exact links for your site. Shortcuts opens the planner in Safari, so keep using the planner in Safari on your iPhone.

## iPhone widgets

A website can't make Home Screen widgets by itself, so `planner-widget.js` is a script for the free **Scriptable** app that does. It shows what's next (with a countdown), today's schedule, or the coming days, depending on the widget size, and tapping it opens your planner. It reads your calendars through Google Calendar's "Secret address in iCal format" (Settings → your calendar → Integrate calendar), so it doesn't need to sign in; setup steps are at the top of the script. Google doesn't include tasks in those addresses, so the widget shows events. For tasks, the Google Tasks app has its own widget.

## Syncing settings between devices

In **Settings → Sync and backup**, pick a group for each device. Devices in the same group share their appearance, layout (widgets, sizes, filters), and where new events and tasks go. For example, put your laptop and PC in **Computers** and your iPhone in **Phones**, so the phone keeps its own one-column layout and look. **New group** makes your own, and the checkboxes let a device share only some of those things.

Joining a group switches that device to the group's current settings. To make a device the starting point instead, join the group, save, then open the tab again and tap **Send this device's settings to the group**. After that, changes on any device in the group show up on the others within a couple of minutes, or as soon as you switch back to the tab.

Your Gemini key and client ID never sync; each device keeps its own. Sync uses the same hidden Drive folder as notes, so it needs the Google Drive API turned on.

## Getting around

The bar at the top has the date on the left, the pages in the middle (**Planner**, **Calendar**, **Notes**, **Assistant**), and **Refresh**, **Customize**, and **Settings** on the right. On tablets the page tabs sit on their own row; on phones they float at the bottom of the screen, slide away while you scroll down, and come back when you scroll up. On both, the right-side buttons become icons, and the sync status moves onto the Refresh button (a green dot when synced, red if something went wrong; hover or long-press for the time). The browser tab and the home-screen icon show a small calendar; the browser tab's version shows today's date in your accent color.

## Editing events and tasks

Tap the name of any event or task, in a widget, the calendar, the day panel, or a daily note's schedule, to open it.

- **Events:** change the title, start and end, all day, location, description, or calendar (moving it to another calendar). Repeating events change only that occurrence. Events on calendars you can only view open read-only, with a link to Google Calendar.
- **Tasks:** change the title, due date and time, importance, list, or notes, mark it complete, or delete it.

Widgets that show events or tasks also have an **Add** button in their header, and each row has a trash button (it appears when you hover on a computer) to delete it after a confirmation.

Tasks only show at a time on Today's schedule if the time is set in this app (the editor, the AI, or a time in the title like "Call mom at 3pm"). Google doesn't let other apps read times set in Google's own apps.

When Add with AI or the Assistant suggests something, you can change its date and times right in the suggestion before tapping Add. Both can also change or delete existing events and tasks when you ask ("move my dentist to 2pm"); each change appears as a before-and-after card with **Apply change** or **Delete**.

A task with a start time and an **Until** time also gets a matching calendar event to block the time. Today's schedule and the calendar show the task spanning that time instead of showing both. The link is kept as an `!Event_link:` line in the task's notes (hidden in this app), and deleting the task removes its event.

If you click outside the editor with unsaved changes, it asks you to Save or Cancel instead of closing.

## Pages

The **☰** button at the top left opens **Pages**. Each page is its own set of widgets with its own layout, so you can keep one for studying, one for the week ahead, and so on. Start from a blank page, a copy of the current one, or a ready-made Study, Focus, or Week planning page. Rename, reorder, or delete pages from the same menu (Delete has an Undo). The page name shows next to the date when you have more than one. Pages sync with your device group like the rest of your layout, but each device remembers which page it has open.

## Assistant

Each conversation is a tab at the top of the chat; **+ New chat** starts another, and × closes one (with an Undo). Each chat has a mode, switched at the top right: **Planning** focuses on your schedule, tasks, and notes; **General help** is for anything else, like explaining something you're studying, quizzing you, or helping write an email. Either mode can still add or change things in your planner if you ask.


The **Assistant** page is a planning helper that can read your events (the past week and next six weeks), open tasks, and notes. Ask things like "plan my day," "what's due this week," or "find free time to study." It can suggest events and tasks, which you add with one tap after reviewing them (with the same calendar, list, and importance dropdowns as Add with AI), and it can suggest text to drop into a note, like a checklist for today.

Next to the chat is a calendar preview of the week. When the assistant suggests events or tasks, they appear there dashed, marked Suggested, so you can see how they fit before tapping Add; the preview jumps to the week of the first suggestion.

**Settings → Assistant** (or **Preferences** on the Assistant page) has **Your preferences**, which tells the assistant how you like to plan: the hours your day starts and ends, your best time for focused work, how long work blocks and breaks should be, days to keep free, how detailed replies should be, and anything else in your own words. These sync with your device group, and Add with AI also keeps to your active hours when it has to pick a time.

The **What it can see** checkboxes, in the same tab, control what it can see. Each question sends what's checked to Google's Gemini using your own key; on the free tier, Google may use that to improve its products. Nothing in your planner changes until you tap Add. **Start over** clears the conversation.

## Calendar

Tap **Calendar** in the top bar. On a phone, Week view shrinks to fit your whole day on screen (based on your active hours in Settings → Assistant), so it only scrolls sideways. **Month** shows chips for each day (dots on a phone); **Week** shows a time grid with a line for the current time. Use **‹ ›** and **Today** to move around, and the chips above the calendar to show or hide individual calendars and tasks.

To add something, use **New** at the top, the **New event** and **New task** buttons in the day panel, double-click a day in Month view, or click an empty spot in Week view to start an event at that time.

Tap any day to see it on the right (or below, on a phone): its events and tasks, that day's note to write in, and a box to add things to that day with the AI. The calendar loads past and future months as you browse, so it isn't limited to the next couple of weeks. **Settings → Planner → Weeks start on** switches between Sunday and Monday.

## Task importance

Put one of these anywhere in a task's notes (the description field in Google Tasks or Google Calendar):

- `!Importance_low` shows green
- `!Importance_medium` shows yellow
- `!Importance_high` shows red

Capitalization doesn't matter, and the tag is hidden from the notes the app displays. Tasks without a tag show in gray. The **Tasks by importance** widget sorts high to low, then by due date and time. Every widget that shows tasks has an **Importance** filter.

When you ask the AI for a task, words like "urgent," "important," or "low priority" set the importance. You can also say which calendar or task list something belongs on ("on my School calendar," "in Classes"). Before you tap Add, each item has dropdowns to change its calendar, list, or importance.

## Scrolling widgets

Tap or click a widget to focus it; it gets a highlighted border. Tap a blank part of a focused widget to let go of it again. A widget with a fixed height only scrolls while it's focused, so scrolling the page never gets stuck inside one; unfocused ones fade at the bottom to show there's more. Tap anywhere else, or press Escape, to unfocus.

## Widget widths

By default, widths are set by column: drag the bars between columns. To size each widget on its own, switch **Widths** to **Per widget** in the Customize bar (or **Settings → Planner → Widget widths**). Then drag a widget's right edge while customizing; it snaps to halves, thirds, quarters, and so on, and widgets fill in around each other. Phones always stack everything in one column.

## Settings and appearance

**Settings** opens in the middle of the screen, with its sections listed down the left side on a computer or tablet. It has these sections: **Appearance**, **Planner** (where new events and tasks go), **Google and AI** (client ID, Gemini key, model, disconnect), and **Layout and backup** (copy a layout between devices, download your notes). **Customize → Appearance** opens the same Appearance tab.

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
