# Yle Teksti-TV archive

Unofficial archive of Yle Teksti-TV, the Finnish teletext service.
All pages are captured from the TV signal every 6 hours, starting 2026-12-18.

**Not affiliated with or endorsed by Yle.** The content belongs to Yle and other
rights holders, and is kept here for preservation and research.

## What is here

- One `.tti` file per teletext page: `P100.tti` is page 100, with all its subpages.
- `_capture.json`: when the snapshot was taken and how many pages it has.
- Subtitle pages are left out.
- A page that has been off the air for four captures in a row is removed from
  the current files, but stays in the history.

## Going back in time

The git history is the archive. Every snapshot is one commit, with times in UTC.

    git clone https://github.com/ttxsnap/yle.git
    cd yle

    # How the front page has changed
    git log -p P100.tti

    # All pages as they were at a given time
    git checkout $(git rev-list -1 --before="2026-12-24 12:00 +0200" main)

    # Back to the newest
    git checkout main

## Viewing the pages

`.tti` is a plain text format used by teletext editors. QTeletextMaker and wxTED
can open the files, and vbit2 can turn them back into a teletext signal.

This is not a news service: pages may be hours old or incomplete.
