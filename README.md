# TikTok Live Rank Scraper

**Turns a TikTok LIVE ranking on a phone into a spreadsheet of creators and their @usernames.** A Windows desktop app that reads an Android phone over USB.

> The code is private. The example rows below are made up.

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

## What you get (example)

| Name | Score | Handle | Match |
|---|---|---|---|
| Creator One | 12,400 | @creator.one | exact |
| Creator Two | 9,850 | @creator_two7 | unconfirmed |
| Creator Three | 7,300 | | no_results |

## What is automated

| Task | How |
|---|---|
| Scrolling the ranking | Reads, swipes and repeats up to rank 99 |
| Avoiding repeats | Only new names are added on later runs |
| Wrong league | The scrape stops if the phone shows a different league |
| Arabic and emoji | Typed through a companion keyboard on the phone |
| Uncertain matches | Labelled, never presented as correct |
| Old results | Not overwritten |

## Limits

- You open the ranking screen on the phone yourself.
- TikTok updates can change its screens and break reading.
- Each username lookup takes several seconds.

## Tools

Python · Windows · Android over USB (adb) · a companion Android app · CSV
