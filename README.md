# Time Card

A simple hours tracker for people who work several contract jobs at once.

> **This is a demo copy.** Every job name, task and hour in it is made up. There are no pay rates or earnings in this version.

## Why I built it

I do AI evaluation work for more than one platform, and each one logs hours its own way: one uses a timer, one is paid per task, and their pay periods all run on different schedules. I wanted one place to see all my hours at a glance, and a backup record in case a platform's own timesheet ever loses an entry.

I designed it and built it with AI (Claude) as my coding partner.

## What it does

- **A timer for each job.** Start and stop with one button. Jobs that are paid per task ask for the task name before the timer starts.
- **Totals at a glance.** Hours today, this week and this month across every job.
- **Pay periods per job.** Each job card shows hours for its own pay period (weekly, twice a month, or the 10th to the 9th).
- **"Logged at the job" checkbox.** Every entry has one, so it's easy to see what still needs to be copied into a platform's own system. Unlogged entries are flagged in red.
- **Work log.** A day-by-day list you can filter by job or by "unlogged only," with a form to add or fix time by hand.
- **CSV download** for a spreadsheet backup.

## How to try it

1. Download `index.html`.
2. Open it in any web browser.

That's it. There's nothing to install and no account. Your entries are saved in your own browser on that device. **Reset sample data** brings back the demo entries.

## How it's built

One HTML file with plain HTML, CSS and JavaScript. No frameworks, no server, and nothing is sent anywhere. It follows your device's light or dark mode and works on a phone.
