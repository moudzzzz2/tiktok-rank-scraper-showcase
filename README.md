# TikTok Live Rank Scraper

**Turns a TikTok LIVE ranking on a phone into a spreadsheet of creators and their @usernames.** A Windows desktop app that reads an Android phone over USB.

> The code is private. The first picture is the real app window. The other pictures are illustrations with example data.

## The problem

A ranking shows nicknames, not usernames. Copying 99 rows by hand and then searching each name takes hours, and it is easy to pick the wrong account.

## How it works

```mermaid
flowchart LR
    A[Ranking open on the phone] --> B[Scrape rank, name and score]
    B --> C[Search each name]
    C --> D{Nickname matches exactly?}
    D -->|Yes| E[exact]
    D -->|No| F[Marked for a manual check]
    E --> G[CSV]
    F --> G
```

## The app

![Rank Scraper window with ranking types, username lookup and log](screenshots/main-window.jpg)

1. **Scrape names.** Pick Hourly, League, Popular LIVE, Gaming or Friends.
2. **Get usernames.** Pick a scraped file and how many names to look up.
3. **Follow the log.** It shows progress as rows are read.

## Stage 1: reading the ranking

1. You open the ranking screen on the phone and choose the type in the app.
2. The tool returns the list to the top, because a ranking popup can open part-way down.
3. It reads the visible rows, swipes and reads again until it has ranks 1 to 99 or no new rows appear.
4. The top-three podium and the regular rows have different layouts, and both are collected.
5. A new timestamped CSV is saved with run number, name and score.

![Illustration of a scrape in progress](screenshots/scrape-log-v2.png)

![Illustration of the scraped list](screenshots/scraped-list-v2.png)

## Stage 2: finding the @usernames

1. You pick a scraped file and how many names to look up.
2. For each name the tool opens search, types the name and opens the Users tab.
3. It reads each result as a handle and nickname pair.
4. A handle counts as confirmed only when the nickname matches exactly.

![Illustration of usernames with their match status](screenshots/handles-v2.png)

| Status | Meaning |
|---|---|
| exact | Nickname matches exactly |
| unconfirmed | First result recorded as a guess; check it by hand |
| no_results | The search returned no users |
| stale_results | The results screen did not update in time |
| no_users_tab | The Users tab could not be reached |
| type_failed | The name could not be typed |

## What is automated

| Task | How |
|---|---|
| Scrolling the ranking | Reads, swipes and repeats up to rank 99 |
| Avoiding repeats | Only new names are added on later runs |
| Wrong league | The scrape stops if the phone shows a different league |
| Arabic and emoji | Typed through a companion keyboard on the phone |
| Uncertain matches | Labelled, never presented as correct |
| Old results | Not overwritten |

## Problems solved while building it

| Problem | Solution |
|---|---|
| Android's standard screen reader waits for a still screen, which live animations never give, costing about 12 seconds per failed read | A companion app reads the screen instead |
| Typing over USB could not handle Arabic or emoji | A companion keyboard types the text |
| A common name can return the wrong account | Every handle is checked against the nickname |
| Old rows linger after switching tabs | It waits until two readings agree |
| The wrong league could be saved under a label | The scrape is refused if the league differs |

## Limits

- You open the ranking screen on the phone yourself.
- TikTok updates can change its screens and break reading.
- Each username lookup takes several seconds.

## Tools

Python · Windows · Android over USB (adb) · a companion Android app · CSV
