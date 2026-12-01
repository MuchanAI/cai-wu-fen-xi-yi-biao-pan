# Where Did the Money Go? Import, Auto-Dedupe, Reconcile on the 1st

> In one sentence, simple enough for an 8-year-old: this is a page that keeps track of your money. You drop in the bill files you download from your payment apps, and it shows you exactly where every cent went. The same bill never gets counted twice. On the 1st of every month you check in once and see how much you saved. Your bills are calculated on your own computer only — they are never sent to anyone.

> Every number and name on this page is **mock data**, included only so the examples are easy to follow. None of your real bills or real amounts appear here.

---

## What It Can Do for You

1. **Where the money went, at a glance.** Look at your spending by day, by month, or by year — one click switches the view. No calculator, no adding things up by hand.
2. **A duplicate bill is never counted.** Every imported row is recognized by its transaction number — the ID number of that one payment. The same number is only counted once. Two payments can have the same amount and still be two different payments, and both are kept.
3. **Reconcile on the 1st, and saving becomes visible.** On the 1st of every month, open the page and check: how much did you plan to save this month, and how much did you actually save? There is a year-end total line, so you can see at a glance whether you are on track.
4. **Your bills never leave your computer.** The bill file is opened and calculated inside your own browser. Nothing is uploaded anywhere. The ID number and account ID printed on the first page of a bill are skipped during parsing and are never written into any file.
5. **It only records. It never lectures.** It does not tell you that you spent too much or too little, and it never gives buy or sell advice. The numbers are yours, and so is the judgment.

---

## How We Built It (7 Steps, Like Stacking Blocks)

> This section only explains the method. It contains no real personal data. Every number and name below is **mock data**.

**Step 1: Start with one sentence.**
We picked one sentence to be the boss: "Record only. Never judge." Every feature we added after that had to answer one question: does this help someone keep their books clear, or is it sticking its nose in? Anything nosy was left out.

**Step 2: Bills are calculated on your own machine only.**
The bill file is opened and calculated on your own computer, in your own browser. It passes through no third party. If you never send the file out, nobody can see your books.

**Step 3: Set the dedupe rule first, then build the page.**
Dedupe by transaction number, not by amount. The same amount shows up all the time — two $25.50 lunches have the same amount but are two different payments. A transaction number never repeats, so it works like an ID number. We set this rule first, then built the page around it.

**Step 4: The ledger is the index. The original file is the evidence.**
The ledger only records "which day, how much, who it went to, and the transaction number" — like the table of contents in a book. To check a payment, find it in the contents first, then open the original exported bill file to verify. The ledger can be rebuilt any time. The original file must never be lost.

**Step 5: Reconcile once a month, on the 1st.**
Open the page on the 1st of every month and reconcile once. Each month has its own savings target, and there is a year-end total line. Reconciling is not a daily chore — once a month is enough, as long as you actually do it.

**Step 6: Hang a freshness banner at the top.**
Right at the top of the page hangs a banner that says, in plain words: "Ledger data through Nov 30 — 3 days since the last update," next to an "Import latest bills to refresh" button. Old data is never hidden: it tells you straight up that the last few days of spending are not in the books yet, and everything below is calculated from old data.

**Step 7: Keep only what is useful. Be brave enough to cut the rest.**
Features grow; they are not piled up. Anything nobody reads gets cut, and cutting does not hurt — we knew it might be cut the day we added it. A space is not good because it has many features. It is good because it dares to cut many features.

---

## Muse Step-by-Step (Copy Every Line)

> Two words first, so you don't get stuck:
> - **Muse**: an AI assistant app that writes web pages and builds things for you. You talk to it, and it does the work.
> - **Prompt**: the words you say to the AI. Say what you want clearly, and it builds what you asked for. The more specific you are, the closer the result.

> One thing to know: Muse works inside a chat. It has no "open a folder" action. You don't need to install anything or open any folder — just type in the chat box.

### Prep: Install Muse First, Then Open the Chat

**Why this step:** Without Muse installed, you can't talk to it — like trying to send a message without a messaging app.

**Where to click, what to type:**
1. Don't want to install anything: open https://muse.ai in your browser, follow the screen to log in to your account, and you can start chatting.
2. Want the Mac app: open https://ai.meta.com/muse/download/ , click the download button on the page, double-click the downloaded file to install, open it, and follow the screen to log in.
3. Want it on your phone: go to your phone's app store (Apple App Store or Google Play), search for "Muse from Meta", tap install, open it, and log in.

**What "done" looks like:** You see a chat box you can type in. Type one sentence, send it, and it replies. That's it — you're in.

### Step 1: Say What You Want — Tell Muse Your Idea in One Message

**Why this step:** If you don't say clearly what you want, it has to guess — and guesses never look like what you wanted. The more specific you are, the closer the result.

**Where to click, what to type:** In Muse's chat box, copy the whole block below, paste it in, and hit send:

> Build me a finance dashboard page that opens in a web browser and just works. Requirements: 1) A button on the page called "Import bills" that lets me pick a CSV bill file from my computer; 2) Every imported row is deduped by transaction number — the same number is only counted once, and two rows with the same amount but different numbers are two different payments; 3) The ledger can be viewed by day, by month, and by year, showing where the money went; 4) A banner at the top of the page that says clearly what date the latest entry is from and how many days it has been since the last update, with an "Import latest bills to refresh" button next to it; 5) Bills are calculated inside my own browser only, never uploaded anywhere, and the ID number and account ID printed on the first page of a bill must never be written into any file; 6) Record only — never judge, never tell me I spent too much or too little, and never give buy or sell advice. First build a skeleton I can open, then add features slowly.

**What "done" looks like:** Muse replies "done" and gives you a link you can click. Click it: you see a page with a title and an "Import bills" button. It can be empty inside — that still counts.

### Step 2: Build the Page — Let Muse Put Up the Skeleton First

**Why this step:** Skeleton first, decoration later. If the skeleton is crooked, everything you add on top of it will be crooked too.

**Where to click, what to type:** Keep talking in the chat box:

> Build the skeleton first: a banner at the top of the page, an "Import bills" button in the middle, and a ledger table below it with 6 columns — Date, Time, Transaction ID, In/Out, Amount, Counterparty. Under the table, put three buttons: View by day, View by month, View by year. Build this shape and show it to me.

**What "done" looks like:** Open the link. There is a banner at the top, a button in the middle, a 6-column table below, and three view buttons under the table. The shape is right — the numbers can still be empty.

### Step 3: Three Rounds of Fixes — One Screenshot, One Fix at a Time

**Why this step:** The first version will always have rough edges. Fix one thing at a time, open the page and check after each fix, and say the next sentence only after checking. If something breaks, you know exactly which fix broke it.

**Where to click, what to type:** Before each fix, open the page, take a screenshot, send it to Muse, and add one sentence. Do it in three rounds like this:

- **Round 1 (looks):** "The table is too cramped to read. Make the text bigger and leave more space between the rows." Wait for the fix, open the page, screenshot it again.
- **Round 2 (dedupe):** "Import the same bill file twice — a row with the same transaction number should only be kept once, the duplicate should be skipped, and the page should tell me how many rows were skipped."
- **Round 3 (banner):** "The top banner must say clearly what date the latest entry is from and how many days it has been since the last update. The number of days should be calculated automatically from the day I open the page."

**What "done" looks like:** After each round, the screenshot you take looks a little better than the last one. After three rounds, the page looks comfortable, dedupe works, and the date and day-count on the banner are correct.

### Step 4: Add the Features — Import, Dedupe, Reconcile, and the Banner All Working

**Why this step:** The skeleton is up and the look is right. Now put in the real skills: importing bills, deduping, reconciling, and a banner that counts the days by itself.

**Where to click, what to type:** Say this in the chat box:

> Now wire up the features: 1) Clicking "Import bills" lets me pick a CSV file from my computer; imported rows are deduped by transaction number, duplicates are skipped, and the page tells me how many rows were skipped; 2) Add a "Monthly reconciliation" area — open it on the 1st of every month to see how much was saved this month, with a year-end total line; 3) The top banner calculates "days since last update" automatically from the newest entry in the ledger, with an "Import latest bills to refresh" button next to it that lets me pick a new file and refresh.

**What "done" looks like:** Try it with the mock bill in the "Use Your Own Bills" section below: import 3 rows, and the page shows only 2 rows and says "skipped 1 duplicate." The day, month, and year totals all add up. The day-count on the banner matches today's date on your calendar.

### Step 5: Check It Off — Go Through This List One by One

**Why this step:** Finished without checking means not finished. Check every box — only when all of them are ticked is it done.

**Where to click, what to type:** Open the page and try each item below. Tick it off when it passes:

- [ ] Clicking "Import bills" lets me pick a CSV file from my computer.
- [ ] Importing a mock bill with a duplicate transaction number skips the duplicate row and says how many rows were skipped.
- [ ] View by day, View by month, and View by year all show numbers that add up.
- [ ] The top banner shows the date of the latest entry and "days since last update," and the day-count matches today.
- [ ] Clicking "Import latest bills to refresh" lets me pick a new file, and the ledger updates.
- [ ] The page contains no real bills and no real amounts — only mock data.
- [ ] On a phone held upright, the whole page fits on one screen without dragging left and right.

**What "done" looks like:** All 7 boxes are ticked. The page is ready to use.

---

## Codex Step-by-Step (Same Steps, Full Text Reposted)

> Two words first:
> - **Codex**: another AI coding assistant, like Muse, made by OpenAI. You talk to it, and it writes code and builds pages for you.
> - **Terminal**: a small window on your computer for typing commands. Don't be scared — every command is copy-paste, and a typo can't break your computer.

> The 5 steps below are the same 5 steps as the Muse version, and the prompts are reposted here in full — you don't need to flip back to the Muse section.

### Prep 1: Install Codex

**Why this step:** Without Codex installed, you can't use it — like trying to send a message without a messaging app.

**Read this first, so you don't waste time:** Codex's command line is not free. The Free plan and the Go plan cannot use the command line. You need a Plus, Pro, Team, Education, or Enterprise plan — or an API key that bills by usage. A free account will get stuck at the login step, and now you know why.

**Where to click, what to type:**
1. First check that Node.js is installed on your computer, version 18 or higher. Node.js is a basic piece of software Codex needs to run — without it, Codex won't install. If you don't have it, go to https://nodejs.org , click the biggest download button on the page (the one that says LTS), double-click the downloaded file to install it.
2. After installing Node.js, open the terminal and type this command, then press Enter, to check the version:
   - Mac: press `Command + Space`, type `Terminal`, press Enter — the terminal opens.
   - Windows: press `Win + R`, type `cmd`, press Enter — the terminal opens.
   ```bash
   node --version
   ```
   **What "done" looks like:** The terminal shows a number like `v20.11.0`. If the first number is 18 or bigger, you're good. If it says `node: command not found`, Node.js is not installed properly — go back and install it again.
3. Then type this command and press Enter to install Codex:
   ```bash
   npm install -g @openai/codex
   ```
   **What "done" looks like:** When it finishes, the last line says something like `added 1 package`, with no red errors. If you see a permission error (it says EACCES or permission denied), put `sudo` in front of the command and try again (on a Mac it will ask for your computer password — the password doesn't show on screen while you type; type it and press Enter).
4. Then type this command and press Enter to confirm it installed:
   ```bash
   codex --version
   ```
   **What "done" looks like:** The terminal shows a version number, like `codex-cli 0.164.0`. That's it — installed.
5. Want a full health check? Type:
   ```bash
   codex doctor
   ```
   It checks everything by itself and tells you what's wrong, if anything is wrong.

**Another way to install:** On a Mac you can also use Homebrew — type `brew install codex` in the terminal and press Enter. Or download the standalone installer from OpenAI's website. Whichever way you pick, always run `codex --version` afterward and confirm you see a version number.

### Prep 2: Log In to Codex

**Why this step:** The first time you use it, you need to log in to your account — otherwise Codex doesn't know who you are and can't work for you. **Log in before making your folder** — don't mix up the order.

**Where to click, what to type:**
1. In the terminal, type this command and press Enter:
   ```bash
   codex
   ```
2. The screen will show login instructions. It gives you a web address — open it in your browser, log in with your ChatGPT account, confirm the permission, then go back to the terminal.
3. After a successful login, the terminal shows Codex's chat screen (a place where you can type).

**What "done" looks like:** The terminal shows Codex's welcome screen and you can type. That's a successful login. If it gets stuck on the login page, just follow the on-screen instructions and go through it again — no rush.

### Prep 3: Make Your Folder, Then Go Into It

**Why this step:** Codex needs to know which folder to work in. You give it an empty folder first, then walk it in. **The order is: make the folder first, go into the folder second, start Codex last.** Typing `cd` inside Codex's chat box does nothing — it treats it as a sentence, not a command.

**Where to click, what to type:**
1. First make an empty folder called `finance-dashboard` (it means "finance dashboard" — you can name it whatever you like).
   - Mac: type this command in the terminal and press Enter:
     ```bash
     mkdir ~/Desktop/finance-dashboard
     ```
   - Windows: type this command in the terminal and press Enter:
     ```cmd
     mkdir %USERPROFILE%\Desktop\finance-dashboard
     ```
   Note: Windows' terminal does not understand the `~` symbol, so on Windows use the command above with `%USERPROFILE%` — don't copy the Mac one.
2. Then go into the folder:
   - Mac:
     ```bash
     cd ~/Desktop/finance-dashboard
     ```
   - Windows:
     ```cmd
     cd %USERPROFILE%\Desktop\finance-dashboard
     ```
3. Then type this to start Codex:
   ```bash
   codex
   ```

**A real trap — don't step in it:** If your folder is somewhere Codex doesn't trust, Codex may refuse to work. If that happens, quit Codex first (press `Ctrl + C`), then start it with this command instead (the extra `--skip-git-repo-check` means "don't check whether this folder is a trusted code folder, just let me work"):
```bash
codex --skip-git-repo-check
```

**What "done" looks like:** The terminal shows Codex's chat screen, and the path shown on it is your `finance-dashboard` folder. That's it.

### Steps 1–5: The Same 5 Steps as the Muse Version (Prompts Reposted in Full)

These 5 steps are exactly the same as the Muse version. The prompts are pasted here in full — copy them, paste them into Codex's chat box, and hit send.

**Step 1: Say what you want.** Copy this whole block and paste it in:

> Build me a finance dashboard page that opens in a web browser and just works. Requirements: 1) A button on the page called "Import bills" that lets me pick a CSV bill file from my computer; 2) Every imported row is deduped by transaction number — the same number is only counted once, and two rows with the same amount but different numbers are two different payments; 3) The ledger can be viewed by day, by month, and by year, showing where the money went; 4) A banner at the top of the page that says clearly what date the latest entry is from and how many days it has been since the last update, with an "Import latest bills to refresh" button next to it; 5) Bills are calculated inside my own browser only, never uploaded anywhere, and the ID number and account ID printed on the first page of a bill must never be written into any file; 6) Record only — never judge, never tell me I spent too much or too little, and never give buy or sell advice. First build a skeleton I can open, then add features slowly.

After that, Codex will create the page files inside your `finance-dashboard` folder — usually a file called `index.html`. **What "done" looks like:** There is a new `index.html` in the folder. Double-click it, and your browser opens a page with a title and an "Import bills" button.

**Step 2: Build the page.** Say this next:

> Build the skeleton first: a banner at the top of the page, an "Import bills" button in the middle, and a ledger table below it with 6 columns — Date, Time, Transaction ID, In/Out, Amount, Counterparty. Under the table, put three buttons: View by day, View by month, View by year. Build this shape and show it to me.

**Step 3: Three rounds of fixes.** Fix one thing at a time. After each fix, double-click `index.html` to open it and check, then say the next sentence:

- **Round 1 (looks):** "The table is too cramped to read. Make the text bigger and leave more space between the rows."
- **Round 2 (dedupe):** "Import the same bill file twice — a row with the same transaction number should only be kept once, the duplicate should be skipped, and the page should tell me how many rows were skipped."
- **Round 3 (banner):** "The top banner must say clearly what date the latest entry is from and how many days it has been since the last update. The number of days should be calculated automatically from the day I open the page."

**Step 4: Add the features.** Say this next:

> Now wire up the features: 1) Clicking "Import bills" lets me pick a CSV file from my computer; imported rows are deduped by transaction number, duplicates are skipped, and the page tells me how many rows were skipped; 2) Add a "Monthly reconciliation" area — open it on the 1st of every month to see how much was saved this month, with a year-end total line; 3) The top banner calculates "days since last update" automatically from the newest entry in the ledger, with an "Import latest bills to refresh" button next to it that lets me pick a new file and refresh.

**Step 5: Check it off.** Open `index.html` and go through the same 7-item checklist from Step 5 of the Muse version, one by one. It's the same list — not reposted here.

---

## Publish to GitHub (Do It Once)

> Two words first:
> - **GitHub**: a big website for storing code and pages. Anyone who opens your link can see your stuff.
> - **Repository (repo)**: a folder on GitHub that holds your page files.
> - **GitHub Pages**: a free feature built into GitHub that turns your repo into a web address anyone can open — no downloading needed.

**Why this step:** A page that only lives on your computer can't be seen by anyone else. Push it to GitHub, turn on Pages, and anyone can open it from a link. You only do this once.

**Read this first, so you don't waste time:** GitHub's phone app cannot create a new repository. To create one, you must open github.com in a computer browser. Make the empty repo there first, then push your files up from your computer.

### Step 1: Create an Empty Repo on the Website

1. Open https://github.com in your computer browser and log in to your account.
2. Click the `+` in the top-right corner, then click `New repository` ("make a new repo").
3. For the repo name, type `cai-wu-fen-xi-yi-biao-pan` (for the Chinese version, type `cai-wu-fen-xi-yi-biao-pan-zh`).
4. Pick `Public` ("public" — anyone can see it; pick Private if you want to keep it to yourself).
5. **Do NOT check** `Add a README file` — you want an empty repo with nothing in it.
6. Click the green `Create repository` button at the bottom.

**What "done" looks like:** You land on a new page that says `Quick setup` and shows you a web address like `https://github.com/your-username/cai-wu-fen-xi-yi-biao-pan.git`. That's it.

### Step 2: Push Your Files Up

Go back to the terminal, go into your `finance-dashboard` folder (the one you made in the Codex section), and type these 6 commands one by one, pressing Enter after each:

```bash
git init
git add .
git commit -m "First commit: finance dashboard guide"
git remote add origin https://github.com/your-username/cai-wu-fen-xi-yi-biao-pan.git
git branch -M main
git push -u origin main
```

> On line 4, replace `your-username` with your own GitHub username. For example, if your username is `muchan`, that line is `git remote add origin https://github.com/muchan/cai-wu-fen-xi-yi-biao-pan.git`.
>
> **What each line does, in plain words:** `git init` means "start keeping track of this folder"; `git add .` means "take in every file in this folder"; `git commit` means "give this batch a name and save it"; `git remote add origin` means "tell the computer where your repo lives on GitHub"; `git branch -M main` means "the main branch is called main"; `git push` means "push it all up to GitHub."

The first time you push, your browser may pop up and ask you to log in and click authorize — just follow the screen.

**What "done" looks like:** The last line in the terminal says something like `Writing objects: 100%` and `To https://github.com/...`, with no red errors. Refresh your repo page on GitHub and you can see the files you pushed. That's it.

### Step 3: Turn On GitHub Pages

1. On the repo page, click `Settings` at the top.
2. In the left menu, find `Pages` and click it.
3. In the `Source` row, pick `Deploy from a branch` ("publish from a branch").
4. In the `Branch` row, pick `main`, and pick `/(root)` ("the top folder") for the folder. Click `Save`.

**What "done" looks like:** A green line appears at the top of the page, like `Your site is live at https://your-username.github.io/cai-wu-fen-xi-yi-biao-pan/`. That means your page is live.

### Step 4: Wait a Minute or Two, Then Open the Link to Check

Wait a minute or two, then click the link above.

**What "done" looks like:** Your browser opens your finance dashboard page — title, buttons, and table all there. If you see a 404 ("page not found") right away, don't panic — wait another minute or two and refresh.

---

## Use Your Own Bills

**The most important sentence first: never send your real bills to any AI, and never paste them into any chat box.** Your bills are your private business. Everything below uses only your own computer and your own files — nobody else is involved.

1. **Export a CSV bill file first.** In WeChat and Alipay, search for "download bills" and follow the screen to export in CSV format. What you get is a `.csv` file that a spreadsheet app can open.
   - Note: export CSV only, not PDF. The transaction numbers inside a PDF are cut short (only part of the number shows), so dedupe can't recognize them and the same payment gets counted twice.
2. **Look at the header row first.** Open the exported CSV and look at the first row. Our page expects these 6 columns: Date, Time, Transaction ID, In/Out, Amount, Counterparty. If your file's column names are different, rename them to these 6 first — or tell the AI the actual column names in your file when you build the page.
3. **Click "Import bills" and pick the file.** After importing, the page dedupes by transaction number, skips the duplicates, and tells you how many rows were skipped.
4. **Don't delete the original file.** The ledger is the table of contents; the original exported bill file is the evidence. To check a payment, find it in the ledger first, then open the original file to verify. The ledger can be rebuilt any time. A lost original file is gone for good.
5. **Each platform keeps its own numbers.** Look at WeChat's bills by WeChat's own numbers and Alipay's bills by Alipay's own numbers. Never mix several platforms' numbers into one "real total spending" figure. Each platform reports amounts its own way — mix them and nothing adds up.

**Practice with mock data first:** If you don't want to start with your real bills, practice with this mock bill. Save it as a `.csv` file and import it into the page:

```csv
Date,Time,Transaction ID,In/Out,Amount,Counterparty
2026-11-01,08:30,202611010001,Out,25.50,Mock Breakfast Shop
2026-11-01,12:10,202611010002,Out,68.00,Mock Bookstore
2026-11-02,09:00,202611010002,Out,68.00,Mock Bookstore
```

> Everything above is **mock data**: the dates, numbers, amounts, and names are made-up examples. Notice that rows 2 and 3 share the same transaction number (`202611010002`). After importing, the page should show only 2 rows and say "skipped 1 duplicate." That's dedupe doing its job.

---

## Stuck? Here's the Fix

1. **Imported 0 rows.** First check whether the file is a CSV — does the file name end in `.csv`? If you imported a PDF, it won't work. Export a CSV and import again.
2. **The same payment is counted twice.** Check whether the transaction number column is empty or cut short. Without a full number, dedupe has nothing to recognize. Export a fresh, complete CSV and make sure the transaction number column is full.
3. **The monthly totals don't add up.** Check the ledger first, then the original file. The ledger is the table of contents; the original file is the evidence. Trust the original file when they disagree. You can clear the ledger and import again.
4. **The page won't open, or it's blank.** Make sure you double-clicked the `index.html` file — not some other file. If that doesn't help, try opening it in a different browser.
5. **Codex says the folder is not trusted.** Quit Codex first (press `Ctrl + C`), then start it again with `codex --skip-git-repo-check`.
6. **The terminal says `npm: command not found`.** That means Node.js is not installed properly. Install Node.js again (version 18 or higher), then run `node --version` — only when you see a version number is it installed.
7. **Can't find "Open Folder" in Muse.** There is no such action in Muse's chat — you don't need to look for it. Just type in the chat box and let it build the page.
8. **GitHub says permission denied when pushing.** The first push pops up a browser window asking you to log in and authorize — follow the screen. If it still fails, check that the username in the `git remote add origin` line from Step 2 is spelled right.
9. **Pages opens to a 404.** Pages needs a minute or two to take effect after you turn it on — refresh and look again. If it's still 404, go back to Settings → Pages and check that the branch is `main` and the folder is `/(root)`.

---

## Honest Notes

- This guide teaches you the **method**, not one-click deployment code. What is open-sourced here is the method, the build diary, the prompt templates, and the list of traps we fell into. Follow it and you can build a working finance dashboard page.
- The original dashboard also has a server-side database behind it — importing, deduping, and saving all happen on the server. This guide builds the core version that runs directly in your browser: import a CSV, dedupe by transaction number, view spending by day/month/year, a freshness banner at the top, and monthly reconciliation. The server part is not in this guide.
- Record only. Never buy or sell advice. The page never tells you what to buy, what to sell, or whether you spent too much or too little.
- Every number and name on this page is **mock data**. Your real bills and real amounts belong on your own computer only — don't send them to anyone.
- MIT License: this guide is open-sourced under the MIT License, which means you can use it, change it, and teach it to others however you like, as long as you keep this note.

---

## Tiny Dictionary

- **Repository (repo)**: a folder on GitHub that holds your page files.
- **CSV**: the simplest kind of spreadsheet file — columns separated by commas. WeChat and Alipay both let you download bills in this format.
- **Transaction number**: the ID number of one payment. It never repeats. Dedupe recognizes payments by it.
- **Dedupe**: keeping only one copy when the same payment is imported twice.
- **GitHub Pages**: a free feature built into GitHub that turns your repo into a web address anyone can open.
- **MIT License**: the most relaxed open-source license. It means: use it and change it however you like, just keep this note.
- **Node.js**: a basic piece of software Codex needs to run. Without it, Codex won't install.
- **Terminal**: a small window on your computer for typing commands. Every command is copy-paste.

---

*License: MIT*
