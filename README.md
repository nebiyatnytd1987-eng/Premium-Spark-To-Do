# ✿ SPARKTo-do

**Small steps. Big dreams.** A bright, ADHD-friendly planner that runs in the browser and installs like an app:
tasks, calendar, budget, projects, habits, diary, cycle tracker, ⏱ 24-hour time log, focus timer and an AI assistant.

🔗 Live app: https://nebiyatnytd1987-eng.github.io/Modified-Spark-To-do/

---

## 📁 Files in this repository

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets phones install it as a real app |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `sw.js` | Makes the app work offline and update smoothly |
| `privacy.html`, `terms.html` | Privacy policy and terms of use |
| `404.html` | Sends wrong links back to the app |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `README.md` | This guide |

⚠️ **Never upload `license-generator-KEEP-PRIVATE.html`.** Keep it only on your own computer.

---

## 🚀 Turn on the website (one time)

1. Upload all the files above (**Add file → Upload files → Commit changes**).
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**. Then choose **main** and **/ (root)**, and tap **Save**.
4. Wait 1–2 minutes. Your app is live at the link above.

---

## ✏️ Your owner settings (price, payment link, contacts)

Open `index.html` on GitHub and tap the ✏️ pencil icon. Near the top you'll find:

```js
const CONFIG={
  appName:'SPARKTo-do',
  paywall:true,          // false = everything free for everyone
  trialDays:14,          // free Premium trial for new users
  price:'299 Birr — one-time',
  payLink:'',            // your Chapa payment link
  telegram:'',           // your Telegram username (without @)
  whatsapp:'',           // e.g. '2519XXXXXXXX'
  email:'',
  website:''
};
```

Fill in your details between the quotes, then tap **Commit changes**. The price and refund terms are only suggestions, so change them to whatever you decide (refunds are in `terms.html`).

---

## 💰 Selling Premium

**Free for everyone:** tasks, calendar, schedules, goals, 1 project, 3 habits, budget (📋 My budgets: starting amount → items → remaining), ⏱ 24-hour time log with daily report, shopping and bills, diary, cycle tracker, password lock, brain dump, One Thing mode.

**Premium:** AI assistant, unlimited projects, custom budget rules, all 8 themes, unlimited habits, focus sounds, personal cycle-pattern insights.

New users get a **14-day free trial** of Premium.

### How a sale works
1. The customer pays you through your Chapa link, telebirr or a bank transfer.
2. They send you their name and receipt (the app has Telegram, WhatsApp and email buttons for this).
3. On **your computer**, open `license-generator-KEEP-PRIVATE.html`, type their name, choose how long the code lasts, and tap **Generate**.
4. Tap **Copy full message** and send it to them.
5. They open **☰ More → ✨ Premium**, paste the code and tap **Unlock**.

Codes are digitally signed, so they can't be faked or edited. Each code shows the buyer's name ("Licensed to …"), which discourages sharing. The generator also keeps a list of every code you issued, and you can download it as a CSV.

🔐 Keep a backup of the generator file (for example on a USB stick). Without it you can't make new codes.

---

## 🔄 Releasing an update (2 minutes)

1. Open `index.html` on GitHub, tap ✏️, and raise the version number: `const APP_VERSION='3.3';`
2. Add one line at the top of `CHANGELOG` saying what's new.
3. Tap **Commit changes**. (Or upload the new `index.html` you got from Claude: **Add file → Upload files**.)

That's it. Everyone, including people who installed from the **Play Store**, gets the update the next time they open the app online, and sees the **🎁 What's new** screen.

Customers send ideas through **💬 Suggest a feature**, so you can add the best ones in the next update.

---

## 🏪 Selling on Google Play (optional)

1. Make a Google Play developer account (one-time US$25, needs a Visa or Mastercard).
2. Go to **pwabuilder.com**, paste your app link and tap **Start**. Then choose **Package for stores → Android**, and download the package.
3. Upload the `.aab` file from that package to the Play Console, and fill in the store listing. Use `privacy.html` as your privacy policy link: `https://nebiyatnytd1987-eng.github.io/Modified-Spark-To-do/privacy.html`
4. PWABuilder also gives you an `assetlinks.json` file. On GitHub tap **Add file → Create new file**, type the name `.well-known/assetlinks.json`, paste its contents and commit. This removes the browser bar inside the Play app. (`.nojekyll` must stay in the repository for this to work.)

**Updating the Play Store app:** you normally don't need to. The Play app shows your GitHub site, so updating GitHub (above) updates Play users too. Upload a new package to Play only if you change the app name, the icons or the Android settings.

---

## 🔒 Privacy in one sentence

All data stays on the user's device. There is no server, no tracking and no ads. See `privacy.html`.

## ⚖️ Before selling

- Read `privacy.html` and `terms.html` and adjust them (a local lawyer can review them).
- Register your business and TIN so you can receive payments legally.
- Google Play (optional): package the app with **PWABuilder** (pwabuilder.com). This needs a Google Play developer account with a one-time US$25 fee.
