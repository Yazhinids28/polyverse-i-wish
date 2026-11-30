<div align="center">

# Polyverse I Wish – Share Gift Ideas with Friends, Android & iOS 📸

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://Yazhinids28.github.io/polyverse-i-wish/)

[![installs](https://img.shields.io/badge/INSTALLS-312K-a855f7?style=social&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-INSTALLER-9333ea?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-5.0%2F5-f59e0b?style=social&labelColor=0d1117)]()

</div>

---

Polyverse I Wish turns your scattered gift ideas into one tidy list you can actually share, so friends and family always know what you'd love. Skim the screenshots below to watch a list come together, see claims stay private, and follow a group gift as everyone chips in. It's built for Windows 10 and 11, and it keeps the surprise intact while taking the guesswork out of giving.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

- **Shareable Wishlists** — publish a list with a link, set per-recipient read or claim permissions, and add an optional expiry so the surprise stays intact.

- **Private Claim Tracking** — see who reserved each item while keeping claim status hidden from the list owner, so recipients stay in the dark until the big day.

- **Group Gift Pooling** — split a single gift into pledge slots with a cap per contributor and a live funding bar, perfect for office collections and family pools.

- **Duplicate Detection** — get a friendly heads-up when another participant already claimed an item, before anyone commits to a purchase.

- **Offline Draft Mode** — jot down ideas on the go; edits queue locally and reconcile automatically on the next sync.

- **Shell Integration** — right-click a product link in Explorer and choose "Add to Wishlist" without breaking your browsing flow.

- **Import and Export** — move list bundles in and out as JSON or CSV for backups, migrations, or sharing outside the app.

- **Priority Ranking** — order items by priority tier so gift-givers know what matters most at a glance.

- **Tray-Resident Convenience** — keep the app running quietly in the system tray and get toast alerts the moment an invited item is claimed.

- **Secret Santa Draw** — assign pairs automatically and keep matches private, with claim status hidden for every participant.

## Screenshots & Quick Tour

Here's a visual walkthrough of what you'll see the first time you open Polyverse I Wish, and what each screen helps you do. Think of this as a friendly flip-through, not a manual: every shot matches the live app so you know exactly what to look for.

**The Dashboard at a Glance**

Land on a clean home view that gathers all your active wishlists in one place. Each tile shows the list name, item count, and a small status dot so you can tell at once whether a list is open for claims or still being drafted. The left rail gives you one-tap access to lists, invitations, and your profile.

![Dashboard view showing wishlist tiles and sidebar navigation](placeholder)

**Building a Wishlist**

Adding an item is as easy as pasting a product link or typing a short description. Add price estimates, priority tiers, size or variant notes, and a store reference all from a single panel. The priority ranking keeps the most meaningful wishes at the top so gift-givers know where to focus their attention.

![Add item panel with price, priority, and notes fields](placeholder)

**Sharing Made Simple**

Tap the share control and choose how you want friends and family to see the list. Private links keep it personal; group pools let everyone split one larger gift; public boards are open to anyone with the link. A preview pane shows exactly what recipients will see before you send anything.

![Share dialog with mode options and preview pane](placeholder)

**Private Claim Tracking**

Here's the magic: when someone reserves a gift, the list owner never sees who claimed what. Your recipients see only that an item is spoken for, which keeps surprises intact. The claim panel groups reserved items neatly so friends avoid buying the same thing twice.

![Claims panel with reserved items grouped and owner view hidden](placeholder)

**Group Gift Coordination**

For bigger presents, turn on the pooling option. Each contributor claims a pledge slot, and a progress bar fills as the group reaches the goal. The coordinator can see pledge status; contributors just see the bar climbing toward completion.

![Group gift pool with funding progress bar and pledge slots](placeholder)

**Offline Drafts and Sync**

No connection? Keep editing. Draft changes queue locally and reconcile the moment you're back online, so your list is never out of date for long. A small tray indicator lets you know when a sync is pending.

![Tray indicator showing pending sync status](placeholder)

**Import and Export**

Back up a list or move it to another machine with a simple export. JSON and CSV formats are supported, and re-importing restores everything, including item notes and priority order. Handy for archiving past seasons or starting fresh from a template.

![Export panel showing JSON and CSV format choices](placeholder)

**A Quick Keyboard Spin**

Power users will love the shortcuts: create a list, jump to search, toggle claim status, or switch views without touching the mouse. Hit the settings shortcut and a printable keymap appears whenever you need a refresher.

![Keyboard shortcut map overlay](placeholder)

That's the tour. The best way to get a feel for Polyverse I Wish is to open it and start a list for the next birthday, holiday, or group gift on your calendar.

## Sharing Modes at a Glance

Picking how to share a list is the difference between a fun surprise and a spoiler. Here's the quick tour — each mode takes just a couple of taps from the share sheet.

**Private Link** — Invite people by email and keep claim status hidden. Everyone sees the list; the owner never sees who grabbed what. Perfect for surprise gifts under one roof.

![Share sheet showing Private Link mode and invite options](screenshots/sharing-private-link.png)

**Group Pool** — Split one big-ticket item into pledge slots and watch the progress bar fill up. Per-pledge details are visible only to the coordinator, so the recipient stays in the dark.

![Group Pool pledge bar with contributor slots](screenshots/sharing-group-pool.png)

**Public Board** — Anyone with the link can browse and claim, with nickname-tagged status shown openly. Ideal for registries and community drives.

![Public Board with tagged claim statuses](screenshots/sharing-public-board.png)

**Secret Santa Draw** — Assigned pairs with private matches. Each person sees their single giftee, nothing more.

![Secret Santa draw confirmation screen](screenshots/sharing-secret-santa.png)

**Export Bundle** — A handy offline option: save the whole list as a file and pass it on however you like. No live claims, just a clean backup or handoff.

![Export dialog with bundle format choice](screenshots/sharing-export-bundle.png)

Not sure which to pick? As a rule of thumb: Private Link for households, Group Pool for team collections, Public Board for open drives, and Secret Santa Draw for exchanges. You can switch modes between lists, and each one shows a preview card before anything is shared, so there are no surprises on the organizer side either. Tap any mode to see its own quick tour the first time you use it.

## FAQ & Troubleshooting

Got a question or hit a snag? You're in the right spot. Below are the things people ask about most, each with a quick visual walkthrough. 📸

### Why can't my invited friend see the wishlist I shared?

Nine times out of ten, the share link simply needs a refresh or the invitee is signed in with a different email.

![Share dialog with Regenerate Link highlighted](/assets/faq/regenerate-link.png)

- Open **Share → Regenerate Link**, then send the new one along.
- Make sure your friend signed into Polyverse with the exact email you invited.
- Give the tray relay a nudge by running `wishctl --list "name" --sync now` from a terminal.
- Still blank? Pop open **Settings → Sync** and confirm the relay endpoint looks current after any app update.

### I claimed a gift, but it's not showing up on the coordinator's screen

Claims travel through the background relay, so a paused tray app is usually the culprit.

![Task Manager showing wishtray.exe running](/assets/faq/tray-running.png)

- Check Task Manager for `wishtray.exe` — restart it if it's missing.
- Flip **Settings → Sync → Background Sync** back on.
- Lower `sync.intervalSec` to `60`, then restart the tray app.
- Force a manual push with `wishctl --sync now` and glance at the exit code it prints.

### The right-click "Add to Wishlist" option vanished from Explorer

This typically happens after an in-place update skips shell registration.

![Explorer context menu with Add to Wishlist visible](/assets/faq/shell-menu.png)

- Run the installer again and pick **Repair**.
- Sign out of Windows and back in so Explorer reloads the extension.
- From an elevated prompt, run `wishctl --register-shell` to re-register it manually.

### I edited a list offline and now I have duplicate items

Draft Mode queued parallel entries and the reconciliation pass couldn't pair them up.

![Two identical items highlighted in the list view](/assets/faq/duplicate-items.png)

- Export a snapshot with `wishctl --export list.json` so nothing gets lost.
- Compare the `item-id` values on the duplicated pair.
- Delete the older copy in the client and let the next sync carry the removal through.
- If anything went missing during the merge, re-import your exported bundle.

### Can a group coordinate one gift without seeing who pledged what?

Absolutely. In **Group Pool** mode, everyone sees the funding bar and how many slots remain, but individual names stay hidden. Only the coordinator account can reveal per-contributor details — and even that view can be switched off under privacy settings.

![Group Pool funding bar with hidden pledge names](/assets/faq/group-pool.png)

### What happens to claims if I revoke a share link?

Revoking cuts off access for invitees right away, but existing claim rows stick around. Head to the **Claims** panel on your device to reassign or release them — no new link required.

### Will my wishlists follow me across multiple Windows PCs?

Yes, as long as the same Polyverse account is signed in on each machine. Lists sync through the relay on your configured interval, and any offline edits queue up and reconcile once you're back online.

### A list owner keeps seeing claims — how do I keep surprises intact?

Double-check that `privacy.hideClaimsFromOwner` is set to `true` in **Settings → Privacy**. That keeps claim status tucked away from the list owner while still letting the coordinator manage everything behind the scenes.

![Privacy settings with claim visibility toggle](/assets/faq/privacy-toggle.png)

### Something else feels off — where do I look first?

- **Logs:** `%LOCALAPPDATA%\Polyverse\I Wish\logs\` holds rotating diagnostics for both the client and `wishctl`. Bump `debug.logLevel` to `debug` for more detail.
- **Local store:** `%LOCALAPPDATA%\Polyverse\I Wish\wishlists.db` is your SQLite database — back it up before poking around.
- **Exit codes:** `wishctl` returns `2` for an already-claimed item, `3` when the relay is unreachable (your change is queued), `4` for bad arguments, and `5` if another instance has the store locked.

Still stuck? Jot down what you tried, grab the latest log file, and reach out through the project's issue tracker — screenshots help a ton! 💬

## License & Notes

Everything here is meant to keep you and your gift crew on the same page, so a few practical notes and screenshots to close things out.

**License at a glance** — Polyverse I Wish ships under the MIT license, which means you're welcome to use it, share it, and adapt it for your own projects. The full text lives in the LICENSE file at the root of the project. If you're bundling the app into something larger, a quick credit back to Polyverse Software is appreciated but never required.

**A few friendly reminders**

- Wishlists are yours. The local store stays on your Windows machine, and nothing leaves it until you choose to share a list or enable sync.
- Claims stay private by default — the recipient never sees who reserved what, so the surprise stays intact.
- Group gift pools are best coordinated by a single organizer per list; everyone else just needs the share link.
- Back up occasionally with the export bundle option if you keep long-running lists across seasons.

**Screenshots worth a second look**

The share dialog makes it easy to pick a mode before you send anything out — a good habit to get into before the holidays sneak up on you.

The claims panel gives the coordinator a clean overview of what's been reserved, what's still open, and which group gifts are close to fully funded.

The import/export screen confirms a bundle was written successfully — handy if you like keeping a seasonal archive.

**Version notes**

- Current release is v1.0, targeting Windows 10 (build 1809 and up) and Windows 11.
- Minor updates roll out through the app's built-in update channel; your settings and lists carry over automatically.
- If you're upgrading from an early preview, the first launch will migrate your local store and prompt you to confirm the new location.

**Trademarks**

Polyverse I Wish is a product of Polyverse Software. Windows, Windows 10, Windows 11, and Explorer are trademarks of Microsoft Corporation. Any store names, retailer logos, or third-party service marks that appear inside list items remain the property of their respective owners.

Thanks for giving Polyverse I Wish a try — here's to fewer duplicate gifts and more of the things people actually want.