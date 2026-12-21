# Case Board

A shared board for two litigators. It’s one self-contained web page (`index.html`), with no outside libraries, fonts or servers.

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

The sample cases are made up. Remove them from **Backup & settings** when you’re ready.

## Install on an iPad (GitHub Pages)

1. In this repository, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
2. After a minute, open the site address GitHub shows (`https://<your-username>.github.io/<repo>/`) in **Safari** on the iPad.
3. Tap **Share → Add to Home Screen**. Case Board opens full screen and works offline.

**Where the data lives:** in that browser on that device, and nowhere else. Nothing is sent to a server. The Home Screen app keeps its own storage, separate from Safari tabs. To move data between devices or people, use **Backup & settings → Save a backup** and **Restore**.

The site itself is public if the repository is public, but it ships no client data. Anything you type stays on your device.

## Use it as a Claude artifact (for example, on a work account)

As an artifact, the board can be shared: everyone you share it with as a Contributor or Editor sees and edits the same board, and the Claude features turn on:

- **Ask Claude** on a case. Claude answers from that case’s tracker only.
- **Draft with Claude** on a dispute. Claude fills in the next move from a pasted email or letter, or drafts the plain-English summary.
- **Read with Claude** when pasting a schedule, including docket screenshots.

To set it up, upload `index.html` to a Claude chat in that account and ask:

> Publish this file as an artifact, unchanged, titled “Case Board”. Then declare these capabilities on it: `{"db": {}, "sample": {"images": true}, "downloads": true, "ui": {"claims": "all"}}`.

Then use Claude’s **Share** button to add your colleague.

An artifact made on one Claude account can’t be moved to a separate organization’s account, so carrying this file over is how you get it there. The board starts empty apart from optional sample cases, so client information exists only in the account where you enter it. Check your firm’s policies before putting client information into any tool.

## Files

- `index.html`: the whole app
- `manifest.webmanifest`, `sw.js`, `icons/`: Home Screen install and offline support (used on GitHub Pages, ignored inside Claude)
- `.nojekyll`: tells GitHub Pages to serve the files as they are
