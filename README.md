# Alice Calendar: photo backup, sync and catalog

A system that backs up photos from a camera's SD card to two drives, proves every copy is good, and turns the result into a calendar you can browse by day. I built it to look after 7,700+ photos of my dog, Alice.

> This is a write-up. The code is in a private repository.

<img src="assets/calendar.png" width="900" alt="Month view for August 2026: each day shows a cover photo of Alice and a photo count">

## The problem

Erasing a camera card can't be undone. Before I erase one, I want proof that every photo on it is stored correctly in two places. "The copy finished without an error" is not proof.

A backup can also fail quietly later: a drive goes bad, or the restore turns out not to work. I don't want to learn that on the day I need it.

So the system follows four rules:

1. **Never overwrite or delete a photo.** Copies are add-only.
2. **Never trust a copy until it has been read back and checked.**
3. **Never say a card is safe to erase unless every photo was checked in that same run.**
4. **Test the backups on a schedule, not during a disaster.**

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/how-it-works-dark.png">
  <img src="assets/diagrams/how-it-works-light.png" width="900" alt="Photos go from the camera card to an archive drive and an SSD inbox, then through sync, index and score into a SQLite catalog that the calendar app reads">
</picture>

1. **Back up.** Each photo is copied from the card to both drives. Both copies are made straight from the card, so a bad copy on one drive can't spread to the other.
2. **Sync.** New photos in the inbox are copied into a library that only the app writes to. I can tidy the inbox without affecting the library.
3. **Index.** Each new photo is opened once. Its date, camera details and SHA-256 hash go into SQLite, and a thumbnail and preview are made.
4. **Score.** Apple Vision looks at each preview to find Alice and judge the shot, so each day can show its best photos.

Each step skips what is already done, so it is safe to run again.

## How a copy is proven good

Each backup copy needs three SHA-256 hashes that match:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/copy-check-dark.png">
  <img src="assets/diagrams/copy-check-light.png" width="900" alt="Hash A and hash B come from two reads of the card and hash C from reading the copy back; if all three match the copy is renamed, otherwise it is deleted and an error is reported">
</picture>

| Check | What it catches |
|---|---|
| A and B differ | A bad read from the card |
| B and C differ | A bad write to the drive |

Four details make this hold up:

- **Flush before checking.** "Written" can still mean "in memory". The copy is flushed with macOS's `F_FULLFSYNC`, which asks the drive itself to save its cache.
- **Read back without the cache.** The check turns off file caching, so it reads what the drive stored and not what is still in memory.
- **Rename last.** The real file name only appears after every check passes, so a half-finished copy can't be mistaken for a photo.
- **Keep both on a name clash.** If a different photo already has that name, the new one is saved under another name.

### If it stops halfway

| Stops | What is on disk | Next run |
|---|---|---|
| While copying or checking | A leftover `.partial` file | Removes it and copies again |
| After the rename | A complete, checked photo | Sees that it matches and skips it |

## How I know the backups still work

A good copy today says nothing about next month, and a backup I have never restored from is only a hope. So checking them is a routine:

| When | What runs |
|---|---|
| After each backup from the app | A fast check and a small practice restore |
| Every week, overnight | A deeper check that re-reads the stored photos on every drive that is plugged in |
| Before erasing a card | A full comparison of the card with both drives |

**The practice restore** acts as if the main SSD had died. It takes a sample of photos from the archive drive, plus every photo I starred or hid, and runs them through the real sync and index steps into an empty temporary library. Then it checks that those starred and hidden photos came back. The real library is never touched.

**The weekly check** hashes every backed-up photo again and compares it with the hash saved when the copy was proven good. If the two drives disagree, the saved hash shows which one went bad. It also opens each photo to make sure it isn't broken.

The checks only report. They never repair or delete anything, and a failed check shows a warning in the app.

## Design decisions

**A quick check every day, a full check before erasing.** Re-reading 879 photos (8 GB) on the card and both drives took about 10 minutes, too slow for daily use. The daily run skips photos whose size and date already match, and fully checks new copies. It is never allowed to say "safe to erase". Only the full check can, and only if every photo matches on both drives, there are no errors and nothing needs review.

**Facts in SQLite, photos on disk.** Opening a day is an indexed query on the date, so it never has to open the photos. Thumbnails and previews are named by their hash, so serving one needs no database query at all.

**Hide duplicates, never delete them.** Two files with the same hash are the same photo. The catalog shows one and marks the other, so a mistake in this step can hide a photo but not lose one.

**Keep working with the drive unplugged.** The catalog and thumbnails live on the Mac, so the calendar still works without the SSD. Writes do the opposite: if a drive is missing, backup and sync stop. They never create the missing folder, which would quietly put "backups" on the wrong disk.

<img src="assets/best-of-day.png" width="900" alt="Best shots for September 11: 67 photos narrowed down to the 10 best moments">

*One day narrowed from 67 photos to the 10 best moments.*

## Limits

- It is built for one user on one Mac. It is not a distributed system.
- Both drives are in the same home. There is no off-site copy yet, so it doesn't meet the 3-2-1 backup rule.
- The weekly check only covers drives that are plugged in. The archive drive usually isn't, so it mostly gets the fast check and practice restore after backups.
- The practice restore uses a sample, not every photo.
- Repairs are manual: the check finds a bad file, and I copy the good one back.
- Videos are not backed up. If the card has any, it warns about them and won't call the card safe to erase.
- The calendar shows JPEG photos only.

## How I'd scale this

This part is a design exercise, not something I built. For 10 million users the ideas stay the same, but each part becomes its own service:

| Here | At scale | Why it changes |
|---|---|---|
| Portable SSD | Object store, such as S3 | One drive can't hold it all or survive a failure |
| SQLite | Database split by user | About 1 TB of new rows a month would outgrow one machine |
| `.partial`, then rename | Upload in parts, then join them | The same commit point, over a network |
| Sync button | Queue and workers | Many users upload at once, and jobs need retries |
| Copies on two drives | Copies or erasure coding across data centers | In a large fleet, some drives fail every day |
| Weekly check, repaired by hand | Constant background checks (scrubbing) with automatic repair | With that many drives, something is always failing |

The full design, with the upload flow, crash handling and the numbers behind it, is in [docs/scaling.md](docs/scaling.md).

## What I learned

- **Match the cost of a check to the cost of the mistake.** A cheap check is fine every day. The expensive one belongs right before the step you can't undo.
- **Make every step safe to repeat.** If a copy is interrupted, the fix is to run it again.
- **A check only covers the moment it ran.** A copy that was good in August still needs checking in December.
- **Practice the restore.** Making copies is half of a backup. The other half is showing you can get the photos back.

## Tech stack

| Part | Built with |
|---|---|
| Backup, sync and catalog | Python, SQLite |
| API | FastAPI |
| Calendar | React, TypeScript |
| Photo scoring | Swift, Apple Vision |
| Timelapse videos | ffmpeg |
| Quality | 950+ Python tests and 380+ front-end tests, run in CI |

I set the rules and made the design decisions. AI coding agents wrote most of the code under my direction, and I checked the results.
