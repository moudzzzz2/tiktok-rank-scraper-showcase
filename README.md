# TikTok Live Rank Scraper: How the Workflow Works

> This repository is a showcase. It explains what the project does. The source code is not included.

A desktop tool that reads the public ranking screens of TikTok LIVE on an Android phone, records each creator's rank, nickname and score, and then finds the matching @username for each name. It runs on a Windows laptop, and the phone is driven over USB. It does not use a TikTok API or ask for a password; it works through the TikTok app already signed in on the phone. The tool only reads what is already on the phone's screen.

---

![Rank Scraper window with ranking types, username lookup and log](screenshots/main-window.jpg)

## 1. What it does

The tool answers two questions for a list of TikTok LIVE creators:

1. **Who is ranked, and where?** It captures the rank number, display name and score from a ranking list (Hourly, League, Popular LIVE, Gaming or Friends).
2. **What is their @username?** It searches each display name inside TikTok and reads the handle from the search results, but only accepts a handle when the nickname matches exactly.

The output is a set of spreadsheet-style CSV files that can be opened in Excel or Google Sheets.

---

## 2. Who it is for, and what you need

- A Windows PC with Python installed.
- An Android phone with Developer Options and USB debugging turned on.
- A USB cable.
- A small companion Android app, called **Dumper**, installed on the phone and switched on under the phone's Accessibility settings. Dumper lets the PC read what is on the screen and type text into the search box.
- The Android platform tools (a standard Google utility called adb) on the PC, which is how the PC talks to the phone.

The phone must have TikTok installed and be logged in.

---

## 3. The big picture

The workflow has two stages, both launched from one window:

```
Phone (TikTok ranking screen)
        |
        |  Stage 1: read rank, name, score
        v
Scraped list (CSV file, saved on the Desktop)
        |
        |  Stage 2: search each name, confirm the nickname, read the @handle
        v
Final list with @usernames (new CSV file)
```

Each stage can be run on its own, and stage 2 can be run on any earlier scrape file.

---

## 4. Stage 1: Scraping names

### What the user does
1. On the phone, the user opens TikTok, enters a LIVE, and opens the ranking screen by hand. (Automatic navigation was tried but was unreliable, so this step stays manual.)
2. On the PC, the user picks one of the ranking types and clicks **Scrape Names**.

### Ranking types
- **Hourly Ranking**: the hourly leaderboard. Any tab of the ranking popup can be open; the tool switches to the right tab itself.
- **League**: a league such as A1 to D5. The user picks the league in a dropdown. Before scraping, the tool checks that the phone is showing that league. If it is not, the scrape is stopped, so no data gets labelled with the wrong league.
- **Popular LIVE**: the popular-LIVE leaderboard. Handled the same way as Hourly.
- **Gaming Ranking** and **Friends Ranking**: separate screens with their own layouts. The user must open that exact screen on the phone first. The tool then reads whatever is on the screen.

### What happens during a scrape
1. The tool scrolls the list back to the top, because the popup can open part-way down.
2. It reads the rows on screen, then swipes down and reads again. It repeats this until it has every rank from 1 to 99, or until the list stops producing new rows.
3. Podium positions (the top three) and regular rows are handled as two different layouts, and both are collected.
4. It shows live progress in the log window, for example "seen so far 14 (+3)".

### What gets saved
- A new CSV file is written each time, with a timestamp in the file name, so an earlier scrape is never overwritten.
- The file lives in a shared output folder on the Desktop: **FFD Output > TikTok Scraper**.
- Each row has three columns: a **run number**, the **name** and the **score**.
- Names already seen in earlier runs are not added again. Only genuinely new names are added, and each is tagged with the number of the run that found it. This means a creator who moves up or down the ranking keeps their original record.

---

## 5. Stage 2: Looking up @usernames

### What the user does
1. In the second section of the window, the user picks a scraped file from the dropdown.
2. The user chooses how many names to look up: all of them, or a set number from the top.
3. The user clicks **Get Usernames**.

### What happens during a lookup
1. The tool goes back to TikTok's home screen and opens search.
2. For each name in the file, it types the name into the search box, runs the search, and opens the **Users** tab.
3. It reads each result as a pair: the @handle and the nickname shown underneath.
4. It looks for a result whose nickname matches the name exactly.

### Match status
Every row in the output gets a status label, so the user knows how far to trust it:

| Status | Meaning |
|---|---|
| **exact** | A result's nickname matches the name exactly. This is the most reliable outcome. |
| **unconfirmed** | Results were found, but none matched the nickname exactly. The first result's handle was recorded as a best guess, so it should be checked by hand. |
| **no_results** | The search ran but returned no Users. |
| **stale_results** | The results screen did not update to the new search in time. |
| **no_users_tab** | The Users tab could not be reached. |
| **type_failed** | The name could not be typed into the search box. |

The tool deliberately does not use TikTok's faster "search as you type" suggestions. Those can show a handle without any way to confirm it belongs to the right nickname, so the tool always runs the full search and checks the result.

### What gets saved
- A new CSV file is written with the original rows plus a **handle** column and a **match** column.
- The file name is the original file name plus "with_handles" and a timestamp.

---

## 6. Where it runs, and when

- **Where**: the PC is the brain. The phone is the source of the data. Everything is driven through a USB connection, apart from a small online status check the app makes.
- **When**: it runs only when the user clicks a button. There is no background scheduling. A typical session is: open the ranking screen on the phone, scrape a list, then look up usernames for part or all of it.
- **Timing**: each name in a lookup takes several seconds, because the phone has to be searched and read every time. A long list is a long wait, which is why the "how many" option exists.

---

## 7. Why it is built the way it is

Several choices exist because of problems that came up during development:

- **The phone's screen is read through the Dumper app, not through Android's standard screen-reader tool.** The standard tool waits for the screen to go still, and TikTok's live animations and chat never let it, which cost about 12 seconds per failed read.
- **Text is typed through a companion keyboard inside Dumper.** Standard typing over USB cannot handle Arabic or emoji, and it crashed on the test phone.
- **Every name is checked against its nickname.** A search on a common name can return the wrong account, so an unverified result is labelled as such instead of being presented as correct.
- **Tab switches wait for the list to settle.** After switching a tab, the old tab's rows can linger on screen for a moment. The tool waits until two readings agree before it trusts the list.
- **Old results are never overwritten.** Each scrape adds to the record rather than replacing it.
- **The league check prevents mislabelling.** A scrape is refused if the phone is showing a different league than the one selected.

---

## 8. Limits and maintenance

- **TikTok changes its screen IDs regularly.** Each app update can rename the internal labels the tool uses to find rank numbers, scores, names and the search box. The tool keeps a list of recent label names and a position-based fallback, so most updates are absorbed automatically. When a scrape suddenly returns only the podium, or nothing at all, the labels need to be re-checked.
- **Layout changes can break things silently.** If TikTok moves buttons, the search button position may need updating.
- **Phone connection problems are common.** If the PC cannot see the phone, check that it is switched to file-transfer mode, that USB debugging is allowed for this PC, and that the Windows driver for the phone is installed.
- **Packaged build.** The tool can be bundled into a single Windows program. After any code change, the bundle must be rebuilt, or the old version keeps running.
- **Origin.** The tool was first built on a Mac and later moved to Windows. 

---

## 9. Summary

In short: the user opens a TikTok ranking on their phone, the PC reads every creator on that list, and then the PC searches each name on TikTok and records the @username, but only trusts a match when the nickname is exactly right. The results are saved as dated spreadsheets, with each run kept separate from the last.

## 10. Tools

Python · Windows · Android phone over USB · adb · Dumper companion app · CSV files
