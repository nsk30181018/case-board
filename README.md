# Case Board

A litigation board for one person to keep up, with a Monday digest email for the colleague you work with. It’s one self-contained web page (`index.html`), with no outside libraries, fonts or servers. It’s built to run as a Claude artifact, where it saves to your Claude account and is the same board on every device where you’re signed in.

- **Home:** what’s due across every case in the next three weeks, topics to discuss, a two-week calendar with travel, what each of you has on the side (so you can see who has room), non-client work, and staffing.
- **Cases:** each case or matter at a glance: due next, live issues, upcoming assignments, and what you’ve put off.
- **Case tracker:**
  - a scrollable timeline by phase, with a quick-add box and a log of every date change
  - “Paste a schedule” to pull dates from an order or docket; it moves dates that are already on the timeline and logs the change
  - the next deadlines, live issues and assignments
  - disputes, claims and counterclaims, and the theory of the case
  - key players, a hot docs inventory, and your team with future staffing needs
  - links to SharePoint and Opus 2
- **Dispute tracker:**
  - a plain-English summary: “We’re fighting with O.C. over … We think … they think … They’re pushing this because …”
  - related disputes, and a way to combine two disputes into one
  - every move in order, side by side (we in blue, they in red), each with its position, support, whether it answered the other side, and its source (link or pasted text)
  - Resolved: yes or no, and how
- **Calendar:** month view and the next 30 days.
- **Monday digest:** the weekly email for your colleague.
  - **Before you send** lists what looks stale so the email is right: past dates and assignments not ticked off, overdue non-client work, disputes with no move in three weeks, put-off items due for a second look, and cases with nothing scheduled ahead. Tick things off right there.
  - **The email:** overdue items, this week, next week, what changed since the last digest (dates moved, new and resolved issues, finished work, new moves in each dispute), where each open dispute stands, topics to discuss, staffing, and who’s away.
  - Add a note at the top, or have Claude draft one. Then **Copy email** and paste it into Outlook (the formatting comes with it), or **Save as Outlook draft** for a file that opens as a ready-to-send draft in Outlook for Windows.
  - **Mark as sent** so next week’s “what changed” starts from there. Home reminds you when a week has gone by.

The sample cases are made up. Remove them from **Backup & settings** when you’re ready.

## Set it up in Claude (for example, on a work account)

An artifact made on one Claude account can’t be moved to a separate organization’s account, so you carry the file over:

1. Download `index.html` from this repository (open it on GitHub, then **Download raw file**).
2. In a chat on the account you want to use, attach `index.html` and ask:

> Publish this file as an artifact, unchanged, titled “Case Board”. Then declare these capabilities on it: `{"db": {}, "downloads": {}, "sample": {"images": true}, "ui": {"claims": "all"}}`.

3. Open the artifact and choose your names. Pin it or bookmark its link so it’s one tap away on Monday mornings.

The board isn’t meant to be shared: you keep it, and the Monday digest is how your colleague hears what’s going on. With the capabilities above, the Claude features turn on:

- **Ask Claude** on a case. Claude answers from that case’s tracker only.
- **Draft with Claude** on a dispute. Claude fills in the next move from a pasted email or letter, or drafts the plain-English summary.
- **Read with Claude** when pasting a schedule, including docket screenshots.
- **Draft the note with Claude** on the Monday digest.

**Updating it later:** attach the new `index.html` in a chat on that account and ask Claude to update the existing Case Board artifact with it, unchanged. Updating the same artifact keeps your data; publishing a new one starts an empty board.

The board starts empty apart from optional sample cases, so client information exists only in the account where you enter it. Check your firm’s policies before putting client information into any tool.

## Other ways to run it

Opened as a plain web page (for example, on GitHub Pages, which needs a public repository or a paid GitHub plan), the board saves in that browser on that device only, with no sync between devices. Use **Backup & settings → Save a backup** and **Restore** to move data. On an iPad, open the Pages address in Safari and tap **Share → Add to Home Screen**; it then opens full screen and works offline.

## Files

- `index.html`: the whole app
- `manifest.webmanifest`, `sw.js`, `icons/`: Home Screen install and offline support (used on GitHub Pages, ignored inside Claude)
- `.nojekyll`: tells GitHub Pages to serve the files as they are
