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

## Testing on your laptop before publishing

In the folder with `index.html`, run `python3 -m http.server 8000` and open `http://localhost:8000` (that origin must be in your OAuth client from step 3.5).

## Changing things

The `CONFIG` block at the top of the script controls the refresh interval, how many days "Upcoming" covers, and how many rows each panel shows. The Gemini model is set in Settings and defaults to `gemini-flash-latest`, which tracks Google's current Flash model.
